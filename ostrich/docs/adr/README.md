# Architecture Decision Records

Durable, architecturally-significant decisions, kept in **two tracks** (D57):

- **Platform ADRs** (this folder, `NNNN-*.md`) — decisions about the hub, the workspace setup, and the AI pipeline itself. Human-authored directly.
- **Product ADRs** (`product/`, `NNNN-<slug>-*.md`) — decisions about the services/estate, born from real development: drafted by the pipeline at SPEC time (`openspec/changes/<slug>/adr.md`, Status: Proposed), ratified at Gate 1, and promoted into `product/` at DoD (lifecycle: `DECISION_LOG.md` §3m). Each track numbers independently; the slug in a product ADR's filename joins it to its run. A decision affecting a single repo is repo-local — if it merits an ADR, that ADR belongs in *that repo's* `docs/adr/`, not here; the hub's product track is for decisions no single repo can own.

Shared convention (per D8):

- **Format:** Status · Context · Decision · Consequences (Nygard style).
- **Append-only:** a new ADR **supersedes** an old one (link both ways, mark the old `Superseded by NNNN`) — never rewrite or delete.
- The chronological working record behind the platform ADRs is **`DECISION_LOG.md`** (renamed from `PLATFORM_DECISIONS.md` 2026-06-12); the runbook `.claude/commands/pipeline.md` is canonical for pipeline flow.

## Platform ADRs

| # | Title | Status |
|---|---|---|
| [0001](0001-cross-org-spec-driven-platform-layer.md) | Cross-org spec-driven platform layer (hub + umbrella) | Accepted |
| [0002](0002-claude-code-session-as-orchestrator.md) | Claude Code session as the pipeline orchestrator | Accepted |
| [0003](0003-security-enforced-at-deterministic-layer.md) | Security enforced at the deterministic layer | Accepted |

## Product ADRs

None promoted yet — the table starts with the first feature that reaches DONE with a ratified ADR.

| # | Feature (slug) | Title | Status |
|---|---|---|---|

Note: the pilot's feature-level ADR (`openspec/archive/payment-settled-notification/adr.md`) was **not** promoted — its run never reached DONE (parked pre-push by user choice). It stands as the worked example of the draft → ratify → promote flow.

## Major decisions recorded in the log (not promoted to full ADRs)

For everything below, the ruling lives in the decision log; the full D1–D57 index (with per-decision status) is at the top of `DECISION_LOG.md`.

| Decisions | Topic | Where in DECISION_LOG.md |
|---|---|---|
| D12 | Bounded autonomy — human gates on cross-org breaking changes | §3b |
| D13–D23 | Workspace tooling: layout/bootstrap/manifest (D13–D19), scoped deps + dev-stack (D20), AI-readiness senses/fences, setup-doctor (D23) | §3c, §3d, §3g |
| D21 | Local secrets/env provisioning — **undecided** (source TBD; local runs interim-unblocked by D55) | §3g |
| D22 | Push identity = GitHub App — **deferred** (interim: developer identity, D44) | §3g |
| D24–D26 | Per-repo CLAUDE.md standard, DRY lang docs, no AGENTS.md | §3h |
| D27–D28 | Superpowers as execution layer; own agents as orchestration glue | §3i, §3j |
| D29–D37 | Pipeline spine + spec phase: triage, brainstorm, conventions (D32), lazy init (D33), spec-agent (D34), question/mismatch routing (D35), doc-review (D36), branch (D37) | §3j–§3p |
| D38–D39 | Orchestrator runtime (→ ADR-0002) · impact-validator | §3q, §3r |
| D40–D49 | Agent roster: executor, reviewer, doc-sync, cleanup, pusher + Gate P, notify, learning, security, repo-onboarding, drift-resync | §3v–§3x, §3w |
| D50–D53 | Cost stack: metrics ledger, model matrix, verify-only batching, output diet | §3y |
| D54 | Security hardening (→ ADR-0003) | §3z |
| D55 | Developer-assisted local phase-2 integration (run recipes, env hand-off) | §3aa |
| P1–P8 | Pilot rule promotions from the retro (P7 TEAMS.md handles still pending) | head index + `docs/learnings/payment-settled-notification.md` |
