# Proposal: payment-settled-notification (repo slice — Ostrich-AI/ostrich-frontend)

Umbrella: platform-docs `openspec/changes/payment-settled-notification/`.
Role: ui · merge_order 4 of 7 · base branch: development ·
change_kind: compatible · **confidence: LOW — confirm-or-prune at Gate#1**
(umbrella questions.yaml QS2).

## Why
`POST /payments/create-intent` will REQUIRE the buyer `user_id` at the
gated CONTRACT step (expand shipped at merge 3 accepts it as optional);
this caller merge is the precondition for that step. The brief names
this repo as the likely caller; spec-time grep
found NO create-intent callsite anywhere in the estate (this repo consumes
other payments endpoints — enterprise/components-lib endpoints.constant.ts).
Either the call flow exists somewhere not yet indexed, or this repo is a
prune.

## What Changes (this repo — IF confirmed in scope)
1. Locate the create-intent call flow (enterprise / components-lib payments
   API clients) and send `user_id` (the authenticated user's id) in the
   request body.
2. Update the request type definitions accordingly.

NOTE: notification UI/polling is explicitly OUT of scope for PILOT-1 — the
GET /notifications API contract is the deliverable, not its rendering.

## Acceptance (repo slice)
- create-intent requests include user_id; flow passes against the updated
  payments contract (contracts/Ostrich-AI/ostrich-payments draft).
