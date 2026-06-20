# ADR-0003 — Security enforced at the deterministic layer

**Status:** Accepted (built and regression-pinned 2026-06-12)
**Decisions recorded:** D54 (see `DECISION_LOG.md` §3z; control map in `docs/security/threat-model.md`)

## Context

Agents run with broad shell access across 27 repos, and the human's command allowlist (`settings.local.json`, ~363 entries) grows by "always allow" clicks — it cannot be a security boundary. Prompt-level rules (CLAUDE.md, agent files) are softer still: a steered or confused model can ignore them. The pilot made this concrete: an external review **live-verified two bypasses on 2026-06-12** (C1: the protected-branch block was fail-open for child repos — the hook evaluated its own cwd and `git -C` parsing broke on the space in the workspace path; C2: secret-file reads via `grep`/`cut` and copy-class exfil like `cp .env /tmp/x` passed). Both holes had survived manual spot-checks that "looked fine".

## Decision

Anything security-relevant must hold at a **deterministic** layer; model-followed rules are guidance, not enforcement.

**Three control layers** (threat-model control map):
- **L1 — deterministic:** the `guard.sh` PreToolUse hook, `settings.json` permission rules, and per-agent least-privilege tool allowlists (read-only validators, write-confined writers).
- **L2 — human gates:** Gate 1 scope, Gate P push, Gate 2 breaking-merge. Gate-protected mutations cannot proceed without recorded approval.
- **L3 — prompt rules:** CLAUDE.md and agent-file conventions. Useful, never load-bearing for security.

**The hook is authoritative; the allowlist is ergonomics.** A `guard.sh` `exit 2` fires *before* the permission allowlist is consulted, so it cannot be eroded by approval fatigue. The 363-entry allowlist therefore legitimately stays — it only removes prompting friction for routine commands. Guard enforces dangerous *effects*, not command shapes: secret-path access across all readers/interpreters and copy-class commands, `gh auth token` (credential print), history rewrite, protected-branch commit/push in child repos.

**Fail closed.** When guard cannot resolve the git target (e.g. `git -C /nonexistent`, unparseable quoting, `cd` chains), it blocks or escalates to ask — never silently passes. Missing gitleaks on a commit escalates to ask rather than fail-open.

**Pinned by executable regression, not assertion.** `tools/test-guard.sh` (`make guard-test`, 36 cases) covers the blocked effects, the C1/C2 bypass shapes, and the fail-closed paths. Standing rule: any guard.sh edit must keep the suite green and extend it for new behavior. This is the direct lesson of C1/C2 — guard claims must be backed by tests, since manual spot-checks demonstrably missed live bypasses.

**Accepted residuals (pilot)** are tracked in `docs/security/threat-model.md`: headline S1 (a steered agent runs attacker-supplied code in an unsandboxed shell), plus I2/SC1 (no egress/supply-chain pinning), T1/T3/R1 (state-tamper, spec-freeze, and gate-audit rest partly on L3), D1 (no hard cost ceiling). These are owned by the deferred orchestrator hardening (§5; see ADR-0002).

## Consequences

- "Always allow" clicks can no longer create security holes; only guard.sh edits can, and those are regression-gated.
- Legitimate workflows are mostly untouched (effects-based blocking), with known sharp edges: D55 run recipes must load env via the app's own loader or `--env-file` — `source .env`-style shell wrappers are correctly blocked; secret provisioning stays human-only.
- Guard is command-line scoped: a secret written by a legitimate test to a non-guarded path, or a booted app logging its own env, are outside L1 — covered only by review lanes and the deferred sandbox/egress work.
- Every new dangerous capability added to the pipeline must land with its L1 enforcement and test cases in the same change; an L3-only "rule" for a security property is a finding, not a control.
