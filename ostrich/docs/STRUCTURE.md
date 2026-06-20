# Hub Structure — folder map of `platform-docs`

This root is the `platform-docs` repo: the spec/knowledge hub of a multi-repo workspace spanning 2 GitHub orgs. The child repos live inside it as gitignored, fully independent git clones — the hub's git is blind to them by design (use `make status` to sweep them).

```
apps/                              # = platform-docs (the hub git repo)
├── CLAUDE.md                      # agent operating manual (always-loaded context)
├── README.md                      # human entry point: overview + high-level pipeline diagram
├── Makefile                       # unified verbs (doctor/status/test/lint/build/deps/eval/…)
├── repos-manifest.yaml            # machine source of truth: repos, base_branch, owners
├── SERVICES.md                    # who-calls-who map: capabilities, providers, consumers
├── DECISION_LOG.md                # decision log (renamed from PLATFORM_DECISIONS.md, 2026-06-12)
├── .claude/
│   ├── agents/                    # the 16 agent definitions (contracts in docs/AGENTS.md)
│   ├── commands/pipeline.md       # the orchestrator runbook (canonical step ids 0–13.6)
│   ├── commands/opsx/ · skills/   # OpenSpec slash commands + skills
│   ├── hooks/guard.sh             # PreToolUse(Bash) hook — the authoritative enforcement point
│   └── settings.json              # harness config (settings.local.json is gitignored)
├── openspec/
│   ├── changes/<slug>/            # one folder per feature = the run's full state (anatomy below)
│   ├── schemas/umbrella/          # schema.yaml artifact DAG + templates/ (generation guidance)
│   ├── capabilities/ · specs/     # capability taxonomy + synced main specs (empty so far)
│   ├── archive/                   # archived (completed) changes — moved, never deleted
│   └── config.yaml                # openspec CLI config (schema: umbrella)
├── contracts/<org>/<repo>/        # POINTER index (*.ref.yaml → producer contract + pinned ref); no copies (D59)
├── docs/                          # adr/ c4/ design/ lang/ learnings/ reports/ security/ TEAMS.md INVENTORY.md BACKLOG.md
├── eval/                          # check.py + golden/ — governance regression harness
├── tools/                         # bootstrap/doctor/branch/test-guard scripts, dev-stack/, schemas/
├── templates/repo-CLAUDE.md       # per-repo CLAUDE.md template (repo-onboarding-agent)
├── _archive/                      # gitignored — retired repo clones, local-only
├── Ostrich-AI/ · OstrichAI-VaultNest/   # gitignored — independent child git repos
└── .venv-tools/ · .worktrees/     # gitignored — tooling venv (CGC) · per-slug git worktrees
```

## Root files

| Path | Purpose | Who writes | Lifecycle |
|---|---|---|---|
| `CLAUDE.md` | The only always-loaded agent context: context discipline, git model, ship lens, hard nos | Human (learning-agent may propose edits) | Updated in the same change as the behavior it describes |
| `README.md` | Human entry point; the high-level pipeline diagram (detailed version: docs/AGENTS.md) | Human | Kept current with the pipeline |
| `Makefile` | Unified verbs shared by humans and agents; scoped ops read affected.yaml | Human | `make help` lists verbs; run from workspace root (path has a space) |
| `repos-manifest.yaml` | Branch policy per repo: `default` vs `base_branch` (BE forks from qa, FE from development — never assume main), pr_target, stack, owner, role, `risk: high` (auth/money/prod-config/on-chain surfaces — feeds the triage carve-out + the Gate 1 risk column); plus `ambiguous:`/`archived:` sections | Human (generated from the developer-filled inventory CSV) | Consulted by branch-agent, drift-resync, doctor, triage; D18/D37 |
| `SERVICES.md` | Capability → provider/consumer edges; the blast-radius lookup | Human + spec-agent-applied doc-sync drafts ([todo]→verified promotions) | Read before any cross-repo change; fed back at DONE |
| `DECISION_LOG.md` | The numbered platform decisions (D-series) and design sections (§3x) | Human (orchestrator records run decisions) | Renamed from `PLATFORM_DECISIONS.md` (2026-06-12); new decisions append, old ones are superseded not rewritten |

## `.claude/` — harness config

