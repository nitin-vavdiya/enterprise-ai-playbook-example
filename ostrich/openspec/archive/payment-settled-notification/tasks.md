# Tasks (grouped by repo, merge_order)

Trace key: AC# = proposal acceptance criteria · R = spec requirement.

## 1. Ostrich-AI/ostrich-notification (merge_order 1, base: qa)
- [ ] 1.1 Failing tests: in_app create persists row with user_id; in_app
      without user_id → 422; duplicate idempotency_key → no second row;
      email-transactional path unchanged (AC1, AC2; notifications R: in-app channel)
- [ ] 1.2 Add `IN_APP` to `Channel` enum + request schema `user_id` (optional,
      required-if-in_app) (AC1)
- [ ] 1.3 Alembic migration: nullable `user_id` on `notifications` + rollback (AC1; design §4.1)
- [ ] 1.4 Service: in_app path — store-only, terminal status on insert,
      idempotency_key conflict returns existing row (AC1, AC2)
- [ ] 1.5 Failing tests: GET scoped listing (user A vs B); missing/empty
      X-User-Id → 401; empty list → 200 [] (AC4, AC5; notifications R: read API)
- [ ] 1.6 Protected GET controller under `{api_base_path}/protected/notifications`
      reading `X-User-Id`; newest-first, limit 20/max 100 (AC4, AC5)
- [ ] 1.7 Update repo docs (docs/api-reference.md) for new channel + endpoint (same-change rule)

## 2. Ostrich-AI/ostrich-gitops (merge_order 2, base: main)
- [ ] 2.1 Add `NOTIFICATION_SERVICE_BASE_URL` to payments configMap values
      (dev + envs in scope); confirm no new Kong route needed for the
      notification GET — protected prefix already carries custom-jwt-auth
      (AC1, AC4; design §1)
- [ ] 2.2 Webhook routability (design §7 R1): verify the payments webhook's
      gateway path resolves under the JWT-free `/payments/api/public` route
      (ostrich-payments-values.yaml:39-53) — the `/payments/api` default
      route applies custom-jwt-auth (values:87-102) and provider webhooks
      carry no JWT; add a dedicated no-JWT route ONLY if the public prefix
      cannot cover it (AC1)

## 3. Ostrich-AI/ostrich-payments (merge_order 3, base: qa per QS1 fold) — BREAKING end-state: the CONTRACT step (3.10) requires gates.breaking_approved; merge 3 itself ships only the compatible EXPAND half (design §4)
- [ ] 3.0 Per QS1 fold, re-verify on the actual base branch (qa): webhook/
      provider/persistence facts; adapt task targets to qa structure
      (webhook_controller / webhook_events) if confirmed — mirrors payments
      seed task 0 (design §1; questions QS1, folded)
- [ ] 3.1 Failing tests (EXPAND): create-intent without user_id → accepted +
      WARN logged; with user_id → provider metadata contains it; body
      user_id ≠ Kong-forwarded X-User-Id (header present) → 403
      (AC3 end-state via design §4; payments R: create-intent MODIFIED)
- [ ] 3.2 EXPAND: `CreatePaymentIntentRequest.user_id` OPTIONAL (min_length 1
      when present) — WARN when absent, propagate into provider PaymentIntent
      metadata when present; reconcile body user_id against Kong-forwarded
      X-User-Id when both present (mismatch → 403, security) (AC3; design §1/§4)
- [ ] 3.3 Failing tests: verified success webhook → notification client called
      once with idempotency key; duplicate event → not called again; invalid
      signature → 4xx, nothing persisted; missing metadata user_id → logged
      anomaly, no call (AC1, AC2; payments R: settle trigger + idempotency)
- [ ] 3.4 Migration: minimal `processed_events` table (or reuse qa
      `webhook_events` per QS1 resolution) + rollback (AC2; design §4.3)
