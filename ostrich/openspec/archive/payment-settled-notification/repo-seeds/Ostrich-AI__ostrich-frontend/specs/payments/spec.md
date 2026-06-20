# Spec Delta: payments (consumer verify stub — ostrich-frontend)

This repo OWNS no payments capability; this delta exists only to record the
repo-slice obligation (proposal task 1/4: locate-or-confirm per QS2 fold) in
validatable form. Hub umbrella is canonical.

## ADDED Requirements

### Requirement: Create-intent consumption located and updated, or confirmed absent
The create-intent call flow SHALL be located or confirmed absent and, where
present, SHALL send the authenticated buyer's `user_id` in the
`POST /payments/create-intent` request body (optional during the expand
phase, per the updated payments contract draft).

#### Scenario: Located caller sends user_id
- **GIVEN** a create-intent call flow exists in this repo
- **WHEN** it issues `POST /payments/create-intent`
- **THEN** the request body includes the authenticated user's `user_id`

#### Scenario: No caller found
- **WHEN** the locate sweep finds no create-intent callsite
- **THEN** no code change is made and the outcome is reported to the umbrella for prune (QS2 fold)
