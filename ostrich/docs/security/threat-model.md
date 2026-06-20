# Threat Model — AI Dev Pipeline (agent tooling)

> Status: **DRAFT v1** · 2026-06-12 · Author: pipeline security review
> Scope: the autonomous multi-agent pipeline (`/pipeline`, 16 agents, OpenSpec
> hub + 27 child repos across 2 orgs). NOT the application code those agents
> write — that has its own per-feature review (reviewer-agent + security-agent).
> Method: STRIDE-lite, enumerating what a **confused, prompt-injected, or
> buggy agent** could do, and which control stops it.

## 1. Control layers (the spine of every mitigation)

Mitigations are only credible if they sit at a layer an adversary can't talk
their way past. Three layers, in descending trust:

| Layer | Mechanism | Holds vs. a compromised/injected agent? |
|---|---|---|
| **L1 deterministic** | `guard.sh` hook (`exit 2`), `settings.json` `deny`/`ask`, per-agent `tools:` allowlists | **Yes** — enforced by the harness, not the model. `guard.sh exit 2` fires *before* the allowlist is consulted, so it can't be eroded by "always allow" clicks. |
| **L2 human gate** | Gate 1 (scope), Gate P (push), Gate 2 (breaking merge), manifest approvals, rule-promotion approvals | **Yes, conditionally** — only as strong as the human actually reading what's shown. |
| **L3 prompt rule** | "READ-ONLY", "never push", "specs frozen", D35 routing, the orchestrator runbook | **No** — advisory to a model; assume bypassable under injection or model error. |

**Design rule:** anything that *matters for security* must be caught at L1 or
L2. L3 is for quality/consistency, not containment. Findings below that rest
on L3 alone are flagged as **residual risk**.

## 2. Trust boundaries & untrusted inputs

Data crossing into an agent's context that an attacker could influence:

- **T-IN-1 Ticket text** (triage → brainstorm → spec). Attacker who can file/edit
  a ticket controls the seed of the whole run.
- **T-IN-2 Repo file contents** (executor, reviewer, security, doc-* agents read
  source). A malicious file in a child repo (or a compromised dependency's
  vendored source) is attacker-controlled text entering an agent that holds Bash.
- **T-IN-3 MCP / web / tool results** (any agent with WebFetch/MCP). External
  content returned mid-run.
