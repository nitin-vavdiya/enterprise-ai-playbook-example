# Tasks — Ostrich-AI/ostrich-gitops (merge_order 2)

- [ ] 1. Add `NOTIFICATION_SERVICE_BASE_URL` to payments configMap in
     environments/dev/helm-values/ostrich-payments-values.yaml (value =
     in-cluster ostrich-notification service URL; confirm service name/port
     against charts/ostrich-notification)
- [ ] 2. Mirror to other environments in PILOT-1 scope (confirm scope at
     Gate#1 — dev only vs dev+qa)
- [ ] 3. Verify notification protected route prefix
     (/notification/api/protected + custom-jwt-auth) covers the new GET
     endpoint — expected NO route change; record the verification in the PR
- [ ] 4. Payments webhook routability (umbrella design §7 R1): /payments/api
     default route carries custom-jwt-auth (ostrich-payments-values.yaml:87-102)
     but provider webhooks have no JWT — verify the final webhook mount path
     (from the payments slice) resolves under the JWT-free
     /payments/api/public route (values:39-53); if it cannot, add a dedicated
     route WITHOUT the custom-jwt-auth plugin (keep request-id/rate-limit/cors)
     and record why
- [ ] 5. helm template / values lint per repo conventions
