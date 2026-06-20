# Security — AI Dev Pipeline

> This is the security overview and operating guide. The STRIDE-level detail — threats, per-row controls, residuals — lives in [`threat-model.md`](threat-model.md) (DRAFT v1, 2026-06-12); this document wraps it and defers to it on any specifics. Scope matches the threat model: the **agent tooling** (`/pipeline`, 16 agents, hub + 27 child repos across 2 orgs), not the application code the agents write — that gets a per-feature adversarial review (security-agent, step 10.2).

## 1. Security architecture — three control layers

The threat model's spine: mitigations are only credible at a layer an adversary can't talk their way past.

| Layer | What it is | Concrete instances here | Holds vs. a compromised/injected agent? |
|---|---|---|---|
| **L1 — deterministic** | Enforced by the harness, not the model | `guard.sh` PreToolUse hook (`exit 2`), `settings.json` `deny`/`ask`, per-agent `tools:` allowlists | **Yes.** The hook fires *before* the permission allowlist is consulted, so it cannot be eroded by "always allow" clicks. |
| **L2 — human gate** | A human reads and decides | Gate 1 (scope), Gate P (push — before any remote mutation), Gate 2 (breaking merge), deletion-manifest approvals, rule-promotion approvals | Yes, conditionally — only as strong as the human actually reading what's shown. |
| **L3 — prompt rule** | Instructions to a model | "READ-ONLY", "never push", "specs frozen", D35 routing, the orchestrator runbook | **No.** Advisory; assume bypassable under injection or model error. |

**Design rule (held throughout):** anything that *matters for security* is enforced at L1 or L2. L3 exists for quality and consistency, not containment. Where a control rests on L3 alone, the threat model flags it explicitly as residual risk (e.g. T1 state-tamper, T3 spec-freeze).

A corollary that surprised even the original design: the 363-entry user allowlist (`settings.local.json`) is **ergonomics, not security** — security lives in the hook precisely because hook blocks precede allowlist evaluation.

## 2. Controls inventory

| Control | Layer | What it enforces | Where |
|---|---|---|---|
| Secret-read/copy block | L1 | Reading **or copying** `.env`/keys/credentials blocked for *all* tools — not just `cat` but `python3 -c`, `sed`, `awk`, `xxd`, `base64`, `grep`, `cut`, `tr`, redirections, shell wrappers (`source .env`, `env $(cat .env)`), and copy-class exfil (`cp`/`mv`/`rsync`/`scp`/`tee`/`install`). `.env.example` exempt; existence checks and the app's own dotenv/`--env-file` loading are not treated as reads. (F2 + C2 fix) | `guard.sh` rule 1 |
| Credential-leak block | L1 | `gh auth token` (prints the GitHub credential to stdout) is blocked; `gh auth status` is the sanctioned check. (F1) | `guard.sh` rule 2 |
| History-rewrite block | L1 | `git filter-branch` / `filter-repo` / `bfg` blocked — history surgery is human-only, never autonomous. | `guard.sh` rule 3 |
| Protected-branch commit/push block | L1 | Commit/push to `main`/`master`/`development`/`qa`/`stage` in child repos blocked. The C1 fix resolves the **real target repo** (tokenized `cd` chains, `git -C` with spaces, subcommand-aware) and **fails closed** on an unresolvable target; shell-wrapped mutations (`bash -c "git commit…"`) escalate to a human ask. Hub commits on main are allowed (the hub IS main-line docs). | `guard.sh` rule 4 |
| Staged-secret scan, fail-loud | L1 | gitleaks runs on every staged diff at commit time; a hit blocks the commit. gitleaks **absent → ask**, never a silent pass. (F3) | `guard.sh` rule 5 |
| `settings.json` deny | L1 | `git push --force`/`-f`, `git reset --hard`, `git clean -fd`, `rm -rf`, `Read` of `.env*`/`*.pem`/`*credentials*`, `Edit` of prod gitops manifests. | `.claude/settings.json` |
| `settings.json` ask | L1→L2 | `git commit/push/merge`, `gh pr create/merge`, `openspec apply/archive` always prompt — evaluated before any allow rule (the F1-correction finding: this was never allowlist-bypassable). | `.claude/settings.json` |
| Per-agent tool allowlists | L1 | Each agent's `tools:` frontmatter caps its capability surface — e.g. triage/impact-validator/doc-review/security/reviewer have no Write/Edit; only executor/cleanup can edit code; the harness enforces the list. | `.claude/agents/*.md` |
| Three human gates | L2 | Gate 1 bounds scope before any mutation; Gate P precedes the pipeline's *first remote mutation* (pusher-agent refuses without a recorded `gates.push_approved`); Gate 2 gates breaking merges. | `pipeline.md` steps 6, 10.9, 12 |
| gitleaks final net | L1+L2 | cleanup-agent (step 10.6) re-scans the full feature diff pre-push; any hit = BLOCK-PUSH, the human decides. A human-ruled false positive is fingerprinted into `.gitleaksignore` in the same pass. | `cleanup-agent.md` |
| Guard regression suite | — | `make guard-test` — 36 crafted payloads asserting the hook's exit-code contract. 7 cases need a child repo in a matching branch state (6 protected-branch, 1 feature-branch) and skip visibly when none exists — run from a normal workspace state for full coverage. Any `guard.sh` edit must keep it green and extend it. | `tools/test-guard.sh` |
| Hub pre-commit gitleaks | L1 | Every hub commit's staged changes are scanned (`gitleaks protect --staged`); a hit blocks the commit. Closes the hub-side gap — the step-10.6 net scans child-repo diffs, not hub run-state/doc commits. Installed by bootstrap (`core.hooksPath tools/hooks`); gitleaks absent = loud warn, not a silent skip. | `tools/hooks/pre-commit` |

