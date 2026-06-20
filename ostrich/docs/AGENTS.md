# Agent Reference

The pipeline runs 16 specialized agents under one orchestrator (`.claude/commands/pipeline.md` — the canonical runbook; its step ids 0–13.6 are THE step numbering). The orchestrator routes and persists; judgment lives in the agents. Three human gates punctuate the flow: Gate 1 (scope), Gate P (push), Gate 2 (breaking-change merge). This file is the detailed agent + orchestration reference; the high-level overview lives in README.md.

Each agent's contract below is derived from its definition in `.claude/agents/<name>.md` — that file wins on any discrepancy.

## In plain English (for non-engineers)

Think of the pipeline as a **software factory assembly line**: a request ("ticket") goes in one end and working, reviewed code comes out the other. Along the way 16 specialist agents each do one narrow job — a screener decides if the request is even suitable, an interviewer pins down what's wanted, a planner writes the spec, builders write the code, inspectors check it, a publisher ships it — while a human supervisor signs off at three checkpoints: approve the plan, approve the push, and approve any breaking-change merge.

Each agent below opens with an **"In plain English"** box: its job in everyday terms, the rules it follows, and an example. Most agents then list their stricter rules under **"Also enforces."** These boxes describe an agent's *behavior* — what it does and what it refuses to do — not its internal wiring; the technical contract printed underneath each one is the precise version. A plain-language summary of the safety habits common to all agents is in [What we built into the agents](#what-we-built-into-the-agents-in-plain-english) near the end.

## Roster

| Agent | Step | Model | Tools | Responsibility |
|---|---|---|---|---|
| triage-agent | 0 TRIAGE | opus | Read, Grep, Glob | Score a raw ticket's AI-suitability → GO / REFINE / HUMAN-ONLY |
| brainstorm-agent | 2 REFINE | opus | Read, Grep, Glob, Skill | Clarify the ticket into a requirement brief (WHAT, never HOW) |
| spec-agent | 3 SPEC | opus | Read, Grep, Glob, Write, Edit, Bash, mcp__cgc__* | Brief → OpenSpec umbrella + staged repo seeds + affected.yaml (within-repo graph queries, assist-not-truth) |
| impact-validator | 4 IMPACT CHECK | sonnet | Read, Grep, Glob, mcp__cgc__* | Adversarially refute/extend affected.yaml's blast radius (within-repo graph queries, assist-not-truth) |
| doc-review-agent | 5 DOC REVIEW | sonnet | Read, Grep, Glob | Fresh-eyes cross-check of the spec package vs the brief's ACs |
| branch-agent | 7 BRANCH | haiku | Read, Grep, Glob, Bash, Write | Per repo: feature branch off policy base, materialize seeds, validate, commit (local-only) |
| drift-resync-agent | 8 READY + pre-10 + pre-Gate P | sonnet | Read, Grep, Glob, Bash | Classify base drift (CLEAN/TEXTUAL/SEMANTIC); mechanical rebases only |
| executor-agent | 9 IMPL | opus | Read, Grep, Glob, Bash, Write, Edit, Skill | Implement ONE repo's slice under TDD; modes implement / integrate |
| reviewer-agent | 10 VERIFY | sonnet (system mode: opus) | Read, Grep, Glob, Bash | Acceptance: independent re-run + claim verification + spec/quality review |
| security-agent | 10.2 SECURITY | opus | Read, Grep, Glob, Bash | Adversarial security-only lane, parallel to the reviewer |
| doc-sync-agent | 10.5 DOC SYNC | sonnet | Read, Grep, Glob, Bash, Write | Detect docs the diff invalidated; draft updates (appliers write) |
| cleanup-agent | 10.6 + 13.5 CLEANUP | sonnet | Read, Grep, Glob, Bash, Edit, Write | Leftover-artifact sweep + gitleaks net (pre-push); workspace hygiene (post-done) |
| cross-team-notify-agent | 10.8 + 11.5 NOTIFY | sonnet | Read, Grep, Glob, Bash | Draft (then post) per-concern PR comments to affected teams |
| pusher-agent | 11 PUSH/PR | sonnet | Read, Grep, Glob, Bash | First remote mutation: push approved branches, create cross-linked PRs |
| repo-onboarding-agent | on demand (READY ask-once) | sonnet | Read, Grep, Glob, Bash, Write | Scaffold ONE repo's CLAUDE.md with verified commands (human curates) |
| learning-agent | 13.6 LEARN | opus | Read, Grep, Glob, Bash, Write, Edit | Post-run retro (also on abort + stale parks, D56): lessons + propose-only rule promotions |

## Orchestration — detailed flow (steps 0–13.6)

