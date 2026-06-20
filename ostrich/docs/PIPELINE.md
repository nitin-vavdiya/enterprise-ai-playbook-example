# The AI Dev Pipeline — How It Works

> Narrative companion to the canonical runbook at `.claude/commands/pipeline.md`. The runbook is the source of truth for step ids, contracts, and routing — if this document and the runbook ever disagree, the runbook wins. Audience: engineers who want to understand the design, and operators driving a run.
>
> Status: steps 0–10.9 are built and pilot-proven end-to-end (`payment-settled-notification`, 2026-06-10/11 — 7 repos implemented and reviewed, parked pre-push by user choice). Steps 11–13.6 are built but not yet exercised against a live remote (step 11 needs `gh auth`; merge automation at 12–13 is unexercised). Deferred and pending items are labeled as such throughout.

## 1. Design overview

The pipeline is **spec-first and multi-repo**. A feature never starts as code: it starts as a triaged ticket, becomes a refined requirement brief, then an OpenSpec **umbrella** in this hub (`openspec/changes/<slug>/`) with **per-repo seeds** staged for every affected repository. The feature **slug is the join key** — the same slug names the hub change folder, each repo's `openspec/changes/<slug>/` seed, and each repo's `feat/<slug>` branch.

The pivotal moment is **Gate 1 (scope approval)**: once a human approves the spec package, the contracts and specs **freeze**. Frozen contracts are what make parallel implementation safe — each repo's executor codes against the same Gate-1 drafts, so all affected repos can implement concurrently — dispatched in waves of at most 3 parallel executors — with zero coordination (the pilot ran 7 repos this way with zero merge conflicts). Any post-freeze scope change goes back to step 3 and a Gate 1 redo; mechanical validator fixes have a cheaper lane (D35 — see the walkthrough).

Merging is the opposite of implementation: it is strictly **sequenced by `merge_order`** in `affected.yaml` (producer before consumer), and cross-org or breaking changes use **expand/contract** delivery — ship the compatible expansion, update the callers, then enforce the contract in a separate, Gate-2-gated step. The pilot's breaking change (`create-intent` requiring `user_id`) ships its EXPAND half in merge 3, the caller in merge 4, and the 422 enforcement only after Gate 2.

```mermaid
flowchart TD
    S0["0 TRIAGE — fit for AI?"] -->|GO / REFINE| S1["1 SETUP — make doctor"]
    S0 -->|HUMAN-ONLY| H0([stop: ai-unsuitable])
    S1 --> S2["2 REFINE — brainstorm loop<br/>(one question at a time)"]
    S2 --> S3["3 SPEC — umbrella + repo seeds<br/>+ affected.yaml"]
    S3 --> S4["4 IMPACT CHECK — adversarial<br/>blast-radius validation"]
    S4 --> S5["5 DOC REVIEW — fresh-eyes<br/>spec-vs-requirement check"]
    S5 -->|FAIL → spec-agent fixes<br/>max 2 cycles| S5
    S5 --> G1{{"6 GATE 1 — human scope approval<br/>SPEC FREEZES HERE"}}
    G1 -->|reject| H1([stop: draft])
    G1 -->|approve| S7["7 BRANCH — feat/&lt;slug&gt; per repo,<br/>seeds materialized, local-only"]
    S7 -->|blocked repo →<br/>retry / skip / abort| S7
    S7 --> S8["8 READY — deps, index, test-runtime<br/>probe, env readiness, drift check"]
    S8 --> S9["9 IMPL — phase 1 parallel waves,<br/>phase 2 integrate serial"]
    S9 -->|SEMANTIC spec-mismatch<br/>→ re-spec + Gate 1 redo| S3
    S9 --> S10["10 VERIFY — reviewer ∥ security<br/>per repo, then system pass"]
    S10 -->|findings → executor fix<br/>max 2 cycles| S9
    S10 --> S105["10.5 DOC SYNC — docs ship<br/>in the same change"]
    S105 --> S106["10.6 CLEANUP — artifact sweep<br/>+ gitleaks final net"]
    S106 --> S108["10.8 NOTIFY DRAFTS — team<br/>notifications drafted"]
    S108 --> GP{{"10.9 GATE P — human push approval"}}
    GP -->|abort| H2([stop: state persisted])
    GP -->|approve| S11["11 PUSH/PR — push branches,<br/>cross-linked PRs, CI watch"]
    S11 --> S115["11.5 NOTIFY POST — approved<br/>comments posted on PRs"]
    S115 --> G2{{"12 GATE 2 — human breaking-merge<br/>approval (breaking changes only)"}}
    G2 --> S13["13 DONE — merge in merge_order,<br/>archive, feed back contracts"]
    S13 --> S135["13.5 CLEANUP post-done"]
    S135 --> S136["13.6 LEARN — retro + rule<br/>proposals (also on ABORT +<br/>stale parks, D56)"]
    style G1 fill:#f9a825,color:#000
    style GP fill:#f9a825,color:#000
    style G2 fill:#f9a825,color:#000
```

