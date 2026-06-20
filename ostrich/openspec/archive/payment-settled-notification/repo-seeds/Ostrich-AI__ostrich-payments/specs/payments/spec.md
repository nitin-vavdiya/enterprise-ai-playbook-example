# Spec Delta: payments (repo-local — ostrich-payments)

Mirrors umbrella `specs/ostrich-payments/spec.md` (hub is canonical).

## ADDED Requirements

### Requirement: Settled payment triggers exactly one buyer notification
The service SHALL cause creation of exactly one in-app notification for the
buyer within 30s of receiving a signature-verified provider payment-success
webhook that carries a buyer `user_id` in payment metadata.

#### Scenario: Verified success webhook triggers the notification
- **GIVEN** a PaymentIntent created with user_id in metadata
- **WHEN** a verified payment-success webhook for it is received
- **THEN** one in-app notification create call is issued for that user_id
- **AND** the notification exists within 30 seconds of receipt

#### Scenario: Duplicate delivery is idempotent
- **GIVEN** the event was already processed
- **WHEN** the same event is redelivered
- **THEN** no second notification is created and the webhook is acked

#### Scenario: Invalid signature rejected
- **WHEN** signature verification fails
- **THEN** 4xx; no notification, no persisted state

#### Scenario: Missing buyer metadata
- **WHEN** a verified success webhook lacks user_id in metadata
- **THEN** no notification is created and the anomaly is logged with the payment id

### Requirement: Minimal idempotency state
The service SHALL persist only the processed-event state exactly-once
notification requires — no general payments domain model.

#### Scenario: Processed event recorded
- **WHEN** a success webhook is processed to completion
- **THEN** a processed-event record (provider event/payment id) is persisted and drives duplicate detection

## MODIFIED Requirements

### Requirement: Create payment intent carries the buyer identity
`POST /payments/create-intent` SHALL accept `user_id` and propagate it
into provider PaymentIntent metadata. Delivered expand/contract (umbrella
design §4): OPTIONAL at this merge (EXPAND); REQUIRED at the later gated
CONTRACT step. (Required end-state is BREAKING: previously absent.)

#### Scenario: Expand — missing user_id accepted with warning
- **GIVEN** the expand phase (enforcement not yet shipped)
- **WHEN** create-intent is called without user_id
- **THEN** the request is processed and a warning is logged (settle notification skipped for that payment)

#### Scenario: user_id propagated
- **WHEN** create-intent is called with user_id
- **THEN** the provider PaymentIntent metadata contains it

#### Scenario: Contract — missing user_id rejected
- **GIVEN** the contract step is live (caller merged AND Gate#2 approved; precondition per QS2 fold: caller status confirmed via the frontend locate-or-confirm task)
- **WHEN** create-intent is called without user_id
- **THEN** 422 validation error

#### Scenario: Body user_id reconciles with Kong identity
- **GIVEN** a request with the Kong-forwarded X-User-Id header and a non-empty body user_id
- **WHEN** they do not match
- **THEN** 403; no PaymentIntent is created (applies in both phases)
