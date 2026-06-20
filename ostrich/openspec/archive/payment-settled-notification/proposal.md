# Proposal: payment-settled-notification

Ticket: PILOT-1 · Status: approved (Gate#1 scope approved 2026-06-10 — all
7 repos as specced; QS1/QS2 folded on their proposed defaults)

## Why

When a buyer's payment settles, nothing tells the buyer. The estate has a
payments service (`Ostrich-AI/ostrich-payments`) that verifies provider
webhooks and a notification service (`Ostrich-AI/ostrich-notification`) that
today sends transactional email only. There is no payments→notification
integration (SERVICES.md edge `[todo]`), no in-app notification channel, no
way to link a notification to a user, and no endpoint for a user to read
their notifications. PILOT-1 closes that loop end to end.

"Settled" is defined (per folded clarification Q1) as: a **verified
provider payment-success webhook** received by ostrich-payments — there is no
SETTLED status in code today, and payments persists ONLY the minimal state
that exactly-once notification (idempotency) requires.

## What Changes

1. **ostrich-payments — settle trigger (new).** On a verified
   payment-success webhook (per QS1 fold: the provider payment-success
   event on the qa baseline — Razorpay equivalent of the brief's Stripe
   `payment_intent.succeeded`; code facts re-verified on qa at branch
   step), trigger creation of exactly one in-app notification
   for the buyer, idempotent across duplicate webhook deliveries. Persist
   only the processed-event state idempotency requires.
2. **ostrich-payments — create-intent contract change (breaking end-state,
   delivered expand/contract).** `POST /payments/create-intent` gains a
   `user_id` (buyer) field carried into the provider PaymentIntent
   `metadata` so the webhook can identify the buyer. Sequencing (design §4):
   the payments merge ships user_id as OPTIONAL (warn-if-absent,
   metadata-if-present); after the caller is updated, a final gated
   CONTRACT step makes it REQUIRED (422). When a Kong-forwarded identity is
   present, a supplied body `user_id` must match it (403 otherwise).
3. **ostrich-notification — in-app channel (new).** Add `in_app` to the
   Channel enum; accept and persist in-app notifications linked to a
   `user_id` (new column; today the model has no user linkage and the
   service hard-rejects anything but transactional email).
4. **ostrich-notification — read API (new).** A Kong-authenticated
   `GET` notifications endpoint returning ONLY the calling user's in-app
   notifications, identified via the Kong-forwarded identity header;
   requests without a valid forwarded identity are rejected.
5. **Caller side.** The create-intent caller must send `user_id`.
   No live `create-intent` callsite was found in the estate (grep no-hit);
   `Ostrich-AI/ostrich-frontend` consumes the payments API surface broadly
   and is included low-confidence per the brief (QS2 folded at Gate#1:
   kept in scope, locate-or-confirm task 4.1; if confirmed unconsumed →
   prune + record the finding in SERVICES.md).
6. **Hub/docs.** SERVICES.md payments→notification edge `[todo]` → verified;
   both touched contracts recorded in `contracts/Ostrich-AI/` (same change).

## Capabilities

- `ostrich/payments` — settle-event handling + create-intent contract
  (delta: `specs/ostrich-payments/spec.md`)
- `ostrich/notifications` — in-app channel, user linkage, scoped read API
  (delta: `specs/ostrich-notifications/spec.md`)

(Capability dirs are one-level `<product>-<capability>` — openspec 1.4.1
parses a single directory level; the D32.3 product prefix is encoded in the
dir name.)

## Acceptance Criteria (testable)

1. Verified Stripe `payment_intent.succeeded` webhook for a payment results
   in exactly one notification row (channel=in_app) linked to the buyer's
   user_id (from Stripe metadata), created within 30s of webhook receipt.
2. Duplicate webhook delivery for the same payment does NOT create a second
   notification (idempotent; payments persists only the minimal state
   idempotency requires).
3. `POST /payments/create-intent` rejects requests missing the now-required
   buyer user_id; accepted requests carry user_id into Stripe PaymentIntent
   metadata. (End-state criterion — reached via expand/contract: optional
   at the payments merge, enforcement at the final gated CONTRACT step,
   design §4.)
4. `GET /notifications` returns only the calling user's in-app
   notifications, identified via Kong-forwarded identity header; other
   users' notifications are excluded.
5. Requests to `GET /notifications` without a valid Kong-forwarded identity
   are rejected.
6. Integration test covers webhook-received → row-created → visible-in-GET
   end to end.
7. SERVICES.md payments→notification edge updated from `[todo]` to
   verified, contract recorded in `contracts/Ostrich-AI/` in the same
   change.

Note: AC6 and AC7 are PROCESS criteria — verified via tasks/DoD checks
(integration-suite task 3.8; hub-docs tasks H.1–H.4), not via spec deltas.

## Assumptions (from brief — verbatim)

- "No read/unread tracking in PILOT-1 (ticket does not ask; YAGNI)"
- "In-app only — no email is sent for this event"
- "30s SLA measured from webhook receipt at payments, not from Stripe-side settlement"

### Spec-step assumptions (safe defaults taken at SPEC; stood unchallenged at Gate#1, 2026-06-10)

- in_app notifications are store-only: the row IS the delivery; no provider
  dispatch, no queue hop required for in_app (status terminal on insert).
- Identity scoping uses the Kong-forwarded `X-User-Id` header set by the
  `custom-jwt-auth` plugin (kong-api-gateway python-plugins,
  custom-jwt-auth.py:183); the gitops protected-route prefix for the
  notification service already applies that plugin, so no new gateway route
  is required — only the new endpoint must live under the protected path.
- `notifications.user_id` is added as a nullable column (expand-only
  migration); existing email rows keep NULL.
- The POST notification-create delta (new enum value + optional user_id) is
  additive; existing consumers (`ostrich-model-orchestrator`,
  `ostrich-flockchain` — grep-verified callers of the public POST;
  `ostrich-datathon` — gitops env-wires `OSTRICH_NOTIFICATION_URL` into it,
  source not checked out locally) are unaffected and included verify-only.
- GET list defaults: newest-first, limit 20 (max 100). No preferences,
  no read/unread (out of scope).

## Out of Scope

- Frontend notification UI / polling
- Read/unread state, pagination beyond a sane default, notification preferences
- Other payment statuses (failed/refunded) and other notification channels (sms/push/whatsapp)
- A general payments domain model beyond idempotent settle handling

## Impact

- Repos: 7 — ALL kept at Gate#1 (see `affected.yaml`; 3 are verify-only).
  Single org (Ostrich-AI); no cross-org delta.
- **Breaking:** create-intent required-field END-STATE → Gate#2 (breaking
  approval) mandatory before the final CONTRACT enforcement step — the
  payments merge itself ships only the compatible EXPAND half (design §4).
  Gate#2 precondition (per QS2 fold → frontend task 4.1 outcome): caller
  confirmed updated or endpoint confirmed unconsumed.
- Contracts: 2 registry entries drafted under this change's `contracts/`
  (payments API — breaking; notification API — additive).
- Coverage gaps at spec time (qa baselines, datathon source, grep-only
  sweep) are recorded in `affected.yaml`'s `unchecked` block — reviewed at
  Gate#1; qa-baseline re-verification deferred to branch step per QS1 fold.
  Webhook-routability and ASB-composition risks: design.md §7.
