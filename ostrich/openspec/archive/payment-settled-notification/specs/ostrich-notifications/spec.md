# Spec Delta: ostrich/notifications

Change: payment-settled-notification
(Capability dir flattened to `ostrich-notifications` — openspec 1.4.1 parses
one-level capability dirs only; D32.3 product prefix encoded in the name.)

## ADDED Requirements

### Requirement: In-app notification channel

The notification capability SHALL accept and persist notifications with
channel `in_app`, linked to a buyer `user_id`. In-app notifications are
store-only: persisting the row completes delivery (no provider dispatch).

#### Scenario: In-app notification is created and linked to the user
- **WHEN** a create request arrives with channel `in_app`, a `user_id`, and message content
- **THEN** exactly one notification row is persisted with channel `in_app` and that `user_id`
- **AND** the row reaches a terminal delivered state without any provider dispatch

#### Scenario: Duplicate idempotency key does not create a second row
- **GIVEN** an in-app notification already created with idempotency key K
- **WHEN** another create request arrives with idempotency key K
- **THEN** no second notification row is created
- **AND** the response identifies the existing notification

#### Scenario: In-app create without user_id is rejected
- **WHEN** a create request arrives with channel `in_app` but no `user_id`
- **THEN** the request is rejected with a 422 validation error

#### Scenario: Existing transactional email behavior is unchanged
- **WHEN** a create request arrives with channel `email` and type `transactional`
- **THEN** it is processed exactly as before this change

### Requirement: User-scoped notification listing

The notification capability SHALL expose a Kong-authenticated GET endpoint
that returns ONLY the calling user's in-app notifications, where the calling
user is identified by the Kong-forwarded identity header (`X-User-Id`, set
by the gateway's `custom-jwt-auth` plugin). Ordering is newest-first;
default page size 20, maximum 100.

#### Scenario: User sees only their own notifications
- **GIVEN** in-app notifications exist for users A and B
- **WHEN** user A calls the GET endpoint with a Kong-forwarded identity of A
- **THEN** the response contains only user A's in-app notifications, newest first

#### Scenario: Request without a forwarded identity is rejected
- **WHEN** a GET request arrives without a valid Kong-forwarded identity header
- **THEN** the request is rejected with an authentication error (401)

#### Scenario: User with no notifications gets an empty list
- **WHEN** a user with no in-app notifications calls the GET endpoint
- **THEN** the response is a 200 with an empty list