The regression suite exists for a reason worth stating plainly: an external review (2026-06-12) **live-verified two real fail-opens** in the hook as then written — the protected-branch block evaluated the hook's own cwd (broken by `cd <repo> && git …` and by the space in the workspace path), and the secret-read rule missed `grep`/`cut` and the entire copy class (`cp .env /tmp/x` passed). Both were fixed the same day (C1/C2) and pinned by the suite. The standing lesson, recorded in the threat model §6: *guard claims must be backed by executable tests, not manual spot checks.*

## 3. Trust boundaries & assumptions

The current posture is calibrated for a **trusted-input, human-gated, single-operator dev pilot**. The assumptions, explicitly:

- **Ticket input is trusted** (internal team). The threat model treats ticket text as a formal injection surface (T-IN-1), but no untrusted party can file tickets today.
- **Dependencies are trusted** — `npm install` / `uv sync` / `docker run` are blanket-allowed with no lockfile/digest pinning (SC1, MED residual, accepted).
- **Single-operator machine** — the developer's workstation holds the repos, keys, and dev stack; there is no multi-tenant concern and no always-on host.
- **Agents run an unsandboxed shell** — guard blocks dangerous *effects* (secret access, cred leak, history rewrite, protected-branch writes), but arbitrary compute is allowed because test runners need it. This is **S1, the HIGH residual**, accepted for the pilot; the real fix is the deferred sandbox (threat model §5).
- **The `.env` boundary is developer-provisioned (D55)** — humans own secret provisioning; the AI runs apps that load their own env at runtime but can never read the values (rule 1 above enforces this, which is why run recipes must use a dotenv loader or `--env-file`, never `source .env`).
- **Agents have no authority of their own** — they propose; the orchestrator (state) and L1/L2 (effects) dispose. Everything crossing into an agent's context (T-IN-1..4) is treated as hostile until validated at that boundary.

## 4. Accepted risks (decisions, not gaps)

The authoritative register is threat-model §4 (posture summary) and §6 (acceptance log). Summarized, not re-litigated:

