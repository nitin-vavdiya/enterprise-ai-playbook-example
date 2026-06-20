# Out of Scope / Deferred — Consolidated Register

> Every explicitly out-of-scope or deferred item, with why it was deferred, the trigger that would revive it, and where the decision is recorded. Nothing here is forgotten — it is parked on purpose. Companion docs: `docs/EXECUTIVE_SUMMARY.md` (what IS built) · `docs/security/SECURITY.md` (security posture).

## Deferred items

### 1. Async human gates (routing.yaml owners / SLA / escalation)
- **What:** gates that page an owner and wait on an SLA instead of an attended session; the D35 routing machinery (its draft table is parked at `docs/design/routing.yaml` — owners are placeholders, nothing reads it today).
- **Why deferred:** explicit user call 2026-06-11 — gates stay interactive until further notice. This decision also removed Temporal's main value proposition (durable timers/signals exist to serve async gates).
- **Trigger:** the user reversing the call; multi-operator or unattended runs.
- **Recorded:** DECISION_LOG.md banner ("OUT OF SCOPE (user call 2026-06-11)") · docs/design/durable-orchestrator.md §8.

### 2. Standalone durable-orchestrator service (+ webhook auto-start, always-on host)
- **What:** a standalone Python doorbell+worker service driving agents via the Claude Agent SDK/API, with webhook intake (Jira/GH) and an always-on host (Home B).
- **Why deferred:** D38 right-size (2026-06-12), cost-driven — an API-driven service bills per token, separately from the Claude Code subscription that ran the pilot at ~zero marginal cost. The right-sized substitute (run.yaml cursor + NL doorbell) was built instead; a cap/crash pauses the run and resume is exact.
- **Trigger:** outgrowing the subscription — untrusted input, unattended scale, or off-subscription billing arriving.
- **Recorded:** docs/design/durable-orchestrator.md §0 (blueprint retained in §2–§9) · DECISION_LOG.md D38/§3q · build plan in docs/design/durable-orchestrator-v1-plan.md.

