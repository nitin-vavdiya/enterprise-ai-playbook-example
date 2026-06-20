# Proposal: payment-settled-notification (repo slice — Ostrich-AI/ostrich-flockchain)

Umbrella: platform-docs `openspec/changes/payment-settled-notification/`.
Role: consumer (VERIFY-ONLY) · merge_order 6 of 7 · base branch: qa ·
change_kind: compatible · confidence: low — **prune candidate at Gate#1**.

## Why
This repo calls `POST /api/public/notifications`
(app/utils/constants/external_api_routes.py:55). That contract is touched
by this feature; the delta is ADDITIVE (new in_app enum value + optional
user_id), so no code change is expected. Included per the consumer-sweep
rule so the no-impact claim is verified, not assumed.

## What Changes (this repo)
Nothing expected. Verification only.

## Acceptance (repo slice)
- Existing notification create payloads validate against the updated
  contract draft (contracts/Ostrich-AI/ostrich-notification); verification
  recorded in the umbrella.
