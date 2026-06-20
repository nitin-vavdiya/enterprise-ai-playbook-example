# Glossary

The in-group vocabulary of this workspace, one or two lines per term. If a doc or a pipeline transcript uses a word that isn't plain English, it should be here.

**affected.yaml** — The cross-repo manifest of a feature, at `openspec/changes/<slug>/affected.yaml`: which repos change, each with role, `merge_order`, change kind, evidence, confidence, and live per-repo status. Doubles as the run-state spine; only the orchestrator writes it.

**base branch (policy)** — The branch a feature branch forks *from* in each repo, recorded per repo in `repos-manifest.yaml`. It is often **not** `main` — most backend repos branch from `qa`, frontends from `development`. Never assume.

**blast radius** — The explicit list of every consumer affected by a contract/API/schema/event change, each marked changed-now or deferred-needs-OK. Mandatory before such a change proceeds; silently deferring a consumer is banned. For a cross-repo feature this list becomes the `affected.yaml` repo set.

**brief** — The refined requirement (`brief.yaml`) produced by the brainstorm-agent at step 2: the validated summary, acceptance criteria, and folded question answers. It feeds the spec step; it is not a spec or a design.

**cap-death** — An agent dispatch killed by hitting the Claude usage cap mid-step. Recorded in `metrics.yaml` (`outcome: cap-death`, `tokens: lost`); the run pauses with a cursor and resumes later rather than losing the feature.

**CGC** — CodeGraphContext, the code-graph indexer installed by bootstrap into `.venv-tools/`. Indexes the affected repos so agents (impact-validator, spec-agent) can query within-repo structure (callers/calls/imports) instead of grepping (`make index-affected`; lifecycle A3 — refresh-at-READY, no continuous `watch`). ASSIST-NOT-TRUTH: grep stays the backstop (dynamic dispatch is invisible to the graph); degrades to grep if absent.

**contract (registry)** — The `contracts/<org>/<repo>/` tree in the hub holding machine-readable interface definitions (e.g. OpenAPI files) for what each service owns. `make contracts` lists entries; specs reference contract *locations*, never secret values.

**cursor** — The `run.yaml` file recording exactly which step a run is on (`current_step`, `step_status`, `paused_reason`, `last_good_commit`) so resume is exact rather than inferred. Machine-owned; never hand-edit.

**D-number** — A numbered platform decision (D17, D21, D55, …) in the historical decision log ([DECISION_LOG.md](../DECISION_LOG.md), renamed from PLATFORM_DECISIONS.md on 2026-06-12). Docs cite them as shorthand for "the reasoning lives there".

**dev-stack** — The shared local infrastructure for phase-2 integration: redis, postgres, mongo, keycloak, and kong via `tools/dev-stack/docker-compose.yml` (`make stack-up` / `make stack-down`). Infra only — the apps themselves run from source per their repo's recipe.

**doorbell** — Natural-language resume. Tell the orchestrator "yesterday's payment notification run didn't finish — resume" and it scans `openspec/changes/*/` for non-terminal runs, fuzzy-matches your words to a slug, shows what it found, and asks for confirmation. It only resolves *which* run — it never skips a gate.

**DoR (Definition of Ready)** — The checklist a spec package must satisfy before Gate 1 (spec-agent output field; criteria in DECISION_LOG.md D32).

**eval golden** — A frozen baseline at `eval/golden/<feature>.yaml` distilled from a real run's review verdicts: the must-catch findings and verdict classes. `make eval FEATURE=<slug>` checks that agent/prompt changes haven't regressed the pipeline's judgment. Opt-in: no golden, no gate.

**expand/contract** — The sequencing pattern for breaking changes across repos that can't merge atomically: first EXPAND (accept old and new behavior), migrate the callers, then CONTRACT (enforce the new contract) as a separate, Gate-2-gated final step with a rollback path.

**feature slug** — The kebab-case feature name (e.g. `payment-settled-notification`). It is the JOIN KEY across the whole estate: the hub change folder, every repo's branch (`feat/<slug>`), seeds, reviews, and learnings all use the identical slug.

**gate (Gate 1 / Gate P / Gate 2)** — The three human approval points. Gate 1 = scope (approve the proposal + affected repos; specs freeze after). Gate P = push (approve every remote mutation: pushes, PRs, notification drafts). Gate 2 = breaking-change merge. Agents can never skip a gate.