- [ ] 3.5 Notification HTTP client (new dep, e.g. httpx): timeout 5s, 1 retry,
      fail-loud 5xx for provider redelivery (AC1; ADR)
- [ ] 3.6 Settle handler wiring in webhook controller — COMPOSE with the qa
      baseline's existing webhook machinery (webhook_controller /
      webhook_events + payment-subscription-events ASB emission consumed by
      ostrich-user), do not add a parallel webhook path (AC1, AC2; design §7 R2, QS1)
- [ ] 3.7 Webhook mount path: ensure the webhook's gateway path falls under
      the JWT-free `/payments/api/public` prefix (provider sends no JWT;
      coordinate with gitops task 2.2); reflect final path in the payments
      contract draft (AC1; design §7 R1)
- [ ] 3.8 Integration test: webhook fixture → row created → visible via GET
      (against dev-stack or notification test double) (AC6)
- [ ] 3.9 Update payments `.env.example`: add NOTIFICATION_SERVICE_BASE_URL
      (file lives in this repo — sample config, same-change rule; gitops 2.1
      carries the deploy value)
- [ ] 3.10 CONTRACT step (separate PR — gated AFTER frontend merge 4 AND
      Gate#2 breaking approval; Gate#2 precondition per QS2 fold = frontend
      task 4.1 outcome: caller confirmed updated or create-intent confirmed
      unconsumed): enforce
      `user_id` REQUIRED → 422 when missing + update tests. Rollback =
      revert enforcement (re-accept optional user_id) (AC3; design §4.5–4.6)

## 4. Ostrich-AI/ostrich-frontend (merge_order 4, base: development) — LOW confidence, KEPT at Gate#1 (QS2 folded): locate-or-confirm via 4.1; if unconsumed → prune + record in SERVICES.md
- [ ] 4.1 Locate/confirm the create-intent call flow (no callsite found at
      spec time); add `user_id` to the request — the payments API already
      accepts it (expand shipped at merge 3) (AC3; design §4.4)
- [ ] 4.2 Test for the updated call payload per repo test conventions (AC3)
- [ ] 4.3 Record the outcome (caller updated / endpoint unconsumed) against
      QS2's fold — the outcome is the Gate#2 precondition that unblocks the
      payments CONTRACT step 3.10 (design §4.5)

## 5. Ostrich-AI/ostrich-model-orchestrator (merge_order 5, verify-only — kept at Gate#1)
- [ ] 5.1 Verify POST /api/public/notifications payloads still validate
      against the additive contract delta; no code change expected
      (blast-radius rule (CLAUDE.md/D32))

## 6. Ostrich-AI/ostrich-flockchain (merge_order 6, verify-only — kept at Gate#1)
- [ ] 6.1 Verify POST /api/public/notifications payloads still validate
      against the additive contract delta; no code change expected
      (blast-radius rule (CLAUDE.md/D32))

## 7. Ostrich-AI/ostrich-datathon (merge_order 7, verify-only — kept at Gate#1; source NOT checked out)
- [ ] 7.1 Check out / inspect the repo (env-wiring evidence only at spec
      time: gitops OSTRICH_NOTIFICATION_URL); locate its notification
      callsites and verify payloads still validate against the additive
      contract delta; no code change expected (blast-radius rule (CLAUDE.md/D32))

## Hub (platform-docs) — same-change docs (DoD)
- [ ] H.1 Promote contract drafts to `contracts/Ostrich-AI/{ostrich-payments,ostrich-notification}/` (AC7)
- [ ] H.2 SERVICES.md: payments→notification edge `[todo]` → verified; add
      notification consumers (orchestrator, flockchain — grep-verified;
      datathon — env-wired, confirm-or-prune); record frontend↔payments
      create-intent finding from QS2 (AC7)
- [ ] H.3 docs/c4: add payments→notification container edge (design §2)
- [ ] H.4 Promote adr.md → docs/adr/NNNN-payments-notification-trigger.md (Accepted)
