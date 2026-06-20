# Proposal: payment-settled-notification (repo slice — Ostrich-AI/ostrich-payments)

Umbrella: platform-docs `openspec/changes/payment-settled-notification/` (join key = slug).
Role: producer (trigger + create-intent contract) · merge_order 3 of 7 ·
base branch: qa · change_kind: **BREAKING end-state, delivered
expand/contract** — the merge-3 PR ships only the compatible EXPAND half;
the final CONTRACT enforcement step (tasks.md task 10) requires
`gates.breaking_approved` in the umbrella affected.yaml (precondition per
QS2 fold: caller confirmed updated or create-intent confirmed unconsumed —
frontend locate-or-confirm task).

> ⚠ Baseline check first (umbrella QS1 — FOLDED at Gate#1): facts below were
> verified on the local `main` scaffold; the `qa` base branch is a full
> Razorpay-based billing service with webhook_controller + webhook_events.
> Per the fold: build on qa, provider-agnostic, reusing qa machinery
> (webhook + webhook_events as the idempotency store); re-verify code facts
> on the actual base at branch step before implementing (task 0).

## Why
A verified provider payment-success webhook must produce exactly one in-app
notification for the buyer. Today the webhook handler verifies the
signature then discards the event (scaffold payments_controller.py:34-42),
and create-intent carries no buyer identity, so settle-time buyer
identification is impossible.

## What Changes (this repo)
1. `POST /payments/create-intent` — expand/contract (umbrella design §4):
   EXPAND (this merge): `user_id` OPTIONAL — WARN when absent, propagated
   into provider PaymentIntent metadata when present; when both a
   Kong-forwarded X-User-Id and a body user_id are present they MUST match
   (403 otherwise — body field is untrusted). CONTRACT (later gated step,
   after the frontend caller merge + Gate#2): `user_id` REQUIRED (422
   without) — the **BREAKING** end-state; rollback = revert enforcement
   (re-accept optional).
2. Settle handling on verified payment-success webhook:
   idempotency check (processed-event record — qa's existing webhook_events
   per the QS1 fold; minimal new state only if re-verification shows it
   cannot serve) → extract user_id from payment metadata
   (absent → log anomaly, ack, stop) → sync POST to
   ostrich-notification create API (channel in_app,
   idempotency_key = provider event/payment id, timeout 5s, 1 retry;
   failure → 5xx so the provider redelivers) → persist processed event, ack.
3. New config: `NOTIFICATION_SERVICE_BASE_URL` (gitops wires it; update
   .env.example). New dep: async HTTP client (none exists today).

## Out of Scope (this repo)
General payments domain model · other payment statuses · notification
content templating (context payload only).

## Acceptance (repo slice)
- Settle webhook → exactly one notification create call within 30s of receipt.
- Duplicate delivery → no second call; invalid signature → 4xx, no state.
- create-intent (expand): accepted + WARN without user_id; metadata carries
  user_id when present; body user_id vs Kong X-User-Id mismatch → 403.
- create-intent (contract step, gated): 422 without user_id.
- Integration test: webhook fixture → row created → visible via notification GET.
