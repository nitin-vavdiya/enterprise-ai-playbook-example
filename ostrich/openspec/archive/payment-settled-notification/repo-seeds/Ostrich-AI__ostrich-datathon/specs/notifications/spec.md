# Spec Delta: notifications (consumer verify stub — ostrich-datathon)

This repo OWNS no notifications capability; this delta exists only to record
the locate-and-verify obligation in validatable form (source not checked out
at spec time; env-wiring evidence only). Hub umbrella is canonical.

## ADDED Requirements

### Requirement: Notification-create consumption located and verified unaffected
Notification-create callsites SHALL be located in source (grep for
`OSTRICH_NOTIFICATION_URL` usage) or confirmed absent; any located payloads
SHALL be verified unaffected by the additive notification-api delta (new
`in_app` channel value + optional `user_id`). No code change is expected.

#### Scenario: Located callsites validate against the updated contract
- **GIVEN** notification-create callsites located in source
- **WHEN** their request payloads are checked against the updated contract draft (contracts/Ostrich-AI/ostrich-notification)
- **THEN** they validate unchanged and the result is recorded in the umbrella change

#### Scenario: No callsite found
- **WHEN** the source grep finds no notification-create callsite
- **THEN** that is recorded and this repo is pruned from the umbrella