This diagram is deliberately mid-detail (steps, gates, loops). The full per-agent detail diagram lives in `docs/AGENTS.md`.

## 2. How orchestration works

**The Claude Code session IS the orchestrator.** There is no standalone orchestrator service — that is a deliberate cost decision, not an accident: a standalone Agent-SDK service would bill per token outside the Claude Code subscription, converting a near-zero-marginal-cost workload into a metered one. The service design exists as a blueprint and is explicitly deferred; what got built instead is the resume cursor (`run.yaml`) and the natural-language doorbell. Full rationale: `docs/design/durable-orchestrator.md` §0.

The orchestrator's job is **routing, never doing**. It walks the runbook, dispatches the 16 agents (definitions in `.claude/agents/`), validates each agent's structured YAML return, and branches on the result — it writes no spec content and no code itself. Agent returns are YAML-only with `file:line` evidence (the D53 output diet); the orchestrator parses them and decides flow.

State lives in **committed files**, not in the session: everything under `openspec/changes/<slug>/` (see §5). After every step the orchestrator updates `affected.yaml` and the `run.yaml` cursor and commits the hub — that commit IS the checkpoint. A killed session loses nothing that was committed.

**One-writer rule:** hub run-state is orchestrator-write-only. Agents REPORT results in their output YAML; the orchestrator folds them into `affected.yaml` and commits. The three sanctioned exceptions are question answers (the orchestrator writes `questions.yaml`), spec-agent's own spec artifacts, and doc-sync-agent's single scratch draft file. Child-repo writes are confined to each agent's declared scope (e.g. the executor writes only its assigned repo's working tree).

Dispatch mechanics (pilot-learned, 2026-06-11): subagents run **foreground only** (background dispatch has no permission-prompt channel — Bash gets auto-denied; this wasted 3 dispatches in the pilot); the orchestrator never changes its own cwd (subagents inherit it as sandbox scope); parallelism = parallel foreground Agent calls in one message, in waves of ≤3.

## 3. Step-by-step walkthrough

**0 — TRIAGE** (`triage-agent`). Scores the raw ticket on six 1–5 dimensions (completeness, clarity, scope_bound, knowledge, risk, testability) plus a size class (S–XL) → `triage.yaml` with a verdict: GO proceeds, REFINE carries clarifying questions to step 2, HUMAN-ONLY labels the ticket `ai-unsuitable` and stops. The pilot ticket scored REFINE (the payments→notification edge was `[todo]` in SERVICES.md).

**1 — SETUP**. `make doctor` (workspace-scope health check). A blocking failure offers `make bootstrap` (the installer), re-runs doctor once, then stops if still red.

**2 — REFINE** (`brainstorm-agent`, interactive). Turns ticket + triage questions into a requirement brief with testable acceptance criteria. The agent asks ONE question per invocation (`status: needs-input`); the orchestrator relays it, records the answer in `questions.yaml`, and re-invokes — looping until `status: complete`. In the pilot this step killed a false ticket premise (payments persists no payment records, so "status=SETTLED" had to be redefined — Q1).

