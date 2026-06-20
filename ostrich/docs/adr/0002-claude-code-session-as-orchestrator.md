# ADR-0002 — Claude Code session as the pipeline orchestrator

**Status:** Accepted (right-sized 2026-06-12; standalone service deferred)
**Decisions recorded:** D38 and its 2026-06-12 right-sizing (see `DECISION_LOG.md` §3q; blueprint in `docs/design/durable-orchestrator.md`)

## Context

The pipeline needs an orchestrator: something that sequences the 0–13.6 steps, dispatches the 16 agents, enforces gates, and survives interruption (the pilot's #1 failure mode was an agent session dying on a usage cap mid-run). Two candidate shapes existed: keep the interactive Claude Code session as the driver, or build a standalone durable service (Claude Agent SDK worker, optionally Temporal, with webhook intake). The deciding constraint surfaced late and was economic: a standalone service drives agents via the **API, billed per-token**, while the interactive session runs on the **flat Claude Code subscription** — the pilot ran at ~zero marginal cost, and a service would convert that free workload into a metered one.

## Decision

**Orchestration is deterministic routing, not LLM judgment.** The flow is defined in the runbook (`.claude/commands/pipeline.md`) and executed by the interactive Claude Code session: it invokes agents, runs tools, asks at gates, and renders summaries. LLM judgment lives only inside the step agents.

**All run state lives in committed files** (affected.yaml status/branches/PRs/CI, questions.yaml, triage.yaml, reviews/*, metrics.yaml, staged seeds). The orchestrator is therefore **stateless and replaceable**: a session death loses nothing committed, and a future service could pick up the same spine mid-run.

**Built (the right-sized increment, 2026-06-12):**
- **`run.yaml` cursor** per run — `current_step / step_status / paused_reason / last_good_commit`, machine-owned, with persist-running-before-work ordering and pause-on-cap semantics.
- **Doorbell** — a natural-language resume protocol ("resume the payment notification thing" → resolve → confirm → continue from the bookmark).
- Resilience model: a usage cap, crash, or power cut **PAUSES** the run; resume from the bookmark. We survive caps rather than pay to avoid them.

**Deferred on cost grounds** (blueprint retained in `docs/design/durable-orchestrator.md` + its 10-task plan):
- The standalone Python durable-runner service (doorbell + worker as a separate process from agent sessions).
- Temporal as substrate (rejected even for the blueprint — its durable-timer value serves async gates, which are out of scope; gates stay interactive per the 2026-06-11 user call).
- Webhook ingress / auto-start (needs the service).
- The threat-model §5 hardening that the service was to own: sandbox (S1), egress allowlist (I2), supply-chain pinning (SC1), hard cost ceiling (D1), append-only gate log (R1) — YAGNI for trusted internal input on flat-rate billing; residuals accepted for the pilot in `docs/security/threat-model.md`.

Trigger to revisit: outgrowing the subscription (volume or async-gate demand), at which point the blueprint is the starting point and the committed-file spine makes migration a swap, not a rewrite.

## Consequences

- Zero new infrastructure and zero marginal token cost for orchestration; the session-bound limits are accepted: no webhook trigger, no offline SLA timers, human present at gates.
- Durability is bookmark-grade, not engine-grade: an interrupted run pauses and waits for a human doorbell instead of self-resuming. The pilot proved committed state + surgical resume is sufficient at current scale.
- The runbook doubles as the future service's spec; any flow change must update it in the same change (standing maintenance rule).
- The §5 security deferrals ride with this decision — see ADR-0003 for what IS enforced now, and threat-model §5 for what the service must own when built.
