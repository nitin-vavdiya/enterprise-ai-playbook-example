# Cross-team notification map

Read by cross-team-notify-agent (steps 10.8 drafts + 11.5 post) — it matches feature diffs against
the trigger column and posts PR comments mentioning the team. Humans edit this
file; keep one concern per row. Placeholder handles: FILL IN real GitHub
usernames (org members) — rows with `@TODO-*` are skipped with a "manual
notify needed" flag until filled.

| Concern trigger (what changed) | Team | Mention | Note |
|---|---|---|---|
| helm-values / gitops manifests / ArgoCD app definitions (`Ostrich-AI/ostrich-gitops` paths) | DevOps | @platform-lead | deploy-window coordination |
| DB migrations (`alembic/`, `migrations/`, schema DDL) | DBA | @platform-lead | wants rollback path in PR body |
| Kong config, auth plugins, ACL/protected routes | ACL/Security | @platform-lead | new public route = explicit callout |
| New queues (ASB/Celery), new required env vars, secret-store keys | Infra | @platform-lead | new required env var with no default = crash callout |
| Breaking contract (`change_kind: breaking` in affected.yaml) | Consumer repo owners | CODEOWNERS of consumer repos; else @platform-lead | Gate 2 applies before merge |
| New external/third-party API dependency | Platform/Arch | @platform-lead | cost + data-egress review |
| ASB/Celery queue *message-contract / schema* change (existing queue payload shape) | Infra | @platform-lead | distinct from a NEW queue — consumers must be re-validated |
| Fleet job-selection / dispatch *behavior* change (priority, ordering, node-assignment) | Fleet Ops | @platform-lead | behavior shift on the remote-node-fleet hot path |
| Code-level security finding on PRE-EXISTING code (e.g. IDOR, missing authz) surfaced in review | ACL/Security | @platform-lead | distinct from Kong/auth config — a bug in existing code, ticket + notify |
