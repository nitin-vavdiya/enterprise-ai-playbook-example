# Design — payment-settled-notification

## 1 Approach (per repo)

### Ostrich-AI/ostrich-notification (merge_order 1 — expand first)
- Add `IN_APP = "in_app"` to `Channel` enum (`app/constants/enum.py`).
- Migration: nullable `user_id` column on `notifications` (model already has
  a unique `idempotency_key` column — reuse it for exactly-once on the
  notification side; no new idempotency machinery needed).
- Service: `NotificationService` currently hard-rejects anything but
  transactional email — add an in_app path: validate `user_id` present,
  persist row, set terminal delivered status on insert (store-only; no
  provider, no ASB hop needed for in_app).
- New protected controller: GET list endpoint under the app's protected API
  path (`{api_base_path}/protected/notifications`) reading `X-User-Id`;
  401 when header absent/empty; filters `channel = in_app AND user_id = ?`,
  newest-first, limit 20 (max 100). The existing gitops Kong route prefix
  `/notification/api/protected` already applies `custom-jwt-auth` (which
  sets `X-User-Id` — kong python-plugins/custom-jwt-auth.py:183), so the
  endpoint is gateway-authenticated with zero gateway changes.
- POST create request schema: `user_id: str | None` (optional — required
  only when channel is in_app; enforced in service/validator).

### Ostrich-AI/ostrich-gitops (merge_order 2 — config before consumer deploy)
- `environments/dev/helm-values/ostrich-payments-values.yaml` (+ other envs
  in scope): add `NOTIFICATION_SERVICE_BASE_URL` (in-cluster service URL) to
  the payments configMap. Additive env: old payments pods ignore it.
- Kong routes — split claim:
  - notification GET: NO new route (protected prefix + custom-jwt-auth, see above).
  - payments WEBHOOK: routability FIX required. The Kong default route
    `/payments/api` applies `custom-jwt-auth`
    (ostrich-payments-values.yaml:87-102) and provider webhooks carry NO
    JWT — a webhook mounted under that prefix would be rejected at the
    gateway. A JWT-free `/payments/api/public` route already exists
    (values:39-53, plugins: request-id/rate-limit/cors only). Decision: the
    webhook endpoint MUST be reachable under that public prefix (preferred —
    zero route changes) or via a dedicated no-JWT route (fallback). Verify
    where the deployed qa baseline actually mounts its webhook (QS1) and add
    a route only if the public prefix cannot cover it.
    → RESOLVED 2026-06-11 (preferred branch — zero Kong route changes): see §7 R1.
- No secret values in specs — key names only.

### Ostrich-AI/ostrich-payments (merge_order 3 — the trigger + breaking contract)
- `CreatePaymentIntentRequest` — EXPAND step only at this merge: add OPTIONAL
  `user_id: str | None` (min_length 1 when present). When present, merge into
  provider PaymentIntent `metadata` at creation
  (`app/services/payment_service.py`); when absent, accept the request and
  log a WARN (settle-time notification will be skipped for that payment).
  Required-field enforcement (422) is a SEPARATE CONTRACT step sequenced
  after the caller merge — see §4.
- Identity reconciliation (security): the body `user_id` is untrusted input.
  When the Kong-forwarded `X-User-Id` header is present on create-intent AND
  a body `user_id` is present, they MUST match — mismatch → 403 (prevents a
  caller minting payments/notifications for another user). Composes with the
  expand phase: user_id stays optional, but if present alongside a gateway
  identity it must reconcile.
- Webhook handler (`payments_controller.py` — today verifies then discards):
  on verified payment-success event, run settle handling:
  1. Idempotency check: provider event/payment id in `processed_events`
     (single new table; qa baseline already has a `webhook_events` table —
     reuse it per the QS1 fold; re-verify on qa at branch step, task 3.0).
  2. Extract `user_id` from payment metadata; absent → log anomaly, ack, stop.
  3. POST to notification create API (sync HTTP, see ADR): channel `in_app`,
     `user_id`, `idempotency_key = <provider_event_or_payment_id>`,
     timeout ~5s, 1 retry. Failure → log loud + return 5xx so the provider
     redelivers; idempotency (both sides) makes redelivery safe. Meets the
     30s SLA without introducing messaging infra.
  4. Persist processed-event record, ack 200.
- New dependency: an async HTTP client (e.g. httpx) — payments has no HTTP
  client dep today (requirements.txt verified).
- Webhook routability: the scaffold mounts the webhook under
  `{api_prefix}/payments/webhook`, which the gateway exposes under the
  JWT-guarded `/payments/api` route — provider webhooks (no JWT) would be
  401'd at Kong. The webhook must be mounted so its gateway path falls under
  the JWT-free `/payments/api/public` prefix (or a dedicated no-JWT route is
  added in gitops). Explicit task in both payments and gitops slices; see
  §7 risk R1 and the contract draft's routability requirement.

