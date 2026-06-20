# Pipeline Resiliency — Failure Handling, Retries, Recovery

> Companion to `docs/PIPELINE.md`; the canonical contracts live in `.claude/commands/pipeline.md` ("State & resume", "Dispatch mechanics") and the agent files. Evidence throughout comes from the pilot run (`payment-settled-notification`), which survived two agent cap-deaths and a wave of blocked dispatches without corrupting state.

## Design principle: commit first, work second

Run state lives ONLY in committed files under `openspec/changes/<slug>/` — never in the session. The durability contract is an **ordering rule** (runbook "State & resume"): the orchestrator sets `step_status: running` in `run.yaml` and **commits BEFORE doing a step's work** (a crash there re-runs the step cleanly), then sets `step_status: done` + `last_good_commit` and **commits AFTER**. On a usage cap or interruption it sets `paused` + a `paused_reason` and stops.

The same principle recurses into long steps. The executor commits per task and ticks `tasks.md` as it goes; its resume contract picks up at the first unticked task (`resume_point`). Long read-only agents write derived output to disk as they go (doc-sync's `doc-sync-draft.yaml` — a pilot rule bought by a 61-minute total-loss cap-death).

**Worst-case loss = the in-flight step** — and inside the executor, the in-flight *task*, not the repo. Pilot proof, both directions: the notification executor died at 69 tool-uses and its work survived as commits, resumed surgically; the first doc-sync run died at 42 tool-uses having written nothing — total loss, full re-run. The write-as-you-go rule exists because of the second case.

## Failure catalogue

| Failure | Handling | Where it lands |
|---|---|---|
| Session crash / usage cap ("cap-death") | State is already committed; resume from the `run.yaml` cursor in a fresh session (`/pipeline --resume <slug>` or the doorbell). `running` → re-run that step; `done` → next step. | Human restarts; no work re-done beyond the in-flight item |
| Agent returns invalid YAML (contract violation) | Re-invoke ONCE → still invalid → halt that step and report | Human |
| Review finds issues (REJECT / CHANGES-REQUIRED) | Findings → that repo's executor (fix under TDD, regression test first) → re-review on findings + new diff only. Max 2 cycles. | Human after cycle 2 |
| Spec vs reality mismatch (executor or drift finding) | D35 routing: **validation/contract mechanics** → spec-agent fix loop + scoped doc-review pass (no unfreeze — absorbed drift 3× in the pilot); **SEMANTIC** → freeze that repo, back to step 3 + Gate 1 redo. Other repos continue. | Human at the Gate 1 redo |
| Blocked repo at BRANCH (dirty tree, diverged base, wrong-base branch) | Per-repo menu: `retry` (surgical re-run, ready repos untouched) / `skip` (impact-validator re-checks; REFUSED if the repo consumes a breaking change) / `abort` (kill the feature, persist state) | Human picks |
| Missing `.env` at phase-2 integrate | `needs-developer-env` hand-off (D55): the human provisions that repo's local `.env` per its CLAUDE.md recipe (the AI never reads `.env` values); recorded in run state; integrate resumes on confirmation. **Not a dead end.** | Human provisions, run continues |
| CI red after push | Failure routed to that repo's executor as findings → fix → re-check. Max 2 cycles. *(CI watch is minimal in v1 — `gh pr checks`; unexercised, pilot parked pre-push.)* | Human after cycle 2 |
| Gitleaks hit at cleanup (10.6) | **BLOCK-PUSH** — stops the whole feature, human decides (history surgery is never autonomous). A human-ruled false positive gets its fingerprint written to `.gitleaksignore` in the same chore commit so it never re-fires (pilot: one FP ruled, fingerprinted). | Human, always |
| Base branch drift (qa moves daily) | `drift-resync-agent` classifies per repo: **clean** → mechanical rebase (pre-push only, suite re-run, backup ref kept) · **textual conflict** → that repo's executor resolves under TDD · **SEMANTIC** (upstream changed a surface the spec assumes) → spec-mismatch / D35 routing. Mandatory before step 10 review and before Gate P; a sync after review invalidates the verdict (re-review). | Human only via the D35 semantic path |
| Blocked dispatch (harness: background Bash denial, cwd poisoning) | Prevented by rule since the pilot: foreground-only dispatch, orchestrator never `cd`s. Cost 7.5% of pilot tokens before the rules existed. | — (rule-prevented) |

## Retry limits — max 2, then a human

Every loop in the pipeline caps at **2 cycles before escalating to a human**. The full list:

- **Doc review (step 5):** FAIL → spec-agent fix → re-review, max 2 cycles → ask the user.
- **Impact check (step 4):** spec-agent applies recommendations → re-validate ONCE → proceed regardless (downstream checks catch residue).
- **Per-repo review fix loop (step 10):** reviewer + security findings → executor → re-review, max 2 cycles → human. (Security CRITs are surfaced to the human even when already fixed.)
- **CI-red fix loop (step 11):** findings → executor, max 2 fix cycles → human.
- **Invalid agent YAML:** re-invoke once → halt the step and report.
- **Doctor at SETUP:** offer `make bootstrap` → re-run doctor once → still failing → STOP.

The pilot stayed inside every cap: payments used its 2 review cycles plus one orchestrator-sanctioned cycle 3 for the system-review F1 fix; notification used 2; nothing escalated past a documented loop.

## Human intervention points

1. **The 3 gates** — Gate 1 (scope; spec freezes), Gate P (push; first remote mutation), Gate 2 (breaking merge). Never skipped, never auto-approved.
2. **Question prompts** — any agent's question reaches you with a proposed default; your answer lands in `questions.yaml` and is folded by the raising agent.
3. **Manifest approvals** — the cleanup DELETION MANIFEST (10.6 / 13.5) and learning-agent rule promotions (13.6) are approve-the-list-once decisions.
4. **Blocked-repo menu at BRANCH** — retry / skip / abort.
5. **Crit-security disclosures** — CRIT findings surface to you even when already fixed; risk acceptances are recorded as conditions (pilot QR2: a HIGH accepted for dev-pilot only, with a pre-prod ticket as the acceptance condition).
6. **Developer-env hand-off (D55)** — you provision `.env` for phase-2 integration repos.
7. **Manual verification** — FE↔BE seams with no automated e2e come back as `manual_verification` for your click-through; never auto-passed.
8. (Plus, interim: **manual team notifications** while TEAMS.md handles are `@TODO-*`.)

## Recovery walkthrough: "the laptop died mid-step-9"

Scenario: the executor wave is running on `payment-settled-notification`, the laptop loses power. What was on disk: `run.yaml` committed with `current_step: "9", step_status: running` (committed before the wave started, per the ordering rule), `affected.yaml` with two repos already folded to `impl-done` and the rest `branched`, and — inside each child repo — the executors' own per-task commits and `tasks.md` ticks up to the moment of death.

A fresh session recovers like this:

1. You open Claude Code and type `/pipeline --resume payment-settled-notification` — or just "the payment notification run died yesterday, pick it up". The doorbell scans `openspec/changes/*/`, finds the non-terminal run, and confirms: "Found `payment-settled-notification`, stopped at step 9 (running). Resume? y/n".
2. On confirm, the orchestrator reads `run.yaml`: `step_status: running` means the step died mid-flight → **re-run step 9**. Completed steps are never restarted.
3. It reads `affected.yaml` for the per-repo picture: `impl-done` repos skip straight to their step-10 review (pipelining); only the in-flight and not-yet-started repos get executor dispatches.
4. Each re-dispatched executor follows its idempotent re-entry contract: ticked `tasks.md` boxes + existing feature-branch commits = completed work, never redone; verify the suite still passes, then continue from the first unticked task. A half-done task (uncommitted changes) is either finished test-first or reset to its last commit — the executor judges from the diff and says which.
5. The run continues normally; the only loss is whatever the in-flight task hadn't committed.

This is not hypothetical — it is exactly how the pilot's notification executor was recovered after its cap-death (work survived as commits, a "finisher" dispatch completed task 8 of 8), and how the run itself ended: parked pre-push, `run.yaml` reading `current_step: "11", paused/parked, last_good_commit: f2c45f2`. (The run folder has since been archived to `openspec/archive/payment-settled-notification/`; an archived run is terminal to the doorbell — resuming it would mean restoring the folder under `openspec/changes/` first.)

A park is not a learning dead-end either (D56): parking offers an immediate retro, and any park left untouched for more than 14 days gets a retro offer at the next pipeline invocation — so lessons are never trapped in a forgotten park. The retro is learning-only; the parked run stays exactly as resumable as before.

## Honest limits

- **Orchestrator context burn is unmeasured.** The metrics ledger records subagent usage only — the orchestrator cannot observe itself. The user checks `/cost`.
- **Cap-death token usage is unreported** — those ledger rows record `tokens: lost`.
- **No automated watchdog.** Nothing detects a dead session; a human notices and resumes. Resume is exact (the cursor), but the noticing is manual.
- **The durable orchestrator service is deferred**, deliberately: a standalone Agent-SDK worker would bill per token outside the subscription. The cursor + doorbell are the built part; the service blueprint (separate worker process, stub-agent kill-testing, exactly-once resume tests) is retained for when the workload outgrows the subscription — `docs/design/durable-orchestrator.md` §0.
- **Steps 11–13 are unexercised live** (the pilot parked pre-push): CI-watch beyond `gh pr checks` and merge automation have no run evidence yet.
