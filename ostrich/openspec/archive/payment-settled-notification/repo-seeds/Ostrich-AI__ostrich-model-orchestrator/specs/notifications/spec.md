# Spec Delta: notifications (consumer verify stub — ostrich-model-orchestrator)

This repo OWNS no notifications capability; this delta exists only to record
the verify-only obligation in validatable form. Hub umbrella is canonical.

## ADDED Requirements

### Requirement: Notification-create integration verified unaffected
This repo's notification-create integration SHALL be verified unaffected by
the additive notification-api delta (new `in_app` channel value + optional
`user_id`); no code change is expected.

#### Scenario: Existing payloads validate against the updated contract
- **GIVEN** the notification create callsites (external_api_enpoints.py:84-85) and their payload builders
- **WHEN** their request payloads are checked against the updated contract draft (contracts/Ostrich-AI/ostrich-notification)
- **THEN** they validate unchanged and the result is recorded in the umbrella change
