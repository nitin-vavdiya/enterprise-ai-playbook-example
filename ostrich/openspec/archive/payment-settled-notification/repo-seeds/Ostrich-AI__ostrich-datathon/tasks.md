# Tasks — Ostrich-AI/ostrich-datathon (merge_order 7, verify-only)

- [ ] 1. Locate notification create callsites (source not checked out at spec
     time — grep checked-out source for OSTRICH_NOTIFICATION_URL usage; env
     wiring evidence: gitops ostrich-datathon-values.yaml:164,
     ostrich-datathon-celery-values.yaml:52, charts values.yaml:91); if NONE
     exist, record that and prune this repo from the umbrella
- [ ] 2. If callsites exist: verify their request payload builders still
     validate against the additive contract delta
     (contracts/Ostrich-AI/ostrich-notification draft); no code change
     expected — record result in the umbrella change