### Ostrich-AI/ostrich-frontend (merge_order 4 — caller, LOW confidence)
- Send `user_id` on the create-intent call. Grep found NO create-intent
  callsite in the estate (frontend consumes other payments endpoints —
  enterprise/components-lib `endpoints.constant.ts`). Included per the brief
  (caller-side change); KEPT at Gate#1 (QS2 folded) — locate-or-confirm in
  repo task 4.1; if confirmed unconsumed → prune + record in SERVICES.md.

### Ostrich-AI/ostrich-model-orchestrator · Ostrich-AI/ostrich-flockchain · Ostrich-AI/ostrich-datathon (5–7, verify-only)
- model-orchestrator/flockchain: existing callers of
  `POST /api/public/notifications` (external_api_enpoints.py:84-85 ·
  external_api_routes.py:55). The POST delta is additive (new enum value +
  optional field) → expected no-op; task = verify request payloads still
  validate. Kept at Gate#1 (scope approved as specced).
- datathon: env-wiring evidence ONLY — gitops wires `OSTRICH_NOTIFICATION_URL`
  into it (dev helm-values ostrich-datathon-values.yaml:164 +
  ostrich-datathon-celery-values.yaml:52; charts/ostrich-datathon/values.yaml:91)
  but the repo source is not checked out locally, so the callsite is
  unverified. Included per the over-inclusion rule, symmetric with the other
  two verify-only consumers; kept at Gate#1 (scope approved as specced).

## 2 Diagrams

### Sequence — settle → notify → read (blast-radius visual)

```mermaid
sequenceDiagram
    participant FE as ostrich-frontend (caller)
    participant Kong as kong-gateway
    participant Pay as ostrich-payments
    participant SP as Payment provider (Stripe*)
    participant Notif as ostrich-notification
    participant DB as notification DB

    FE->>Kong: POST /payments/.../create-intent {amount, user_id}
    Kong->>Pay: + X-User-Id headers (custom-jwt-auth)
    Pay->>SP: PaymentIntent.create(metadata={user_id})
    SP-->>FE: client_secret / payment flow
    Note over SP: buyer pays — payment succeeds
    SP->>Pay: webhook payment_intent.succeeded (signed)
    Pay->>Pay: verify signature
    Pay->>Pay: processed_events check (idempotency)
    alt first delivery
        Pay->>Notif: POST create {channel:in_app, user_id, idempotency_key}
        Notif->>DB: INSERT notification (unique idempotency_key)
        Notif-->>Pay: 200 {id}
        Pay->>Pay: persist processed event
    else duplicate delivery
        Pay-->>SP: 200 ack (no second notification)
    end
    Pay-->>SP: 200 ack (within webhook window)
    FE->>Kong: GET /notification/api/protected/notifications
    Kong->>Notif: + X-User-Id (custom-jwt-auth)
    Notif->>DB: SELECT where user_id = X-User-Id AND channel = in_app
    Notif-->>FE: 200 [caller's notifications only]
```

\* provider baseline per QS1 fold: provider-agnostic on the qa baseline
(Stripe shown per brief; Razorpay equivalent on qa — re-verify at branch step).

### ER delta

```mermaid
erDiagram
    NOTIFICATIONS {
        int id PK
        uuid uuid
        string channel "ADD enum value: in_app"
        string user_id "NEW nullable - buyer linkage"
        string idempotency_key "existing UNIQUE - reused"
        json recipients
        json context
        string status
    }
    PROCESSED_EVENTS {
        string provider_event_id PK "NEW table (payments) - minimal idempotency state"
        string payment_intent_id
        datetime processed_at
    }
```

- State diagram: not needed — in_app rows are created in a terminal state
  (store-only), no lifecycle introduced.
- C4 delta: NEW container-level edge payments→notification → add to
  `docs/c4` at DoD (task in tasks.md).

## 3 Contract decisions

| Contract | Delta | Versioning | Breaking? |
|---|---|---|---|
| `contracts/Ostrich-AI/ostrich-payments/payments-api.openapi.yaml` | added (registry empty) | initial 1.0.0 documenting the NEW shape | **YES** (end-state) — `user_id` required on create-intent request. Delivered expand/contract (§4): merge 3 ships user_id OPTIONAL; the required-field CONTRACT step is a final gated step AFTER caller merge 4 AND Gate#2. No live callsite found (grep) → Gate#2 precondition (per QS2 fold → frontend task 4.1 outcome): caller confirmed updated or endpoint confirmed unconsumed. No API version bump path exists yet (registry empty); the expand/contract sequencing + gate is the migration. |
| `contracts/Ostrich-AI/ostrich-notification/notification-api.openapi.yaml` | added | initial 1.0.0 | No — POST delta additive (enum value + optional `user_id` + in_app semantics); GET endpoint new. Existing POST consumers verified unaffected. |