| Path | Purpose | Who writes | Notes |
|---|---|---|---|
| `agents/*.md` | The 16 agent definitions: frontmatter (tools, model tier) + the contract prompt | Human; learning-agent proposes edits, a human approves | The agent file is the contract of record |
| `commands/pipeline.md` | The orchestrator runbook; its step ids are canonical | Human | Maintenance rule: any pipeline-flow change updates this file in the SAME change |
| `commands/opsx/`, `skills/` | OpenSpec slash commands and skills (`/opsx:propose` etc.) | Vendored/human | Generation guidance itself lives in the umbrella schema, not here |
| `hooks/guard.sh` | PreToolUse(Bash) hook — the authoritative security enforcement: blocks dangerous *effects* (secret reads, credential leaks, history rewrite, protected-branch writes) before the permission allowlist is even consulted | Human | Any edit must keep `make guard-test` (tools/test-guard.sh) green; the allowlist in settings.local.json is ergonomics, not security |
| `settings.json` / `settings.local.json` | Harness settings / per-machine allowlist (gitignored) | Human | |

## `openspec/` — spec layer + run state

`openspec/changes/<slug>/` is one feature's complete state — the spec package, the run cursor, and every verdict. Resume works entirely from these committed files.

| Path (inside `changes/<slug>/`) | Purpose | Who writes |
|---|---|---|
| `proposal.md`, `design.md`, `tasks.md`, `specs/`, `adr.md` | The umbrella spec package, generated per the schema's artifact DAG; frozen at Gate 1 | spec-agent |
| `affected.yaml` | The cross-repo manifest: repos, roles, merge_order, change_kind, evidence/confidence — and the live per-repo status, branches, PRs, CI, gate records | spec-agent creates; thereafter ORCHESTRATOR-only (agents report, it folds) |
| `run.yaml` | The resume cursor (D38): current_step, step_status, paused_reason, last_good_commit — committed before and after every step | Orchestrator only; never hand-edited |
| `triage.yaml`, `brief.yaml` | Step-0 verdict + scores; the persisted step-2 requirement brief | Orchestrator (persisting agent returns) |
| `questions.yaml` | Open-questions ledger (D35): question, proposed_default (mandatory), blocking, status open→answered→folded | spec-agent creates; orchestrator writes answers/status |
| `reviews/<repo>-cycleN.yaml`, `system-cycleN.yaml` | Persisted review/security verdicts per repo and cycle, plus the system pass | Orchestrator (full curated context — D53-exempt) |
| `metrics.yaml` | The D50 cost ledger: one row per agent dispatch (model, tokens, outcome, waste) | Orchestrator |
| `repo-seeds/<org>__<repo>/` | Staged per-repo seeds — materialized verbatim into each child repo by branch-agent after Gate 1 | spec-agent |
| `contracts/` | Change-local contract deltas (ADDED/MODIFIED drafts) — at DoD they update the root POINTER (`*.ref.yaml`), not a copy (D59) | spec-agent |
| `notify/drafts.yaml` | The Gate-P-approved notification draft set | Orchestrator (from cross-team-notify output) |
| `doc-sync-draft.yaml` | doc-sync-agent's write-as-you-go scratch file (crash insurance) | doc-sync-agent (its only write target) |

The folders around it follow OpenSpec's mental model — **`specs/` is the present, `changes/` is the in-flight future, `archive/` is the past**: a feature is born as a *delta* in `changes/`, and on completion its delta folds into the main specs while the folder moves to `archive/`.

| Path | Purpose | Notes |
|---|---|---|
| `schemas/umbrella/` | The canonical generation guidance: `schema.yaml` defines the artifact DAG (proposal → affected → specs → design → repo-tasks → adr? → questions) with a per-artifact `instruction` + `template` (in `templates/`) | spec-agent follows THIS when authoring a change; the rules live here and are never duplicated elsewhere |
| `specs/` | The synced **main specs** — the current-state description of the system, which an archived change's deltas fold into | Empty until the first change reaches DONE — nothing has folded yet |
| `capabilities/` | The capability taxonomy specs are organized under — the same vocabulary as SERVICES.md's capability → provider/consumer edges | Empty until populated; SERVICES.md carries the vocabulary alone today |
| `archive/` | Completed changes are MOVED here at DONE (at both hub and repo levels), never deleted — terminal to the doorbell, frees the slug, keeps the full record browsable | One exception so far: the parked pilot was archived early by explicit user decision, to free its slug for a fresh run |
| `config.yaml` | OpenSpec CLI config — points the CLI at the umbrella schema so `openspec validate` checks OUR artifact shapes | |

## Other areas

