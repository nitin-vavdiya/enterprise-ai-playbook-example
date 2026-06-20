# ADR-0001 — Cross-org spec-driven platform layer (hub + umbrella)

**Status:** Accepted (implemented; pilot-proven on `payment-settled-notification`, 2026-06-10 → 06-11)
**Decisions recorded:** D1–D11, D13, D29, D32 (see `DECISION_LOG.md` §2, §3c, §3j, §3k)

## Context

The estate spans 2 GitHub orgs (Ostrich-AI, OstrichAI-VaultNest) and 27 active, fully independent child repos. A single requirement routinely crosses repo and org boundaries (REST + Celery/AMQP + Redis + gRPC edges, FE↔BE seams, gitops config), but no tool provides cross-repo change coordination: OpenSpec 1.4.1 is per-repo only (its beta workspace/context-store is machine-local visibility, not committed shared state), and no atomic cross-org merge exists on GitHub. Contracts were mostly runtime-only and partly untyped (Celery payloads, Redis keys). An AI-driven pipeline needs a system-level map, a per-feature blast-radius manifest, and durable run state that survives session crashes.

## Decision

Adopt **model C — a hybrid platform layer**: one central hub repo over per-repo OpenSpec engines.

- **One hub repo, `platform-docs`** (D1–D3), hosted in Ostrich-AI but org-neutral by convention (D4). It folds the knowledge layer (SERVICES.md, `contracts/`, `docs/adr/`, c4) and the change layer (`openspec/`) into a single source of truth (D2, D9, D10). The workspace root IS this repo; child repos are nested, gitignored, independent clones (D13).
- **OpenSpec per repo** as the intra-repo spec engine, pinned to `@fission-ai/openspec@1.4.1`, `/opsx:` namespace (D11).
- **The cross-repo glue we build ourselves** (OpenSpec does not provide it):
  - Fully-qualified `org/repo` addressing; the **feature slug is the join key** — the same `openspec/changes/<slug>/` folder name in the hub and in every touched repo (D5).
  - A per-feature **`affected.yaml` manifest** (D6, schema D32.2): repos, roles, `merge_order`, contract refs, evidence/confidence, gates. Derived from SERVICES.md at propose time, human-reviewed, then extended in place.
  - **Committed-file run state**: status/branches/PRs/CI/gate records live in `affected.yaml` and sibling YAMLs, committed in the hub — the run-state spine is crash-safe and orchestrator-independent.
- **Cross-org delivery = expand/contract, sequenced by `merge_order`** (D7) — there is no atomic cross-org merge, so producer merges before consumer, with backward-compatible intermediate states.
- **Human gates on breaking/cross-org changes** (D12 via D29): the pipeline is maximally automated with human adjudication at scope approval (Gate 1), push (Gate P), and breaking-merge (Gate 2). The canonical step sequence is D29; the runbook `.claude/commands/pipeline.md` is its living, canonical form.
- **ADRs are durable and separate from OpenSpec proposals** (D8): proposals are transient and archived; significant proposals spawn ADRs here, append-only, superseded never rewritten.

## Consequences

- A requirement→repos function now exists (SERVICES.md → affected.yaml), making blast radius explicit and reviewable; its completeness is bounded by SERVICES.md plus human review — a consumer missing from both is the known blind spot.
- The slug join key and staged repo seeds mean zero child-repo mutation before Gate 1; the slug is immutable after approval (renames would break N repos).
- Committed-file state bought checkpoint/resume "for free" and later enabled the right-sized orchestrator (ADR-0002).
- Cross-org expand/contract is first-of-kind (no attested prior art found in research, §3b) — sound but externally unvalidated; mitigated by gates and the pilot.
- Cost: the hub must be fed back (SERVICES.md/contracts updates are a DoD item) or the linchpin rots; deferred CDC/contract-test enforcement remains the biggest gap for full autonomy.
- Re-evaluation trigger: if OpenSpec's context-store stabilizes into git-backed committed shared state, revisit whether `affected.yaml` should delegate to it (re-check on upgrades past 1.4.1).
