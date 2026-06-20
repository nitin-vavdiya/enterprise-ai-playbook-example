# Design — Durable Orchestrator (Phase 2, D38) · v1

> Status: **RIGHT-SIZED 2026-06-12 — see §0.** The standalone-service design
> below (§2–§9) is retained as the BLUEPRINT for when we outgrow the
> subscription; it is NOT the near-term build.
> Elaborates: DECISION_LOG.md §3q (D38). Spec it implements: `.claude/commands/pipeline.md`.

## 0. RIGHT-SIZE UPDATE (2026-06-12) — read this first

A standalone service that drives agents via the **Claude Agent SDK / API** bills
**per token, separately from the Claude Code subscription**. The pilot ran inside
Claude Code (subscription) at ~zero marginal cost; moving to the API would convert
a free workload into a metered one — a cost the team plan may not cover. So we
**right-sized**:

- **Keep Claude Code (the subscription) as the orchestrator** — no standalone API
  service for now. No new bill.
- **Build only two small things**, as a light enhancement to the existing session
  orchestrator: the **run cursor** (`run.yaml`, exact resume) and the
  **doorbell** (natural-language "resume the payment notification thing" →
  find run → confirm → continue). No new infra.
- **Resilience model:** a usage cap / crash / power-cut **pauses** the run; you
  resume from the bookmark (manually or via the doorbell). We *survive* caps, we
  don't pay the API to *avoid* them.
- **DEFERRED until we outgrow the subscription** (not built, blueprint retained):
  the standalone Python service (§2–§9 below), the **entire §5 security
  hardening** (sandbox/egress/supply-chain are YAGNI for trusted internal input;
  cost-ceiling is moot under flat-rate billing; gate-log is solo-operator polish —
  all residuals already accepted-for-pilot in the threat model), and **webhook
  auto-start** (needs the deferred service).
- **Trigger:** stays the developer launching/​resuming via the doorbell. No webhook.

Everything from §2 onward is the *full-service blueprint* — accurate, and the
thing to build IF/WHEN untrusted input or unattended scale or off-subscription
billing actually arrives. Until then, ignore it and build the cursor + doorbell.

---

> (Historical) Original scope of THIS doc: v1 = crash-resilience only; §5 and
> webhook named but deferred. Superseded by §0 above.

## 1. Problem (in one paragraph)

Today the Claude Code interactive session *is* the orchestrator — it walks the
`pipeline.md` runbook, dispatches the 16 agents, pauses at the 3 human gates,
and saves progress to committed files. Because the manager lives inside the
chat session, anything that kills the session (usage cap, closed terminal,
crash) kills the manager mid-run. The pilot lost 2 agents this way. Work
already committed survives, but a human must manually restart and resume.

## 2. What we're building (v1)

A small standalone **Python program** in `tools/orchestrator/` that performs the
same runbook walk-through as its own process — independent of any chat session —
and **resumes itself from the last completed step after any crash.** Nothing
else about the pipeline changes: same 16 agents, same 3 human gates, same
committed-file run-state.

**Decided in brainstorming (2026-06-12), do not relitigate:**
- **Language: Python.** Reuses the existing Python/bash tooling layer (guard.sh,
  doctor, metrics, eval/check.py) and matches backend ops/deploy. Use `pydantic`
  models for the spine + agent I/O contracts to get static-typing benefit.
- **Substrate: a lightweight home-grown durable runner over the committed-file
  spine — NOT Temporal.** The spine is already the checkpoint. Temporal's value
  (durable timers/signals/SLA) maps to the async-gate machinery that is OUT OF
  SCOPE, so it would be infrastructure paying for a declined feature. The
  stateless/replaceable property (D38) is preserved; Temporal can wrap the same
  spine later if heavy concurrency or async gates ever arrive.
- **Run location (v1): a detached background process on the developer's machine
  (Home A).** Zero new infra; the machine already has the repos, API key, and
  dev-stack. Accepted limit: a power cut to that machine pauses the run — recovery
  is one `resume`, no committed work lost. Move to an always-on host (Home B)
  together with the webhook in a later phase. This is a cheap, reversible call.

