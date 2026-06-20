# Spec Delta: deployment (config slice — ostrich-gitops)

Validatable form of the repo-slice acceptance (proposal: env wiring + Kong
routability verification). Hub umbrella is canonical.

## ADDED Requirements

### Requirement: Payments deployment wires the notification target and webhook reachability
The payments helm values SHALL provide `NOTIFICATION_SERVICE_BASE_URL`
(in-cluster ostrich-notification service URL, plain config — NOT a secret)
in the environments in PILOT-1 scope, and the payments webhook gateway path
SHALL be reachable WITHOUT a JWT (verified, not assumed).

#### Scenario: Payments pods receive the notification URL
- **GIVEN** the updated ostrich-payments-values.yaml is synced
- **WHEN** a payments pod starts
- **THEN** its environment contains NOTIFICATION_SERVICE_BASE_URL

#### Scenario: Notification GET needs no Kong route change
- **WHEN** the existing /notification/api/protected route (custom-jwt-auth) is checked against the new GET endpoint path
- **THEN** it covers the endpoint and NO route change ships (verification recorded in the PR)

#### Scenario: Webhook path is JWT-free
- **GIVEN** the final webhook mount path from the payments slice
- **WHEN** it resolves under the JWT-free /payments/api/public route
- **THEN** no route change ships; otherwise a dedicated route WITHOUT custom-jwt-auth (keeping request-id/rate-limit/cors) is added with the reason recorded
