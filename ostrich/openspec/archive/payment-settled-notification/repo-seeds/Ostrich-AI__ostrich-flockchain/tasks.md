# Tasks — Ostrich-AI/ostrich-flockchain (merge_order 6, verify-only)

- [ ] 1. Verify notification create callsites
     (external_api_routes.py:55 — OSTRICH_NOTIFICATION_CREATE_ROUTE — and
     their request payload builders) still validate against the additive
     contract delta (contracts/Ostrich-AI/ostrich-notification draft); no
     code change expected — record result in the umbrella change