## 3. Architecture — doorbell + worker

Two separated pieces, on purpose:

```
  Human (plain English)                 deterministic, crash-proof
        │                                        │
        ▼                                        ▼
  ┌───────────────┐   resolves + confirms   ┌──────────────────────┐
  │  DOORBELL     │ ───────────────────────▶│  WORKER              │
  │ (chat / LLM)  │   "resume <slug> @ step"│  tools/orchestrator/ │
  │ which run?    │                         │  reads spine → runs  │
  │ what action?  │                         │  step → commits →    │
  └───────────────┘                         │  repeats; resumes    │
                                            │  from spine on start │
                                            └──────────┬───────────┘
                                                       │ dispatch (swappable)
                                                       ▼
                                          ┌──────────────────────────┐
                                          │ AGENT DISPATCHER          │
                                          │  real: Claude Agent SDK   │
                                          │  test: stub (canned out)  │
                                          └──────────────────────────┘
```

### 3a. Worker (the durable engine)
A loop: **read the spine → decide the next step → dispatch the step's agent →
fold the result into the spine → commit → repeat.** The commit *is* the
checkpoint. On startup it reads the spine and continues from the next unfinished
step; it never re-runs completed steps. Step sequencing comes straight from
`pipeline.md` (the runbook is the worker's spec).

**Crucial structural fix:** the worker is a **separate process from the agent
sessions it spawns.** When an agent hits a usage limit or crashes, it no longer
takes the manager down — the worker catches the error, records it, and
retries/resumes. This is the direct fix for the pilot's #1 failure.

### 3b. Doorbell (natural-language intake)
A thin LLM layer (v1 = the Claude Code chat you already use) whose ONLY job is to
**resolve a fuzzy instruction into a precise, confirmed action** and press the
button. It scans `openspec/changes/*/` for runs with non-terminal status,
fuzzy-matches the user's words to a slug, and echoes back a concrete plan for
one-word confirmation:

> "Found `payment-settled-notification` — last completed step 9, parked
> pre-push. Resume from there? (y/n)"

**Hard rule:** the doorbell decides *which run* and *what action* only. It never
runs pipeline steps itself, and never triggers without confirmation. This keeps
the crash-proof property (the worker, not the LLM, is the manager) and keeps a
fuzzy sentence from silently launching real work. The 3 human gates still apply
to a resumed run.

### 3c. Agent dispatcher (swappable — load-bearing for testing)
The step→agent call goes through one interface with two implementations: the
**real** one (Claude Agent SDK, reusing the existing `.claude/agents/*.md`
definitions) and a **stub** one (returns canned outputs, writes to the spine).
Swapping the stub in is what makes durability testable for free (see §6).

## 4. Run-state & the resume cursor

All state stays in committed files (D38): `affected.yaml` (per-step status,
branches, prs, ci), `questions.yaml`, `triage.yaml`, review verdicts, plus the
per-repo git commits themselves. **One small addition:** a top-level run cursor
(in `affected.yaml` or a sibling `run.yaml`) so resume is deterministic rather
than inferred:

```yaml
run:
  current_step: 10          # step index per pipeline.md
  step_status: running | done | paused
  paused_reason: null | quota | gate | error | parked  # parked = human-park (runbook-set, not worker-set)
  last_good_commit: <sha>   # the checkpoint to resume from
```

**Two levels of bookmark:**
- **Step-level** — the worker tracks which steps are done (the cursor + spine).
- **Task-level** — inside a long step (executor), the agent commits per task and
  ticks `tasks.md`; resume picks up at the first unticked task (`resume_point`,
  already in the executor contract). Worst-case loss = the one in-flight task.

## 5. Failure handling (the cases that motivated this)

| Failure | Behavior |
|---|---|
| Agent hits usage limit | Worker catches it, sets `step_status: paused, paused_reason: quota`, exits cleanly (or backs off + retries). Resume continues. Worker is NOT killed (separate process). |
| Closed chat / terminal | Irrelevant — worker is a detached process, not tied to the launcher. |
| Hard crash / power cut (Home A) | Files survive on disk + git. After reboot, `resume` continues from `last_good_commit`. No completed work lost. |
| Step half-done at crash | On resume the worker re-runs that one step; the **exactly-once** rule (§6) prevents duplicate side effects (no double branch/commit/PR-comment). |
| Bad agent output | Existing runbook rule: re-invoke once → else halt that step, record, surface. Unchanged. |

## 6. Testing strategy (first-class — validate durability without the expensive parts)

Durability is a property of **worker + spine**, independent of what agents say —
so we test the scary part cheaply by swapping in **stub agents** (§3c).

**Level 1 — "kill it everywhere" (automated, free, the main event).**
With stub agents the engine runs in seconds. Tests:
- Hard-kill (SIGKILL — simulates power loss, no graceful shutdown) at **every
  step boundary** and **mid-step** → restart → assert resume continues at the
  correct next step, completed steps are not re-run, spine stays consistent.
- **Exactly-once / idempotent resume (the highest-value test):** kill *after* a
  step did its work but *before* it recorded "done" → resume → assert the work
  is detected as already done and NOT repeated (no duplicate branch, commit, or
  PR comment). This is where durable systems actually break.
- **Usage-limit simulation:** stub agent raises the rate-limit error → assert
  `paused_reason: quota`, clean exit, and resume continues.
- **Process isolation:** launch detached, close the launcher → assert the worker
  is still alive.

**Level 2 — replay the pilot as a fixture (no cost).** Use the real
`payment-settled-notification` run already in git: reconstruct its spine at
intermediate states from git history, point the worker at each, assert it
resumes at the right next step. Reuses the `eval/golden` pattern from D54.

**Level 3 — one tiny real feature end-to-end (the live-wiring proof).** A single
trivial real change run fully through the worker with REAL agents on the dev
machine — proves the Agent SDK wiring, the doorbell, the gates, real commits.
This is folded into the planned **fresh A/B pilot** (see §7); keep the change
deliberately small (one repo, typo-class).

Testing principle (per repo conventions): the worker's state-machine + resume
logic is well-specified → **test-first**. Agent *outputs* are non-deterministic
→ never assert on them; assert on the worker's *handling* of them (stubs).

## 7. Relationship to the planned fresh pilot

The next planned activity is a fresh-session A/B pilot (a real feature, to
validate D51 model tiers + D55 local-integration vs the pilot baseline). **That
pilot doubles as Level-3 validation of this orchestrator** once the v1 engine
exists: run the small real feature through the worker, then deliberately kill +
resume it mid-run to confirm crash-resilience on a live run. Until the engine is
built, the fresh pilot runs on the current session-orchestrator as planned.

## 8. Explicitly deferred (NOT in v1 — named so they aren't forgotten)

- **Security §5 hardening (priority #2)** — sandbox agent execution, egress
  allowlist, hard cost/token ceiling, append-only attributable gate log,
  supply-chain pinning. Own increment; see docs/security/threat-model.md §5.
  (The swappable dispatcher in §3c is the seam the sandbox plugs into later.)
- **Webhook auto-start (priority #3)** — Jira/GH ingress + move to an always-on
  host (Home B). Own increment.
- **Async human gates** — OUT OF SCOPE per user call (routing.yaml owners/SLA/
  escalation). Gates stay human-attended.

## 9. Open items for the build plan
- ~~Exact shape of the run cursor (inline vs sibling).~~ RESOLVED 2026-06-12:
  sibling `run.yaml`, machine-owned; built + live (see pipeline.md "State &
  resume"). `paused_reason` gained a runbook-only `parked` value.
- How the worker is launched detached + a `status`/`list` command for the doorbell.
- Backoff vs clean-exit policy on quota pause.