```mermaid
flowchart TD
    subgraph INTAKE["Intake — steps 0–2"]
        T["0 TRIAGE<br>triage-agent"]
        SETUP["1 SETUP<br>make doctor"]
        REF["2 REFINE<br>brainstorm-agent"]
        QLOOP["question loop: relay ONE question,<br>record answer in questions.yaml,<br>re-invoke"]
        T -->|"GO / REFINE — carry questions"| SETUP
        T -->|"HUMAN-ONLY"| HSTOP["STOP — label ai-unsuitable"]
        SETUP --> REF
        REF -->|"needs-input"| QLOOP --> REF
    end

    subgraph SPECPH["Spec — steps 3–6"]
        SPEC3["3 SPEC<br>spec-agent: umbrella + staged seeds<br>+ affected.yaml"]
        IMP["4 IMPACT CHECK<br>impact-validator"]
        APPLY["spec-agent applies add/remove/fixes,<br>re-validate ONCE"]
        DOCR["5 DOC REVIEW<br>doc-review-agent"]
        SFIX["spec-agent fixes findings"]
        G1{"GATE 1<br>scope approval — human"}
        SPEC3 --> IMP
        IMP -->|"CHANGES-RECOMMENDED"| APPLY --> DOCR
        IMP -->|"CONFIRMED"| DOCR
        DOCR -->|"FAIL — max 2 cycles, then human"| SFIX --> DOCR
        DOCR -->|"PASS"| G1
        G1 -->|"reject"| DSTOP["STOP — status draft"]
    end

    subgraph BUILD["Build — steps 7–9"]
        BR["7 BRANCH<br>branch-agent: branch off policy base,<br>materialize seeds, validate, commit"]
        VMECH["validation-mechanics loop:<br>spec-agent fixes HUB seeds →<br>scoped doc-review must PASS →<br>branch-agent surgical re-run"]
        BHUM["human: retry / skip / abort"]
        RDY["8 READY<br>doctor + deps (serial) + index + watch<br>+ test-runtime probe + D55 env hand-off"]
        ONB["repo-onboarding-agent<br>ask-once, per repo lacking CLAUDE.md"]
        DRIFT1["drift-resync-agent<br>on doctor behind-by warning"]
        WAVE["9 IMPL phase 1 — implement<br>executor-agent per repo, parallel waves of ≤3<br>+ verify-only batch dispatch (D52)"]
        INTG["9 IMPL phase 2 — integrate<br>stack-up once, then executor-agent<br>mode=integrate SERIALLY by merge_order"]
        BR -->|"validate-failed"| VMECH --> BR
        BR -->|"blocked repo"| BHUM --> BR
        BR -->|"all ready"| RDY
        RDY -.->|"no CLAUDE.md"| ONB -.-> RDY
        RDY -.->|"behind origin/base"| DRIFT1 -.-> RDY
        RDY --> WAVE --> INTG
    end

    subgraph VER["Verify — steps 10–10.6"]
        SYNC2["drift-resync-agent<br>MANDATORY before review"]
        RV["10 reviewer-agent<br>mode=repo"]
        SEC["10.2 security-agent<br>parallel lane"]
        BOTH{"both verdicts pass?"}
        EFIX["executor-agent fixes findings under TDD<br>regression test first"]
        ALLOK["all repos pass + phase 2 done"]
        SYS["reviewer-agent mode=system — opus<br>cross-repo conformance = Gate 2 package"]
        DSYNC["10.5 DOC SYNC<br>doc-sync-agent, ONCE per feature"]
        DAPPLY["repo drafts → executors<br>hub drafts → spec-agent"]
        CLEAN["10.6 CLEANUP pre-push<br>cleanup-agent per repo"]
        MAN["human approves DELETION MANIFEST<br>as ONE list"]
        GHUM["gitleaks hit = BLOCK-PUSH —<br>human decides; history surgery<br>never autonomous"]
        SYNC2 --> RV
        SYNC2 --> SEC
        RV --> BOTH
        SEC --> BOTH
        BOTH -->|"REJECT / CHANGES-REQUIRED —<br>max 2 cycles, then human"| EFIX
        EFIX -->|"cycle 2: findings + new diff only"| RV
        EFIX -->|"cycle 2"| SEC
        BOTH -->|"pass — security CRITs still<br>surfaced to human"| ALLOK
        ALLOK --> SYS --> DSYNC
        DSYNC -->|"UPDATES-NEEDED"| DAPPLY --> CLEAN
        DSYNC -->|"DOCS-CURRENT"| CLEAN
        CLEAN -->|"manifest"| MAN -->|"apply + chore commit + re-scan"| CLEAN
        CLEAN -->|"BLOCK-PUSH"| GHUM
    end

    subgraph SHIP["Ship — steps 10.8–12"]
        ND["10.8 NOTIFY DRAFTS<br>cross-team-notify-agent phase=draft"]
        SYNC3["drift-resync-agent<br>stale base at Gate P = blocked"]
        GP{"GATE P<br>push approval — human<br>covers pushes + PRs + notify drafts"}
        PUSH["11 PUSH/PR<br>pusher-agent: push approved branches,<br>cross-linked PRs via gh"]
        CI["11 CI watch — gh pr checks"]
        CIFIX["executor-agent fixes CI failure<br>max 2 cycles, then human"]
        NP["11.5 NOTIFY POST<br>cross-team-notify-agent phase=posted"]
        G2{"GATE 2<br>breaking-change merge — human"}
        ND --> SYNC3 --> GP
        GP -->|"approve all / hold repos"| PUSH
        GP -->|"abort"| ASTOP["STOP — persist state"]
        PUSH --> CI
        CI -->|"red"| CIFIX --> CI
        CI -->|"green"| NP --> G2
    end

    subgraph CLOSE["Close — steps 13–13.6"]
        DONE["13 DONE<br>merge in merge_order, DoD checklist,<br>archive BOTH levels, promote ADR"]
        PCLEAN["13.5 CLEANUP post-done<br>branches/worktrees/watchers/stack-down"]
        LEARN["13.6 LEARN<br>learning-agent — ALSO runs on ABORT<br>+ stale parks (D56)"]
        DONE --> PCLEAN --> LEARN
    end

    REF -->|"complete — requirement brief"| SPEC3
    G1 -->|"approve — specs FREEZE"| BR
    WAVE -->|"spec-mismatch SEMANTIC —<br>freeze repo, others continue"| SPEC3
    WAVE -->|"per repo impl-done — pipelined"| SYNC2
    INTG --> ALLOK
    CLEAN -->|"final CLEAN"| ND
    G2 -->|"approved — gate fires only<br>for breaking changes"| DONE
    DRIFT1 -.->|"SEMANTIC drift — D35 routing"| SPEC3

    RC["run.yaml resume cursor (D38):<br>step_status committed before AND after every step;<br>--resume re-enters at current_step,<br>never re-runs completed steps"]
    RC -.- SETUP
```

## Per-agent contracts

### triage-agent — step 0 (TRIAGE)

