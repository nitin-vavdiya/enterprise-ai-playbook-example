# Spec Delta: notifications (repo-local — ostrich-notification)

Mirrors umbrella `specs/ostrich-notifications/spec.md` (hub is canonical).

## ADDED Requirements

### Requirement: In-app notification channel
The service SHALL accept and persist channel `in_app` notifications linked
to a `user_id`; persistence completes delivery (store-only, no provider).

#### Scenario: In-app create persists one row linked to the user
- **WHEN** a create request arrives with channel in_app, user_id, content
- **THEN** exactly one row is persisted with channel in_app and that user_id, in a terminal delivered state

#### Scenario: Duplicate idempotency key is a no-op
- **GIVEN** an in_app notification created with idempotency key K
- **WHEN** another create arrives with key K
- **THEN** no second row is created and the existing notification is returned

#### Scenario: in_app without user_id rejected
- **WHEN** channel is in_app and user_id is absent
- **THEN** the request is rejected with 422

#### Scenario: Email-transactional behavior unchanged
- **WHEN** a create arrives with channel email, type transactional
- **THEN** it is processed exactly as before

### Requirement: User-scoped notification listing
The service SHALL expose a protected GET endpoint returning ONLY the
calling user's in_app notifications, identified by the Kong-forwarded
`X-User-Id` header; newest-first, default limit 20, max 100.

#### Scenario: Caller sees only their own notifications
- **GIVEN** in_app rows for users A and B
- **WHEN** the GET endpoint is called with X-User-Id = A
- **THEN** only A's rows are returned, newest first

#### Scenario: Missing forwarded identity rejected
- **WHEN** a GET arrives without a valid X-User-Id header
- **THEN** the request is rejected with 401

#### Scenario: Empty result
- **WHEN** the caller has no in_app notifications
- **THEN** the response is 200 with an empty list