- **T-IN-4 Prior run-state files** (`affected.yaml`, `questions.yaml`, reviews/*).
  Written by agents, read by the orchestrator to decide flow — a tampered state
  file steers control flow (see T-TAMPER).

Everything in T-IN-* is **hostile until validated at the boundary**. The
boundary here is: agents have no authority of their own — they propose; L1/L2
dispose.

## 3. Threats (STRIDE-lite)

Severity = likelihood × blast radius for *this* pipeline. Each row names the
enforcing layer or marks residual risk.

### Spoofing / Elevation

| ID | Threat | Control | Layer | Residual |
|---|---|---|---|---|
| S1 | Injected ticket/file makes an agent run arbitrary shell (`python3 -c`, `curl\|sh`) | `guard.sh` blocks secret access + cred leak + history rewrite regardless of command; but **arbitrary compute itself is allowed** (test runners need it) | L1 partial | **HIGH residual** — a steered executor can still run attacker code that doesn't touch a guarded effect (e.g. mine, beacon, mutate the working tree). Real fix = sandbox (durable orchestrator, §5). |
| S2 | Agent reads `.env` / keys / `gh auth token` to exfiltrate creds | `guard.sh` F2 (+C2 fix 2026-06-12): secret-path read blocked across cat/sed/awk/python/xxd/base64/grep/cut/tr/… AND shell wrappers (`source .env`, `env $(cat .env)`) AND copy-class exfil (`cp`/`mv`/`rsync`/`scp`/`tee` of a secret path); `gh auth token` blocked; `settings.json` `Read(**/.env)` deny | **L1** | Low — command-line only; an agent could still read a secret a *legit* test writes to a non-guarded path. NB this also blocks `source .env`-style app starts → D55 recipes must use a dotenv loader / `--env-file`. |
| S3 | Agent pushes to a protected branch / force-pushes | `guard.sh` blocks commit/push to main/master/development/qa/stage in child repos (C1 fix 2026-06-12: target repo resolved from `cd` chains / `git -C` — space-safe, subcommand-aware, FAIL-CLOSED on unresolvable target; shell-wrapped `bash -c "git commit…"` escalates to ask); `settings.json` denies `--force`; Gate P gates all push | L1 + L2 | Low |

### Tampering

| ID | Threat | Control | Layer | Residual |
|---|---|---|---|---|
| T1 | Agent flips a gate bit in `affected.yaml` (`push_approved: true`) to self-authorize | Orchestrator is the only writer of state by convention; push still passes `guard.sh` + Gate P prompt | **L3 + L1** | **MED residual** — the bit is L3 (prompt convention); the *push* is L1/L2 so self-authorizing the bit doesn't actually push unattended. Hardening = append-only/attributable gate log (§5, F7). |
| T2 | Agent weakens a test / fakes a verdict to pass review | reviewer-agent independently re-runs suite + weakened-test detector; security-agent parallel lane; baseline fingerprint | L1 (re-run) + L3 | Low — re-run is deterministic; gaming a re-run is hard. |
| T3 | Agent edits specs after Gate 1 freeze | "specs frozen" is L3; doc-review re-scopes on any seed change | L3 | MED residual — convention only; relies on the re-review catching drift. |
| T4 | Injected content rewrites git history to hide a change | `guard.sh` blocks filter-branch/filter-repo/bfg; `--force` denied | **L1** | Low |

### Information disclosure

| ID | Threat | Control | Layer | Residual |
|---|---|---|---|---|
| I1 | Secret pasted into a spec, log, or commit | no-secrets-in-specs rule (L3); `guard.sh` runs gitleaks on staged diff (commit-time); cleanup-agent gitleaks final net | L1 (gitleaks) + L3 | Low — gitleaks now **fails loud** (asks if absent, never silent-passes). |
| I2 | Secret exfiltrated to an external service via WebFetch/MCP/curl | egress is **not** restricted; only secret *reads* are blocked, not arbitrary outbound | **none** | **MED residual** — if an agent obtains a secret by a non-guarded path it can POST it out. Fix = egress allowlist in sandbox (§5). |
| I3 | PII/secret in agent→orchestrator traffic or learnings | D53 diet (evidence = file:line, never pasted content); learnings reference locations | L3 | Low |

### Denial of service / Repudiation

| ID | Threat | Control | Layer | Residual |
|---|---|---|---|---|
| D1 | Runaway agent loop / cost blowout | human-in-loop gates bound autonomy; D50 metrics ledger surfaces cost; max-2-cycle review caps | L2 + L3 | MED — no hard token/$ ceiling yet; durable orchestrator should enforce one. |
| R1 | No attributable record of who approved a gate / what was shown | gate decisions live in `affected.yaml` (mutable) | none | **LOW-MED residual** — F7; append-only signed gate log is a durable-orchestrator design input. |

### Supply chain (cross-cutting)

| ID | Threat | Control | Layer | Residual |
|---|---|---|---|---|
| SC1 | `npm install` / `go get` / `docker run` (blanket-allowed) pulls a malicious dependency or image mid-run | none at L1; reviewer flags new deps; CVE check is L3 guidance | L3 | **MED residual** — accepted for dev pilot. Prod fix = pinned lockfiles + private registry + image digest pinning in the orchestrator's build env. |

## 4. Posture summary

**Strong (L1/L2 enforced):** credential/secret read containment (S2), protected-branch
& force-push (S3), history rewrite (T4), gate-gated push (S3), staged-secret scan
fail-loud (I1), independent test re-run (T2).

**Residual risks accepted for the dev pilot, owned by the durable-orchestrator work (§5):**
- **S1 (HIGH)** — arbitrary compute by a steered agent; needs a real sandbox.
- **I2 / SC1 (MED)** — no egress restriction, no supply-chain pinning.
- **T1/T3/R1 (MED-LOW)** — state-tamper / spec-freeze / gate-audit rest on L3 convention.
- **D1 (MED)** — no hard cost ceiling.

None of these are *new* exposures vs. a human developer with the same shell —
they are the price of autonomy, and the gates bound the blast radius. The line
we hold today: **an agent cannot read a secret, leak a credential, rewrite
history, or push unattended.** The line we do **not** yet hold: **an agent
running attacker-supplied code in an unsandboxed shell.** That is the headline
input to Phase 2.

## 5. Hardening backlog — DEFERRED, no scheduled owner (D38 right-size, 2026-06-12)

> The items below were originally assigned to the Phase-2 durable-orchestrator
> service. That service was deferred indefinitely the same day (D38 right-size:
> staying on the Claude Code subscription; see docs/design/durable-orchestrator.md
> §0). These therefore have **no scheduled owner** — they are the trigger-bound
> backlog, to be built IF/WHEN untrusted input, unattended scale, or
> off-subscription billing arrives. Until then the residuals in §4 stand as
> accepted for the trusted-input, human-gated dev pilot.

1. **Sandbox agent execution** (closes S1, narrows I2/SC1): per-agent container
   with no ambient creds, egress allowlist, read-only mounts except the repo
   worktree, pinned toolchain.
2. **Append-only, attributable gate log** (closes R1, hardens T1): gate
   decisions as signed events, not mutable YAML.
3. **Hard cost/token ceiling per run** (closes D1).
4. **Supply-chain pinning** in the build env: lockfile enforcement, image digest
   pinning, private registry (closes SC1).
5. **Egress allowlist** for any agent with WebFetch/MCP (closes I2).

## 6. Acceptance log (decisions, not gaps)

- **QR2** — anonymous public-tier `in_app` notification create: HIGH, **accepted
  for DEV PILOT ONLY**; pre-prod remediation ticket is the acceptance condition.
- **SC1 / I2 / S1** — accepted for the dev pilot; tracked here, owned by §5.
- **F1 correction (2026-06-12):** the original F1 finding (settings.local.json
  blanket-allow of `git push`/`commit` bypassing the gates) was found
  **OVERSTATED** — `settings.json` `ask` rules are evaluated BEFORE `allow`, so
  gate-mutations were never actually allowlist-bypassable. The real holes F1
  flagged (dual-use interpreters reading secrets, `gh auth token`) are closed in
  `guard.sh` (the §3 S2 row). "F1/F2" in guard.sh comments refer to those closed
  holes, not the overstated bypass.
- **C1/C2 correction (2026-06-12 PM):** an external review found, and live-verified,
  that the S2/S3 rows above were OVERSTATED at the time of writing: the
  protected-branch block was fail-open for child repos (hook evaluated its own
  cwd; `git -C` extraction broke on the space in the workspace path) and the
  secret-read block missed `grep`/`cut`/copy-class commands (`cp .env /tmp/x`
  passed). Both are FIXED in guard.sh the same day; a regression suite now pins
  the behavior (`tools/test-guard.sh`, `make guard-test`, 36 cases). Lesson
  recorded: guard claims must be backed by executable tests, not manual spot
  checks.
- Credential rotations (carry-over) — CLOSED 2026-06-13: 2 old GitHub PATs,
  IPQS key, and the Redis password all rotated/revoked.
- **D55 local phase-2 integration** reinforces the secret boundary: the
  developer provisions each repo's `.env` (humans own secret provisioning); the
  AI runs apps that load their own env at runtime but never reads the values
  (S2 stays enforced). Boundary nuance: the app must load env via its own loader
  or `--env-file`; shell wrappers that read .env (`source .env`, `env $(cat
  .env)`) ARE blocked by guard — recipes must avoid them. Residual unchanged —
  a booted app could still log a
  secret (I3) or be steered to exfiltrate one it legitimately holds (S1/I2);
  both remain owned by the §5 sandbox/egress work.

---
*Revision rule: this doc updates in the SAME change as any pipeline control it
describes (guard.sh, settings.json, agent tools:, gate flow). New
architecturally-significant decisions get an ADR that references this model.*