- **S1 (HIGH)** — a steered agent running attacker-supplied code in the unsandboxed shell. Accepted for the pilot; headline input to any Phase-2 hardening.
- **I2 / SC1 (MED)** — no egress restriction; no supply-chain pinning.
- **T1 / T3 / R1 (MED–LOW)** — state-tamper, spec-freeze, and gate-audit rest on L3 convention (the *push* itself still passes L1+L2, so a self-flipped gate bit doesn't push anything unattended).
- **D1 (MED)** — no hard cost/token ceiling; bounded by attended gates, the max-2-cycle review caps, and the D50 metrics ledger surfacing cost.
- **QR2** — anonymous public-tier `in_app` notification create (pilot feature finding): HIGH, accepted **for the dev pilot only**, with a pre-prod remediation ticket as the acceptance condition.
- **C1/C2 — found and fixed (2026-06-12):** the S2/S3 control claims were overstated at the time the threat model was first written (fail-open protected-branch check; secret-read gaps). Both closed same-day; the regression suite now pins them. Recorded as a correction, kept honest.
- **F1 correction:** the original "allowlist bypasses gates" finding was itself overstated (`ask` rules evaluate before `allow`); the real holes it surfaced (interpreter secret reads, `gh auth token`) are closed in guard.sh.
- **Credential rotations (carry-over) — CLOSED 2026-06-13:** the 2 old GitHub PATs, the IPQS key, and the Redis password (the IMPL_REPORT exposure) were all rotated/revoked. No standing credential exposure remains from that set.

The threat model's one-line framing stands: none of these are *new* exposures versus a human developer with the same shell — they are the price of autonomy, and the gates bound the blast radius.

## 5. Security limitations (what is NOT in place)

All five §5 hardening items are **deferred with no scheduled owner** (the durable-orchestrator service that owned them was itself deferred — D38 right-size; see `docs/OUT_OF_SCOPE.md` item 3). Practically, that means:

- **No sandbox** — an injected agent can run arbitrary compute (mine, beacon, mutate the working tree) so long as it avoids guarded effects. The line held today: *an agent cannot read a secret, leak a credential, rewrite history, or push unattended.* The line not held: *an agent running attacker-supplied code in an unsandboxed shell.*
- **No egress restriction** — if an agent obtains a secret by a non-guarded path (e.g. a value a legitimate test writes to an unguarded file, or one a booted app logs), nothing stops an outbound POST.
- **No hard cost ceiling** — a runaway loop is bounded by human attendance and cycle caps, not by an enforced budget (moot under flat-rate billing, real the day API billing arrives).
- **Mutable gate records** — gate decisions live in `affected.yaml` (ordinary YAML in git); there is no append-only signed gate log, so approval provenance is convention plus git history, not cryptography.
- **No supply-chain pinning** — a malicious dependency or image pulled mid-run is caught, if at all, by the reviewer flagging new deps (L3).

The revival trigger for all five is the same: untrusted input, unattended scale, or off-subscription billing. Until one arrives, these residuals stand as accepted for the trusted-input, human-gated pilot.

## 6. Operational security rules for contributors

- **Never put secrets in specs, commits, logs, or learnings.** Reference contract/secret *locations*, never values. The D53 output diet reinforces this structurally (evidence is `file:line`, never pasted content).
- **Provision `.env` yourself; don't ask the AI to.** And don't work around the guard: run recipes must use the app's own dotenv loader or `--env-file` — `source .env`-style wrappers are blocked by design.
- **Any edit to `guard.sh` ships with regression coverage** — keep `make guard-test` green and add cases for the new behavior, in the same change. Update `threat-model.md` in the same change as any control it describes (its standing revision rule).
- **History surgery and PAT/credential handling are human-only operations.** The hook enforces the former; treat the latter the same way.
- **The hub now has a personal remote** (first pushed 2026-06-12, after a clean gitleaks full-history scan). The underlying caution stands: `IMPL_REPORT.md` and the repos-inventory CSV were archived (deleted) on 2026-06-12 (commit 3596b03) but **remain in the hub's git history**. Before widening visibility (an org remote, additional collaborators), re-review that history for internal inventory/report content you don't want published — and flag the decision explicitly. (The credentials that history exposed were rotated/revoked 2026-06-13 — see §4.)
- **A gitleaks hit at a gate is a human decision** — rule it, and if it's a false positive, fingerprint it into `.gitleaksignore` in the same cleanup pass so it never re-fires.
