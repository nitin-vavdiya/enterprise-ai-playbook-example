# ADR: Payments→notification trigger — synchronous REST with provider-redelivery idempotency

Status: Accepted (ratified at Gate#1, 2026-06-10; promote to docs/adr/NNNN at DoD)

## Context

PILOT-1 needs a payments→notification trigger path that does not exist
today (SERVICES.md edge `[todo]`). Verified code facts constrain the choice:

- `ostrich-payments` has NO messaging dependencies (requirements.txt: no
  celery/pika/azure-servicebus) and no HTTP client; its webhook handler
  verifies signatures then discards events.
- `ostrich-notification` already exposes a REST create endpoint
  (`POST {base}/public/notifications`) and handles its own internal
  queueing via Azure Service Bus or direct mode (`QueueBackend` enum) — the
  queue is an internal detail behind the REST contract.
- The payment provider (Stripe/Razorpay) redelivers webhooks on non-2xx
  responses, giving a free retry loop.
- The notification model has a UNIQUE `idempotency_key` column; payments
  will persist a minimal processed-event record — exactly-once is enforced
  at BOTH ends.
- AC requires the notification row within 30s of webhook receipt.
- Estate alternatives: Celery/AMQP (used elsewhere) or Azure Service Bus
  would require adding messaging infra + deps to payments.

## Decision

`ostrich-payments` calls `ostrich-notification`'s REST create endpoint
**synchronously inside webhook handling** (timeout ~5s, 1 retry), passing
`idempotency_key = <provider event/payment id>`. On failure, payments
returns 5xx so the provider redelivers; duplicate deliveries are neutralized
by the processed-event record (payments) and the unique idempotency key
(notification). No message broker is introduced between the two services.

## Consequences

- (+) Smallest change that meets the 30s SLA: one HTTP client dep in
  payments; zero new infra; notification's ASB stays an internal detail.
- (+) Reliability without a broker: provider redelivery + two-sided
  idempotency = at-least-once delivery, exactly-once effect.
- (+) Contract is an OpenAPI-documented REST call — registry-friendly
  (D32.6), testable with a consumer-driven contract test.
- (−) Temporal coupling: notification downtime delays buyer notifications
  until provider redelivery (bounded by provider retry schedule; acceptable
  for a non-critical in-app notice).
- (−) Webhook handler now does network I/O; the timeout must stay well
  inside the provider's webhook deadline.
- (−) If many event-driven service-to-service triggers accumulate, this
  point-to-point pattern should be revisited (a future ADR may supersede
  this with an event bus); for ONE edge, a broker is YAGNI.