**3 — SPEC** (`spec-agent`). Brief → OpenSpec umbrella (proposal, design, specs, tasks), contract deltas, staged per-repo seeds, and `affected.yaml` with evidence and confidence per repo. Specs only — never code. Generation guidance comes from `openspec/schemas/umbrella/schema.yaml`.

**4 — IMPACT CHECK** (`impact-validator`). Adversarially attacks `affected.yaml` from both directions: refute low-confidence inclusions AND hunt for missed consumers across the whole workspace. Read-only; recommendations go back to spec-agent, which applies them, then ONE re-validation, then proceed regardless (doc-review and Gate 1 catch residue). Coverage gaps (`unchecked` repos) surface at Gate 1 — a gap is not a cleared repo.

**5 — DOC REVIEW** (`doc-review-agent`). Fresh-eyes adversarial cross-check of the whole spec package against the brief: AC coverage matrix, reverse trace (task → requirement), consistency sweep, completeness, quality. FAIL → spec-agent fixes → re-review, max 2 cycles, then ask the user. In the pilot it caught an unsequenced expand/contract claim before Gate 1.

**6 — GATE 1 (human — scope approval).** Proposal summary + affected table + assumptions + open questions + coverage matrix. Approve / adjust scope / reject. Approval records `gates.scope_approved` and **freezes the spec**. Not approved → stop with status `draft`.

**7 — BRANCH** (`branch-agent`). Per approved repo: feature branch off the manifest `base_branch` (BE repos branch from qa, FE from development — never assumed), lazy `openspec init`, seeds materialized and validated, committed locally (no push). Seed validation failures route to the D35 validation-mechanics loop (spec-agent fixes the hub seeds, a scoped doc-review must pass, branch-agent re-runs surgically); blocked repos get a retry/skip/abort menu.

**8 — READY**. Feature-scoped doctor, serial dep installs (shared interpreter — parallel installs race), then `make index-affected FEATURE=<slug>` (A3 lifecycle: incremental code-graph refresh of the affected repos; no continuous watch; an engine-wide outage degrades to grep, non-blocking — but a per-repo index FAILURE now exits non-zero and records `cgc_degraded` so downstream agents knowingly fall back to grep instead of trusting a silently-empty graph, D60). Three pilot-bought additions: the **test-runtime probe** (a DB-backed test suite with no test DB is a READY blocker — provision a throwaway container before fan-out), the **local-env readiness check** (D55: a repo that will run phase-2 integrate needs its CLAUDE.md run recipe and a developer-provisioned `.env` — see §4), and the **drift check** (behind origin/base → `drift-resync-agent`).

**9 — IMPL** (`executor-agent`, two phases — D40). Phase 1: implement in parallel waves of ≤3, one agent per repo, TDD inner loop against the frozen seed, committing per task and ticking `tasks.md`. Pure-verification repos are batched into one dispatch (D52). Phase 2: `make stack-up` then serial integration per merge_order; an FE↔BE seam with no automated e2e returns `manual_verification` for the human. Failures: `blocked` (env, deps), or `spec-mismatch` → D35 routing (mechanics fix loop vs SEMANTIC → freeze that repo, back to step 3 + Gate 1; other repos continue).

**10 — VERIFY** (pipelined — each repo enters review at impl-done). Two independent lanes fan out in parallel per repo: `reviewer-agent` (re-runs the suite, verifies every executor claim, spec compliance then quality) and `security-agent` (step 10.2, adversarial security-only; authoritative — the reviewer keeps only a smell-check). Both must pass. REJECT/CHANGES-REQUIRED → findings to that repo's executor → re-review, max 2 cycles, then human. After all repos pass plus phase 2: `reviewer-agent mode=system` — the cross-repo pass that becomes the Gate 2 package (in the pilot it caught F1, a cross-repo bound asymmetry invisible to any single-repo review). Verdicts persist to `reviews/`.