Trigger mechanism (sync REST vs queue): see `adr.md` (Status: Accepted —
ratified at Gate#1, 2026-06-10).

## 4 Migration plan (expand/contract)

1. **Expand (notification, merge 1):** add nullable `user_id` column —
   old pods tolerate it; alembic downgrade = drop column (no data loss for
   pre-existing rows). New enum value is app-level (String(50) column) — no
   DB enum migration.
2. **Config (gitops, merge 2):** add `NOTIFICATION_SERVICE_BASE_URL` to
   payments values — inert until payments code ships.
3. **Expand (payments, merge 3):** new `processed_events` table (additive;
   rollback = drop table). create-intent EXPAND: accept OPTIONAL `user_id`
   — log WARN when absent, carry into provider (Stripe*/qa-provider)
   PaymentIntent metadata when present. Existing callers keep working
   unchanged; NO enforcement ships at this merge.
4. **Caller (frontend, merge 4):** frontend sends `user_id` on its
   create-intent call (QS2 confirm-or-prune). From this merge on, new
   intents carry buyer linkage.
5. **Contract (payments, final gated step — separate PR/deploy):** enforce
   `user_id` REQUIRED → 422 when missing. Gated AFTER merge 4 AND Gate#2
   (breaking_approved). **Gate#2 precondition (per QS2 fold → frontend task
   4.1 outcome):** caller confirmed updated, or the endpoint confirmed
   unconsumed.
6. **Rollback:** payments deploy rollback restores discard-only webhook
   (notifications stop, nothing breaks). create-intent CONTRACT step
   rollback = revert the enforcement (re-accept optional `user_id`) — a
   pure validation change, no migration, returns to the expand-phase
   behavior. Notification rollback after payments rollback only
   (consumer-before-producer in reverse).

## 5 Verification plan (AC → test → repo)

| AC | Test type | Repo |
|---|---|---|
| 1 settle → one in_app row in 30s | integration (webhook fixture → assert row). 30s SLA strategy: **SLA by construction** — synchronous in-handler call with 5s timeout + 1 retry bounds the path at ~10s ≪ 30s; recorded here, no flaky timing assertion in the test | ostrich-payments (+ notification test double or dev-stack) |
| 2 duplicate webhook idempotent | unit + integration (replay same event) | ostrich-payments; unit on idempotency_key conflict in ostrich-notification |
| 3 create-intent user_id (expand→contract); metadata propagation | unit — expand: missing user_id accepted + WARN asserted, present → provider metadata asserted (mock client), body user_id ≠ Kong X-User-Id → 403; contract step: missing user_id → 422 | ostrich-payments |
| 4 GET scoped to caller | integration (rows for A+B; header A → only A) | ostrich-notification |
| 5 GET without identity rejected | unit (no/empty X-User-Id → 401) | ostrich-notification |
| 6 e2e webhook → row → GET | integration suite (dev-stack: payments + notification + DB) | umbrella verify step |
| 7 SERVICES.md + contracts registry updated | hub doc check at DoD | platform-docs |

## 6 ADR

`adr.md` (this change) — "Payments→notification trigger: synchronous REST
with provider-redelivery idempotency". Status: Accepted (ratified at
Gate#1, 2026-06-10); promote to `docs/adr/NNNN-*.md` at DoD.

## 7 Risks (validator findings — reviewed at Gate#1; mitigation tasks stand)

- **R1 (med) — webhook routability behind Kong.** The scaffold's webhook
  path resolves under the Kong `/payments/api` default route, which applies
  `custom-jwt-auth` (ostrich-payments-values.yaml:87-102); provider webhooks
  carry no JWT → gateway 401 before the app ever sees the event (AC1 dead on
  arrival). Mitigation is an explicit task pair: payments mounts the webhook
  so its gateway path falls under the existing JWT-free
  `/payments/api/public` prefix (values:39-53), gitops verifies routability
  (dedicated no-JWT route only as fallback). Contract draft carries the
  routability requirement.
  RESOLVED (2026-06-11, gitops tasks 3-4 + reviews/ostrich-gitops-cycle1.yaml):
  qa baseline mounts webhook under existing JWT-free `/payments/api/public` —
  verified against RENDERED manifests, ZERO Kong route changes (preferred R1
  branch). Residual carried to Gate#2: no declarative Kong strip/inject of
  client `X-User-Id` — header-trust evidence OPEN.
- **R2 — compose with existing webhook machinery, don't bypass it.** The qa
  payments baseline (the deployed one) already emits a
  `payment-subscription-events` ASB queue consumed by ostrich-user (gitops
  ostrich-user-values.yaml:190 dev, :195 stage). The new settle→notification
  trigger MUST be added inside qa's existing webhook handling
  (webhook_controller/webhook_events) so the existing ASB emission keeps
  firing — a parallel/bypass webhook path risks splitting event handling and
  silently starving ostrich-user. Ties directly into QS1's folded answer
  (build provider-agnostically on qa's machinery); ostrich-user is recorded
  in affected.yaml's unchecked block since its qa coupling is unverifiable
  from this checkout.