**gitleaks** — The secret scanner. Runs as the final net in pre-push cleanup (step 10.6); any hit is a BLOCK-PUSH that only a human can clear (false positives get a `.gitleaksignore` fingerprint, as happened in the pilot).

**guard.sh** — The deterministic security hook at `.claude/hooks/guard.sh`: blocks secret-path reads, credential leaks, pushes/commits to protected branches, and history rewrites *before* the model's intent matters (L1 in the threat model). Has its own regression suite — `make guard-test` after any edit.

**hub** — This root repo (`platform-docs`): the documentation, spec, contract, and run-state center of the workspace. The 27 child repos live beneath it but are independent git repos the hub's git cannot see (`make status` sweeps them).

**materialization** — Copying a feature's staged per-repo seed from the hub (`repo-seeds/`) into the actual child repo (`<repo>/openspec/changes/<slug>/`) on its feature branch. Done by the branch-agent at step 7; the hub copy stays canonical.

**merge_order** — The integer per repo in `affected.yaml` dictating the *merge and integration* sequence (providers before consumers, expand before contract). It does not serialize implementation — repos code in parallel against contracts frozen at Gate 1.

**OpenSpec** — The spec-driven-change CLI (`@fission-ai/openspec`, pinned at 1.4.1 by bootstrap) and its conventions: changes live in `openspec/changes/<slug>/` with proposal, design, specs, and tasks, validated against schemas.

**orchestrator** — The role the main Claude Code session assumes when you run `/pipeline`: it sequences steps, dispatches agents, enforces gates, and persists state — but never writes specs or code itself. Defined by `.claude/commands/pipeline.md`.

**output diet (D53)** — The rule that agent→orchestrator returns are YAML-only with file:line evidence, no prose wrappers — deduplication, not omission. Human-read deliverables (notify drafts, learnings) are exempt.

**P-rules** — Pilot-derived rule promotions (P1–P8): lessons from the pilot retro that were approved by a human and applied as permanent edits to the runbook, Makefile, and agent files (P1–P6, P8; P7 — filling TEAMS.md handles — remains a human follow-up). See `docs/learnings/INDEX.md`.

**park** — Deliberately pausing a run at a human's request (`paused_reason: parked` in `run.yaml`). State stays committed; nothing is lost. Parking offers an immediate 13.6 retro, and a park older than 14 days gets a retro offer at the next pipeline start (D56) — the run stays resumable either way. The pilot was parked at step 11, pre-push, and has since been archived — resuming it would first require moving it back from `openspec/archive/`. Resume a parked run with `/pipeline --resume <slug>`.

**phase 1 / phase 2** — The two-wave implementation model at step 9. Phase 1 *implement*: repos coded in parallel against frozen contracts, each by its own executor. Phase 2 *integrate*: serial per `merge_order` against the shared dev-stack, including e2e — this is the phase that needs Docker and developer-provisioned `.env`s.

**pilot** — The first and so far only end-to-end run, `payment-settled-notification` (7 repos, dual-lane reviews, Gate P approved, parked pre-push). Its folder under `openspec/archive/` is the canonical worked example; its retro produced the P-rules.

**seed** — One repo's slice of a feature: the per-repo OpenSpec change package (tasks.md, spec deltas) staged in the hub under `repo-seeds/<org>__<repo>/` at spec time, then materialized into that repo at branch time. The executor implements *from* its seed.

**spine** — The committed-file run state: everything under `openspec/changes/<slug>/` (`affected.yaml`, `triage.yaml`, `questions.yaml`, `reviews/`, `metrics.yaml`, plus the machine-owned `run.yaml` cursor). Because it's all committed, a run survives crashes, caps, and parks.

**Superpowers** — A Claude Code plugin providing process skills (TDD, debugging, verification). Agents probe for it at start and fall back to inline equivalents when absent — never a hard dependency.

**umbrella** — The feature's cross-repo spec package in the hub (`openspec/changes/<slug>/`): proposal, design, specs, tasks, `affected.yaml`, and the staged repo seeds. "Umbrella" distinguishes it from the per-repo deltas it spawns.

**verify-only batching** — A cost lever (D52): repos whose slice is pure verification (no code tasks, compatible change) are checked in one batched executor dispatch plus one batched review, instead of a solo dispatch each. Strict carve-outs: any code task or gate-critical finding gets its own dispatch.

**waste ledger** — The part of the final metrics rollup listing blocked, retried, and cap-death dispatches and the percentage of tokens they wasted. Feeds the learning-agent — cost lessons are lessons.
