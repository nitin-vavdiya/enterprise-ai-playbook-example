# Spec Delta: ostrich/payments

Change: payment-settled-notification
(Capability dir flattened to `ostrich-payments` — openspec 1.4.1 parses
one-level capability dirs only; D32.3 product prefix encoded in the name.)

## ADDED Requirements

### Requirement: Settled payment triggers exactly one buyer notification

The payments service SHALL, upon receiving a signature-verified provider
payment-success webhook (brief baseline: Stripe `payment_intent.succeeded`)
that carries a buyer `user_id` in payment metadata, cause the creation of
exactly one in-app notification for that buyer, within 30 seconds of webhook
receipt.

#### Scenario: Verified success webhook creates the buyer notification
- **GIVEN** a PaymentIntent created with buyer `user_id` in its metadata
- **WHEN** payments receives a signature-verified payment-success webhook for it
- **THEN** an in-app notification creation request for that `user_id` is issued to the notification capability
- **AND** the notification row exists within 30 seconds of webhook receipt

#### Scenario: Duplicate webhook delivery is idempotent
- **GIVEN** a payment-success webhook already processed for a given provider event/payment
- **WHEN** the same event is delivered again
- **THEN** no second notification is created
- **AND** the webhook is acknowledged successfully to the provider

#### Scenario: Webhook with invalid signature is rejected
- **WHEN** a webhook arrives whose signature fails verification
- **THEN** the request is rejected with a 4xx response
- **AND** no notification is created and no event state is persisted

#### Scenario: Success webhook without buyer metadata creates no notification
- **WHEN** a verified payment-success webhook arrives whose payment metadata lacks `user_id`
- **THEN** no notification is created
- **AND** the condition is logged with the payment identifier as an anomaly

### Requirement: Minimal idempotency state

The payments service SHALL persist only the minimal processed-event state
required to guarantee exactly-once notification per settled payment — not a
general payments domain model.

#### Scenario: Processed event is recorded
- **WHEN** a payment-success webhook is processed to completion
- **THEN** a processed-event record (provider event/payment identifier) is persisted
- **AND** re-processing decisions are made from that record

## MODIFIED Requirements

### Requirement: Create payment intent carries the buyer identity

`POST /payments/create-intent` SHALL accept a buyer `user_id` field and
SHALL propagate it into the provider PaymentIntent `metadata`. The
requirement is delivered expand/contract (design §4): in the EXPAND phase
(payments merge 3) `user_id` is OPTIONAL — requests without it are accepted
and logged as a warning; in the CONTRACT phase (a final step gated AFTER the
caller merge AND Gate#2, precondition per QS2 fold = caller status
confirmed via frontend task 4.1) `user_id` becomes
REQUIRED. (Previously: `amount` + optional `currency`/`metadata`; no buyer
identity — the required end-state is BREAKING for existing callers.)

#### Scenario: Expand phase — request without user_id is accepted with a warning
- **GIVEN** the expand phase (required-field enforcement not yet shipped)
- **WHEN** a create-intent request arrives without `user_id`
- **THEN** the request is processed as before (no buyer linkage)
- **AND** a warning is logged that settle-time notification will be skipped for this payment

#### Scenario: Request with user_id propagates it to provider metadata
- **GIVEN** a create-intent request with a non-empty `user_id`
- **WHEN** the PaymentIntent is created at the provider
- **THEN** the provider PaymentIntent metadata contains that `user_id`

#### Scenario: Contract phase — request without user_id is rejected
- **GIVEN** the contract phase is live (caller updated at merge 4 AND Gate#2 breaking approval recorded, precondition per QS2 fold: caller confirmed updated or endpoint confirmed unconsumed)
- **WHEN** a create-intent request arrives without `user_id`
- **THEN** the request is rejected with a 422 validation error

#### Scenario: Body user_id must reconcile with the Kong-forwarded identity
- **GIVEN** a create-intent request whose gateway hop carries the Kong-forwarded `X-User-Id` header
- **AND** the request body carries a non-empty `user_id`
- **WHEN** the body `user_id` does not equal the forwarded `X-User-Id`
- **THEN** the request is rejected with a 403
- **AND** no PaymentIntent is created at the provider
- **AND** this holds in BOTH phases (body `user_id` is untrusted input; optional-in-expand, but if present alongside a gateway identity it must match)