| Path | Purpose | Who writes | Notes |
|---|---|---|---|
| `contracts/<org>/<repo>/` | POINTER index — `*.ref.yaml` files referencing each producer's contract + pinned ref (no spec copies; D59) | spec-agent updates the pointer at DoD | First pointer live — `Ostrich-AI/ostrich-notification/notification-create.openapi.ref.yaml` (added by notification-reply-to, 2026-06-15); further pointers added per-feature at DoD |
| `docs/adr/` | Two tracks (D57): platform ADRs human-authored at the root (`NNNN-title.md`, 0001–0003 + index); feature ADRs promoted from a change's adr.md at DONE into `product/NNNN-<slug>-*.md` (own number sequence) | Human + orchestrator/spec-agent flow | Superseded ADRs are marked, never deleted |
| `docs/c4/` | C4 architecture diagrams (Mermaid) | Applied from doc-sync drafts when design.md flags a C4 delta | Empty so far |
| `docs/design/` | Design blueprints (e.g. the deferred durable-orchestrator service) | Human | |
| `docs/lang/` | Per-language best practices (python, go, node-ts, solidity) — pointed to by repo CLAUDE.md files, never inlined | Human | |
| `docs/learnings/` | Per-run lesson files + INDEX.md one-liners; scan the index before a pipeline run | learning-agent (its only write scope) | Deduped: recurring patterns update existing entries; promoted lessons marked `→ rule` |
| `docs/security/threat-model.md` | Agent-tooling STRIDE threat model; controls = guard.sh + gates | Human | |
| `docs/TEAMS.md` | Trigger → team → @mention map driving cross-team-notify | Human (the agent proposes new rows, never invents handles) | |
| `docs/INVENTORY.md` | Technology-side inventory: tools, infra, cloud, third-party services — each row = used-by + credential class/location + risk notes | Human + doc-sync drafts (a diff adding an external call with no row = a flagged gap) | The credential column feeds the D21 secret-source decision; values never appear |
| `docs/BACKLOG.md` | One index of every OPEN item — pointers to sources of truth, never copies; an item is done when its line is deleted | Human | Deliberate non-goals live in OUT_OF_SCOPE.md instead |
| `eval/` | `check.py` compares a run's reviews/ against `golden/<slug>.yaml` — flags lost/downgraded must-catch findings, never text-diffs | Human + learning-agent refreshes goldens | Opt-in: no golden, no gate; `make eval FEATURE=<slug>` |
| `tools/` | `bootstrap.sh` (installer), `doctor.sh` (check-only), `branch.sh` (branch mechanics), `test-guard.sh` (guard regression suite), `check-docs.sh` (doc-consistency checks), `hooks/pre-commit` (gitleaks on hub commits), `dev-stack/` (docker-compose: redis/postgres/mongo/keycloak/kong), `schemas/affected.schema.json` | Human | Agents call these via make verbs, not directly where a verb exists |
| `templates/repo-CLAUDE.md` | The per-repo CLAUDE.md shape (stack, run/test, D55 local-run recipe, owned contracts) | Human; instantiated by repo-onboarding-agent | Drafts carry a curation marker until a human approves |

## Local-only (gitignored)

| Path | Purpose | Notes |
|---|---|---|
| `Ostrich-AI/`, `OstrichAI-VaultNest/` | The child repos — each its own independent git clone | The hub never adds/commits/pushes their content; `cd` decides which git you act on |
| `_archive/` | Retired repo clones (moved out of the active set) | Local-only; kept for traceability per the manifest's `archived:` section |
| `.worktrees/` | Per-slug git worktrees (branch-agent worktree mode) | Removed by post-done cleanup |
| `.venv-tools/` | Python venv for hub tooling (CodeGraphContext indexer) | Recreated by `make bootstrap` |
| `.env*` (except `.env.example`), `settings.local.json` | Secrets and per-machine config | guard.sh blocks reads of secret files outright |

## Ownership rules

- **Hub commits happen at root; child code commits in the child.** Each `<org>/<repo>` is its own git repo; never `git add` a child from root or commit child code "through" the hub. Root `git status` cannot see child changes — `make status` sweeps them.
- **Run state is orchestrator-write-only.** Agents return YAML; the orchestrator folds results into `affected.yaml` / `run.yaml` / `reviews/` / `metrics.yaml` and commits. The narrow exceptions: spec-agent authors the package under `openspec/changes/**`, doc-sync-agent appends to its one scratch draft, learning-agent writes under `docs/learnings/**`.
- **Specs freeze at Gate 1.** Post-approval, seeds are materialized verbatim; semantic spec changes mean going back to step 3 and a Gate 1 redo. Only validation mechanics may be fixed in place (spec-agent + scoped doc-review + branch-agent surgical re-run).
- **`_archive/` and the child repos are never pushed from here.** Remote mutation of child repos happens only via pusher-agent after Gate P, as the developer's identity; the hub repo's own remote (a personal remote since 2026-06-12) is pushed by the developer, never by an agent.
- **Archiving means moving, never deleting** — at DONE the change folder moves to `openspec/archive/` and each repo's `openspec/changes/<slug>` is archived too; cleanup-agent verifies both levels but never performs the archive itself.