**10.5 — DOC SYNC** (`doc-sync-agent`, once per feature, after the system pass). Diff-driven detection of docs the feature invalidated, repo level (README, openapi, .env.example — applied by that repo's executor) and hub level (SERVICES.md, contract registry — applied by spec-agent). Docs ship in the SAME change; deferring a doc task past push needs an explicit human OK.

**10.6 — CLEANUP pre-push** (`cleanup-agent`, per repo). Diff-scoped leftover sweep (debug residue, stray files, dead code, `.only`/skip markers → executor) producing a DELETION MANIFEST the human approves once, then apply + chore commit + re-scan. Plus the **gitleaks final net**: any hit = BLOCK-PUSH, human decides (history surgery is never autonomous). Pusher requires a final CLEAN.

**10.8 — NOTIFY DRAFTS** (`cross-team-notify-agent`, phase=draft). Diff + affected.yaml matched against `docs/TEAMS.md` triggers → one drafted PR comment per concern (PRs don't exist yet, so `pr: null`). The drafts go into the Gate P summary for pre-approval.

**10.9 — GATE P (human — push approval).** Per repo: branch, commits, diffstat, review verdict, contract_coverage, integration_coverage (verified | skipped: reason — every Level-B skip is shown with its reason, never silent), doc-sync state, cleanup result, gitleaks status, PR target, planned notifications. Approve all / hold specific repos / abort. Records `gates.push_approved` — the approval covers pushes, PR creation, AND posting the shown drafts. The first remote mutation happens only after this gate.

**11 — PUSH/PR** (`pusher-agent`). *Pending a live run (needs `gh auth`; the pilot parked here.)* Pushes approved branches as the developer's identity (plain push, never force), creates cross-linked PRs with merge-order tables and DO-NOT-MERGE-BEFORE lists, breaking repos get the Gate 2 banner. Then CI watch (`gh pr checks`, minimal in v1): red → findings to that repo's executor, max 2 fix cycles, then human.

**11.5 — NOTIFY POST**. *Pending.* Posts exactly the Gate-P-approved comments on the now-existing PRs, idempotently (marker line). `@TODO-*` handles or off-GitHub teams → `manual_notify` list for the human — never silent. Feeds the Gate 2 package ("breaking consumers informed").

**12 — GATE 2 (human — breaking-change merge approval).** *Unexercised.* Required before any breaking merge (in the pilot: before the create-intent CONTRACT enforcement, not before the compatible expand). Records `gates.breaking_approved`.

**13 / 13.5 — DONE + post-done cleanup.** *Unexercised.* Merge PRs in merge_order, DoD checklist, `openspec archive` at both levels, SERVICES.md/contract registry feedback, ADR promotion (feature ADRs go to `docs/adr/product/` — the platform track at `docs/adr/` is human-authored only, D57); then branch/worktree/watcher/stack teardown via the same manifest→approval flow.

**13.6 — LEARN** (`learning-agent` — also runs on ABORT, and for parked runs per D56: choose "retro now" when parking, or accept the offer the pipeline makes for any park older than 14 days; the run stays resumable and a later DONE retro updates the entries, never duplicates them). Mines the entire persisted run state (triage-vs-outcome, questions-vs-reality, review findings, metrics, cap-deaths) → `docs/learnings/<slug>.md` + an INDEX line + rule-promotion PROPOSALS (exact edits to agent files/schema/CLAUDE.md/TEAMS.md/pipeline.md — propose-only, human approves). The pilot retro produced 8 approved promotions (P1–P6 and P8 applied as edits; P7 — filling the TEAMS.md handles — remains a human follow-up).

## 4. Operator guide — driving a run

### Starting

At the workspace root, in a Claude Code session: `/pipeline <ticket key or request text>`. The first thing you'll see is the triage verdict; if it's REFINE (common), the brainstorm agent starts asking you clarifying questions, one at a time, each with a proposed default. Expect the early phase to be conversational — your answers shape the spec.

### The three gates

- **Gate 1 (scope, step 6).** Shows the proposal summary, the affected-repo table with evidence and confidence, the assumptions list, any unresolved questions, and the coverage matrix (including `unchecked` gaps). Options: **approve** (records `gates.scope_approved`, spec freezes, branching begins), **adjust scope** (edit the affected set before approval), **reject** (run stops as a draft). Treat this as the real decision point: **Gate 1 freezes the spec** — changing scope afterwards means a re-spec (step 3) plus re-review, not a quick edit.
- **Gate P (push, step 10.9).** A per-repo readiness table (commits, diffstat, verdicts, contract + integration coverage, cleanup, gitleaks, planned team notifications). Options: **approve all**, **hold specific repos** (they stay local; the rest push), **abort**. Nothing touches a remote before this gate. In the pilot, the user approved Gate P and then chose to park anyway — that works too; approval doesn't force a push.
- **Gate 2 (breaking merge, step 12).** Fires only for breaking changes, before the breaking merge/enforcement step. You're shown the system-review package plus precondition evidence (e.g. in the pilot: "caller confirmed updated, or create-intent confirmed unconsumed" + the open Kong header-trust evidence). Your approval records `gates.breaking_approved`.

### Questions

Any agent can raise a question mid-run. You'll see it via a prompt with the agent's **proposed default** as the recommended option — pick it or override. The orchestrator writes your answer to `questions.yaml`, re-invokes the raising agent to fold it in, and the question is marked `folded`. The pilot had 7 (ticket premises, the qa-baseline call, a test-DB request, a security-risk acceptance) — all folded with zero ambiguity later.

### Park / stop

Say "stop", "park this", or "abort" at any point. The orchestrator halts, persists state (committed files), and summarizes what exists. Nothing is lost — the pilot was parked at step 11 with three push-ready local branches; its run state has since been archived to `openspec/archive/payment-settled-notification/`.

When you park (not abort), the orchestrator asks one extra question: **"run the lessons retro now, or at the end?"** (D56). And a park left untouched for more than 14 days gets a retro offer at the next pipeline start — so lessons are never trapped in a forgotten park. Either way the run stays parked and resumable; a later finish updates the lessons rather than duplicating them.

### Resume

Two ways, both in a fresh session:

- Exact: `/pipeline --resume <slug>`.
- Fuzzy (the doorbell): just describe it — "yesterday I was on the payment notification thing, resume it". The orchestrator scans `openspec/changes/*/` for non-terminal runs, matches your words to a slug, and shows you what it found with the cursor position ("Found `<slug>`, stopped at step 11 (paused/parked). Resume? y/n") before doing anything. Archived runs are terminal — the doorbell scans active changes only, so the archived pilot no longer matches. The doorbell only resolves which run — it never skips a gate.

### Costs

The pilot ran **~$170–350 worth of quota** with every dispatch on the top model tier (45 dispatches, ~1.94M subagent tokens, plus orchestrator context burn that the ledger can't see — check `/cost`). The D51 model matrix (opus for judgment lanes, sonnet for procedural, haiku for tool-wrappers) prices the same run at **≈$50–90**. Practical expectations: one run = many agent dispatches (dozens for a multi-repo feature); dispatches are **foreground-only**, so you'll be answering permission prompts as agents work — plan to be at the keyboard, not AFK. Per-dispatch costs land in `metrics.yaml` with a rollup at the end.

### Your duties beyond the gates

- **Answer questions** as they come (above) — defaults are offered, but load-bearing calls (like the pilot's QS1 baseline question) deserve real thought.
- **Provision `.env` files** when asked (D55 developer hand-off): for phase-2 integration, you provision the repo's local `.env` per its CLAUDE.md recipe. The AI never reads `.env` values — it only runs the app, which loads its own env. The run records `needs-developer-env` and waits for your confirmation.
- **Run manual click-throughs**: an FE↔BE seam with no automated e2e comes back as `manual_verification` — you verify it by hand; it is never recorded as an auto-pass.
- **Handle manual notifications**: while `docs/TEAMS.md` handles are `@TODO-*` placeholders, every team notification falls to a `manual_notify` list (all 7 of the pilot's drafts did) — you deliver those.
- **`gh auth login` before approving a push**: step 11 creates PRs via `gh`; unauthenticated, you get push-only mode plus manual PR instructions.
- **Approve manifests**: the cleanup deletion manifest (10.6/13.5) and any rule-promotion proposals at 13.6 are one-shot approval lists.

## 5. State files reference — `openspec/changes/<slug>/`

*(The pilot artifacts cited below now live under `openspec/archive/payment-settled-notification/` — same shapes, archived location.)*

**`affected.yaml`** — the cross-repo manifest and run-state spine: per-repo rows (`id`, `role`, `merge_order`, `branch`, `change_kind`, `contracts_touched`, `evidence`, `confidence`, `pr`, `ci`, `status`), the feature-level flags (`breaking`, `cross_org`, `delivery`), the `gates` record, contract deltas, and assumptions carried verbatim from the brief. The pilot's copy tells the whole story in one file: 7 repos all `review-passed`, `scope_approved` 2026-06-10, `push_approved` 2026-06-11 with held repos noted, `breaking_approved: null` with its precondition spelled out, and an inline comment block recording the spec-time coverage gaps reviewed at Gate 1.

**`run.yaml`** — the machine-owned resume cursor (D38 right-sized). Never hand-edit it. Shape, verbatim from the runbook:

```yaml
run:
  current_step: "<step id>"     # canonical step id from the runbook, as a STRING — e.g. "9", "10.6"
  step_status: pending | running | done | paused
  paused_reason: null | quota | gate | error | parked   # why it stopped; parked = human-requested park
  last_good_commit: <sha>       # the hub checkpoint to resume from
```

The pilot's reads `current_step: "11", step_status: paused, paused_reason: parked, last_good_commit: f2c45f2` — exactly enough for a fresh session to continue at step 11.

**`triage.yaml`** — the step-0 verdict: dimension scores, size, risk flags, the clarifying questions, and the reason. The pilot scored `knowledge: 2` on the `[todo]` SERVICES.md edge — which predicted precisely where run cost later landed (every notification manual).

**`questions.yaml`** — the question ledger and the mid-run human channel. Each entry: who raised it, the question, why it blocked, the proposed default, your answer, and a lifecycle status (`open → answered → folded`). Pilot: 7 entries (Q1–Q3 brainstorm, QS1/QS2 spec, QR1/QR2 mid-run), all folded.

**`reviews/`** — one verdict YAML per repo per cycle (`<repo>-cycleN.yaml`) plus `system-cycle1.yaml` for the cross-repo pass. These keep full curated context (exempt from the output diet) — they are the audit trail Gate P and Gate 2 read. Pilot: 6 files, including payments' two cycles and the system review that found F1.

**`metrics.yaml`** — the D50 cost ledger: one row per agent dispatch (`agent, model, step, repo, cycle, tokens, tool_uses, duration_ms, outcome`) plus the end-of-run rollup with per-repo cost and the waste ledger. The pilot's (reconstructed retroactively) shows 45 dispatches, ~1.94M tokens, 7.5% wasted on blocked dispatches, and 2 cap-deaths — the evidence base for the D50–D53 cost stack.

**`notify/`** — `drafts.yaml` from step 10.8: the drafted PR comments per concern (with idempotency markers) and the `manual_notify` fallback list. The pilot's holds 7 drafts across 5 teams, every one manual because TEAMS.md handles are `@TODO-*`.

The folder also holds the spec package itself (`proposal.md`, `design.md`, `specs/`, `tasks.md`, `contracts/`, `repo-seeds/`, `adr.md`, `brief.yaml`) — the frozen WHAT the run state above tracks.
