# Proposal: payment-settled-notification (repo slice — Ostrich-AI/ostrich-gitops)

Umbrella: platform-docs `openspec/changes/payment-settled-notification/`.
Role: config · merge_order 2 of 7 · base branch: main · change_kind: additive.

## Why
ostrich-payments gains a runtime call to ostrich-notification and needs the
target URL wired via helm values (the estate's service-to-service URLs live
in gitops env values). Additive env: old payments pods ignore it, so it can
land before the payments deploy.

## What Changes (this repo)
1. `environments/dev/helm-values/ostrich-payments-values.yaml` (and any
   other environments in PILOT-1 scope): add
   `NOTIFICATION_SERVICE_BASE_URL` to the payments configMap data
   (in-cluster service URL of ostrich-notification). Plain config — NOT a
   secret.
2. Verify (no change expected): notification protected route
   `/notification/api/protected` already exists with `custom-jwt-auth` →
   the new GET endpoint needs no new Kong route.
3. Payments WEBHOOK routability (umbrella design §7 R1): the Kong default
   route `/payments/api` applies `custom-jwt-auth`
   (environments/dev/helm-values/ostrich-payments-values.yaml:87-102) and
   provider webhooks carry no JWT. Verify the webhook's gateway path falls
   under the existing JWT-free `/payments/api/public` route (values:39-53,
   no auth plugin) once payments finalizes its mount path (payments slice
   task 7 / umbrella 3.7); add a dedicated no-JWT route ONLY as fallback.

## Acceptance (repo slice)
- Payments pods receive NOTIFICATION_SERVICE_BASE_URL after sync.
- Notification GET: no Kong route changes (verified against notification values).
- Payments webhook gateway path is reachable WITHOUT a JWT (public prefix
  covers it, or a dedicated no-JWT route exists) — verified, not assumed.