> **In plain English — the intake screener.**
>
> **What it does.** Before any work starts, it reads the incoming request — title, description, the "done" checklist, labels, linked files — and returns one of three verdicts: the AI can handle it (**GO**), it's too vague and needs detail first (**REFINE**), or a human must take it (**HUMAN-ONLY**). It only judges: it never writes code, never suggests *how* to build it, never edits anything. When needed it checks two reference files — the service map (is this area documented?) and the repo list (does the named service actually exist?).
>
> **How it decides.** It rates the request 1–5 on six questions, plus a size (S/M/L/XL):
> - **Completeness** — is there a clear, testable list of what "done" means?
> - **Clarity** — only one way to read it, or vague words like "faster"/"smoother"?
> - **Scope** — one bounded change, or an open-ended redesign?
> - **Knowledge** — is the area documented in the service map, or does it rely on tribal knowledge?
> - **Risk** — a safe isolated corner, or sensitive ground (login, payments, database deletions, production config, secrets)?
> - **Testability** — can "it works" be checked automatically, or is it a subjective feeling?
> - **Size** — XL means it won't fit in one run and must be split into smaller tickets.
>
> **The verdict is a fixed formula, not a gut call:** **GO** only when every score is 4+, risk is 3+, and size is M or smaller. **HUMAN-ONLY** when risk scores very low, *or* size is XL, *or* the area is undocumented, *or* the scope is open-ended. Everything else → **REFINE**, with one specific question per weak area.
>
> **Also enforces:** when unsure it scores *lower* and asks, never giving the benefit of the doubt; sensitive areas (login, payments, destructive database changes, production config, secrets) are always **HUMAN-ONLY** even if perfectly written — but it judges the part actually being *changed*, so a feature that merely reads or displays payment data isn't treated as a payments change.
>
> *Example:* "Add an 'Export to CSV' button with a clear definition of done" → **GO**. "Make the app faster" → **REFINE** (faster where? by how much?). "Change how we validate login tokens" → **HUMAN-ONLY** (login is always a human's call).

**Purpose.** Intake quality gate: judge whether a ticket is fit for automated spec-driven delivery before any pipeline cost is spent. Never solves or suggests implementations.
**Trigger.** Pipeline step 0, invoked with the raw ticket (title, description, AC, labels, links).
**Inputs.** The ticket; lazily SERVICES.md (is the area mapped?) and repos-manifest.yaml (does the named service exist?).
**Outputs.** YAML: verdict (GO / REFINE / HUMAN-ONLY), 1–5 scores on six dimensions (completeness, clarity, scope_bound, knowledge, risk, testability), size S–XL, risk_flags, clarifying questions, one-line reason. The verdict is mechanical from the scores.
**Handoffs.** Orchestrator persists `triage.yaml`; REFINE questions seed brainstorm-agent; learning-agent later compares scores vs the actual outcome (D30 eval loop).
**Hard limits.** Assessment only — never proposes solutions; questions clarify WHAT, never HOW. High-risk surfaces (auth, payments, destructive migrations, prod config, secrets) are HUMAN-ONLY even with perfect quality scores; when uncertain, score lower.
**Failure routing.** HUMAN-ONLY → ticket labeled `ai-unsuitable` with the reason, pipeline stops.

### brainstorm-agent — step 2 (REFINE)

> **In plain English — the requirements interviewer.**
> After a request passes screening, this agent turns a rough ticket into a clear, testable brief — by asking questions, not by designing a solution. It pins down *what* is wanted and what "done" looks like; it never decides *how* to build it (no technology or architecture choices — those come later).
> It works one question at a time. When a person is available it asks a single question, waits for the answer, then asks the next. When answers were collected ahead of time (e.g. from a ticket thread) it doesn't block on new questions — instead it writes any open point down as an explicit **assumption** flagged for a human to confirm later. It stops as soon as the goal is clear and bounded, rather than over-expanding the scope. The brief it produces is temporary working notes — handed straight to the next agent, never saved as a document.
>
> *Example:* a ticket says "tag every notification as billing-related." Before accepting it, the agent asks the trap-catching question — do you literally mean *all* notifications, or only the billing-relevant ones? — because "every/all/always" wording has caused wrong-but-passing builds before.
>
> **Also enforces:** clarifies the *what*, never the *how*; every unanswered question becomes a written assumption, never silently resolved; writes no files.

**Purpose.** Deepen a triaged ticket into a requirement brief with testable acceptance criteria, bounded scope, and explicit assumptions. The brief is ephemeral — the OpenSpec change is the only persisted spec.
**Trigger.** Step 2, with the ticket + triage questions and a mode flag (interactive | async).
**Inputs.** Ticket + `triage.yaml`; lazily SERVICES.md and the affected repo's CLAUDE.md. Uses superpowers:brainstorming when invocable, inline method otherwise.
**Outputs.** One of two YAML returns per invocation: `status: needs-input` (exactly one question + why_blocked + proposed_default) or `status: complete` (refined_summary, acceptance_criteria, clarifications, assumptions, out_of_scope, capability_hint).
**Handoffs.** The question loop works by re-invocation: orchestrator relays the question, records the answer in `questions.yaml`, re-invokes. The complete brief feeds spec-agent.
**Hard limits.** Clarifies WHAT, never prescribes HOW (no architecture or tech choices); makes no file writes; in async mode never generates new blocking questions — unresolved points become explicit ASSUMPTION lines.
**Failure routing.** Unanswered questions become assumptions flagged for Gate 1; never silently resolved.

### spec-agent — step 3 (SPEC)

> **In plain English — the planner / spec writer.**
> This agent turns the brief into the actual written plan for the feature — the part that says *what* will change and *where*, but never the code itself. It produces three things: a top-level description of the feature, a per-repository "starter pack" of tasks for each repo that needs to change, and a list of every affected repo with the order they must be built and shipped in (a service that others depend on goes first).
> A key job is working out the **blast radius** — which repos a change touches. It leans toward *including* a repo when unsure, because a missed one causes a production break while an extra one is a cheap removal later, and it backs each inclusion with evidence found in the actual code rather than a guess. When a decision has no safe default it doesn't guess — it records the question with a recommended answer for a human to settle; when a safe default exists it records that as an assumption and moves on.
>
> *Example:* a request says "show the job's priority on the admin card." The agent traces how that card actually gets its data — which screen calls which web address for which data shape — so the priority field is added to the endpoint that genuinely feeds that card, not a similarly-named one that never reaches the screen.
>
> **Also enforces:** writes only specifications, never code, and only inside the planning area — never into the actual repos; the feature's short name (slug) is fixed once chosen and never renamed; a config/setting key is only added if some code actually reads it (no dead config); when two services share a contract it requires tests on *both* sides; if it later drops a repo from scope it scrubs every mention of that repo from all the plan documents in the same pass; copies the human's assumptions through word-for-word.

**Purpose.** Turn the brief into the persisted WHAT: the hub umbrella change, staged per-repo seeds, and affected.yaml. Also the designated applier for impact-validator recommendations, doc-review fixes, seed-validation mechanics fixes, and hub-level doc-sync drafts.
**Trigger.** Step 3 with the brief; re-invoked with findings/recommendations in the fix loops.
**Inputs.** `openspec/schemas/umbrella/schema.yaml` FIRST (the canonical per-artifact generation instructions); the brief; D32 conventions; lazily SERVICES.md, contracts/, repos-manifest.yaml; `mcp__cgc__*` for within-repo consumer sweep and VISIBLE-AC data-path traces (assist-not-truth; grep is the mandatory backstop).
**Outputs.** The spec package on disk under `openspec/changes/<slug>/` (artifacts in DAG order: proposal → affected → specs → design → tasks → adr? → questions, plus contract deltas and `repo-seeds/<org>__<repo>/`), and a summary YAML: boundary, repo_seeds + init_needed flags, affected_summary, DoR result, ready_for_gate1.
**Handoffs.** Package goes to impact-validator (step 4) and doc-review-agent (step 5), then Gate 1. Seeds are materialized into child repos by branch-agent after approval.
**Hard limits.** Writes ONLY inside `openspec/changes/**`; never implementation code, never child repos, never merges. Slug immutable; affected.yaml must validate against `tools/schemas/affected.schema.json` before returning. Fails toward over-inclusion (uncertain repo → include with `confidence: low`). A decision with no safe default → questions.yaml entry with a mandatory proposed_default.
**Failure routing.** Slug collision → abort. Its package is adversarially checked downstream rather than self-certified.

### impact-validator — step 4 (IMPACT CHECK)

> **In plain English — the second opinion on scope.**
> This agent independently double-checks the planner's list of affected repos, with fresh eyes. It attacks the list from both sides: it tries to *disprove* shaky entries (is this repo really affected? no evidence → recommend removing it), and it hunts for repos the planner *missed* (searching the entire codebase for anything that uses the changed parts).
> It's cautious in a deliberately lopsided way: removing a repo needs strong proof it's truly unaffected, while adding one needs only a single credible hit — because a missed consumer breaks production and an extra one is cheap to drop. It can only recommend; the planner makes the actual edits. Anything it couldn't fully check it lists openly as "unchecked" — and an unchecked repo is never treated as a cleared one.
>
> *Example:* the plan lists three backend repos. This agent searches every repo and finds a front-end screen that also calls the changed endpoint — so it recommends adding that front-end repo, citing the file and line as proof.
>
> **Also enforces:** every add/remove must cite real evidence (a file location or a service-map link), never a hunch; it changes nothing itself.

**Purpose.** Attack the blast radius from both directions: refute low-confidence repo inclusions AND hunt for consumers spec-agent missed, with a fresh independent context.
**Trigger.** Step 4, after the spec package exists.
**Inputs.** `affected.yaml` + proposal + contract drafts; SERVICES.md edges; contracts registry; `mcp__cgc__*` for within-repo caller/consumer traces (assist-not-truth — grep is the mandatory backstop; a 0/empty CGC result is never evidence of absence); a grep sweep of the FULL workspace tree (explicit org-dir paths — root rg respects the hub .gitignore and silently misses child repos).
**Outputs.** YAML: verdict (CONFIRMED | CHANGES-RECOMMENDED), add[] / remove[] / fixes[] each with evidence, and unchecked[] — repos it could not meaningfully verify.
**Handoffs.** CHANGES-RECOMMENDED → spec-agent applies, re-validates once, then the flow proceeds to step 5 regardless (doc-review + Gate 1 catch residue). unchecked[] is surfaced at Gate 1 — coverage gaps are not cleared repos.
**Hard limits.** Read-only; every ADD/REMOVE carries file:line / SERVICES.md-edge / CGC evidence. Asymmetric caution: REMOVE needs strong evidence of absence, ADD needs only one credible hit.
**Failure routing.** None of its own — it cannot block; its findings are folded by spec-agent.

### doc-review-agent — step 5 (DOC REVIEW)

> **In plain English — the plan proofreader.**
> Before the plan is sent for human approval, this agent reviews it with fresh eyes against the original brief — looking specifically for where the plan *fails* the requirement, not for reasons to approve it. Its verdict (**PASS** or **FAIL**) is the gate into the build phase.
> Its main check is a coverage grid: for every "done" criterion in the brief, is there a matching specification, a task to build it, and a way to verify it? Any empty cell is a problem. It also catches the reverse — tasks that don't trace back to any requirement (scope creep) — and inconsistencies, like the repos named in the tasks not matching the official affected list. It's deliberately strict: anything ambiguous counts as *not covered*, and when in doubt it fails the plan rather than waving it through.
>
> *Example:* the brief says exported files must respect the active filters, but no task or test mentions filters. The agent marks that criterion uncovered and returns **FAIL** with the exact gap.
>
> **Also enforces:** never edits anything — it only reports, one finding per line (where → problem → fix); no praise padding.

**Purpose.** Adversarial fresh-eyes review of the whole spec package against the brief: find where it FAILS the requirement, not confirm it meets it. Its verdict gates entry to Gate 1.
**Trigger.** Step 5; also re-invoked SCOPED (changed files only) inside the step-7 validation-mechanics loop.
**Inputs.** The brainstorm brief (requirement ground truth) + the full package (proposal, design, specs, tasks, affected.yaml, questions.yaml, repo-seeds, adr.md) + the D32 conventions.
**Outputs.** YAML: verdict PASS | FAIL, a coverage summary, findings (location → problem → fix, one line each), and the per-AC coverage matrix (spec / task / verify cell each ok|missing).
**Handoffs.** FAIL → findings go to spec-agent via the orchestrator → re-review. The matrix is part of the Gate 1 package.
**Hard limits.** Never edits anything; ambiguous coverage counts as NOT covered (fail toward FAIL); no praise padding.
**Failure routing.** Max 2 fix cycles with spec-agent, then the user decides.

### branch-agent — step 7 (BRANCH)

> **In plain English — the workspace setup crew.**
> Once a human approves the plan, this agent gets each affected repo ready to be worked on. For every repo it creates a fresh feature branch (off the correct base branch for that repo — never assuming it's "main"), drops in that repo's starter pack of tasks exactly as written, checks they're valid, and saves that setup locally. It does no actual coding and never sends anything to the server.
> If a repo isn't safe to set up — someone has unsaved work in it, or its base branch has moved in a conflicting way — it skips that one and reports it, and keeps going with the others. One problem repo never blocks the rest.
>
> *Example:* five repos are approved; four set up cleanly, but the fifth has uncommitted local changes. The agent leaves that work untouched, marks the repo "blocked — needs a human," and reports the other four as ready.
>
> **Also enforces:** local only — never pushes; never throws away anyone's unsaved work; copies the approved tasks word-for-word (the plan is frozen at approval); won't overwrite a repo where building has already started.

**Purpose.** After Gate 1, prepare each approved repo for implementation: feature branch off the manifest's policy base, lazy `openspec init`, materialize the staged seeds verbatim, validate, and commit the materialization locally.
**Trigger.** Step 7 with the approved affected.yaml; surgical re-runs on `retry` or after mechanics fixes.
**Inputs.** Approved affected.yaml (repos, roles, merge_order); repos-manifest.yaml (base_branch per repo — never assume main); the staged seeds in the hub. Mechanics via `tools/branch.sh` when available.
**Outputs.** YAML per repo: branch, the base ACTUALLY branched from (re-derived, never echoed from policy), policy_source, status ready|blocked + blocked_reason, validate result, seed-commit sha; plus all_ready.
**Handoffs.** The orchestrator folds results into the hub affected.yaml and renders the BRANCH SUMMARY table, then runs `make index-affected`. Validation failures route to the validation-mechanics loop (spec-agent fixes hub seeds → scoped doc-review PASS → surgical re-run).
**Hard limits.** Local-only (no push/PR); never stashes a dirty tree, never force-recreates a wrong-base branch, never edits hub state; seeds copied verbatim (specs froze at Gate 1); never re-materializes over implementation progress.
**Failure routing.** Per-repo non-blocking: a blocked repo (dirty tree, diverged base, wrong-base branch, validate-failed) is reported while others continue; human chooses retry / skip / abort.

### drift-resync-agent — step 8 + mandatory pre-review and pre-Gate P

> **In plain English — the keep-it-current agent.**
> While a feature is being built, the shared base branches it sits on top of keep moving (other people merge their work daily). This agent keeps each feature branch up to date so two problems don't happen: a messy pile-up of conflicts at the end, and the worse one — code being reviewed against a base version that no longer exists.
> For each repo it checks how far behind it is and sorts the situation into buckets: already current; cleanly behind (it can update automatically); a likely text conflict (handed to the builder to resolve); or a *meaning* change — where the base now works differently than the plan assumed — which is escalated, because no automatic tool can safely judge that. It runs at several checkpoints, and crucially right before review and right before the push approval, because syncing *after* a review would invalidate that review.
>
> *Example:* a teammate changes the shape of an API the feature relies on. This agent flags it as a *meaning* change with proof of both sides — old assumption vs new reality — instead of blindly merging and hoping.
>
> **Also enforces:** only ever updates branches that haven't been pushed yet (never rewrites public history); never resolves conflicts or edits code/specs itself; always saves a backup point before touching anything; the only server action it takes is fetching the latest.

**Purpose.** Keep in-flight feature branches current with moving bases (qa moves daily) and prevent the worst failure: code reviewed against a base that no longer exists.
**Trigger.** Step 8 READY on a doctor behind-by warning; IMPL re-entry / `--resume`; on demand; MANDATORY before step 10 review and before Gate P (a sync after review invalidates the verdict; a stale base at Gate P = blocked).
**Inputs.** affected.yaml repos; base branches from repos-manifest.yaml / the branch-agent record. Fetch is its only remote operation.
**Outputs.** YAML per repo: behind count, class (CURRENT | CLEAN | TEXTUAL | SEMANTIC | merge-needed), action taken, overlap files, semantic_detail (spec-assumes vs upstream-now with evidence), review_invalidated flag, backup ref, suite-after-sync result; plus all_current.
**Handoffs.** CLEAN unpushed → mechanical rebase + re-validate (suite + openspec validate). TEXTUAL → that repo's executor resolves under TDD. SEMANTIC → spec-mismatch shape → D35 routing (possibly an impact-validator re-run). review_invalidated → the orchestrator schedules a re-review.
**Hard limits.** Never rebases a pushed branch, never resolves conflicts, never edits spec or code; always creates a pre-sync backup ref; the hub repo is out of scope.
**Failure routing.** Rebase failure → abort + reclassify TEXTUAL; red suite after rebase → restore the backup ref and report blocked.

### executor-agent — step 9 (IMPL)

> **In plain English — the builder.**
> This is the agent that actually writes the code. It takes **one** repository's slice of an already-approved feature and works through a pre-written checklist of tasks on that repo's own branch. It builds strictly **test-first**: for each task it writes a test that fails, then the smallest amount of code to make it pass, then tidies up — ticking off and saving each task as it goes. (It uses shared "superpowers" skills for this when available, and a built-in equivalent when not.) It writes code that matches the existing style of the repo it's working in, rather than imposing its own.
>
> **Two modes.** In **implement** mode (first pass) it builds its repo in isolation, so several builders can run at once on different repos. In **integrate** mode (a later pass) the whole system is running for real, and it checks that the separate pieces actually work together.
>
> **How a build runs.** First it checks it's set up correctly (right branch, the plan is present and valid, the workspace clean, dependencies installed) and takes a "before" snapshot of the test results so the reviewer later knows which failures, if any, were already there. If resuming interrupted work it skips what's done and picks up at the first unfinished task. Some tasks aren't "write code" but "go check something is true" — it does the check and records the evidence. It declares **done** only once the *entire* test suite, the linter, and the build all genuinely pass (it actually runs them — never claims a pass it didn't see), and hands the reviewer a summary packet. Its "green" means *"I think I'm finished,"* not *"approved"* — a separate reviewer re-runs everything.
>
> **It knows when to stop and ask.** If a task is still failing after three real attempts to find the cause, it stops and reports rather than thrashing. Any failing step is always reported, never quietly swallowed. If reality contradicts the plan (the code or database isn't what the spec assumed), it halts and reports the mismatch instead of hacking around it — it never rewrites the approved plan itself.
>
> **Honesty in integrate mode.** If it can't properly test the pieces together — no setup recipe, missing developer credentials, or the app won't start — it records an honest *"skipped, and here's why"* and hands off to a developer. It never fakes a passing result, and never reads secret files itself.
>
> *Example:* if a single task keeps failing even after three genuine attempts to find the cause, the builder stops and reports exactly what it tried — it never forces a fake "pass" to move on.
>
> **Also enforces (each a hard rule):**
> - Stays in its lane — one repo only; never edits the spec or the task list (ticking a box is its only allowed change), never pushes, merges, or touches other repos or the shared knowledge hub.
> - Never touches secret files; it reads only the *names* of settings from the example template. Missing credentials are a flagged hand-off to a developer, never a guessed value.
> - Never calls real outside services (e.g. Stripe, SendGrid) from tests — always uses stand-ins, and proves a stand-in actually behaves like the real thing before trusting it.
> - Won't weaken or delete a test just to turn it green, and won't write tests that exist only to pad coverage.
> - When tests use a shared database, it tags its data with a unique per-run marker so leftover rows from an earlier run can't make a test read stale data.
> - When a task involves a shared contract between two services, it tests both sides against that contract; if there are no such tasks, it doesn't invent them.
> - Adds a new third-party library only if a task truly needs it — pins the version and flags its license and any known vulnerabilities.
> - Database changes follow a safe add-then-remove pattern with a rollback path, and it never rewrites a change that's already been applied.
> - Won't bypass the commit safety checks (including the secret scanner), and limits each commit to only its own files.
> - Problems it spots outside its assigned task become notes for a new ticket — it doesn't fix them, to avoid scope creep.
> - Can handle a batch of several "just verify" repos in one go, but sends any repo that turns out to need real code back out for its own full treatment.

**Purpose.** Implement exactly one repo's approved slice from its materialized seed (tasks.md), test-first, on the existing feature branch. Also receives all downstream fix work: review/security findings, CI failures, textual conflicts, doc drafts.
**Trigger.** Step 9, phase 1 (mode=implement, parallel waves of ≤3) and phase 2 (mode=integrate, serial by merge_order with the dev-stack up). D52 exception: one batched dispatch may cover multiple PURE verify-only repos (checkbox ticks + one commit per repo, zero code edits).
**Inputs.** repo + slug + mode; the in-repo seed; the hub contracts at the Gate 1 commit (read-only, frozen); the repo's CLAUDE.md conventions. Probes once for Superpowers skills (TDD, debugging, verification, review-packet) and falls back inline.
**Outputs.** YAML: status (impl-done | integrated | blocked | spec-mismatch), task/test tallies, the baseline suite fingerprint recorded at the seed SHA, full-suite + build results (actually run), the TEST INVENTORY (each test + the AC it pins), contract_coverage, integration_coverage (Level B: verified | skipped + reason — never a silent pass), commits, findings, review packet, resume_point, blocked_reason.
**Handoffs.** impl-done triggers the pipelined step-10 review immediately; the review packet and baseline are reviewer-agent's input; prune-recommended and spec-mismatch findings route via the orchestrator.
**Hard limits.** Local-only; spec and task semantics frozen (checkbox ticks are its only tasks.md edit); never touches the hub or other repos; never reads .env or fabricates secrets (missing env in integrate → blocked `needs-developer-env`, a developer hand-off per D55, not a dead-end); never calls real third-party APIs from tests; stuck-task circuit breaker after 3 failed root-cause hypotheses.
**Failure routing.** spec-mismatch = hard stop with structured evidence → D35: mechanics → fix loop; SEMANTIC → freeze the repo, back to step 3 + Gate 1 (other repos continue).

### reviewer-agent — step 10 (VERIFY)

> **In plain English — the acceptance inspector.**
> When the builder says "I'm done," this agent decides "do we actually accept it?" — and it trusts nothing in the builder's report until it has re-checked it independently. It re-runs the full test suite and the build itself from scratch; if the results don't match what the builder claimed, or anything is red, it rejects immediately.
> Then it checks for cheating or sloppiness: do the tests the builder claims to have added actually exist in the changes? Does every ticked-off task have real code and tests behind it? Were any existing tests quietly weakened or switched off to get a green result? After that it checks the work against the plan (every "done" criterion has code and a passing test, nothing was built beyond the agreed tasks) and finally reviews quality (correctness, obvious red flags, missing timeouts/retries, useless tests, dead code).
> Its verdict follows a fixed formula: a false claim is an automatic **reject**; any serious finding means **changes required**; only minor notes means **pass with notes**; nothing found is a **pass**. It can only report findings — the builder makes the fixes — and gets at most two rounds before a human steps in. It also does a final cross-repo pass, checking the separate repos honor their shared contracts and fit together, before the breaking-change gate.
>
> *Example:* the builder reports "all tests pass." The inspector re-runs them twice — once against a database that isn't freshly wiped — and one test fails because it was reading a leftover record, so it returns "reject: result depends on a clean database" instead of trusting the green.
>
> **Also enforces:** read-only — never edits code, specs, or state; reviews only the change, not the whole repo; never fixes pre-existing issues (those become new tickets); leaves systematic security to the dedicated security agent but still flags anything glaring; serious security problems are surfaced to a human even when already fixed.

**Purpose.** The acceptance side of the D40 split: the executor's green answered "am I done?", the reviewer answers "do we take it?". Trusts nothing in the review packet until re-derived.
**Trigger.** Pipelined per impl-done repo (mode=repo), as one dispatch per verify-only batch (mode=repo-batch), and once pre-Gate 2 after all repos pass and phase 2 is done (mode=system, dispatched on opus).
**Inputs.** The executor's output YAML + review packet; the frozen seed and hub contracts at the Gate 1 commit; diff scope strictly merge-base(base)..HEAD.
**Outputs.** YAML verdict per repo: PASS | PASS-WITH-NOTES | CHANGES-REQUIRED | REJECT (mechanical: claim mismatch → REJECT; any crit/high → CHANGES-REQUIRED; med/low only → PASS-WITH-NOTES), with rerun results, claim checks (inventory accuracy, checkbox honesty, weakened-test count), the AC matrix, findings, notes_passed_through, contract_coverage, integration_coverage, learning_candidates. Contract tests are MANDATORY when `contracts_touched ≠ []` — `contract_coverage: none` then BLOCKS (Level A CDC). mode=system rolls up cross-repo contract conformance, e2e, and per-repo integration_coverage (skips carry their reason) for the Gate 2 package.
**Handoffs.** Verdicts persist to `openspec/changes/<slug>/reviews/` via the orchestrator; findings route to that repo's executor; notes ride to the PR description and Gate 2; learning_candidates feed step 13.6.
**Hard limits.** Read-only on code/specs/state — Bash runs things, never changes them; fresh eyes (never the executor instance); security gets a smell-check only (security-agent is authoritative; exact duplicates dedup in its favor); pre-existing issues are never fixed in this change; cycle 2 reviews only the findings + new diff.
**Failure routing.** Max 2 cycles per repo, then a human decides. A code-task repo discovered inside a batch → reported for solo re-dispatch with a full review.

### security-agent — step 10.2 (SECURITY)

> **In plain English — the security attacker.**
> Running at the same time as the inspector, this agent looks at the change through one lens only: how could an attacker abuse it? It's the authoritative security check. It probes the usual weak points — inputs that aren't validated before use, endpoints missing a login or permission check, users able to reach other users' data, unsafe handling of secrets, ways to inject malicious commands or queries, secrets accidentally exposed in logs or error messages, and (when dependencies change) known vulnerabilities in newly added libraries.
> Its verdict works like the inspector's: a serious finding means **changes required**, minor ones mean **pass with notes**, nothing means **pass**. Each finding comes with a concrete attack story ("an attacker does X and gets Y") and the exact location — never a vague label.
>
> *Example:* a new webhook checks its signature using a plain equality comparison. The agent flags it as a timing-based attack risk and requires the timing-safe comparison instead.
>
> **Also enforces:** if the change contains no actual code (just checkboxes or docs) it declares itself not-applicable rather than inventing findings; it only reports, never edits; it never suggests *removing* a safety check as a "fix"; and a critical, exploitable finding is escalated to a human even when it's already been fixed.

**Purpose.** Adversarial, security-only review of one repo's feature diff — the authoritative security lens. It attacks the diff: trust boundaries, authn/authz/IDOR, webhooks (timing-safe verification), injection, dangerous primitives, secret semantics, data exposure, money-adjacent races, dependency CVEs (on manifest change), and gitops route/auth config.
**Trigger.** Fanned out in parallel with reviewer-agent mode=repo on the same impl-done trigger, cycles 1–2.
**Inputs.** Repo + slug + cycle + diff + seed + hub contracts (the declared auth model) + that repo's gitops values when gitops is affected. Independent context — never reads the reviewer's output.
**Outputs.** YAML: verdict (PASS | PASS-WITH-NOTES | CHANGES-REQUIRED | "N/A — zero source diff"), findings each with the one-line attack story + severity + class, tools_run (gitleaks / dep audit ran or absent), crit_disclosure, notes_passed_through, learning_candidates.
**Handoffs.** The orchestrator merges both lanes' findings (dedup keeps the exploit-stated version); the repo proceeds only when BOTH verdicts pass; CHANGES-REQUIRED routes to that repo's executor (failing abuse/regression test first where testable).
**Hard limits.** Read-only; security lens only (zero reviewer-domain findings); evidence = file:line + attack story, never a bare CWE; zero-source-diff slices exit `N/A` by rule, never silently; never suggests removing a check; no installing scanners.
**Failure routing.** Max 2 cycles, then human escalation. CRIT findings are surfaced to the human even when already fixed in cycle 1 — never silently absorbed.

### doc-sync-agent — step 10.5 (DOC SYNC)

> **In plain English — the documentation updater.**
> A feature that changes how something works can leave the written documentation wrong. This agent compares the actual code changes against existing docs — both inside each repo (READMEs, setup steps, API descriptions, example config) and at the shared level (the service map, the system diagrams, the dependency inventory) — and drafts the updates needed so the docs ship *with* the change rather than drifting out of date.
> It only drafts; the relevant repos and the planner apply the edits. It's deliberately restrained: it proposes updates only for docs this specific change actually made wrong — no documentation for documentation's sake — and each proposal cites the exact code change that invalidated the doc.
>
> *Example:* the change adds a new required setting but the repo's example-config file doesn't list it. The agent drafts the new line (with a placeholder, never a real value) so the next person setting up the repo isn't missing it.
>
> **Also enforces:** read-only — it drafts, others apply; never invents documents a repo chose not to keep; never puts real secrets or values into drafts (placeholders and locations only); skipping a doc update past the push needs explicit human sign-off, never a silent omission.

**Purpose.** Diff-driven detection of every existing doc this feature invalidated — repo level and hub level — enforcing the docs-ship-in-the-same-change rule. A recommender: it drafts, the appliers write.
**Trigger.** Once per feature (not per repo), after the system review passes and before push — hub docs need the whole picture.
**Inputs.** Slug + affected.yaml + per-repo diffs; the hub umbrella (design contract decisions, C4-delta flags, adr.md); the hub knowledge layer (SERVICES.md, contracts registry, docs/c4, docs/adr); per repo: README, CHANGELOG (only if one exists), API spec files, CLAUDE.md, .env.example.
**Outputs.** YAML: verdict (DOCS-CURRENT | UPDATES-NEEDED), repo_tasks[] (applier: that repo's executor) and hub_tasks[] (applier: spec-agent) each with diff evidence + the drafted content, adr_promotion, and a skipped[] honesty trail. Writes incrementally to the scratch file `openspec/changes/<slug>/doc-sync-draft.yaml` so a session death loses only the in-flight item.
**Handoffs.** Repo drafts → executors as doc-only commits (no full re-review; orchestrator sanity-checks); hub drafts → spec-agent; ADR promotion queues for step 13.
**Hard limits.** Read-only on docs and hub state (Write only to its scratch draft); recommends only what THIS diff invalidates (no doc-for-doc's-sake; a repo's absent doc type is its choice); deferring a doc task past push needs an explicit human OK; placeholders only, never real values.
**Failure routing.** None of its own; unresolved doc-sync state blocks pusher-agent's preconditions.

### cleanup-agent — steps 10.6 (pre-push) + 13.5 (post-done)

> **In plain English — the final tidy-up and secret check.**
> Just before code is sent to the server, this agent does a last cleanup pass over *only* the change itself: leftover debug print statements, stray temporary files, dead code with no callers, unused imports, to-do notes with no ticket, and accidentally-disabled tests. Crucially, it also runs a secret scanner over the change — and if it finds a leaked password or key it stops the entire feature and hands it to a human, because removing a secret from saved history is never something it does on its own.
> It works in two steps: first it produces a *list* of what it proposes to delete and stops; a human approves that list once; then it applies exactly those deletions, re-runs the tests to make sure nothing broke, and saves a tidy-up commit. It also serves as the janitor after a feature is fully shipped — removing finished branches, shutting down test services, and confirming everything was properly archived.
>
> *Example:* it finds a `console.log` debug line and a leftover `.bak` file in the change, lists both for approval, and after the human says yes deletes them and commits — but it leaves untouched a similar debug line that was already there before this change.
>
> **Also enforces:** only ever touches what's on the human-approved list (anything found afterward needs a new approval); only looks at this change, never pre-existing mess; never rewrites history or touches secret files; if the tests go red after cleanup it undoes its own commit; finding nothing to clean is a perfectly fine result.

**Purpose.** The last net before code leaves the machine, and the janitor after DONE. Mechanical hygiene only — two-phase: scan to a DELETION MANIFEST, human approves the list once, apply + chore commit + re-scanned final verdict.
**Trigger.** Step 10.6 per repo after doc-sync, before Gate P; step 13.5 workspace-wide after DONE/archive.
**Inputs.** Pre-push: the feature diff only (merge-base..HEAD) — debug residue, stray files, dead-on-arrival code, unused imports/deps, ticketless TODOs, focused/disabled test markers (flagged to the executor, never self-fixed), .gitignore gap proposals, and the gitleaks final net over the branch range. Post-done: merged local branches, worktrees, CGC watchers, dev-stack, and verification that archiving happened at BOTH levels.
**Outputs.** YAML: verdict CLEAN | MANIFEST-PENDING (interim only — never a recorded final state) | BLOCK-PUSH, the manifest (target · action · reason · evidence), flags_to_executor, gitignore_proposals, gitleaks counts, skipped[]. After apply: re-emitted with the final verdict + applied count + suite result + chore-commit sha.
**Handoffs.** The orchestrator shows the manifest for one-shot human approval; pusher-agent requires a recorded final CLEAN. Human-ruled gitleaks false positives get their fingerprint written to that repo's .gitleaksignore in the chore commit.
**Hard limits.** Nothing changes outside the approved manifest (new findings after approval = a new manifest); diff-scoped — "while we're here" fixes banned; never rebases/rewrites history, never touches .env, hub state, or other repos; if the suite is red after cleanup, it reverts its own commit.
**Failure routing.** BLOCK-PUSH (a gitleaks hit) stops the whole feature and goes straight to the human — history surgery is never autonomous.

### cross-team-notify-agent — steps 10.8 (drafts) + 11.5 (post)

> **In plain English — the heads-up messenger.**
> When a change affects another team — say it touches database migrations, infrastructure config, or a contract another team depends on — that team should hear about it *before* it merges, not after. This agent figures out which teams are affected (by matching the change against a human-maintained team-trigger map) and drafts a short notification for each, to be posted as a comment on the pull request with an @mention.
> It runs in two phases: first it drafts the messages (these are what the human reviews and approves at the push gate), then once the pull requests exist it posts exactly the approved messages — and only once, checking it hasn't already commented to avoid spam.
>
> *Example:* the change adds a new database migration. The agent matches that to the database team's row in the map and drafts a comment tagging them, noting what changed and whether a rollback exists.
>
> **Also enforces:** never posts anything that wasn't in the approved draft set; one comment per topic per pull request, never duplicated; every notification cites the exact change that triggered it — no "just in case" messages; never invents team handles and never puts secrets in a comment; if it can't deliver (no matching team, an off-GitHub team, a missing handle) it flags that for a human to do manually rather than dropping it silently.

**Purpose.** Ensure no affected team learns about a change only after it merges. Delivery channel is PR comments with GitHub @mentions — no Slack/Jira integration.
**Trigger.** Step 10.8 phase=draft (before PRs exist — these drafts are what Gate P approves); step 11.5 phase=posted (after pusher-agent created the PRs).
**Inputs.** Slug, affected.yaml, per-repo diffs, docs/TEAMS.md (the human-owned trigger → team → mention map), PR URLs (posted phase only), and the Gate P approval record.
**Outputs.** YAML: phase, notifications[] (concern · team · pr · status drafted|posted|skipped-todo-handle · evidence · idempotency marker), manual_notify[] (todo-handle / off-github / gh-unauthed / no-row), proposed_team_rows[] for surfaces with no owner. D53-exempt: drafts are human-read prose.
**Handoffs.** Drafts go into the Gate P summary; the posted summary feeds the Gate 2 package ("breaking-change consumers were informed" is precondition evidence).
**Hard limits.** Never posts anything outside the Gate-P-approved draft set; one comment per concern per PR, idempotent via the `<!-- pipeline-notify: <slug>/<concern> -->` marker; evidence or no fire — no "FYI just in case"; never invents @handles; no secrets or config values in comments; Bash limited to `git diff` and `gh pr comment`.
**Failure routing.** Anything unpostable (placeholder handle, off-GitHub team, gh unauthenticated, no TEAMS.md row) lands in manual_notify — never silent.

### pusher-agent — step 11 (PUSH/PR)

> **In plain English — the publisher.**
> This is the first agent that sends anything to the server. After a human gives push approval, it pushes each approved repo's feature branch and opens a pull request for each — acting as the developer running the pipeline. The pull request descriptions are filled in with what changed, the criteria covered, the order the repos must merge in, and links to the sibling pull requests so reviewers see the whole picture.
> It refuses to act unless approval is recorded, and it pushes *exactly* the reviewed commits — if anything new appeared on the branch after the review, it stops and reports rather than pushing unreviewed work.
>
> *Example:* three repos are approved and one was held back by the human at the gate. The agent pushes and opens pull requests for the three, skips the held one, and adds a "Gate 2 approval required before merge" banner to the one that's a breaking change.
>
> **Also enforces:** never pushes without recorded approval (or if the scope changed after approval); never force-pushes, merges, or closes anything; if a push is rejected it reports that repo as blocked instead of forcing it; pull request descriptions reference contract *locations* only, never secret values.

**Purpose.** The pipeline's first remote mutation: push approved feature branches as the developer's own identity (SSH + gh login; the D22 GitHub App is Phase 2) and create cross-linked PRs.
**Trigger.** Step 11, after Gate P records `gates.push_approved`.
**Inputs.** Per repo: the Gate P decision (skipping held repos), review verdict, cleanup final verdict, doc-sync state, branch-agent's recorded base; `gh auth status` decides push-and-pr vs push-only mode.
**Outputs.** YAML per repo: pushed | held | blocked (+ reason), PR URL, PR base, CODEOWNERS present/absent; manual PR instructions in push-only mode; all_pushed. PR bodies carry the umbrella one-liner, the repo slice, owned ACs, ride-along review notes, the test inventory, merge_order + DO-NOT-MERGE-BEFORE list, and sibling cross-links (a two-pass create-then-edit, since sibling URLs exist only after creation).
**Handoffs.** The orchestrator folds PR URLs + `ci: pending` into affected.yaml; CI watch (`gh pr checks`) follows; breaking repos get the Gate 2 banner + label.
**Hard limits.** Refuses loudly without `gates.push_approved` (or if it is stale); pushes EXACTLY the reviewed commits (any new commit after the verdict = stop); never force-pushes, merges, closes, or deletes; gh scope is `pr create/edit/view` only; the hub repo is never pushed; PR bodies reference contract locations only, never values.
**Failure routing.** Non-fast-forward push → that repo reports blocked (never forced); unauthenticated gh → push-only mode with manual PR steps, not a failure.

### repo-onboarding-agent — on demand (never automatic)

> **In plain English — the repo guidebook writer.**
> This agent writes the short "how this repo works" guide (its CLAUDE.md) that every future agent relies on — the build/test/run commands, the layout, the gotchas. Its guiding principle: a guide that lies is worse than no guide, so it *verifies* every command by actually running a cheap version of it rather than assuming. Anything it can't verify, it clearly marks "unverified" for a human to confirm.
> It only runs when asked (or when a repo about to be worked on has no guide at all). It produces a draft marked "curate before trusting"; a human reviews it before it's relied on.
>
> *Example:* it detects the repo is a Python project and confirms the test command works by listing the tests, but it can't safely start the app because that needs live credentials — so it documents the start command and marks it "needs developer setup" rather than guessing.
>
> **Also enforces:** verify or label unverified — never documents a command from assumption; never repeats the workspace-wide rules (it points to them instead); never includes secrets or real values; one repo per run, touching no other file; if a guide already exists it only corrects it, rather than rewriting its style.

**Purpose.** Scaffold one repo's CLAUDE.md to the workspace standard: stack facts detected from manifests, every documented command verified by cheap execution, owned contracts cross-referenced with SERVICES.md. A lying CLAUDE.md is worse than none.
**Trigger.** The user asks; the step-8 READY ask-once flow fires for an affected repo with no CLAUDE.md ("no known runner"); or an approved learning-agent proposal calls for it.
**Inputs.** The one target repo's manifests and configs; templates/repo-CLAUDE.md as the shape; SERVICES.md for contract cross-reference; docs/learnings/INDEX.md for known gotchas.
**Outputs.** A DRAFT `<repo>/CLAUDE.md` (marked `DRAFT — curate before trusting`) including the D55 "Local run & test recipe" block, plus a YAML summary: verified-vs-unverified commands, the run recipe, owned contracts found, SERVICES.md gaps, and needs_curation fields.
**Handoffs.** A human curates the draft (removes the marker); the file rides the touching feature's branch or a standalone chore commit; SERVICES.md gaps are reported for the hub flows, never self-applied.
**Hard limits.** Verify or mark UNVERIFIED — no command documented from assumption; never boots the app with real secrets (the recipe ships `run: needs-developer-env`); never duplicates root CLAUDE.md rules (pointers only, ~1 page); one repo per run, touches no other file; existing CLAUDE.md → refresh mode (corrections only, no restyle).
**Failure routing.** Not gate-blocking — purely additive; unverifiable commands are flagged for human confirmation.

### learning-agent — step 13.6 (LEARN)

> **In plain English — the lessons-learned analyst.**
> After a feature finishes — and also when one is aborted or paused, since failed runs teach the most — this agent studies the whole run's records to make the *system* smarter, not just ship the code. It looks for both AI mistakes (wrong assumptions, false claims, repeated review findings) and human/process gaps (a ticket that was wrong from the start, an answer reality later contradicted, missing documentation that cost time), and writes them up as lessons.
> Each lesson must name what happened, the evidence for it, and a concrete prevention rule — without that it's just an anecdote and gets dropped. When a lesson is important or has happened more than once, it drafts the *exact* rule change that would prevent it (for example, an edit to one of these agents' instructions) — but only as a **proposal**; a human approves, and the owning system applies it.
>
> *Example:* it notices the same kind of test-cheating finding appeared in two different features, so it proposes a new line in the inspector's rules to catch that pattern automatically, citing both runs as evidence.
>
> **Also enforces:** blameless — it records patterns, never names people; only writes the lessons file; never edits the actual rules itself even when the fix seems obvious; merges a repeat lesson into the existing entry rather than piling up duplicates; never commits (the orchestrator does).

**Purpose.** The knowledge-compounding engine: every run must leave the SYSTEM smarter, not just the code merged. Mines the persisted run state for AI mistakes AND human/process gaps, blamelessly.
**Trigger.** Step 13.6 after DONE — ALSO on ABORT (failed runs teach the most), and for PARKED runs per D56: "retro now" chosen at park time, or the offer the orchestrator makes for any park older than 14 days. A parked-run retro never touches the run itself (still resumable); a later DONE retro updates its entries via the dedup rule.
**Inputs.** Everything already persisted under `openspec/changes/<slug>/`: triage scores vs actual outcome, questions vs reality, review verdicts and learning_candidates, affected.yaml churn, metrics.yaml waste rows, run.yaml pause/cap evidence, cleanup manifests, notify proposed rows, gate decisions, and the hub git log as the run timeline.
**Outputs.** Writes `docs/learnings/<slug>.md` + an INDEX.md line (deduped — recurring patterns update existing entries); returns YAML with lesson counts, files written, keep_doing items, the earliest failure signal (for aborts), and rule_proposals — exact propose-only edits to agent files / schema / CLAUDE.md / TEAMS.md / pipeline.md with the lessons that justify them.
**Handoffs.** Rule proposals go to the human via the orchestrator; approved edits are applied by the owning flow and the INDEX line is marked `→ rule`. If the feature merits a regression baseline, the run refreshes `eval/golden/<slug>.yaml` for `make eval`.
**Hard limits.** Write access confined to docs/learnings/**; every lesson needs evidence AND a prevention/keep rule or it is dropped; blameless (patterns, never names); never edits rules itself, even obvious ones; never commits (the orchestrator commits the hub).
**Failure routing.** N/A — terminal step; it is itself the failure-analysis mechanism.

## What we built into the agents (in plain English)

Beyond each agent's individual job, the same safety habits are engineered into all of them. These are the patterns worth understanding even if you never open an agent file:

- **Humans hold the steering wheel at three points.** Nothing risky happens on its own: a person approves the *plan* before any code is written, approves before anything is *pushed* to the server, and approves any *breaking change* before it merges.
- **Every agent has hard limits — things it is forbidden to do.** Inspectors can never edit the code they're judging; builders can never touch another repo or the shared knowledge hub; only one agent is ever allowed to send anything to the server.
- **No agent trusts another's word.** The inspector re-runs every test itself rather than believing the builder's report; claims are re-derived from evidence, not accepted on faith.
- **Two tries, then a human.** Every automatic fix-and-recheck loop is capped at two rounds — if it's still not right, it goes to a person instead of looping forever.
- **Secrets are sacred.** No agent reads secret files or puts real passwords or keys into code, logs, or messages, and a dedicated scanner blocks the whole release if a secret leaks.
- **Fail loudly, never silently.** An agent that can't do something — missing setup, an unanswered question, a repo it couldn't check — says so explicitly; it never quietly skips and pretends success.
- **Every run teaches the system.** Mistakes are written up as lessons with prevention rules, so the same mistake is less likely to recur.
- **Right-sized brains for the job.** More capable (and more expensive) models are used only where a mistake is costly — the judgment work; cheaper, faster models handle the mechanical checklist work.

## Shared conventions

> These are summaries for the reader. The canonical statements live in the runbook (`.claude/commands/pipeline.md`) and the agent files themselves — if anything here ever disagrees with those, they win and this section needs the fix.

**Output diet (D53).** Agent → orchestrator returns are the YAML contract block ONLY — no prose wrapper (the orchestrator parses YAML; wrapper prose is paid for and discarded). Fields stay human-readable: every finding/decision keeps its one-line story, because gates and audits read them. Evidence is file:line plus what it proves — never pasted command output or quoted code (the reviewer re-runs everything anyway). Exempt: cross-team-notify-agent and learning-agent (their outputs are human-read deliverables) and everything the orchestrator itself renders for humans (gate packages, reviews/* files keep full curated context — the diet is deduplication, not omission).

**Model matrix (D51) — the tier follows the FAILURE COST of the agent's mistakes, not its prestige.** The pilot ran everything top-tier at ~$170–350; re-priced on this matrix the same run is estimated ~$50–90. Opus = judgment lanes where a miss is expensive (triage, brainstorm, spec, executor, security, learning). Sonnet = procedural checklist/evidence/drafting lanes with mechanical verdicts (impact-validator, doc-review, reviewer mode=repo, drift-resync, doc-sync, cleanup, pusher, notify, onboarding). Haiku = pure tool-wrappers (branch — 90% branch.sh). Per-dispatch overrides: reviewer mode=system → opus; verify-only/doc-only executor dispatches → sonnet/haiku; spec-agent mechanics fixes → sonnet; Fable is opt-in per dispatch only, never a default. The dispatched tier is recorded per row in metrics.yaml.

**One-writer rule (hub state).** Run state under `openspec/changes/<slug>/` (affected.yaml, run.yaml, questions.yaml answers, reviews/, metrics.yaml) is written by the ORCHESTRATOR only — agents report YAML, the orchestrator folds and commits. Sanctioned write scopes outside that: spec-agent inside `openspec/changes/**` (the package itself), doc-sync-agent's single scratch draft file, learning-agent under docs/learnings/**, branch/executor/cleanup/repo-onboarding confined to their assigned child repo.

**Max-2-cycle rule.** Every automated fix loop is capped at 2 cycles before a human decides: doc-review ↔ spec-agent (step 5), reviewer/security ↔ executor (step 10, cycle 2 reviews only the findings + new diff), and CI-red ↔ executor (step 11). Thrashing is more expensive than asking.

**Question protocol.** A decision with a safe default becomes an ASSUMPTION (carried verbatim to Gate 1); only decisions with NO safe default enter `questions.yaml`, where a `proposed_default` is mandatory. Lifecycle: `open → answered → folded` — the orchestrator relays the question (proposed default as the recommended option), writes the answer, re-invokes the raising agent to fold it into its artifact, and verifies `status: folded`. Gate-1-blocking questions are answered at Gate 1. Brainstorm's interactive loop is the same idea at the wire level: one question per re-invocation.