### 3. Threat-model §5 security hardening (5 items)
- **What:** sandboxed agent execution (closes S1), egress allowlist (I2), hard per-run cost/token ceiling (D1), append-only signed gate log (R1/T1), supply-chain pinning (SC1).
- **Why deferred:** originally owned by the Phase-2 orchestrator service, which was itself deferred the same day — so these are now **trigger-bound with no scheduled owner**. Rationale per item: sandbox/egress/supply-chain are YAGNI for trusted internal input; a cost ceiling is moot under flat-rate billing; the gate log is solo-operator polish.
- **Trigger:** untrusted input, unattended scale, or off-subscription billing (same trigger as item 2 — the sandbox plugs into the deferred service's dispatcher seam).
- **Recorded:** docs/security/threat-model.md §5 · durable-orchestrator.md §8 · DECISION_LOG.md D38 right-size note.

### 4. D21 — dev-secret vault (`make env` source)
- **What:** materializing per-repo `.env` from a documented non-prod secret source (vault/Doppler/1Password — source never chosen).
- **Why deferred:** the source decision is open; the interim is **D55 developer hand-off** — the human provisions each repo's `.env` once, the AI runs apps that load their own env and never reads the values (guard-enforced).
- **Trigger:** needing automated env provisioning (more repos, more operators, or CI needing env).
- **Recorded:** DECISION_LOG.md D21 + PARKED list · pipeline.md step 8 LOCAL-ENV READINESS · threat-model.md §6 (D55 note).

### 5. D22 — GitHub App agent/CI identity
- **What:** a least-privilege GitHub App on both orgs minting short-lived installation tokens for agent pushes/PRs.
- **Why deferred:** App creation is an admin task; the v1 identity decision (2026-06-11) is the **developer's own SSH key + gh login** — pusher-agent acts as the developer.
- **Trigger:** Phase-2 / automation needing its own auditable identity.
- **Recorded:** DECISION_LOG.md D22 · pusher-agent.md preamble.

### 6. CI on the hub
- **What:** wiring `make eval`, `make guard-test`, and the affected-schema validation into a CI pipeline on the hub repo.
- **Why deferred:** originally the hub had no GitHub remote; it gained a personal remote on 2026-06-12 (see SECURITY.md §6 for the history caveat), but no CI pipeline has been wired on it yet.
- **Trigger:** wiring a pipeline on the hub remote ("when it gets CI, wire this check into it" — eval/README.md).
- **Recorded:** eval/README.md · DECISION_LOG.md PARKED list ("GitHub remote + push").

### 7. Ticket-system MCP intake
- **What:** fetching tickets by key from Jira/etc. via a configured MCP server at pipeline step 0.
- **Why deferred:** no ticket-system MCP is configured; the pipeline accepts raw request text today and the input contract already allows a ticket key when an MCP exists.
- **Trigger:** configuring the ticket-system MCP (pairs naturally with the deferred webhook intake, item 2).
- **Recorded:** pipeline.md Input section.

### 8. Temporal / off-the-shelf durable-execution engines
- **What:** running the pipeline on Temporal (or similar) instead of the home-grown committed-file spine.
- **Why deferred:** deliberate substrate decision in the D38 design — the spine already IS the checkpoint, and Temporal's distinguishing value (durable timers/signals) maps to the async-gate machinery that is out of scope (item 1). Adopting it would be infrastructure paying for a declined feature.
- **Trigger:** heavy concurrency or async gates arriving; the stateless/replaceable property is preserved so Temporal can wrap the same spine later.
- **Recorded:** docs/design/durable-orchestrator.md §2 ("NOT Temporal") · DECISION_LOG.md D38 v1 design.

### 9. Semantic-drift detection (Analysis B)
- **What:** automated detection that upstream changes semantically invalidated a frozen spec (beyond what drift-resync-agent classifies from git evidence).
- **Why deferred:** known-deferred analysis track; today semantic drift is caught by drift-resync classification, doc-review re-scoping, and the review lanes.
- **Trigger:** undecided — it remains a named analysis item, not scheduled.
- **Recorded:** pipeline.md step 10 note ("Analysis B, still deferred") · DECISION_LOG.md consistency-review note ("CDC = Analysis B (deferred, known)").

### 10. Contract-registry population (Analysis A)
- **What:** code-tracing the estate to populate `contracts/<org>/<repo>/` and resolve SERVICES.md `[todo]` edges into verified provider/consumer facts.
- **Why deferred:** queued work; the pilot showed the cost of this debt concretely (a `knowledge: 2` triage score predicted exactly where manual-notify fallbacks would land).
- **Trigger:** working it down per-feature (doc-sync flips edges to verified as features prove them) or running the queued Analysis-A trace.
- **Recorded:** DECISION_LOG.md PARKED list ("Analysis-A code-tracing queue (SERVICES.md [todo] edges)").

### 11. Production deploys
- **What:** any autonomous change to production GitOps manifests or prod environments.
- **Why deferred:** not deferred so much as **excluded by design** — `settings.json` denies `Edit` on `*-gitops/environments/prod/**`, and the root CLAUDE.md hard-no forbids touching prod gitops without a gate. The pipeline ends at gated merge; ArgoCD owns rollout from there.
- **Trigger:** none planned; prod stays human-gated.
- **Recorded:** .claude/settings.json deny list · root CLAUDE.md hard nos.

### 12. Child-repo application security (as a framework concern)
- **What:** a standing security program for the application code in the 27 child repos.
- **Why deferred:** explicitly out of this framework's scope — the threat model covers the *agent tooling*; application code gets a per-feature adversarial pass from security-agent (step 10.2) on each diff it ships, not a whole-repo audit. Pre-existing vulnerabilities found during a feature are recorded (`class: pre-existing` → ticket/learnings), never fixed in-change.
- **Trigger:** a dedicated application-security initiative, outside this pipeline.
- **Recorded:** docs/security/threat-model.md scope header · security-agent.md preamble.

## Explicitly IN scope (for contrast)

- The full ticket→merge pipeline on **trusted, internal** input: triage, refine, spec, adversarial validation, 3 human gates, parallel TDD implementation, dual-lane + system review, doc sync, cleanup, push/PR, expand/contract merge, learning retro.
- Deterministic (L1) security for the pilot threat model: secret-read/copy blocking, credential-leak blocking, history-rewrite blocking, protected-branch enforcement, staged-secret scanning — all regression-tested.
- Exact pause/resume across crashes and usage caps via the committed-file spine + run.yaml cursor + doorbell.
- Cost measurement and control (D50–D53): metrics ledger, tiered model matrix, verify-only batching, output diet.
- Knowledge compounding: per-run learnings, human-approved rule promotions, golden-baseline evals.
