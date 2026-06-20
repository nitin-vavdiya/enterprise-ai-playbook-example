# Proposal: payment-settled-notification (repo slice — Ostrich-AI/ostrich-datathon)

Umbrella: platform-docs `openspec/changes/payment-settled-notification/`.
Role: consumer (VERIFY-ONLY) · merge_order 7 of 7 · base branch: qa ·
change_kind: compatible · confidence: low — **prune candidate at Gate#1**.

## Why
This repo is env-wired to the notification service via `OSTRICH_NOTIFICATION_URL`
in gitops (environments/dev/helm-values/ostrich-datathon-values.yaml:164,
ostrich-datathon-celery-values.yaml:52, charts/ostrich-datathon/values.yaml:91).
The `POST /api/public/notifications` contract is touched by this feature; the
delta is ADDITIVE (new in_app enum value + optional user_id), so no code change
is expected. Source is NOT checked out locally (empty tree), so the actual
callsite is UNVERIFIED — included per the consumer-sweep rule (env wiring =
presumed consumer) so the no-impact claim is verified, not assumed.

## What Changes (this repo)
Nothing expected. Verification only.

## Acceptance (repo slice)
- Notification create callsite(s) located in source (grep for
  OSTRICH_NOTIFICATION_URL usage) — or absence confirmed, in which case prune
  this repo from the umbrella.
- If callsites exist: existing notification create payloads validate against
  the updated contract draft (contracts/Ostrich-AI/ostrich-notification);
  verification recorded in the umbrella.
