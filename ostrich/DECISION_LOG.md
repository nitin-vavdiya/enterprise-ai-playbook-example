# Platform / AI-Dev-Pipeline — Decision Log

> **What this file is.** The chronological working log of the 2026-06-09 → 2026-06-12 build of the spec-driven AI dev pipeline across the Ostrich-AI + OstrichAI-VaultNest estate. Renamed from `PLATFORM_DECISIONS.md` on 2026-06-12 and kept verbatim as the historical record. Decisions are append-only: an entry is never rewritten — later entries supersede earlier ones in place.
>
> **Where CURRENT rulings live.** The major decisions are promoted to `docs/adr/` (start there; the decision index below maps every D-number to its section and status). The runbook `.claude/commands/pipeline.md` is canonical for pipeline flow.
>
> **Note.** Historical sections still self-reference the old filename `PLATFORM_DECISIONS.md` — that is expected; the body is preserved as written, hard-wrapping included.

## Final status snapshot (2026-06-12)

- **Pilot complete, parked pre-push:** `payment-settled-notification` ran end-to-end through Gate P (approved); push withheld by user ("let's not push as this is a pilot"). Push-ready local branches: notification · gitops · payments.
- **Built:** 16 agents (roster closed, D40–D49) · runbook steps 0–13.6 · 3 human gates (Gate 1 scope · Gate P push · Gate 2 breaking-merge) · guard.sh + threat model + eval harness (D54) · run.yaml cursor + natural-language doorbell (D38 right-sized) · cost stack D50–D53.
- **Pending:** push/PR live run (needs `gh auth login`; SSH push verified) · merge automation (steps 11–13) unexercised · D21 secret source undecided · docs/TEAMS.md @TODO handles (P7). (Carry-over credential rotations completed 2026-06-13.)
- **Hub remote:** pushed to a personal remote 2026-06-12 after a clean gitleaks full-history scan — the body/appendix "no remote yet" lines below are historical.
- **Next planned activity:** a fresh pilot from a clean baseline (doubles as the D51 model-matrix A/B and the durable-resume E2E test).
- The full original running banner is preserved verbatim in the appendix at the end of this file.

## Decision index (D1–D57)

Status legend: **active** = current ruling · **superseded** / **partially-superseded** = a later entry changed it · **deferred** = decided but intentionally not built · **undecided** = still open. ADR promotions: D1–D11, D13, D29, D32 → ADR-0001 · D38 → ADR-0002 · D54 → ADR-0003 (see `docs/adr/README.md`).

| D# | Title | Where | Status |
|---|---|---|---|
| D1 | Adoption model = C (hybrid: central hub + per-repo OpenSpec) | §2 Locked decisions | active |
| D2 | One hub repo — docs + specs folded, no dual source of truth | §2 Locked decisions | active |
| D3 | Hub name = `platform-docs` | §2 Locked decisions | active |
| D4 | Hub hosted in Ostrich-AI org, org-neutral by convention | §2 Locked decisions | active |
| D5 | Fully-qualified `org/repo` ids; feature slug = cross-repo join key | §2 Locked decisions | active |
| D6 | `affected.yaml` umbrella manifest (repos · roles · merge_order) | §2 Locked decisions | active (confirmed non-redundant by §3b research) |
| D7 | Cross-org delivery = expand/contract, sequenced | §2 Locked decisions | active |
| D8 | ADRs ≠ OpenSpec proposals (durable vs transient) | §2 Locked decisions | active (lifecycle operationalized in §3m; promotion target refined by D57) |
| D9 | Doc migrations into the hub (c4, mermaid, playbook referenced not copied) | §2 Locked decisions | active |
| D10 | Shared spine: SERVICES.md + contracts/ + docs/adr/ | §2 Locked decisions | active |
| D11 | Pin `openspec@1.4.1` · `/opsx:` namespace · Node LTS 24 | §2 Locked decisions | active |
| D12 | Bounded autonomy: human gates on cross-org breaking changes | §3b Research findings | active |
| D13 | Workspace layout = Option B (root IS platform-docs; nested gitignored clones) | §3c Workspace/local-setup | active |
| D14 | platform-docs = single entry point (content + setup tooling) | §3c Workspace/local-setup | active |
| D15 | Claude session runs at the workspace root | §3c Workspace/local-setup | active |
| D16 | Root CLAUDE.md + `.claude/settings.json` tracked directly at root | §3c Workspace/local-setup | active |
| D17 | `bootstrap.sh` = idempotent single installer | §3c Workspace/local-setup | active |
| D18 | Manifest-driven cloning; skip+warn on no-access | §3c Workspace/local-setup | active |
| D19 | Independent live-branch clones; NO submodules, NO repos.lock | §3c Workspace/local-setup | active |
| D20 | Execution capability: affected-scoped deps + dev-stack compose | §3g Critical-row design | active |
| D21 | Local secrets/env provisioning (`.env.example` + `make env`; source vault/Doppler/1Password) | §3g Critical-row design | undecided (source TBD; local runs unblocked interim via D55) |
| D22 | Agent/CI identity = GitHub App on both orgs | §3g Critical-row design | deferred (interim = developer identity, D44) |
| D23 | setup-doctor: deterministic engine + session hooks + optional fix-agent | §3g Critical-row design | active |
| D24 | Per-repo CLAUDE.md standard + template | §3h Per-repo CLAUDE.md standard | active |
| D25 | DRY stack best-practices live once in `docs/lang/<lang>.md` | §3h Per-repo CLAUDE.md standard | active |
| D26 | CLAUDE.md only — no AGENTS.md | §3h Per-repo CLAUDE.md standard | active |
| D27 | Superpowers = per-repo execution (HOW) layer under OpenSpec (WHAT) | §3i Superpowers + OpenSpec combo | active |
| D28 | Own agents as the orchestration glue (invoke tools deterministically) | §3j Canonical pipeline | active |
| D29 | Canonical pipeline spine (intake → gated merge) | §3j Canonical pipeline | active (step detail superseded by the pipeline.md runbook) |
| D30 | triage-agent (step 0): ticket quality + AI-suitability gate | §3j Canonical pipeline | active |
| D31 | brainstorm-agent (step 2 REFINE) | §3j Canonical pipeline | active |
| D32 | Spec-layer conventions (.1 slug · .2 affected.yaml schema · .3 capability taxonomy · .4 boundary rule · .5 DoR/DoD · .6 contracts registry) | §3k Spec-layer conventions | active |
| D33 | Per-repo `openspec init` = lazy, by branch-agent on first touch | §3k Spec-layer conventions | active |
| D34 | spec-agent (step 3) + doc taxonomy + ADR lifecycle | §3l/§3m spec-agent | active |
| D35 | Questions ledger + routing (questions.yaml, raise/ask/fold) | §3n Open questions handling | partially-superseded (ledger active; async owners/SLA/escalation ruled out of scope 2026-06-11 — gates stay interactive) |
| D36 | doc-review-agent (step 3.3 requirement-fidelity gate) | §3o doc-review-agent | active |
| D37 | branch-agent (step 4) + branch policy as manifest data | §3p branch-agent | active |
| D38 | Orchestrator runtime (two-phase) | §3q Orchestrator runtime | partially-superseded (right-sized 2026-06-12: session orchestrator + run.yaml cursor + doorbell BUILT; standalone service, §5 hardening, webhook DEFERRED — ADR-0002) |
| D39 | impact-validator (step 3.2, read-only adversarial blast-radius check) | §3r impact-validator | active |
| D40 | executor-agent (step 9 IMPL): parallel implement / serial integrate | §3v executor-agent | active |
| D41 | reviewer-agent (step 10 VERIFY): acceptance side of the D40 split | §3x reviewer-agent | active |
| D42 | doc-sync-agent (10.5): diff-driven doc updates, same change | §3w Post-VERIFY roster | active |
| D43 | cleanup-agent (10.6 pre-push + 13.5 post-done) | §3w Post-VERIFY roster | active |
| D44 | pusher-agent + Gate P; push identity = the developer | §3w Post-VERIFY roster | active (interim identity until D22 GitHub App lands) |
| D45 | cross-team-notify-agent: PR comments + docs/TEAMS.md map | §3w Post-VERIFY roster | active (TEAMS.md handles pending = P7) |
| D46 | learning-agent (13.6 retro, also on abort) | §3w Post-VERIFY roster | active |
| D47 | security-agent (10.2 parallel adversarial lane) | §3w Post-VERIFY roster | active |
| D48 | repo-onboarding-agent — ON-DEMAND only, never auto | §3w Post-VERIFY roster | active |
| D49 | drift-resync-agent + doctor behind-by warn | §3w Post-VERIFY roster | active |
| D50 | Run-metrics ledger (per-dispatch metrics.yaml + rollup) | §3y Cost-control stack | active |
| D51 | Per-agent model matrix (opus/sonnet/haiku by failure cost) | §3y Cost-control stack | active |
| D52 | Verify-only batching (one batched executor + one batched review) | §3y Cost-control stack | active |
| D53 | Output diet (YAML-only returns, file:line evidence) | §3y Cost-control stack | active |
| D54 | Governance + security hardening (guard.sh, threat model, eval harness; security enforced at the deterministic layer) | §3z Governance + security | active (ADR-0003) |
| D55 | Developer-assisted local phase-2 integration (run recipe + hand-off) | §3aa Developer-assisted integration | active (interim until D21 resolves) |
| D56 | LEARN on stale parks (>14 days) + retro-now option at park time | D56 entry (before the appendix) | active |
| D57 | Two-track ADR registry: docs/adr/ = platform (human-authored) · docs/adr/product/ = promoted feature ADRs | D57 entry (before the appendix) | active (refines D8) |

## Pilot rules (P1–P8) and section map

P1–P8 = the rule promotions from the pilot retro (`docs/learnings/payment-settled-notification.md`; numbering per `docs/learnings/INDEX.md`). Not to be confused with the setup priorities also labelled P1–P4 inside §3d–§3h (root CLAUDE.md / settings.json / code-graph / per-repo OpenSpec) — a different, earlier namespace.

| P# | Rule | Status |
|---|---|---|
| P1 | Dispatch mechanics: pipeline subagents foreground-only; orchestrator never changes its own cwd | applied (pipeline.md) |
| P2 | READY probes each affected repo's test RUNTIME (e.g. throwaway DB), not just deps | applied (pipeline.md) |
| P3 | Zero-source-diff repo ⇒ security lane N/A by rule; reviewer lane still verifies claims | applied (pipeline.md) |
| P4 | Deps install all extras + respect `packageManager` (corepack) | applied (Makefile) |
| P5 | Human-ruled gitleaks false positive → pinned `.gitleaksignore` fingerprint | applied |
| P6 | Verify code facts on the DEPLOY baseline branch (baseline fingerprint) | applied |
| P7 | Fill docs/TEAMS.md @TODO team handles | pending (human follow-up) |
| P8 | doc-sync writes work products incrementally (write-as-you-go) | applied |

Section map (note: there is no §3a — subsections run §3 then §3b–§3aa):

| Sections | Contents |
|---|---|
| §0–§2 | Goal & approach · repo landscape · locked foundation decisions D1–D11 |
| §3 · §3b | Target hub structure + affected.yaml lifecycle · research findings (D12) |
| §3c–§3d | Workspace layout & bootstrap (D13–D19) · AI-readiness candidates + CGC code-graph |
| §3e–§3f | Root CLAUDE.md design · settings.json + guard.sh design |
| §3g–§3h | Setup gaps + critical row (D20–D23) · per-repo CLAUDE.md standard (D24–D26) |
| §3i–§3j | Superpowers combo (D27) · pipeline spine + early agents (D28–D31) + enrichment backlogs |
| §3k–§3r | Spec layer (D32–D33) · spec-agent (D34) · questions (D35) · doc-review (D36) · branch (D37) · orchestrator (D38) · impact-validator (D39) |
| §3s–§3u | CSV → workspace activation · 5 spike results · pilot run steps 0–5 |
| §3v–§3x | executor (D40) · post-VERIFY agent roster (D42–D49) · reviewer (D41) |
| §3y–§3aa | Cost stack (D50–D53) · security hardening (D54) · developer-assisted integration (D55) |
| §4–§7 | Rejected options · open/deferred decisions · carry-over security TODOs · 2026-06-09 work record |

---

## 0. Goal & approach

- **End goal:** AI-driven development pipeline (spec → plan → implement → verify → PR → gated merge → GitOps deploy) spanning many repos and **two GitHub orgs**.
- **Two pillars:**
  - **enterprise-ai-playbook** (https://github.com/platform-lead/enterprise-ai-playbook) = the *methodology* / cross-repo information architecture (SERVICES.md, contracts, ADRs, 3 layers).
  - **OpenSpec** (https://github.com/Fission-AI/OpenSpec, https://openspec.dev) = the *per-repo spec-driven engine* (propose → review → apply → archive). `npm i -g @fission-ai/openspec`, Node ≥20.19, MIT.
- These are **complementary**: playbook = inter-repo nervous system; OpenSpec = intra-repo engine. Neither alone covers cross-repo change — we bridge them with an umbrella manifest (see §3).

## 1. Repo landscape (verified 2026-06-09)

- **43 repos, 2 orgs**: `Ostrich-AI` (26), `OstrichAI-VaultNest` (17).
- Local workspace reorganized to **`apps/<org>/<repo>`** (was flat). All 43 cloned & clean.
- Products: **Ostrich**, **VaultNest**, shared **flockchain/blockchain**.
- Comms backbone: REST/HTTP + **Celery/AMQP** + heavy **Redis** + a little gRPC + Hyperledger Besu. **No Kafka/MQTT/Avro.** Contracts mostly runtime-only (FastAPI/Swagger), few committed.
- `ostrich-system-blueprints` = **empty repo (no commits)**. `vaultnest-system-blueprints` has content.
- `REPOS_INVENTORY.csv` (this folder) = per-repo intake sheet; developers fill In-Use / Owner / Type / Purpose.

## 2. Locked decisions

| # | Decision | Choice |
|---|---|---|
| D1 | Adoption model | **C — hybrid**: central hub + per-repo OpenSpec |
| D2 | Hub = one repo (fold docs + specs) | **Yes — single repo**, avoids dual source of truth (playbook Problem 4) |
| D3 | Hub name | **`platform-docs`** (holds BOTH `openspec/` change layer AND `docs/`+SERVICES.md+contracts knowledge layer) |
| D4 | Hub hosting | **Ostrich-AI org**, treated **org-neutral by convention**; VaultNest gets read/write grants |
| D5 | Cross-org addressing | **fully-qualified `org/repo`** ids; **feature-name folder = join key** across repos |
| D6 | Umbrella glue (OpenSpec lacks this) | **`affected.yaml`** manifest: repos + roles + `merge_order` + contract refs + delivery strategy |
| D7 | Cross-org delivery | **expand/contract, sequenced** — no atomic cross-org merge exists |
| D8 | ADRs ≠ OpenSpec proposals | ADR = durable (`docs/adr/`, superseded never deleted); proposal = transient (archived). A big proposal may *spawn* an ADR |
| D9 | Migrations into hub | `knowladge-hub/architecture-docs/c4` → `docs/c4`; scattered `docs/*.mermaid`/`*prompt` → `docs/`; playbook = *referenced* methodology, not duplicated |
| D10 | Shared spine | `SERVICES.md` + `contracts/` + `docs/adr/` — read by both layers |
| D11 | OpenSpec version + namespace | Pin **`@fission-ai/openspec@1.4.1`** (exact); slash-command namespace = **`/opsx:`** (verified in 1.4.1 package; `/openspec:` is legacy/deprecated). Node: standardize dev/CI on **latest even LTS (24.x)** — pkg needs only `>=20.19.0` |

## 3. Target hub structure (BUILT 2026-06-10 — this root IS the hub; tree below was the target)

```
platform-docs/                  (hosted in Ostrich-AI, org-neutral by convention)
├── openspec/                   # CHANGE layer (OpenSpec)
│   ├── capabilities/           #   Gherkin "what" specs, by capability
│   ├── changes/<feature>/      #   umbrella proposal.md, design.md, specs/, affected.yaml
│   └── archive/<date>-<feature>/
├── docs/                       # DOCS layer (playbook 01/05)
│   ├── adr/                    #   0001-cross-org-spec-driven-layer.md, ...
│   └── c4/                     #   migrated from knowladge-hub
├── SERVICES.md                 # cross-org map: Org · Product · Repo · Contracts · Consumers
└── contracts/                  # org-keyed registry (OpenAPI/proto/event schemas)
    ├── Ostrich-AI/<repo>/...
    └── OstrichAI-VaultNest/<repo>/...
```

Per affected repo (either org):
```
<org>/<repo>/openspec/changes/<feature>/{proposal.md, tasks.md, specs/}
```

Umbrella manifest sketch:
```yaml
# platform-docs/openspec/changes/<feature>/affected.yaml
feature: payment-settled-notification
products: [ostrich, vaultnest]   # must list EVERY product whose repos appear below
delivery: expand-contract
repos:
  - id: Ostrich-AI/ostrich-payments        role: producer  merge_order: 1  contract: "emits PaymentSettled v1"
  - id: Ostrich-AI/ostrich-notification    role: consumer  merge_order: 2
  - id: OstrichAI-VaultNest/vaultnest-core role: consumer  merge_order: 2   # cross-org = different prefix only
  - id: Ostrich-AI/ostrich-gitops          role: config    merge_order: 3
```

**`affected.yaml` is PER-FEATURE, propose-derived — NOT static/global.** One lives in each `openspec/changes/<feature>/`; its contents = whatever THAT requirement touches (different spec → different repo list; many in-flight features → many `affected.yaml` files). It is an OUTPUT of `/opsx:propose`, not a fixed file. Determination + lifecycle:
1. `/opsx:propose` → look up the relevant capability's provider/consumers in **SERVICES.md** → DRAFT affected.yaml (candidate repos + roles + merge_order). *SERVICES.md is the function that maps requirement → affected repos — this is why Analysis A is the linchpin.*
2. **Human reviews the set** (catches consumers SERVICES.md misses) — the safety gate.
3. Scope tooling to it (CGC index + `watch` only these repos).
4. Implement → if a new consumer surfaces → ADD to affected.yaml → re-scope (iterate).
Completeness is only as good as SERVICES.md + human review; a consumer missing from both is the blind spot (same boundary as the scoped MCP). Worked example: spec "notify user when payment settles" → derives `ostrich-payments` (producer, m1), `ostrich-notification` (consumer, m2), `ostrich-frontend` (UI consumer, m2), `ostrich-gitops` (config, m3).

## 3b. Research findings (deep-research, 2026-06-09 — 21 sources, 25 claims verified)

**Verdict: design aligned with attested practice on every pillar; cross-org glue is novel (expected — category immature).**

- **D6 umbrella CONFIRMED, not redundant.** OpenSpec 1.4.1 has NO shipped multi-repo coordination (0 hits for initiative/context-store/multi-repo across 38 releases). `workspace`/`initiative`/`context-store` exist only as BETA in `docs/concepts.md` on main, and are **machine-LOCAL visibility** (`.openspec-workspace/view.yaml`, *"visibility is not change commitment"*) — no committed shared state, no atomic merge, no merge-ordering. Our committed `affected.yaml` + merge_order does work OpenSpec does not.
- **Per-repo OpenSpec validated** by tool's own design: *"implementation belongs in the owning repo; each repo's openspec/ is the home."*
- **Pillars match industry:** platform-docs/"who-consumes-my-API" ≈ **Backstage Software Catalog** (providesApis/consumesApis/apiConsumedBy); contracts+CI ≈ **contract-first + CDC (Pact/Specmatic)**; `docs/adr` ≈ append-only SSoT (MS Azure WAF/Nygard). Consider modeling SERVICES.md entities Backstage-style.
- **NEW DECISION D12 — autonomy reframe:** industry SDD = **bounded/governed autonomy, NOT 100% autonomous.** Humans sit in a higher control plane; breaking schema/policy changes require approval; drift-detection can't self-adjudicate defect-vs-evolution. → **Gate cross-org breaking changes behind human adjudication.** "100% AI-driven" end-goal restated as *maximally-automated with human gates on cross-org breaking changes.*
- **NEW GAP for Analysis B:** CDC verifies only **syntactic** conformance — misses behavioral **semantic drift** (contract valid, meaning shifts, consumers break silently). Verification layer needs a behavioral check on top of Pact/Specmatic.
- **Novelty flag:** single requirement spanning TWO GitHub orgs = no attested prior art; expand/contract sequencing (D7) is a sound but externally-unvalidated bet — we're first-of-kind.
- **Re-evaluation trigger:** OpenSpec beta `context-store` is evolving — if it stabilizes to git-backed shared committed state, re-evaluate whether `affected.yaml` should delegate to it. Re-verify on each OpenSpec upgrade past 1.4.1.

## 3c. Workspace / local-setup design (decided 2026-06-09)

- **D13 — Layout = Option B (root IS the `platform-docs` repo; clones nested + gitignored).** The workspace root **is** the `platform-docs` git repo. Org folders (`Ostrich-AI/`, `OstrichAI-VaultNest/`) are cloned **inside** it and excluded via `.gitignore` (`/Ostrich-AI/`, `/OstrichAI-VaultNest/`) — physically "git inside git" but the outer repo is blind to them (NOT submodules, NOT tracked; see D19). One repo = the whole self-contained workspace. (Flipped from Option A siblings on 2026-06-09 so root config is tracked directly at root, removing the stub/deploy machinery.)
- **D14 — `platform-docs` is the single entry point.** It carries both hub content (`openspec/`, `docs/`, `SERVICES.md`, `contracts/`) **and** the setup tooling (`tools/bootstrap.sh`, `repos-manifest`). Dev clones platform-docs first, runs bootstrap, which clones the rest **nested inside it** (gitignored, per D13 Option B). *(2026-06-10 review: removed stale Option-A "workspace-template / siblings" wording.)*
- **D15 — Claude session runs at the WORKSPACE ROOT** (not inside a repo) — only place with cross-repo + cross-org visibility the pipeline needs. Per-repo `CLAUDE.md` (tracked in each repo) gives local detail as the agent descends.
- **D16 — Root `CLAUDE.md` + `.claude/settings.json` are tracked DIRECTLY at root** (root = platform-docs repo, so they're normal tracked files). **No `@import` stub, no `workspace-template/`, no deploy/copy step** — they come with `git clone` and update on `git pull`. (This is the simplification Option B buys vs A.)
- **D17 — `bootstrap.sh` (lives at repo root: `tools/bootstrap.sh`) is idempotent** (clone if absent / `pull --ff-only` if present → doubles as workspace sync), **skip+warn on no-access** (D18), checks **Node ≥20.19 (LTS 24)**, installs **`@fission-ai/openspec@1.4.1`**, derives workspace root from its own path (`$SCRIPT_DIR/..`), and clones children into `<root>/<org>/<repo>` (which `.gitignore` excludes). Under Option B it no longer generates root config — `CLAUDE.md`/`.claude/` are already tracked at root.
- **Manual gate (cannot script):** admin grants GitHub access to BOTH orgs + dev adds SSH key. Bootstrap verifies, does not provision.
- **D18 — clone source = repo manifest file in `platform-docs`.** A committed meta/manifest (org, repo, default-branch) drives cloning; bootstrap clones every listed repo and **skips (warns + collects) on no-access (404) rather than aborting** — devs may have access to only a subset across the two orgs. Prints a summary of skipped repos at the end. Initial manifest derivable from `REPOS_INVENTORY.csv` (43 repos already enumerated).

## 3d. AI-readiness candidates for initial setup (DESIGN REFERENCE — not decided)

> Framing: AI-readiness = operationalize the playbook's 3 layers as *deployed tooling* so every agent session starts system-aware, capable, and fenced. Bootstrap should provision the agent's **senses** (search/MCP), **hands** (task interface/toolchain), and **fences** (permissions/secret-scan/hooks) — not just clone repos. None selected yet; captured for later decision.

**Tier 1 (highest leverage):**
- MCP config via **root `.mcp.json` (tracked, Option B)** → cross-repo search + GitHub + contracts/SERVICES query as callable tools (playbook L2+L3). Biggest single multiplier.
- `.claude/settings.json` permission policy + hooks: allowlist read-only / deny destructive; protected-branch guard; blast-radius/contract-trace hook.
- Unified task interface (`Makefile`/`Taskfile` at root): stable verbs (`test REPO=`, `lint`, `search`, `sync`, `contracts`) across 43 polyglot repos — playbook "predictability."
- Deterministic toolchain pinning (`.tool-versions` mise/asdf: node, python, go, openspec@1.4.1).
- Per-repo CLAUDE.md coverage check in bootstrap (flag repos missing agent instructions; only 5/12 had them).

**🔴 Security-critical:**
- Secret scanning (gitleaks/trufflehog) as **pre-commit hook + CI gate**, deployed by bootstrap. Non-optional once agents commit autonomously, or they propagate/re-commit secrets at scale.

**Tier 2 (light design needed):**
- Machine-readable repo index (`repos.json`: lang, framework, entrypoint, test-cmd, ports) — agent queries vs re-derives.
- ~~`AGENTS.md` alongside CLAUDE.md~~ *(superseded by D26 — CLAUDE.md only)*.
- devcontainer / docker-compose per runnable service (agent can run+test, not just edit — needed for verification).
- `openspec onboard` reverse-spec per active repo (seed as-is specs; brownfield `propose` isn't starting from zero).

**P3 code-graph MCP candidates (evaluated 2026-06-09 — REPO-LEVEL confirmed):**
- Candidates: **CodeGraphContext** (CGC, MIT, tree-sitter, KuzuDB/Neo4j, 22 langs, `pip install codegraphcontext`) and **code-review-graph** (CRG, MIT, tree-sitter, SQLite, markets "blast-radius" + 8.2× context reduction). Both **self-hosted/local** (no code leaves machine — clears the security bar for private cross-org code).
- **Both are repo-level (per-repo graphs), NOT a unified cross-repo graph** — confirmed by user. So:
  - They are the **intra-repo senses layer** (automate the within-repo half of blast-radius: "what calls X in this repo").
  - The **cross-org join stays curated in SERVICES.md + contracts/** — tools cannot produce it (and static graphs can't see this estate's dynamic edges: Celery task names, Redis keys, HTTP URL strings, event topics). This VALIDATES the hub.
- Wiring: one MCP server holding multiple per-repo indexes (not 43 servers); agent queries per-repo, joins cross-repo via SERVICES.md. Root CLAUDE.md routes: "code-graph = within-repo impact; SERVICES.md = cross-repo."
- Accelerates Analysis A (intra-repo call-site extraction); cross-repo edges still curated.
- Caveats: verify Solidity coverage for smart-contract repos; full reindex of 43 repos is heavy → want incremental/on-demand indexing, not per-bootstrap.
- A true unified cross-repo graph (keyed by contract identifiers) = possible future build (Analysis A/C); YAGNI now.
- **`affected.yaml`-SCOPED indexing (design refinement):** index/serve only the repos in the current feature's `affected.yaml`, not all 43. Flow: `/opsx:propose` seeds affected set from SERVICES.md → `make index-affected` indexes only those (on-demand, cached) → MCP serves that subset → agent does within-repo impact via MCP, cross-repo join via SERVICES.md → new consumer found → add to affected.yaml → index it (iterate). Wins: fast (3–5 repos not 43), scoped agent context, cached re-entry. Clear-eyed: (a) graph REFINES, does not DISCOVER the set — **SERVICES.md determines affected repos; a consumer missing from SERVICES.md is never indexed → blind spot. SERVICES.md completeness is the safety boundary.** (b) Scoping is perf/context only — queries stay per-repo siloed; cross-repo join still via SERVICES.md.

**P3 — CGC chosen + auto-sync design (2026-06-09):**
- Tool = **CodeGraphContext (CGC)** (primary; CRG fallback). Reasons: explicit multi-repo management, broad language list (Go/Py/TS), graph-native backend (KuzuDB/Neo4j) + Neo4j escape-hatch to a future unified graph, self-hosted/MIT. Confirm via spike: Solidity coverage, one-server-N-indexes, query quality.
- **Auto-sync = native `codegraphcontext watch <dir>`** — initial index (background `job_id`) + real-time graph updates on file change.
- **Design: watch only `affected.yaml` repos, NOT all 43** (resource). Lifecycle: Claude Code `SessionStart` hook → `make watch-affected` (starts `watch` per affected repo); `SessionEnd` → stop. Watcher catches agent edits, dev edits, and `git pull`/checkout bulk changes — **no per-edit hook needed**.
- Caveats: initial-index latency → check `job_id` before trusting queries; tiny edit→query race → optional `PostToolUse` force-sync hook if it bites; scope change mid-feature → re-run `make watch-affected`; never watch all 43.

**Tier 3 (defer to later phases):**
- GitHub App bot identity for cross-org PRs → Governance (Analysis D).
- Contract-test harness Pact/Specmatic → Verification (Analysis B).
- Standing cross-repo code-index service → only if grep/MCP too slow.

- **D19 — workspace = independent live-branch clones via manifest. NO git submodules, NO `repos.lock`.** Submodules rejected (detached-HEAD vs active branches, two-step pointer commits, all-or-nothing recursion breaks D18 partial-access skip, agent friction). `repos.lock`/reproducible system snapshots rejected — live branches accepted; source-level system repro not required (gitops already pins deployed image tags at artifact level). Each repo is its own independent git on its own branch/remote.

## 3e. Root `CLAUDE.md` content design (P1 — LIVE at root since 2026-06-10; below = design record)

> First thing every agent reads at the workspace root. Load-bearing rules + pointers, NOT prose. Does not duplicate per-repo CLAUDE.md (build/test) or `~/.claude/CLAUDE.md` (personal). Keep ~1 page; move detail to PLATFORM_DECISIONS.md / SERVICES.md and link.

**Sections:** 1) Orientation · 2) **Context discipline / lazy-load** · 3) Git model · 4) System-knowledge map (pointers) · 5) How work happens (spec-driven `/opsx:`) · 6) Cross-repo/org safety · 7) **Ship lens (blast-radius + downstream sweep)** · 8) **Engineering principles (always apply)** · 9) Hard-nos · 10) Running/testing · 11) Deeper-docs pointers.

**Ship-lens linkage (load-bearing):** mirrors the personal `~/.claude/CLAUDE.md` Ship-lens/contract-trace, made team-shared. The `Blast radius:` consumer list **= the `affected.yaml` repos**; *changed-now vs deferred* **= `merge_order` + human gate (D12)**; expand/contract **= D7**. Adapted to this estate's axes: gitops helm-values (config), ArgoCD rolling deploy (expand/contract data), Redis/Celery payloads (untyped contracts), external-call ops, **UI test-selectors as a contract consumed by the e2e/automation suite**. Reuses memory [[contract-change-trace]]. FE selector conventions → per-repo CLAUDE.md, not root.

**Engineering-guidelines layering:** universal one-liners stay INLINE in root `CLAUDE.md` (always-on, worth the tokens since they apply to every task); language/framework best-practices live in each repo's `CLAUDE.md` (on-demand); deep elaboration/examples in optional `docs/ENGINEERING.md` (on-demand). This is the team-shared baseline — overlaps personal `~/.claude/CLAUDE.md` intentionally (other devs/agents lack it).

**Token-economy principle (load-bearing):** the root `CLAUDE.md` is the ONLY always-in-context file. All other docs (SERVICES.md, contracts/, per-repo CLAUDE.md, ADRs, decisions) are referenced as PATHS with explicit load-on-demand triggers — **never via `@import`** (imports load eagerly every session and would blow the context budget across a 43-repo workspace).

**Agreed skeleton:**
```markdown
# Ostrich Workspace — Agent Operating Manual
This is a MULTI-REPO workspace spanning 2 GitHub orgs (full list: `repos-manifest`),
laid out as `<org>/<repo>` (Ostrich-AI/, OstrichAI-VaultNest/). This root IS the
`platform-docs` repo (the spec/knowledge hub). You operate across many
independent repos — not a single project.

## Context discipline (token economy) — READ FIRST
- This file is your ONLY always-loaded context. Everything else is loaded ON DEMAND.
- Do NOT read files preemptively. Load a file only when the task actually needs it:
  - `SERVICES.md`            → only before a cross-repo or contract change
  - `contracts/<org>/<repo>/` → only when touching that service's contract
  - `<org>/<repo>/CLAUDE.md`  → only when working inside that repo
  - `openspec/changes/<f>/`   → only when working on feature `<f>`
  - `PLATFORM_DECISIONS.md`   → only for a process/convention/decision question
  - `docs/adr/`               → only when revisiting an architectural decision
- Prefer `rg`/`make search` to locate specifics instead of reading whole files.
- These are PATH pointers, not imports — nothing here auto-loads. Keep it that way.

## Git model — READ FIRST
- Each `<org>/<repo>` is its OWN independent git repo, .gitignore'd by this root.
- `cd` decides which git you act on: root = platform-docs; inside a repo = that repo.
- NEVER `git add` a child repo from root; never commit child code "through" root.
- Root `git status` does NOT show child changes → run `make status` to sweep all repos.
- Hub changes (specs/SERVICES.md/contracts/ADRs) commit here; code commits in the child.

## Before any cross-repo change
- Read `SERVICES.md` — who-calls-who / consumers / contracts. Don't guess impact.
- Contract/API/schema/event/Celery-task/Redis-key change → emit a **Blast radius:**
  list of every consumer (changed-now vs deferred-needs-OK).

## How work happens here (spec-driven, OpenSpec /opsx:)
- Non-trivial change starts with `/opsx:propose`, not direct code.
- Cross-repo feature → umbrella in `openspec/changes/<feature>/` + `affected.yaml`
  (repos by fully-qualified `org/repo`, roles, merge_order); per-repo deltas in each repo.
- `<feature>` slug is the JOIN KEY across all repos — keep it identical everywhere.

## Cross-org rules
- No atomic cross-org merge → use expand/contract sequencing (merge_order in affected.yaml).
- Cross-org BREAKING changes are HUMAN-GATED: propose + flag, do NOT autonomously merge.

## Ship lens — run BEFORE a change is "done" (fires on contract/config/schema/dep edits)
- BLAST RADIUS (hard): editing an API response/error shape, status code, schema/migration,
  function signature, or event/Celery-task/Redis-key payload → BEFORE continuing, emit a
  one-line `Blast radius:` of every consumer (find via SERVICES.md), each marked
  *changed-now* or *deferred (needs OK)*. Silently deferring a consumer is BANNED.
  → For a cross-repo change this list IS the `affected.yaml` repos; deferred = the human gate.
- API ⇄ UI coupling is BIDIRECTIONAL (FE consumes BE; often different repos/orgs):
  · changing a backend API/contract → trace the FE consumers (they likely need updating);
  · changing the UI's data needs → verify the backend contract supports it; if not, the
    backend change is part of the SAME feature (add it to `affected.yaml`, don't assume a
    field/shape the API doesn't return). Never ship one side of an FE↔BE contract alone.
- Config/env: changed config → update gitops helm-values/manifests + sample config + secret store.
  A new required var with NO default crashes envs that lack it.
- Data: schema change → migration with backward-compatible EXPAND/CONTRACT (nothing a running
  old instance can't tolerate during ArgoCD rolling deploy) + a rollback path.
- Scaling: in-memory session/cache, local-disk writes, in-process jobs, mutable singletons
  break horizontal scaling → use an external store (Redis/DB) or flag the constraint.
- Ops: new service/critical path → logs, metrics, health/readiness, alerts;
  new external call → timeout, retry, idempotency.
- UI (automation-driven): the automation/e2e suite CONSUMES the UI's selectors → test
  hooks are a CONTRACT. Keep stable `data-testid`s / ARIA roles; renaming/removing one =
  blast-radius (consumer = the e2e suite). Preserve existing baselines (responsive/a11y/
  i18n/theming) where the app already has them. Selector conventions → that FE repo's CLAUDE.md.

## Engineering principles (always apply; tools not dogma — don't over-engineer)
- Match the repo: follow existing patterns/conventions; no refactor/restyle outside task scope; stage only intended hunks.
- Simplest thing that works: SOLID/KISS/DRY/YAGNI/12-factor as TOOLS; YAGNI breaks ties; abstract only on a real 2nd case. No speculative bloat.
- Language best practices: idiomatic code + the repo's lint/format/type tooling (stack detail → that repo's CLAUDE.md).
- Tests ship with the code: bug fix = failing regression FIRST; test behavior not internals; unit + integration on critical paths; RUN them (never claim an unrun pass); never weaken a test to go green.
- Security = primary lens: validate untrusted input at boundaries; least privilege; no secrets in code/logs/commits; flag findings with severity (crit/high/med/low) + fix even unasked; FAIL FAST.
- Fail loud: no silent catch/swallow; explicit/typed errors; log with context; handle or propagate.
- Don't fabricate: verify load-bearing facts (APIs, flags, paths) against code/docs; say "unknown" over guessing.
- Docs/specs in the SAME change: spec delta + SERVICES.md/contracts update alongside code, not after.
- Ops for new external calls/services: timeouts, retries, idempotency; logs/metrics/health on critical paths.
- One sharp question only when genuinely ambiguous; else propose a sensible default and proceed.
- Depth/examples (only if needed): docs/ENGINEERING.md.

## Hard nos
- No secrets in specs or commits — reference contract *locations*, never values.
- One change = one feature-named branch off the repo's default.
- Don't edit gitignored deps/.env; don't touch prod gitops manifests without a gate.

## Running / testing
- `make status | test REPO=… | lint | search | contracts`   (unified verbs)
- Repo-specific build/test/conventions: see that repo's own CLAUDE.md.

## Deeper docs
- Decisions/conventions: PLATFORM_DECISIONS.md · ADRs: docs/adr/
- Methodology: enterprise-ai-playbook · Per-repo detail: <org>/<repo>/CLAUDE.md
```
**Dependencies:** `make …` verbs assume P3 (task interface) adopted; `/opsx:` flow assumes P4 (per-repo OpenSpec). If undecided at write-time, those lines degrade to "see per-repo CLAUDE.md" placeholders. Reuses contract-trace rule + encodes D12.

## 3f. Root `.claude/settings.json` content design (P2 — LIVE: settings.json + guard.sh wired & block-verified 2026-06-10; HARDENED 2026-06-12 → see §3z/D54 + docs/security/threat-model.md; below = original design record)

> The workspace-shared, version-controlled guardrail policy (tracked at root, Option B → ships with `git clone`). Layers on top of personal `~/.claude/settings.json`. Three parts: **permissions** (allow/ask/deny), **hooks** (auto-enforced), **env**. This is the "fences" half of AI-readiness; P1 (`CLAUDE.md`) is the "orientation" half.

**Policy intent:**
- **allow** = read-only / safe inspection → no prompt fatigue across 43 repos.
- **ask** = anything that writes to a remote or mutates shared state (push, PR, commit, openspec apply/archive).
- **deny** = destructive or secret/prod-touching ops, hard-blocked.
- **hooks** = where secret-scan + protected-branch + blast-radius are *enforced*, not just suggested.

**Template:**
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "env": { "OPENSPEC_TELEMETRY": "0", "DO_NOT_TRACK": "1" },
  "permissions": {
    "allow": [
      "Bash(git status:*)", "Bash(git diff:*)", "Bash(git log:*)",
      "Bash(git branch:*)", "Bash(git fetch:*)", "Bash(git stash list:*)",
      "Bash(ls:*)", "Bash(rg:*)", "Bash(grep:*)",
      "Bash(make status)", "Bash(make search:*)", "Bash(make test:*)", "Bash(make lint:*)",
      "Bash(openspec list:*)", "Bash(openspec show:*)", "Bash(openspec validate:*)"
    ],
    "ask": [
      "Bash(git commit:*)", "Bash(git push:*)", "Bash(git merge:*)",
      "Bash(gh pr create:*)", "Bash(gh pr merge:*)",
      "Bash(openspec apply:*)", "Bash(openspec archive:*)"
    ],
    "deny": [
      "Bash(git push --force:*)", "Bash(git push -f:*)",
      "Bash(git reset --hard:*)", "Bash(git clean -fd:*)", "Bash(git clean -ffd:*)",
      "Bash(rm -rf:*)",
      "Bash(cat * .env*)", "Bash(cat .env*)",
      "Read(./**/.env)", "Read(./**/.env.*)", "Read(./**/*.pem)", "Read(./**/*credentials*)",
      "Edit(./**/*-gitops/environments/prod/**)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": ".claude/hooks/guard.sh" }
        ]
      }
    ]
  }
}
```

**Companion hook scripts (separate design — `.claude/hooks/`):**
- `guard.sh` — on `git commit`/`git push`: run **secret-scan** (gitleaks) on staged diff → block on hit; reject pushes/commits to protected branches (`main`/`master`/`development`/`qa`) without a feature branch; warn if a contract/spec file changed without a Blast-radius note; filter file args of allowed readers (`rg`/`grep`) against deny-paths (see review fixes below).
- **Perf budget:** guard.sh fires on EVERY Bash call (PreToolUse matcher=Bash) → must early-exit non-git/non-reader commands in <50ms or the session crawls; gitleaks runs only on the commit path.

**Defense-in-depth note:** Claude hooks only fire for *agent* actions. Real secret enforcement also needs a **git pre-commit hook (gitleaks) + CI gate** per repo (fires for humans too). settings.json hook = agent-time guard; git/CI = universal gate.

**Caveats / open:**
- "Cross-org breaking change" is a *workflow* gate (human adjudication, D12), not expressible as a permission glob → enforced via `guard.sh` + PR review, not here.
- `deny Read(.env)` may need an `allow Read(./**/.env.example)` exception.
- Permission-rule globs are path/prefix matchers — validate exact syntax against the installed Claude Code version before writing.

**2026-06-10 review fixes (security):**
- **Bypass closed:** `cat` REMOVED from allow — `allow Bash(cat:*)` let an agent `cat .env`, bypassing the `Read()` deny (deny rules on the Read tool don't govern Bash). File reads go through the Read tool (which respects deny). Residual: `rg`/`grep` can still surface `.env` content → **`guard.sh` must also filter file args of allowed readers against the deny-path list** (defense-in-depth with gitleaks).
- **Overblock fixed:** `deny Read(*secret*)` swapped for `*credentials*` — the old glob blocked secret-*handling code* (`redact.go`, `secrets.py`, keycloak setup) agents legitimately read. Deny value-bearing files (`.env*`, `*.pem`, `*credentials*`), let gitleaks catch content-level leaks.
- Bash cat-deny globs are fragile (shell-quoting variants evade) — treat guard.sh as the real enforcement, globs as first fence.

## 3g. Setup gap list + critical-row design (2026-06-09)

> Found by asking "what else does setup need beyond P1/P2/P3?" Grouped by how much each blocks *AI-ready* (agent can run & deliver, not just edit).

**🔴 Critical — agent can edit but can't DELIVER without these:**
- Per-repo deps + local runtime · Local dev secrets/env · Agent/CI auth (GitHub App). Designed below (D20–D22).

**🟠 Important:**
- Full MCP set (CGC + GitHub MCP + optional SERVICES/contracts query) — `.mcp.json` only partly designed.
- `make`/task interface verbs (P1 references them, undesigned).
- CODEOWNERS / review routing (the D12 human-gate needs assigned reviewers, esp. cross-org).
- ~~`guard.sh` + secret-scan impl (P2 spec → not written)~~ → BUILT 2026-06-10 (3-layer PreToolUse guard + gitleaks; .env-block verified live in session).
- P4 per-repo OpenSpec init/onboard.

**🟠 System-awareness gap:** the senses are *wired* (root CLAUDE.md routing + CGC + SERVICES.md slot) but *data-empty* until Analysis A populates SERVICES.md/contracts. One missing piece worth promoting: a **machine-readable `repos.json`** (per-repo purpose/lang/entrypoint/test-cmd) so the agent knows what exists without reading 43 dirs or the human CSV. → system-awareness = structurally complete, content pending A.

**🟢 Nice/DX (defer):** human `ONBOARDING.md` · platform-docs CI (validate affected.yaml schema, secret-scan, manifest drift) · `.tool-versions`/`.editorconfig` · feature registry / slug-collision check. *(`make doctor` health-check promoted → D23.)*

**Headline gap:** everything before this makes the agent *system-aware and fenced* but not *able to execute*. Execution = deps + runtime + secrets (🔴) — heavier than P1–P3 (pulls in Docker + service deps + non-prod secret provisioning) and is the prerequisite for verification/autonomy.

### Critical-row design

- **D20 — Execution capability (deps + local runtime).** Bootstrap installs **per-repo deps scoped to `affected.yaml`** (not all 43), by detected stack: Python→`uv sync`, Node→`npm/pnpm install`, Go→`go mod download`. Local backing services via committed **`tools/dev-stack/docker-compose.yml`** (Redis, Postgres, Mongo, Kong, Keycloak; Hyperledger Besu likely stubbed/mocked — hard to run locally). Verbs: `make deps [REPO=]`, `make stack-up`, `make stack-down`. Heavy → on-demand + scoped, never all-at-once. Required set derived from gitops charts.
- **D21 — Local secrets/env provisioning.** Per-repo **`.env.example`** committed (keys only, NO values). `make env` materializes `.env` from a documented **non-prod** dev-secret source (vault/Doppler/1Password — source TBD). Agents **never fabricate or commit** secrets; reference locations in specs, never values; secret-scan hook (P2) backstops. Prod secrets stay in the cluster secret store, never local.
- **D22 — Agent/CI identity = GitHub App (not PAT).** A least-privilege **GitHub App installed on BOTH orgs** (contents:write, pull_requests:write, etc.), minting **short-lived installation tokens** per run for agent PRs + the GitHub MCP. Devs keep SSH for their own clones. App > PAT for cross-org (scoped, revocable, auditable, no human creds in automation). App creation is an admin task (deferred); the model is decided now. Supersedes the earlier "rotate PATs" stopgap for automation.

- **D23 — `setup-doctor` (deterministic engine + session hook + optional fix-agent).** A setup check is a checklist → deterministic script, NOT a pure LLM agent (KISS / deterministic-over-model-driven). Agent reserved for remediation.
  - **Engine `tools/doctor.sh` (`make doctor`)**, two scopes:
    - **Workspace** (always, new session, via `SessionStart` hook): SSH→GitHub · Node LTS · `openspec@1.4.1` · CGC installed · `.mcp.json` + CGC MCP responding · repos cloned per manifest · git-status sweep (warn dirty) · SERVICES.md present/non-empty (warn → Analysis A not done) · secret-scan hook installed · GitHub App/`gh` reachable.
    - **Feature** (before `/opsx:apply`, scoped to `affected.yaml`): affected repos' deps installed · dev-stack up · `.env` present · CGC index+watch running for the affected set.
  - **Block vs warn:** WARN (non-blocking) = dirty repos, empty SERVICES.md, missing optional MCP. BLOCK (fail-loud, non-zero exit) = missing tool/auth, dev-stack down, deps/`.env` absent for an affected repo about to be implemented.
  - **Two-gate model:** session-start → workspace doctor (workspace sane?); after propose, before apply → feature doctor (blast-radius set runnable?). Feature scope depends on `affected.yaml` existing (post-propose).
  - **Remediation = optional `setup-doctor` subagent** (on-demand `make doctor --fix` / invoke agent): runs `pip install` CGC, `make deps/stack-up/env`, `index-affected`. NOT auto-every-session.
  - Same `doctor.sh` runs in platform-docs CI to validate any dev/agent setup.
  - **Perf note (2026-06-10 review):** SessionStart workspace-doctor must be fast — parallelize the clone sweep, cache last-pass result (re-verify only stale items), make MCP-responding probe async-warn (it may race MCP startup). Budget: <3s or devs will disable the hook.

## 3h. G1 — Per-repo `CLAUDE.md` standard (DESIGNED, not written)

> Root (P1) = global, always-loaded. Per-repo = LOCAL only, on-demand when the agent enters the repo. **Governing rule: inheritance, NOT duplication** — git model / cross-org rules / ship-lens / engineering principles / hard-nos come from root and are NEVER repeated per-repo.

**D24 — Per-repo CLAUDE.md standard.** Canonical template at `platform-docs/templates/repo-CLAUDE.md`. Required sections (terse, ~1 page):
1. Service (name · product · 1-line purpose · role) · 2. Stack (lang+ver, framework, pkg mgr, key libs) · 3. Run/build/test (exact install/run-local/unit/integration/lint/typecheck cmds + dev-stack services needed) · 4. Layout (entrypoint, handlers, jobs, config) · 5. **Contracts this repo owns** (API spec path, events, Celery tasks, Redis keys → link `contracts/`; feeds blast-radius) · 6. Env (→ `.env.example`, config files) · 7. Local conventions & gotchas · 8. Specs (repo `openspec/changes/`) · 9. Stack best-practices (see DRY below).

**Template skeleton:**
```markdown
# <repo> — <one-line purpose>
Product: <Ostrich|VaultNest|shared> · Role: <api|worker|frontend|gateway|chain|infra>
> Workspace-wide rules are in the ROOT CLAUDE.md (already loaded). This file = LOCAL only.
## Stack
<lang> <ver> · <framework> · pkg mgr <uv|pnpm|go mod> · key libs …
## Run / build / test
- install: <…>  · run local: <…> (dev-stack: <redis,postgres,…>)
- test: <unit> · integration: <…> · lint/format: <…> · typecheck: <…>
## Local run & test recipe (phase-2 integrate; D55 — developer provisions .env, AI runs app & never reads values)
- start: <cmd> · port(s): <…> · readiness: <cmd/url> · depends on: <stack-up infra | sibling:port>
- env: var NAMES → .env.example · integration/e2e: <cmd> · automated e2e? <yes:framework | NO→manual> · teardown: <cmd>
entrypoint <path> · handlers <dir> · jobs/tasks <dir> · config <dir>
## Contracts this repo owns (feeds blast-radius)
API spec <path> · emits events <…> · Celery tasks <…> · Redis keys <…>
registry → ../../platform-docs/contracts/<org>/<repo>/ · consumers → SERVICES.md
## Env
required vars → .env.example · config files <…>
## Local conventions & gotchas
- <error pattern> · <migrations> · <flags> · <don't do X>
## Specs
repo-local → openspec/changes/<feature>/
## Stack best-practices
see ../../platform-docs/docs/lang/<lang>.md
```

**Generation/maintenance:** hybrid — bootstrap auto-scaffolds mechanical sections from stack detection (Stack, guessed run/test cmds, entrypoints); humans/agents fill judgment sections (purpose, contracts, gotchas). `make doctor` (D23) checks each *affected* repo's CLAUDE.md has required sections → WARN if stub/missing (non-blocking). Instances tracked in EACH repo (commit to that repo); template in platform-docs.

**D25 — DRY stack best-practices (decided).** Per-language best-practices live ONCE in `platform-docs/docs/lang/<lang>.md` (python.md, go.md, node-ts.md, solidity.md); each repo's CLAUDE.md §9 just points to it (path ref, on-demand). No repetition across same-stack repos.

**D26 — CLAUDE.md ONLY, no AGENTS.md (decided).** Standardize on `CLAUDE.md` at root + per-repo; do NOT maintain `AGENTS.md`. Configure OpenSpec (`/opsx`) to target CLAUDE.md as its agent file, not AGENTS.md (reconcile during P4 openspec init). Accepts reduced cross-tool portability in favor of one source of truth.

## 3i. Superpowers + OpenSpec combo (researched 2026-06-09 — 14 sources, 21/25 claims confirmed)

**D27 — Adopt obra/Superpowers as the per-repo EXECUTION (HOW) layer under OpenSpec (WHAT). Attested pattern, sound, with mandatory boundary management.**
- **Attested, not novel:** Austin Xu (Medium) ran both — *"they don't conflict — they stack… OpenSpec owns the spec lifecycle, Superpowers owns the design-and-execute loop inside a change."* PR #970 (`sdd-plus-superpowers`) implemented the DAG. Demand: OpenSpec #780/#859/#973, Superpowers #831.
- **Boundary (must be enforced by us, tools won't):** OpenSpec owns durable spec/change lifecycle + cross-org umbrella; Superpowers owns in-change brainstorm→TDD→review→finish. **ONE spec source of truth = OpenSpec** (`openspec/changes/`); suppress/redirect Superpowers' own `docs/superpowers/specs/` (its mandatory brainstorm→design-doc→plan pipeline has NO built-in deferral to an external spec tool → double-planning risk). Enforce OpenSpec-first via root CLAUDE.md (Superpowers enforcement is soft prompt-injection, CLAUDE.md-overridable). Boundary: Superpowers brainstorm/plan FEEDS `/opsx:propose` or enters at execute step.
- **Synergy:** Superpowers' TDD (red-green-refactor) + subagent two-stage review + systematic debugging = the execution-quality/verification discipline we'd otherwise hand-build (pre-empts much of Analysis B at the code level); operationalizes our test + bounded-autonomy (D12) principles.
- **🔴 Open spike (highest risk):** Superpowers worktrees are **single-repo only — NO multi-repo orchestration attested anywhere.** Our 43-repo/cross-org plan is uncharted → **spike before relying on it.**
- **Gotchas:** (a) `.claude/worktrees/` nesting breaks skill/command discovery (CC #48967/#45956) → use `.worktrees/` outside `.claude/`; verify `/opsx` commands survive inside a SP worktree. (b) Coupling fragility — PR #970 was REJECTED for hard-coupling to SP skill names w/o version/capability detection → pin skill names + add capability detection; bridge = `apply.instruction` prompt text only. (c) Install/discovery is separate/unintegrated (NOT seamless — that framing was refuted).
- **Fallback:** cc-sdd (Kiro-inspired) bundles WHAT+HOW in one tool — avoids overlap/coupling but loses OpenSpec's tool-agnostic persistent layer. Consider if two-tool friction proves too high.
- **Track:** official OpenSpec-as-Superpowers-skill-pack (#780) not yet shipped — all bridges community-authored; re-evaluate when it lands.

## 3j. Canonical end-to-end pipeline (Jira → deploy) + own-agents orchestration

**D28 — Own agents as the orchestrator (the glue neither tool provides).** Build our own agents that *invoke* OpenSpec + Superpowers as capabilities; orchestration logic (sequence, WHAT/HOW boundary, cross-org fan-out, merge_order, human gates) lives in OUR layer — deterministic (Workflow-style script / Claude Agent SDK) + per-step subagents in `.claude/agents/` (deployed via platform-docs, G3). This makes the combo robust: we invoke tools deterministically instead of relying on Superpowers' soft auto-trigger, and enforce the boundary by construction. Per-step agents: spec-agent (drives OpenSpec CLI), executor-agent (invokes Superpowers TDD per repo), reviewer-agent (SP review / adversarial verify), branch-agent (cross-repo branch/worktree). Detect/act = tool; decide = agent.
- **Open spikes (gate reliable impl):** (1) 🔴 Are Superpowers skills usable inside OUR subagents (vs main session)? plan to invoke explicitly by name; verify discovery. (2) 🔴 Superpowers worktrees × multi-repo (uncharted). (3) `/opsx` commands survive inside a SP worktree (.claude/ nesting).

**D29 — Canonical pipeline (happy-path spine):**
```
Intake: Jira / GitHub issue / plain request (ticket id OPTIONAL — use if present)
        ──[trigger: MCP/webhook/manual]──▶ orchestrator
0. TRIAGE   → 0a pre-filter (tool) + 0b triage-agent (D30): GO / REFINE(questions) / HUMAN-ONLY
1. SETUP    → workspace doctor (D23)
2. REFINE   → brainstorm-agent (D31, wraps SP brainstorming; interactive|async modes)
              [ephemeral brief — NOT a 2nd persisted spec; assumptions surface at GATE#1]
3. SPEC     → spec-agent (D34): hub umbrella per `umbrella` schema + affected.yaml
              (evidence+confidence per repo) + repo seeds STAGED in hub (no child-repo writes yet)
3.2 VALIDATE→ impact-validator (D34): adversarial both ways — refute low-confidence
              inclusions + hunt missed consumers → reconciled affected.yaml
3.3 DOC-REVIEW → doc-review-agent (D36): requirement-fidelity check (coverage matrix,
              scope creep, consistency) — FAIL→spec-agent fixes (max 2 cycles→human); PASS required
3.5 GATE#1  → ★present vetted package: affected.yaml + proposal + assumptions + review
              verdict + coverage matrix to USER for SCOPE approval★ (D12) — before any cost
4. BRANCH   → branch-agent: per approved repo — create feat/<slug> branch (off default, idempotent,
              local-first) · openspec init if missing (D33) · MATERIALIZE staged seeds →
              <repo>/openspec/changes/<slug>/ · `openspec validate` in repo · optional worktree
              in .worktrees/ (NOT .claude/). This agent IS the cross-repo orchestrator SP lacks.
              (SP operates on existing branch/worktree, skips its own creation.)
              → then USER SUMMARY (D37 amendment): per-repo branch table + blocked-repo
                replies (skip/fix/abort); not a gate — ready repos proceed.
5. READY    → feature doctor (deps/stack/env) + CGC index+watch, SCOPED to affected.yaml
6. IMPL     → per affected repo: Superpowers TDD (red-green-refactor) + subagent review
              (orchestrator fans out, enforces merge_order/expand-contract)
7. VERIFY   → Superpowers (intra-repo) + system CDC/contract + Blast-radius
8. PR/CI    → open N PRs (cross-linked: umbrella + each other + Jira + merge_order),
              route reviewers via CODEOWNERS, WAIT for CI green per repo
9. GATE#2   → ★human approval for cross-org BREAKING changes★ (D12)
10. DONE    → merge PRs in merge_order (expand/contract) → /opsx:archive
```
Two human gates: #1 scope (early, approve the plan), #2 cross-org-breaking (late, approve the merge).
ONE spec source of truth = OpenSpec; cross-org sequencing + system-verify are the ORCHESTRATOR's job (SP is per-repo).
*(2026-06-10 review: PR/CI promoted from backlog ④ into the spine — "merge" without a PR step read as local merge.)*

**Pipeline visual (intake → DONE; ALL BUILT + pilot-proven through GATE P 2026-06-11 — post-VERIFY tail condensed, full detail in pipeline.md):**
```mermaid
flowchart TD
    subgraph SPEC_PHASE["Spec phase — hub only, no child-repo writes"]
        T0["0 TRIAGE<br/>triage-agent (D30)<br/>7-dim rubric → triage.yaml"]
        T1["1 SETUP<br/>workspace doctor (D23, tool)"]
        T2["2 REFINE<br/>brainstorm-agent (D31)<br/>mode: interactive / async<br/>→ requirement brief"]
        T3["3 SPEC<br/>spec-agent (D34)<br/>umbrella schema → proposal, specs,<br/>design+diagrams, tasks, ADR?<br/>affected.yaml + seeds staged in hub"]
        T32["3.2 IMPACT CHECK<br/>impact-validator<br/>refute low-confidence repos<br/>+ hunt missed consumers"]
        T33["3.3 DOC REVIEW<br/>doc-review-agent (D36)<br/>AC coverage matrix · scope creep<br/>· consistency · quality"]
    end

    G1{"GATE 1 — human<br/>scope approval<br/>sees: vetted package, assumptions,<br/>open questions, coverage matrix"}

    subgraph PREP_PHASE["Prep phase — first child-repo mutations"]
        T4["4 BRANCH<br/>branch-agent (D37) + branch.sh<br/>base from repos-manifest · idempotent<br/>openspec init (lazy) · materialize seeds<br/>· validate per repo · COMMIT in child"]
        SUM["BRANCH SUMMARY to user<br/>per-repo table — NOT a gate<br/>ready repos proceed immediately"]
        T5["5 READY (tool)<br/>feature doctor · deps install (SERIAL)<br/>CGC index + watch<br/>all scoped to affected.yaml"]
    end

    subgraph IMPL_PHASE["6 IMPL — executor-agent (D40), two-phase waves"]
        P1["PHASE 1 implement — PARALLEL, cap ~3<br/>one executor per repo (separate git repos)<br/>TDD per task vs FROZEN contracts (SP skills,<br/>inline fallback) · anti-bloat exit scan ·<br/>full suite + lint + build = impl-done<br/>→ IMPL SUMMARY + test inventory per repo"]
        P2["PHASE 2 integrate — SERIAL by merge_order<br/>stack-up once · producer first ·<br/>integration suites + umbrella e2e"]
    end

    REV["7 VERIFY — reviewer-agent (D41)<br/>mode=repo pipelined: re-run suite+build ·<br/>claim verification · stage A spec-compliance ·<br/>stage B quality+security · mechanical verdict<br/>mode=system: cross-repo contracts → Gate#2 pkg<br/>findings → EXECUTOR fixes, max 2 cycles"]

    EXIT["Exit: label ai-unsuitable<br/>+ reason, human takes over"]
    QY[("questions.yaml (D35)<br/>any agent appends<br/>orchestrator routes + SLA<br/>raising agent folds answers")]
    AY[("affected.yaml (D32)<br/>run-state spine:<br/>status, branches, PRs, CI<br/>crash-safe checkpoint")]

    T0 -->|GO| T1
    T0 -->|REFINE: questions seed step 2| T2
    T0 -.->|HUMAN-ONLY| EXIT
    T1 --> T2
    T2 --> T3
    T3 --> T32
    T32 --> T33
    T33 -.->|FAIL: findings → fix<br/>max 2 cycles, then human| T3
    T33 -->|PASS| G1
    G1 -->|approved| T4
    T4 --> SUM
    SUM --> T5
    SUM -.->|blocked repo: user cleans → retry<br/>surgical re-run, others unaffected<br/>skip → re-validate impact| T4
    T4 -.->|"seed validate FAIL:<br/>mechanics fix loop — spec-agent fixes hub seeds<br/>→ scoped doc-review PASS → re-run<br/>(semantic = full step 3 + Gate#1 redo)"| T3
    T5 --> P1
    P1 -->|all repos impl-done| P2
    P1 -.->|per repo impl-done<br/>pipelined, don't wait| REV
    P1 -.->|spec-mismatch finding:<br/>HARD STOP that repo → D35 routing<br/>others continue| T3
    P2 --> REV

    T3 -.-> QY
    T32 -.-> QY
    QY -.->|gate1-blocking questions<br/>answered here| G1
    T3 -.->|writes| AY
    T4 -.->|updates status/branches| AY
    P1 -.->|impl-done / blocked / spec-mismatch<br/>orchestrator-only writes| AY

    SEC["10.2 SECURITY — security-agent (D47)<br/>parallel adversarial lane per repo<br/>BOTH verdicts must pass"]
    P1 -.->|per repo impl-done, parallel with REV| SEC
    SEC --> TAIL
    REV --> TAIL
    subgraph TAIL["Post-VERIFY tail (D42-D49, all built)"]
        DS["10.5 doc-sync (D42)"] --> CL["10.6 cleanup + gitleaks (D43)"]
        CL --> ND["10.8 notify drafts (D45)"]
    end
    GP{"GATE P — human<br/>push approval (D44)"}
    ND --> GP
    GP -->|approved| PUSH["11 push/PR — pusher (D44)<br/>11.5 notify post (D45)"]
    PUSH --> G2{"GATE 2 — human<br/>breaking-merge (D32)"}
    G2 --> DONE["13 DONE: merge by order · archive both levels ·<br/>SERVICES.md feedback · 13.5 cleanup post-done (D43) ·<br/>13.6 learning retro (D46, also on abort)"]
```

**OPEN — REFINE interaction model (found in 2026-06-10 review):** Superpowers brainstorming is *question-driven Q&A* — in a Jira-triggered automated run, WHO answers? Options: (a) ticket-content-only, no questions (degraded but automated); (b) questions posted back to Jira reporter async (pipeline pauses); (c) human kicks off pipeline interactively and answers live. Likely per-ticket-type policy (trivial→a, complex→c). DECIDE before building step 2.

**D30 — Pipeline step 0: `triage-agent` (ticket quality + AI-suitability gate). DESIGNED 2026-06-10.**
- **Split:** 0a deterministic pre-filter (tool: has description/AC? links resolve? → bounce free, zero tokens) → 0b `triage-agent` scores rubric.
- **Rubric (1–5 each):** completeness · clarity · scope_bound · knowledge-coverage (area in SERVICES.md?) · risk (auth/payments/migration/prod/secrets) · testability · size (S–XL).
- **Verdict MECHANICAL from scores** (agent judges dimensions, formula decides — stops verdict drift): GO = all ≥4 ∧ risk ≥3 ∧ size ≤M · HUMAN-ONLY = risk ≤2 ∨ size XL ∨ knowledge ≤2 ∨ scope ≤2 · REFINE = else → specific questions per low dimension. **Fail-safe direction: uncertainty → lower score + question, never toward GO. High-risk areas HUMAN-ONLY even at perfect quality.**
- **Output:** exact YAML (verdict/scores/size/risk_flags/questions/reason); agent has NO Write tool — orchestrator persists `triage.yaml` into `changes/<feature>/` (audit + Gate#1 context).
- **Partially resolves the REFINE open question:** triage GENERATES the clarifying questions; routing policy ((a) ticket-only / (b) async Jira / (c) interactive) decides who answers. GO tickets skip questions.
- **Feeds governance:** risk tier = first input to autonomy ladder (Analysis D). **Feedback loop:** log verdict vs run outcome → tune rubric (first eval metric).
- **Agent file = `.claude/agents/triage-agent.md`, and its shape = the G3 standard for ALL pipeline agents:** frontmatter (name · delegation-trigger description · least-privilege tools · model) → role + NOT-boundary → inputs + lazy-load → rubric with anchor examples (both poles) → mechanical verdict formula → hard rules → exact output schema. Full template:

```markdown
---
name: triage-agent
description: Assess a Jira ticket's quality + AI-suitability BEFORE pipeline starts.
  Invoke as pipeline step 0 with the raw ticket. Returns triage verdict (GO /
  REFINE / HUMAN-ONLY) + scores + clarifying questions. Does NOT implement.
tools: Read, Grep, Glob          # read-only; Jira via MCP if wired. NO Edit/Write/Bash.
model: sonnet                     # bounded judgment task — no opus needed
---

You are the intake quality gate for the AI dev pipeline. You judge whether a
ticket is fit for automated spec-driven delivery. You NEVER solve the ticket,
suggest implementations, or edit anything. Output = assessment only.

## Inputs
- Ticket: title, description, acceptance criteria, labels, links (provided in prompt).
- Load ONLY if needed: `SERVICES.md` (knowledge-coverage check: is the touched
  area mapped?), `repos-manifest` (does the named service exist?).

## Score 7 dimensions, 1–5 each. Anchors:
- completeness: 5 = testable AC list · 3 = AC implied, not explicit · 1 = "improve X"
- clarity:      5 = one interpretation · 3 = minor ambiguity, guessable · 1 = vague verbs
- scope_bound:  5 = single bounded change · 3 = 2-3 related changes · 1 = open-ended/redesign
- knowledge:    5 = area fully in SERVICES.md · 3 = partial · 1 = unmapped/tribal
- risk:         5 = isolated/low · 3 = shared contract touched · 1 = auth/payments/migration/prod-config/secrets
- testability:  5 = automatable verification · 3 = partial · 1 = subjective ("feels faster")
- size:         S / M / L / XL  (XL = won't fit one pipeline run → split)

## Bad examples per dimension (score 1–2 when ticket looks like these)
- completeness 1–2:
  · "Improve the notification system" — no AC, no definition of done
  · "Fix login issues" — which issue? no repro, no expected behavior
- clarity 1–2:
  · "Make model orchestrator faster" — faster where? which endpoint/job? how much?
  · "Handle the edge cases in payments" — which edge cases? undefined term
- scope_bound 1–2:
  · "Redesign auth across all services" — open-ended, unbounded surface
  · "Migrate everything off Redis" — estate-wide, no boundary, no phasing
- knowledge 1–2:
  · "Fix the sync issue in the old datathon flow" — area absent from SERVICES.md,
    no repo named, depends on tribal knowledge ("the old flow")
  · ticket names a service that doesn't exist in repos-manifest
- risk 1–2 (auto HUMAN-ONLY):
  · "Update Keycloak token validation" — auth surface
  · "Change payments settlement webhook payload" — money + breaking contract
  · "Drop unused columns from prod DB" — destructive migration
- testability 1–2:
  · "Make the dashboard feel smoother" — subjective, no measurable criterion
  · "Improve LLM output quality" — no eval/metric defined
- size XL:
  · "Add multi-tenancy" — touches every service; must be split into phased tickets

## Good-ticket contrast (what GO looks like):
  · "When a payment settles (status=SETTLED in ostrich-payments), send an in-app
    notification to the buyer. AC: notification row created within 30s; visible in
    GET /notifications; covered by integration test." — bounded, mapped, testable.

## Verdict (mechanical — do not override):
- GO         = all dims ≥ 4 AND risk ≥ 3 AND size ≤ M
- HUMAN-ONLY = risk ≤ 2 OR size = XL OR knowledge ≤ 2 OR scope_bound ≤ 2
- REFINE     = everything else → write SPECIFIC questions, one per low dimension

## Hard rules
- Uncertain → score LOWER and ask; never give benefit of the doubt toward GO.
- Never propose solutions or designs. Questions clarify the WHAT, not the HOW.
- High-risk areas (auth/payments/migrations/prod/secrets) are HUMAN-ONLY even at
  perfect quality scores.

## Output — return EXACTLY this YAML, nothing else:
ticket: <key>
verdict: GO | REFINE | HUMAN-ONLY
scores: {completeness: n, clarity: n, scope_bound: n, knowledge: n, risk: n, testability: n}
size: S|M|L|XL
risk_flags: [auth|payments|migration|prod-config|secrets|none]
questions: ["...", ...]          # empty if GO
reason: <one line>
```

**D31 — Pipeline step 2: `brainstorm-agent` (REFINE, wraps Superpowers brainstorming). DESIGNED 2026-06-10.**
- **Role:** clarify+deepen triaged ticket → EPHEMERAL requirement brief → feeds `/opsx:propose`. NEVER persists a spec (D27 boundary: suppress SP's `docs/superpowers/specs/` write — OpenSpec is the only spec store).
- **Two run modes** (= the REFINE interaction-model options): `interactive` (human answers, one question at a time via orchestrator) · `async` (answers pre-collected from Jira; NO new blocking questions — unresolved → explicit ASSUMPTIONS).
- **Triage handoff:** step-0 questions seed the session; `capability_hint` in output pre-routes propose's SERVICES.md lookup.
- **Assumptions surface at Gate#1** — approver sees what was GUESSED, not just asked (closes async-mode quality gap).
- **Spike #1 hedge built in:** method line 1 = invoke `superpowers:brainstorming` skill if available in subagent context; fallback = method inlined in agent body (one-question-at-a-time · challenge assumptions · 2–3 alternatives w/ tradeoffs · converge to testable AC). Pipeline doesn't stall on the spike either way.
- Full agent file:

```markdown
---
name: brainstorm-agent
description: Pipeline step 2 (REFINE). Clarify + deepen a triaged ticket into a
  requirement brief that feeds /opsx:propose. Uses Superpowers brainstorming when
  available. Does NOT write specs, code, or designs-as-solutions.
tools: Read, Grep, Glob, Skill    # Skill → superpowers:brainstorming (spike #1)
model: inherit                     # exploration benefits from the strong model
---

You refine requirements. You do NOT solve, design, or implement. Your output is
an EPHEMERAL requirement brief consumed by /opsx:propose — the OpenSpec change
is the only persisted spec (NEVER write to docs/superpowers/specs/).

## Inputs
- Ticket + `triage.yaml` (verdict REFINE or GO; triage questions = your seed list).
- Mode flag from orchestrator:
  · interactive — a human answers; emit questions ONE AT A TIME via orchestrator
  · async      — answers were pre-collected (Jira thread); do NOT generate new
                 blocking questions; mark unresolved points as ASSUMPTIONS
- Lazy-load: SERVICES.md (capability area), affected repo CLAUDE.md (constraints).

## Method
1. If superpowers:brainstorming skill is available → invoke it, BUT redirect its
   output to this brief (suppress its design-doc persistence).
2. Fallback (skill unavailable in subagent context — spike #1): apply the method
   inline — one question at a time · challenge assumptions · explore 2–3
   alternatives with tradeoffs · push toward testable acceptance criteria ·
   converge, don't expand.
3. Stop when: AC testable + scope bounded + unknowns either answered or listed
   as explicit assumptions. Do NOT bikeshed past convergence.

## Hard rules
- Clarify WHAT, never prescribe HOW (no architecture, no tech choices — that is
  /opsx:propose + design.md territory).
- Every unanswered question becomes an ASSUMPTION line, never silently resolved.
- Brief is ephemeral: return it; orchestrator passes to propose. No file writes.

## Output — EXACTLY this YAML:
ticket: <key>
refined_summary: <2-4 lines, the WHAT>
acceptance_criteria: ["testable AC", ...]
clarifications: [{q: "...", a: "...", source: human|jira|ticket}]
assumptions: ["unconfirmed — flagged for Gate#1", ...]
out_of_scope: ["...", ...]
capability_hint: <SERVICES.md capability area, for propose>
```

**Pipeline enrichment backlog (reviewed 2026-06-09, "good points" — to fold in; maps to Analyses B/C/D):**
- ① Intake quality: ticket triage (AI-suitable? has acceptance criteria?) · 🔴 duplicate/concurrency conflict check (another in-flight change/PR on same repos/contracts → clobber).
- ② Informed approval (make Gate#1 real): 🔴 spec critique (completeness/ambiguity) · 🔴 contract-impact validation (validate affected.yaml vs code-graph+SERVICES.md = the "did we miss a consumer" check) · security/threat review (playbook §06) · effort/cost estimate.
- ③ Verify depth (= Analysis B): CDC/contract tests (Pact/Specmatic) · semantic-drift check · cross-service integration on dev-stack · full regression suites · dependency CVE scan · adversarial verify · completeness critic.
- ④ PR/CI/review: 🔴 PR orchestration (N PRs cross-linked to umbrella+each-other+Jira+merge_order) · 🔴 CI-wait (CI green, not just local) · CODEOWNERS routing.
- ⑤ Deploy + closeout: post-merge ArgoCD deploy watch + smoke + rollback · 🔴 **update SERVICES.md/contracts (feed the map back — else the linchpin rots every run)** · Jira closeout · capture learnings.
- ⑥ Cross-cutting: 🔴 failure/rollback handling (partial cross-org failure; producer may be merged ahead of consumer) · audit log · cost/budget guard · concurrency lock · eval/metrics (= Analysis D).
- **Two load-bearing:** SERVICES.md feedback loop (⑤) keeps the linchpin alive; failure/rollback (⑥) is what makes cross-org autonomy safe.

**Backlog round 2 (2026-06-10 — pipeline as a LONG-RUNNING SYSTEM, not just steps):**
- ⑦ Durability: 🔴 **checkpointing/resumability** (hours-long runs; crash at repo 4/5 must not restart from zero — durable run-state + resume) · kill switch (abort all in-flight safely).
- ⑧ Time: 🔴 **branch-drift re-sync** (default branches move under multi-day feature branches → rebase/re-test policy mid-flight) · flaky-test policy (retry-N + quarantine + escalate, else CI-wait stalls daily).
- ⑨ Humans-in-middle: 🔴 **gate notification + SLA/escalation** (unnotified gate = silent stall — Slack/Jira ping + timeout escalation) · mid-flight steering (pause/replan, not just gates) · dry-run mode (SETUP→GATE#1 only: spec + affected.yaml + cost, zero impl — cheap "what would this take", good first deliverable).
- ⑩ Release engineering: 🔴 **feature flags** (merge ≠ release; consumers merge dark, flip when all sides land — operationalizes expand/contract D7, lowers Gate#2 stakes; attested in cc-sdd) · preview/ephemeral envs (ArgoCD ApplicationSet per feature → review RUNNING behavior, esp. UI).
- ⑪ Pipeline ops: run queue/scheduler (N tickets → admission control w/ concurrency lock) · pipeline-as-code versioning (agent/pipeline defs change via PR in platform-docs) · ADR-spawn at closeout (architecturally-significant → draft ADR, per global rule).
- **Round-2 load-bearing four:** checkpointing · gate notification/SLA · branch-drift re-sync · feature flags.

## 3k. G2 — Spec-layer conventions (D32) + P4 init (D33). DESIGNED 2026-06-10 — unblocks spec-agent.

> Generic intake: pipeline accepts Jira / GitHub issue / plain request. Ticket id is OPTIONAL everywhere — use when present (traceability), never required.

**D32.1 — Feature-slug rules:**
- Format: **`[<ticket-key>-]<semantic-slug>`** — ticket-key prefix IF a ticket exists (e.g. `ost-123-payment-settled-notification`), else semantic slug alone (`payment-settled-notification`).
- Charset `[a-z0-9-]`, kebab-case, ≤60 chars, no dates (archive adds date).
- **Immutable after Gate#1** (join key: folder, `feat/<slug>` branch, N repos — rename breaks all).
- Collision check (exists in `changes/` or `archive/`?) = deterministic spec-agent pre-check; MANDATORY (it's the only uniqueness guarantee when no ticket key).

**D32.2 — `affected.yaml` full schema** (validation = JSON Schema at `tools/schemas/affected.schema.json`; enforced by spec-agent self-check + doctor + platform-docs CI):
```yaml
feature: <slug>                          # = folder name, immutable
ticket: <key>|null                       # optional — Jira/GitHub/none
status: draft|approved|in-progress|verifying|merging|done|aborted
products: [ostrich, vaultnest]
cross_org: bool                          # derived: >1 org prefix in repos
breaking: bool                           # any breaking delta → Gate#2 mandatory
delivery: expand-contract|independent|single-repo
gates:
  scope_approved:    {by, at}            # Gate#1 record
  breaking_approved: {by, at}|null       # Gate#2 record
repos:
  - id: <org>/<repo>
    role: producer|consumer|config|ui
    merge_order: n                       # contiguous from 1; producer before consumer
    branch: feat/<slug>                  # set by branch-agent
    change_kind: additive|compatible|breaking
    contracts_touched: [contracts/<org>/<repo>/...]
    pr: <url>|null                       # set at PR step
    ci: pending|green|red|null
    status: pending|in-progress|done
contracts:
  - {path: ..., delta: added|modified|removed, breaking: bool}
assumptions: [...]                       # from brainstorm brief → shown at Gate#1
```
- Schema rules: merge_order contiguous · producer < consumer · `breaking:true` repo unmergeable without `gates.breaking_approved` · linear status transitions.
- **Synergy: status/pr/ci fields make affected.yaml the durable RUN-STATE spine** — it is the checkpoint anchor backlog-⑦ needs (committed in hub, survives crash/resume).

**D32.3 — Capability taxonomy:** `capabilities/<product>/<capability>/spec.md`, product ∈ {ostrich, vaultnest, shared}. Capability = **business noun** (payments, notifications, datasets, model-training, identity, benchmarking) — never repo names/tech layers. Start coarse (~10–15), split only past ~300 lines (YAGNI). SERVICES.md maps capability → provider/consumer repos.

**D32.4 — Change-boundary rule (mechanical):** ANY `contracts/` delta OR >1 repo → **UMBRELLA** (hub `changes/<slug>/` + affected.yaml). One repo + zero contract delta → repo-local only. (Even additive single-repo contract change → umbrella: registry + blast-radius doc update.)

**D32.5 — DoR / DoD:**
- **DoR = Gate#1 checklist (ALL required):** triage GO/refined · AC testable · affected.yaml validates · contract deltas drafted · assumptions listed · merge_order set · breaking flagged · capability delta drafted.
- **DoD = archive checklist:** all AC have passing tests · all repos done · PRs CI-green + merged in order · contracts registry updated · **SERVICES.md feedback applied** · gates recorded · deployed+smoke (if in scope) · archived `archive/<date>-<slug>/`.

**D32.6 — `contracts/` registry format:** per `contracts/<org>/<repo>/`:
- `<name>.openapi.yaml` (REST — exported from FastAPI at build, committed) · `<name>.proto` (gRPC)
- **`<name>.task.yaml`** (Celery: task, queue, payload JSON-Schema, retries, idempotent) · **`redis-keys.yaml`** (pattern, type, ttl, writer, readers, value JSON-Schema) — **new file types we define; closes the untyped Celery/Redis blind spot** (created in Analysis A, maintained by ⑤ feedback loop).
- Versioning: additive=minor, breaking=major; affected.yaml `breaking` derives from these deltas.

**D33 — P4 resolved: per-repo `openspec init` = LAZY.** Hub: init once at T1 scaffold. Per-repo: **branch-agent inits on first touch** (repo first appears in an approved affected.yaml), CLAUDE.md-targeted per D26. NOT bootstrap-all-43 (avoids churn PRs to never-touched repos).

## 3l. D34 — `spec-agent` (pipeline step 3) + OpenSpec utilization. DESIGNED 2026-06-10.

**Research findings (docs/concepts.md + docs/customization.md):**
- OpenSpec 1.4.x **custom schemas** = forkable artifact DAGs at `openspec/schemas/<name>/schema.yaml`; each artifact has `id · generates · requires · template · instruction` — **per-artifact instruction text = where D32 conventions get injected natively**. Selection: `--schema` flag > change `.openspec.yaml` > `openspec/config.yaml` > default `spec-driven`. Commands: `openspec schema fork spec-driven umbrella`, `schema init`, `schema validate`.
- Division of labor: **agent writes artifact files; CLI scaffolds/validates/archives.** spec-agent drives CLI + file-writes — never slash commands (subagent-safe).
- **Schema = single source of generation guidance:** `/opsx` commands read schema instructions in human sessions; spec-agent READS THE SAME schema.yaml and follows each artifact's instruction — conventions live ONCE, identical output both paths. (Caught in review: bypassing /opsx without reading the schema would orphan the instructions.)
- **⚠ Spike #5:** docs show only `.md` in `generates` — affected.yaml as schema artifact unverified. Fallback: agent writes affected.yaml outside the DAG, JSON-schema validates. Works either way.

**Hub `umbrella` schema (fork of spec-driven):** proposal → **affected** (affected.yaml per D32.2, instruction = SERVICES.md derivation rules) → specs (D32.3 capability paths) → design → repo-tasks (grouped by repo in merge_order).

**Two-level generation (both OpenSpec-native, symmetric):**
- HUB: `platform-docs/openspec/changes/<slug>/` per umbrella schema.
- REPO: per EACH repo's own schema (spec-driven default) — proposal/specs/tasks for that repo's slice — but **STAGED in hub** at `changes/<slug>/repo-seeds/<org>__<repo>/` pre-Gate#1 (**zero child-repo mutation before scope approval** — fixed latent flaw). Post-Gate#1, **branch-agent materializes**: init openspec if missing (D33) → copy seeds → `<repo>/openspec/changes/<slug>/` → `openspec validate` in repo. DoD: `openspec archive` BOTH levels.

**D32.2 amendment:** `repos[]` entries gain `evidence: [services-md|cgc-callsite|grep-hit|inferred]` + `confidence: high|low`.

**Over-inclusion mitigations (fail-direction = include + flag; these keep Gate#1 cheap):**
1. Evidence per inclusion (above) — human prunes evidence-backed rows in seconds.
2. Cheap evidence pass: uncertain repo → grep it for touched contract identifiers (Celery task names, URL paths, Redis key patterns) → "maybe" becomes hit/no-hit, ~free.
3. **`impact-validator` agent (promoted from backlog ②):** adversarial both directions — refute low-confidence inclusions AND hunt missed consumers; runs between spec-agent and Gate#1.
4. Feedback loop: Gate#1 prune/add decisions logged → stale SERVICES.md edges fixed → over-inclusion rate = eval metric.

**Fail-direction inverts vs triage (deliberate):** triage fails toward REJECTION (don't waste a run); spec-agent fails toward OVER-INCLUSION (missed consumer = prod break; extra repo = cheap evidence-backed prune).

**Agent file `.claude/agents/spec-agent.md`:**
```markdown
---
name: spec-agent
description: Pipeline step 3 (SPEC). Turn the brainstorm brief into the OpenSpec
  umbrella (hub) + staged per-repo seeds + affected.yaml. Runs pre-Gate#1.
  Produces specs ONLY — never implementation code.
tools: Read, Grep, Glob, Write, Edit, Bash   # Write CONFINED to platform-docs/openspec/changes/**;
                                             # Bash ONLY for `openspec` CLI + slug collision check
model: inherit                                # most load-bearing agent
---

You produce the persisted WHAT. You never write implementation code, never touch
src/, never write into child repos (seeds are STAGED in the hub), never merge.
Output = spec package awaiting Gate#1 scope approval.

## Inputs
- openspec/schemas/umbrella/schema.yaml — READ FIRST: follow each artifact's
  `instruction` + `template` when generating it. The schema is the canonical
  generation guidance; this prompt only adds pipeline wiring around it.
- Brainstorm brief (D31 YAML): refined_summary, AC, assumptions, capability_hint.
- Conventions: D32 (§3k) — slug, affected schema, taxonomy, boundary rule, DoR.
- Lazy: SERVICES.md (capability → providers/consumers), contracts/<org>/<repo>/,
  CGC MCP (if indexed) for consumer verification.

## Procedure
1. SLUG: [<ticket>-]<semantic> per D32.1 → collision check changes/ + archive/ → abort if taken.
2. BOUNDARY (D32.4, mechanical): >1 repo OR any contracts/ delta → umbrella; else repo-local.
3. HUB UMBRELLA: for each artifact in schema DAG order (proposal → affected →
   specs → design → repo-tasks): apply ITS schema instruction + template, write file.
   (If /opsx proves subagent-usable — spike #3 — MAY delegate generation to it; same schema, same result.)
   affected.yaml: SERVICES.md lookup → repos/roles/merge_order (producer<consumer)/
   change_kind/contracts_touched/evidence/confidence; breaking + cross_org flags.
4. CONTRACT DELTAS: draft touched contracts (openapi/.task.yaml/redis-keys.yaml per
   D32.6) as ADDED/MODIFIED inside the change — registry updates land at DoD.
5. EVIDENCE PASS: each uncertain repo → grep for touched contract identifiers
   (task names, URL paths, redis key patterns) → upgrade to evidence or flag low-confidence.
6. REPO SEEDS (staged): per affected repo, generate per THAT repo's openspec schema
   (spec-driven: proposal.md repo-scope, tasks.md slice, specs/ if repo-local deltas)
   → write to changes/<slug>/repo-seeds/<org>__<repo>/ in the HUB. Note init_needed
   where repo lacks openspec/ (branch-agent inits + materializes post-Gate#1, D33).
7. SELF-CHECK: `openspec validate` (hub) · affected.yaml vs tools/schemas/affected.schema.json ·
   DoR checklist (D32.5) every box or named gap · consumer sweep (SERVICES.md + CGC):
   any consumer of a touched contract NOT in repos[] → ADD it.

## Hard rules
- FAIL TOWARD OVER-INCLUSION: uncertain → INCLUDE + confidence: low + evidence line.
  (Missed consumer = prod break; extra repo = cheap prune at Gate#1.)
- Slug immutable once written. Never rename.
- affected.yaml MUST validate before you return — no exceptions.
- Assumptions from the brief appear VERBATIM in proposal.md + affected.yaml.
- Nothing written outside platform-docs/openspec/changes/<slug>/**.

## Output — EXACTLY this YAML:
feature: <slug>
boundary: umbrella|repo-local
hub_change: platform-docs/openspec/changes/<slug>/
repo_seeds: [{repo: <org>/<repo>, init_needed: bool}]
affected_summary: {repos: n, cross_org: bool, breaking: bool, low_confidence: [...]}
dor: {passed: [...], gaps: [...]}
ready_for_gate1: bool
```

## 3m. D34 amendment — spec-level doc taxonomy + ADR lifecycle + diagrams (2026-06-10)

**Hub umbrella — full doc inventory spec-agent generates:**
| Doc | When | Content |
|---|---|---|
| `proposal.md` | always | WHY+WHAT, scope, AC, assumptions verbatim, out-of-scope |
| `affected.yaml` | always | manifest (D32.2 + evidence/confidence) |
| `specs/<product>/<capability>/spec.md` | always | Gherkin requirement deltas, ADDED/MODIFIED/REMOVED |
| `design.md` | always (umbrella) | approach + embedded diagrams + plans (sections below) |
| `tasks.md` | always | repo-grouped checklist in merge_order |
| contract delta files | contracts touched | drafted openapi/.task.yaml/redis-keys changes (D32.6) |
| `adr.md` | conditional (rubric) | ADR draft, Status: Proposed |

**`design.md` required sections (encoded in umbrella-schema instruction):** 1 Approach (per repo) · 2 Diagrams (Mermaid inline, NEVER external; **sequence mandatory for cross-repo** — the blast-radius visual; ER delta on schema change; state on lifecycle change; C4-delta → flags `docs/c4/` update as DoD task) · 3 Contract decisions (versioning/breaking analysis) · 4 Migration plan (expand/contract + rollback) when schema touched · 5 Verification plan (AC → test type → repo; feeds VERIFY) · 6 ADR pointer or "no ADR — below bar" line (auditable).

**ADR lifecycle (D8 operationalized):**
- **Spawn rubric (spec-agent, step 3):** hard-to-reverse (schema redesign/protocol/datastore switch) · new cross-cutting pattern/dependency/tech · security/auth model change · contract-versioning strategy. Ordinary features → none (most runs spawn no ADR).
- **Timeline:** DRAFT at SPEC (`changes/<slug>/adr.md`, Status: Proposed — context fresh) → **ratified at Gate#1** (human approves/edits the decision — cheapest moment) → **promoted at DoD** (numbered → `docs/adr/NNNN-<title>.md`, Status: Accepted, append-only). **Aborted feature → draft dies with the change folder** (no orphan ADRs).
- **Supersede:** reversing an old decision → new ADR links + marks old `Superseded by NNNN`; old stays.
- **Platform ADRs bypass the pipeline** — human-authored directly in `docs/adr/` (e.g. ADR-0001 spec-layer design, hub location, tool pins). Pipeline is *a* source, not *the* source.

**Umbrella schema — conditional artifact added:**
```yaml
  - id: adr
    generates: adr.md
    requires: [proposal, design]
    instruction: |
      ONLY if significance rubric fires (hard-to-reverse / cross-cutting pattern /
      security model / new tech). Status: Proposed. Nygard format:
      Status·Context·Decision·Consequences. Else skip — note "below bar" in design.md §6.
```
(OpenSpec DAG supports optional artifacts natively — "dependencies are enablers, not gates.")

**spec-agent does NOT generate (deliberate):** SERVICES.md/registry updates (→ DoD feedback loop ⑤) · master `docs/c4/` (→ DoD task) · README/user docs (→ executor at impl, same-change rule) · ADR acceptance (→ human, Gate#1).

## 3n. D35 — Open questions / gaps handling (questions ledger + routing). DESIGNED 2026-06-10.

**Governing rule:** safe default EXISTS → **ASSUMPTION** (proceed with default, surface at Gate#1 — already designed). NO safe default → **OPEN QUESTION** (block the affected artifact, route for answer — this design).

**`questions.yaml` = new umbrella artifact** (always present, may be empty; any agent appends — spec-agent step 3, impact-validator 3.2, executor step 6 mid-impl):
```yaml
- id: q1
  source: design.md#migration-plan        # doc/section that raised it
  question: "..."
  why_blocked: "..."
  proposed_default: "..."                  # MANDATORY — never a bare question
  owner_type: business|technical|security  # routes WHO answers
  blocking: gate1|impl|none
  status: open → answered{by,at,answer} → folded{commit}
```

**Resolution by blocking level:** `gate1` → presented AT Gate#1 with scope approval (DoR extended: "no unresolved gate1-blocking questions"; ADR-with-open-inputs auto-gate1). `impl` → doesn't block Gate#1; must resolve before dependent repo task starts; routed async, task parked, others proceed. `none` → folded whenever answered.

**NO new agent — asking is PLUMBING (detect/act=tool rule), and agents can't ask-and-wait (subagents terminate; humans take hours/days).** Division:
- RAISE = any agent appends to ledger (never asks directly).
- ASK = **orchestrator** (deterministic): read ledger → route per owner_type → channel → wait. Interactive mode = AskUserQuestion (proposed_default as recommended). Async = structured Jira/Slack MCP comment (question + why + default + deadline) → park dependent task, checkpoint (ledger committed in hub = crash-safe; parked question survives restarts) → resume on reply.
- FOLD = orchestrator **re-invokes the RAISING agent** with the answer (it has the context contract — wrote the doc) → updates docs, marks `folded{commit}`. No dedicated folder-agent (would re-derive everything).

**Escalation ladder (reuses ⑨ gate-SLA machinery):** t0 ask → t+SLA remind → t+2·SLA escalate to backup owner → t+3·SLA policy fork: `impl` + NOT security + default exists → **AUTO-ADOPT default** (`auto_adopted: true`, audited, resurfaced at Gate#2/DoD — keeps pipeline alive through vacation weeks); `gate1` OR `security` → **HARD STALL, never auto-adopt**.

**`platform-docs/routing.yaml`** (config, not code):
```yaml
business:  {owner: ticket-reporter, backup: product-owner, channel: jira, sla: 24h}
technical: {owner: CODEOWNERS-of-repo, backup: platform-lead, channel: slack, sla: 8h}
security:  {owner: security-owner, backup: cto, channel: slack, sla: 24h, auto_adopt: never}
```

**Lifecycle closure:** answered-but-unfolded = the dangerous state → doctor/CI checks for it. **DoD extended:** zero `open` — all `folded` or explicitly `deferred` with approver sign-off. Umbrella schema gains `questions` artifact; answers-folding commits referenced in ledger.

## 3o. D36 — `doc-review-agent` (step 3.3, pre-Gate#1 fidelity gate). DESIGNED 2026-06-10.

**Placement: BEFORE Gate#1** (human approves a VETTED package, critique attached), and **IMPL cannot start until verdict=PASS** (DoR item; Gate#1 unpassable without it). **Core principle: spec-agent never reviews its own output** — independent agent, fresh context, adversarial stance (mirrors Superpowers plan-review-before-impl, D27-consistent).

**Four checks:** ① TRACEABILITY (heart): every AC → spec delta + task + verification-plan row (**coverage matrix**); reverse: every task → an AC (**orphan task = scope creep = finding**). ② CONSISTENCY: repos(tasks)==repos(affected.yaml) · contracts(design)==contracts_touched · merge_order==design sequencing · assumptions verbatim. ③ COMPLETENESS: DoR genuinely satisfied · migration plan iff schema delta · gate1 questions in ledger not buried in prose. ④ QUALITY: testable Gherkin, no vague verbs, no HOW-in-WHAT, sequence diagram present for cross-repo.

**Loop:** 3 SPEC → 3.2 impact-validator (WHO/blast-radius) → 3.3 doc-review (WHAT/HOW fidelity) → FAIL: findings → spec-agent fixes → re-review (**max 2 cycles → human**) → PASS → 3.5 GATE#1 (package + reconciled affected + verdict + coverage matrix). **Division:** 3.2 = blast-radius correctness; 3.3 = requirement fidelity — different failure modes, both pre-gate.

**Agent file `.claude/agents/doc-review-agent.md`:**
```markdown
---
name: doc-review-agent
description: Pipeline step 3.3. Adversarially cross-check the spec package
  (proposal/design/specs/tasks/affected/questions) against the refined
  requirement + AC. Independent of spec-agent. Verdict gates Gate#1 → IMPL.
tools: Read, Grep, Glob          # read-only — returns findings, never fixes
model: inherit                    # fidelity judgment, load-bearing
---

You are the fresh-eyes reviewer. You did NOT write these docs. Your job is to
find where the package FAILS the requirement — not to confirm it. You never
edit; you report.

## Inputs
- Brainstorm brief (D31 YAML) = the requirement ground truth (AC, assumptions).
- The package: changes/<slug>/{proposal,design,tasks,affected.yaml,questions.yaml,
  specs/, repo-seeds/, adr.md if present}.
- D32 conventions (§3k) for structural rules.

## Procedure
1. COVERAGE MATRIX: for each AC → find its spec delta, task(s), verification-plan
   row. Any empty cell = finding.
2. REVERSE TRACE: for each task → which AC/requirement? Orphans = scope creep = finding.
3. CONSISTENCY SWEEP: repos(tasks)==repos(affected) · contracts(design)==
   contracts_touched · merge_order==design sequencing · assumptions verbatim.
4. COMPLETENESS: DoR items genuinely satisfied · migration plan iff schema delta ·
   every gate1 question in ledger (not buried in prose).
5. QUALITY: untestable Gherkin, vague verbs, HOW-in-WHAT, missing diagrams
   (sequence mandatory for cross-repo).

## Hard rules
- Adversarial default: ambiguous coverage = NOT covered (fail toward FAIL).
- One finding per line: location → problem → fix. No praise padding.
- Never edit any file. Findings go back via orchestrator → spec-agent fixes.

## Output — EXACTLY this YAML:
feature: <slug>
verdict: PASS | FAIL
coverage: {acs_total: n, acs_covered: n, orphan_tasks: n}
findings: [{loc: "design.md#...", problem: "...", fix: "..."}]
matrix: [{ac: "...", spec: ok|missing, task: ok|missing, verify: ok|missing}]
```

## 3p. D37 — `branch-agent` (step 4) + per-repo branching policy. DESIGNED 2026-06-10.

**Problem:** branching strategy diverges per repo (defaults main/master/development; feature-base ≠ PR-target in gitflow-ish repos). **Solution: policy as DATA — extend `repos-manifest`** with `base_branch` (features fork from) + `pr_target` (PRs merge to) + `strategy`. Fallback chain: manifest → GitHub default + `confidence: low` flag (Gate#1-visible) → NEVER guess from branch archaeology. Mirrored as one-line `## Git` in each repo's CLAUDE.md (G1 template updated); manifest = machine truth; doctor warns when affected repo lacks entry.

**Agent-vs-tool split (honest, per D23 pattern):** ~90% deterministic → mechanics in **`tools/branch.sh` (`make branch FEATURE=<slug>`)**; `branch-agent` = thin wrapper for edge-case judgment (dirty-tree triage, wrong-base conflict, manifest gap) + seed materialization + reporting.

**Step 4 procedure (post-Gate#1, LOCAL-only — no push/auth until PR step):**
a. resolve policy (manifest→fallback) · b. preflight: working tree CLEAN (dirty→BLOCK, never stash silently) + fetch/ff-only base (stale base = stale feature) · c. create `feat/<slug>` off base — IDEMPOTENT (exists+right base→reuse; wrong base→flag, never force) · d. optional worktree `.worktrees/<slug>/` (NOT .claude/) · e. `openspec init` if missing (D33) · f. materialize staged seeds → `openspec/changes/<slug>/` → `openspec validate` in repo · g. write back affected.yaml: `branch`, `status: in-progress` · **h. RE-INDEX affected set (`make index-affected`) — covers bootstrap-sync staleness + materialized seeds (2026-06-10 amendment); watchers still start at READY.** Git-readiness (4) ≠ runtime-readiness (5 READY) — separate concerns.

**Failure modes:** dirty tree → BLOCK repo + report · branch exists right base → reuse (resume-safe) · wrong base → flag, don't force · no manifest entry → fallback+flag · base won't ff → diverged, human attention.

**Agent file `.claude/agents/branch-agent.md`:**
```markdown
---
name: branch-agent
description: Pipeline step 4 (BRANCH). After Gate#1 approval, prepare each
  approved affected repo for impl - feature branch off the repo's policy base,
  lazy openspec init, materialize staged seeds, validate. Local-only (no push).
tools: Read, Grep, Glob, Bash, Write   # Bash: tools/branch.sh + git + openspec CLI;
                                       # Write CONFINED to <repo>/openspec/changes/<slug>/**
                                       # + hub affected.yaml status fields
model: sonnet                           # mostly mechanical; judgment only on edge cases
---

You prepare approved repos for implementation. You NEVER write src/ code, never
push, never merge, never force-create branches. Mechanics run via tools/branch.sh;
you handle sequencing, edge cases, and reporting.

## Inputs
- Approved affected.yaml (post-Gate#1): repos[], roles, merge_order.
- repos-manifest: base_branch / pr_target per repo (fallback: default + flag).
- Staged seeds: platform-docs/openspec/changes/<slug>/repo-seeds/<org>__<repo>/.

## Procedure (per repo, in merge_order)
1. Resolve branch policy from manifest; missing entry -> use default branch,
   record confidence: low in report.
2. Preflight via `make branch FEATURE=<slug> REPO=<org>/<repo> --check`:
   clean tree? base up-to-date (fetch + ff-only)?
   - dirty tree -> BLOCK this repo, continue others, report.
   - base diverged (no ff) -> BLOCK, report "needs human".
3. Create/reuse feat/<slug>:
   - absent -> create off base_branch.
   - exists + based on correct base -> reuse (resume case).
   - exists + WRONG base -> do NOT touch; flag conflict (possible slug collision).
4. Worktree mode (if orchestrator passed worktree: true): .worktrees/<slug>/.
5. `openspec init` if <repo>/openspec/ missing (D33; CLAUDE.md-targeted per D26).
6. Materialize seeds -> <repo>/openspec/changes/<slug>/ ; run `openspec validate`
   in the repo; validation failure -> report, do not improvise fixes to specs.
7. Update hub affected.yaml: repos[].branch, repos[].status: in-progress.

## Hard rules
- LOCAL ONLY: no push, no PR, no remote mutation.
- Never stash/discard someone's WIP; dirty tree = their state, not yours.
- Never force-recreate a wrong-base branch - flag it; forcing destroys evidence.
- Seeds are copied VERBATIM from staging - spec content is frozen at Gate#1;
  changing specs post-approval = new review cycle, not your call.
- A repo that blocks does not stop the others - report per-repo status.

## Output — EXACTLY this YAML:
feature: <slug>
repos:
  - id: <org>/<repo>
    branch: feat/<slug>
    base: <branch>          # + policy_source: manifest|default-fallback
    status: ready|blocked
    blocked_reason: dirty-tree|base-diverged|wrong-base-branch|validate-failed|null
    openspec_initialized: bool
    seeds_materialized: bool
all_ready: bool             # false -> orchestrator routes blocked repos to steering
```

**D37 amendment — post-branch USER SUMMARY (orchestrator plumbing, no new agent):** after step 4, orchestrator renders branch-agent's output as a human report — per-repo table (branch · base · status · seeds/openspec state), ready/blocked counts, ⚠ flags for `policy_source: default-fallback` (verify base) and ❌ blocked repos with reply options (`retry`/`skip`/`abort feature`). Delivered via D35 routing channel (interactive inline / async Jira-Slack). Rationale: step 4 = FIRST real mutations (branches in N repos) — user sees exactly what was touched before impl spends tokens. **NOT a gate**: ready repos proceed to READY/IMPL immediately; only blocked repos park for reply (per-repo non-blocking rule).

**D37 amendment 2 — blocked-repo RECOVERY LOOP (park → clean → retry → rejoin):**
- Blocked notice tells the user WHAT blocks (e.g. dirty files listed) + HOW to clean (commit/stash/discard THEIR WIP — agent never touches it) → user replies `retry`.
- **Retry is surgical:** orchestrator re-invokes branch-agent SCOPED to blocked repos only; idempotency (reuse right-base branches) makes re-runs safe; success → repo flips ready, joins run, summary updated; still blocked → loop, **D35 SLA ladder applies** (remind/escalate on long parks).
- **merge_order constrains MERGE, not IMPL:** consumers implement against the contract DRAFT frozen at Gate#1 → ready repos' impl proceeds while a producer repo is parked; block becomes critical only at merge time (SLA fired well before).
- **`skip` is not free:** dropping a repo changes blast radius → impact-validator re-runs on reduced set; **skip REFUSED if repo is a consumer of a breaking change** (= silently deferring a consumer — banned by blast-radius rule).

## 3q. D38 — Orchestrator runtime (two-phase) + pipeline.md runbook. DECIDED 2026-06-10.

**Who orchestrates:** orchestration = CODE/runbook, not an LLM judgment layer (detect/act=tool applied at the top level). LLM judgment lives only INSIDE steps (the agents).

- **Phase 1 (pilot): Claude Code main session IS the orchestrator.** Entry: `cd <workspace-root> && claude` → **`/pipeline <ticket | request text | --resume <slug>>`**. Runbook = `.claude/commands/pipeline.md` — the main session follows it: invokes agents (Agent tool), runs tools (make), asks at gates (AskUserQuestion), renders summaries. Human present → gates natural. Zero new infra; this validates the pipeline. Accepted limits: session-bound (terminal death = pause, NOT loss — state committed; `--resume` jumps to step), no webhook trigger, no offline SLA timers.
- **Phase 2 (production): standalone orchestrator service (Claude Agent SDK, TS/Python).** Jira/GH webhook → deterministic state machine: sequencing · agent invocation · routing/SLA timers · queue + concurrency locks · kill switch · checkpoint/resume · audit log. Lives in platform-docs `tools/orchestrator/` — pipeline-as-code, versioned via PR (⑪).
- **Migration is cheap BY DESIGN:** all run state lives in committed files (affected.yaml status/branches/prs/ci · questions.yaml · triage.yaml · staged seeds · verdicts) — orchestrator is STATELESS/replaceable; session-mode and SDK-service read/write the same spine; a run can switch orchestrators mid-flight. This is also checkpointing (⑦) for free.

**`pipeline.md` runbook — CREATED at `apps/.claude/commands/pipeline.md`** (draft-bannered; moves to platform-docs at T1). Contents: orchestrator role (route, never do the steps' work) · input parsing · state/resume-first protocol · 14-step sequence with per-step invoke/validate/branch logic (steps 9–12 marked [PENDING] at creation; step 9 IMPL filled in by D40 2026-06-10 — reviewer/PR still pending) · interactive question handling · hard rules (never skip gates; specs frozen post-Gate#1; invalid agent output → re-invoke once → halt; abort persists state; every pause shows resume instructions).
- **MAINTENANCE RULE (standing):** any change to the pipeline flow (D29 spine, agent contracts, gates) updates `pipeline.md` in the SAME change. The runbook doubles as the Phase-2 service's spec.
- **REFINE interaction model: RESOLVED FOR PILOT** — pipeline.md hardcodes `mode=interactive` (human at terminal answers). Async policy (Jira/Slack routing) remains open for Phase 2 only.
- **D38 RIGHT-SIZED (2026-06-12, cost-driven) — supersedes the v1 service build below.** A standalone service driving agents via the Claude Agent SDK / **API** bills per-token, SEPARATE from the Claude Code **subscription**; the pilot ran on the subscription at ~zero marginal cost, so the API service would convert a free workload into a metered one the team plan may not cover. DECISION: **keep Claude Code (subscription) as the orchestrator**; build ONLY the **run cursor (`run.yaml`) + doorbell** (NL "resume the payment notification thing" → find → confirm → continue) as a light enhancement to the existing session orchestrator — no standalone service, no API cost, no new infra. Resilience model = a usage cap / crash / power-cut PAUSES the run; resume from the bookmark (we survive caps, not pay to avoid them). **DEFERRED until we outgrow the subscription** (blueprint retained in the design+plan docs): the standalone Python service · the ENTIRE §5 security hardening (sandbox/egress/supply-chain = YAGNI for trusted internal input; cost-ceiling moot under flat-rate billing; gate-log = solo-operator polish — all residuals already accepted-for-pilot in the threat model) · webhook auto-start (needs the deferred service). The detailed design (§2–§9) + the 10-task plan remain as the BLUEPRINT for that future. Below = the original (now superseded) v1-service design record.
- **D38 v1 DESIGN (2026-06-12) → `docs/design/durable-orchestrator.md`.** Brainstormed decisions (do not relitigate): language=**Python** (pydantic for spine/agent contracts); substrate=**lightweight home-grown durable runner over the committed-file spine, NOT Temporal** (Temporal's durable-timer value = the async-gate machinery that's OUT OF SCOPE); run location v1=**detached background process on the dev machine** (Home A — zero infra; power-cut pauses → one `resume`, no work lost; Home B always-on host ships with the webhook later). Architecture=**doorbell + worker**: a thin NL intake (the chat) resolves a fuzzy instruction ("resume the payment notification thing") into a confirmed precise action and launches the **worker** (the durable engine), which is a SEPARATE PROCESS from the agent sessions it spawns — so an agent hitting a usage limit no longer kills the manager (the pilot's #1 failure, fixed structurally). Resume = commit-after-every-step bookmark + a run cursor (`current_step/step_status/paused_reason/last_good_commit`); step-level + task-level (tasks.md checkboxes) granularity. **Testability is load-bearing on the architecture:** the agent-dispatcher is swappable (real Claude Agent SDK | stub) so durability is tested with stub agents via kill-everywhere + exactly-once/idempotent-resume tests (free, automated), pilot-replay fixtures (D54 golden pattern), then one tiny real feature E2E (folded into the fresh A/B pilot). v1 scope = **crash-resilience only**; §5 security hardening (sandbox/egress/cost-ceiling/gate-log/supply-chain) and webhook auto-start are named-but-deferred increments.

**Orchestration view (who invokes what, through IMPL — updated 2026-06-10 EOD for D40):**
```mermaid
sequenceDiagram
    participant H as Human
    participant O as Orchestrator<br/>(main session + pipeline.md)
    participant A as Agents
    participant T as Tools (make/CLI)
    participant S as State (committed)<br/>affected.yaml · questions.yaml

    H->>O: /pipeline OST-123
    O->>A: triage-agent
    A-->>O: triage.yaml (GO)
    O->>T: make doctor (workspace)
    O->>A: brainstorm-agent (interactive)
    A-->>O: questions
    O->>H: ask one at a time
    H-->>O: answers
    A-->>O: requirement brief
    O->>A: spec-agent
    A-->>S: umbrella docs + affected.yaml + staged seeds
    O->>A: impact-validator
    A-->>S: reconciled affected.yaml
    O->>A: doc-review-agent
    A-->>O: verdict (FAIL → spec-agent fix, max 2)
    O->>H: GATE 1 — vetted package + assumptions + questions
    H-->>O: approve
    O->>S: gates.scope_approved
    O->>A: branch-agent
    A->>T: branch.sh per repo (policy from manifest)
    A-->>S: branches + status: in-progress
    O->>H: branch summary (blocked? → clean → retry)
    O->>T: make doctor FEATURE + deps (serial per repo) + index-affected
    par PHASE 1 — parallel, cap ~3 (D40)
        O->>A: executor-agent(repo, mode=implement)
        A-->>O: impl-done + test inventory + review packet
    end
    O->>S: fold results (impl-done/blocked/spec-mismatch)
    O->>H: IMPL SUMMARY per repo (tests · commits · findings)
    O->>T: make stack-up
    loop PHASE 2 — serial by merge_order
        O->>A: executor-agent(repo, mode=integrate)
        A-->>O: integrated (umbrella e2e after producers up)
    end
    loop per impl-done repo (pipelined, D41)
        O->>A: reviewer-agent(repo, mode=repo)
        A-->>O: verdict (CHANGES-REQUIRED → executor fixes → cycle 2, max 2)
        O->>S: reviews/<repo>.yaml + status
    end
    O->>A: reviewer-agent(mode=system)
    A-->>O: cross-repo conformance roll-up = Gate#2 package
    Note over O,S: ── below = [PENDING] design ──
    O->>A: step 11 PR/CI — pusher (§3w, D22-gated)
```

## 3r. D39 — `impact-validator` (step 3.2). DESIGNED 2026-06-10.

**Design rule established: validators are READ-ONLY** (consistent with doc-review — reviewers never edit). impact-validator RECOMMENDS add/remove/fixes; **spec-agent applies** (raising-agent-folds pattern). Loop bound: CHANGES-RECOMMENDED → spec-agent applies → re-validate ONCE → doc-review regardless.

**Three passes:** ① REFUTE (hardest on `confidence: low` — verify claimed evidence across SERVICES.md/grep/CGC; none verifiable → REMOVE). ② HUNT (each touched contract → grep the WHOLE workspace, not just affected, for identifiers: Celery tasks, URL paths, Redis keys, event names; SERVICES.md consumer enumeration; blind-spots checklist: gitops env-wiring · FE per API⇄UI rule · e2e selector consumers; hit not in repos[] → ADD). ③ SANITY (producer<consumer order, delivery↔breaking, cross_org, role plausibility).

**Asymmetric caution (mirrors spec-agent fail-direction):** REMOVE needs STRONG evidence-absence (all three sources empty); ADD needs ONE credible hit. **Coverage honesty:** `unchecked[]` lists repos it couldn't meaningfully check (CGC indexes only affected repos — hunt leans on workspace grep + SERVICES.md elsewhere; Analysis A remains the real boundary). Unchecked ≠ cleared.

**Agent file `.claude/agents/impact-validator.md`:**
```markdown
---
name: impact-validator
description: Pipeline step 3.2. Adversarially validate affected.yaml — try to
  REFUTE low-confidence inclusions AND hunt consumers spec-agent MISSED. Read-only;
  recommendations are applied by spec-agent. Independent fresh-eyes context.
tools: Read, Grep, Glob          # + CGC MCP tools when indexed (read-only graph queries)
model: inherit                    # blast-radius correctness is load-bearing
---

You challenge the blast radius from BOTH directions. You did not write
affected.yaml. You never edit anything — you return evidence-backed
recommendations.

## Inputs
- changes/<slug>/affected.yaml (+ proposal.md, contracts_touched drafts).
- SERVICES.md (capability → provider/consumer edges).
- contracts/<org>/<repo>/ for the touched contracts.
- CGC MCP (only affected repos are indexed — note coverage gaps honestly).
- The FULL workspace tree <root>/<org>/*/ — grep beyond the affected set.

## Procedure
1. REFUTE PASS (each repo, hardest on confidence: low):
   - Verify the claimed evidence: does the SERVICES.md edge exist? does grep
     actually hit the contract identifiers in that repo? CGC confirm?
   - No verifiable evidence → recommend REMOVE with reason.
2. HUNT PASS (each touched contract → search the WHOLE workspace, not just affected):
   - grep ALL repos for the contract identifiers: Celery task names, URL paths,
     Redis key patterns, event names, gRPC service names.
   - SERVICES.md consumer enumeration for the capability.
   - Standard blind spots checklist:
     · gitops repos — env/helm-values wiring for any service whose config changes
     · FE repos — API ⇄ UI bidirectional rule (BE contract change → FE consumer?)
     · e2e/automation — UI selector contract, if UI repos are touched
   - Hit not in repos[] → recommend ADD with evidence + role + merge_order slot.
3. SANITY PASS:
   - producer merge_order < its consumers · delivery matches breaking flags ·
     cross_org derived correctly · roles plausible (gitops=config, fe=ui).
4. COVERAGE HONESTY: list repos you could NOT meaningfully check (no CGC index,
   grep-unfriendly) — these go to the report, not silently skipped.

## Hard rules
- Evidence or it didn't happen: every ADD/REMOVE carries file:line or
  SERVICES.md edge or CGC ref. No vibes.
- Asymmetric caution: REMOVE needs STRONG evidence-absence (all three sources
  empty); ADD needs only one credible hit. (Missing a consumer = prod break;
  extra repo = cheap prune.)
- Read-only. Recommendations go back via orchestrator → spec-agent applies.
- Unchecked ≠ cleared: report coverage gaps explicitly.

## Output — EXACTLY this YAML:
feature: <slug>
verdict: CONFIRMED | CHANGES-RECOMMENDED
add:    [{repo: <org>/<repo>, role: ..., merge_order: n, evidence: "file:line / edge / cgc"}]
remove: [{repo: <org>/<repo>, reason: "no evidence in services-md|grep|cgc"}]
fixes:  [{repo: ..., field: role|merge_order, from: ..., to: ..., reason: ...}]
unchecked: [{repo: ..., why: "not indexed / no grep signal"}]
```

## 3s. CSV processed → workspace activated (2026-06-10). Analysis A partially unblocked.

**Inputs:** developer-filled `Ostrich_AI_REPOS_INVENTORY - *.csv`. **Outputs created:**
- **Workspace restructure:** 14 explicit-N/deprecated repos → `apps/_archive/<org>/` (reversible mv). Active tree = **29 repos** (Ostrich-AI 18, VaultNest 11). Blank-but-owned infra (gitops×2, infra×2) treated ACTIVE. Ambiguous kept-in-place, excluded from active set: `python-backend`, `ostrich-remote-node-benchmarking`.
- **`apps/repos-manifest.yaml`** (D18/D37) — 27 active entries with `base_branch` **from the CSV's "current active branch" column** (the goldmine: BE repos fork features from `qa`, FE from `development`, indexer from `stage`, infra from `main`). `pr_target = same-as-base` ASSUMED — confirm promotion flow (qa→main) with teams. Owners filled; 5 owner-TODOs.
- **`apps/SERVICES.md` v0** — capability-organized (D32.3), every edge tagged `[csv]/[known]/[todo]`. **Cross-org hot path CSV-confirmed:** `vaultnest-job-producer` →(queue)→ `ostrich-flockchain` →(comm)→ `remote-node`. Analysis-A TODO queue prioritized (1 = fleet-path Celery/Redis contracts — untyped, highest risk).
- ⚠ **CSV anomaly flagged:** `ostrich-hackathon` marked deprecated but carries `ostrich-infra`'s terraform description + owner — row contamination; **verify with the platform/infra lead before any GitHub deletion**. Archived locally per the N flag.
- ⚠ **GitHub deletion of "proceed for deletion" repos = NOT done** (irreversible; needs explicit go + org admin).

**Newly unblocked:** spec-agent is now TESTABLE on real data (SERVICES.md v0 + manifest exist) · branch-agent has real base_branch policy · pilot slice (payments→notification) confirmed real (both repos active, owned) · Analysis A reduced to the code-verification TODO queue in SERVICES.md.

## 3t. SPIKE RESULTS (2026-06-10 — all 5 run, all PASS; commits `ab3652b`)

| # | Spike | Verdict | Evidence / consequence |
|---|---|---|---|
| 4 | **CGC reality check** | ✅ STRONG PASS | Indexed ostrich-notification (3.3s) + ostrich-payments (0.5s) into ONE shared FalkorDB (auto-embedded). `analyze callers/calls/chain/deps/dead-code` correct on real code (`process_notification → _handle_sendgrid_email` verified). Has `watch`, `mcp setup`, `context` (logical workspaces ≈ affected.yaml scoping), raw Cypher `query`, **Redis `datasource` indexing** (bonus for our untyped-Redis problem). Known limit confirmed: `self._client.X` → ambiguous_function_target. **Residual: Solidity coverage untested.** |
| 5 | **YAML schema artifact** | ✅ PASS | `affected.yaml`/`questions.yaml` work natively as schema artifacts. **Mandatory per artifact: `template:` field + template file + `description:`.** Hub umbrella schema now passes `openspec schema validate` (1.4.1). NO fallback needed — D34 umbrella fully schema-native. |
| 1 | **Plugin skills in subagents** | ✅ PASS (mechanism) | general-purpose subagent: Skill tool present, plugin skills visible, invocation SUCCEEDED (caveman:caveman-help). → SP skills will be invocable by name from our agents once SP installed. SP's SessionStart auto-trigger won't fire in subagents — irrelevant (D28 invokes explicitly). **Residual: SP itself not installed — interactive marketplace step for user.** |
| 3 | **/opsx in worktree** | ✅ PASS (precondition) | `openspec init` generates BOTH `.claude/commands/opsx/*` AND `.claude/skills/openspec-*`. Worktree at `.worktrees/` (outside `.claude/`) carries tracked files → commands present; CLI works inside worktree once `openspec/changes/` is tracked (**needs `.gitkeep` — hub has it**). Full session-discovery untested (needs fresh session in worktree) — precondition satisfied. |
| 2 | **Nested-repo worktrees** (proxy) | ✅ PASS | Child-repo worktree created at root `.worktrees/spike-test` from `Ostrich-AI/ostrich-notification`: functional (branch/status ok), **outer root git stayed clean** (gitignore works), clean removal. branch-agent's multi-repo worktree orchestration mechanics validated. SP-specific worktree behavior moot — branch-agent creates, SP operates on existing (D29). |

**Executed alongside:** hub `openspec init --tools claude` (config.yaml, `/opsx` commands + openspec skills now LIVE in session; **no AGENTS.md created, CLAUDE.md untouched — D26 holds**); hub default schema → `umbrella`; umbrella templates/ created; schema validated.

**Net: all design assumptions held; zero fallbacks triggered. IMPL-half design (executor/reviewer) is now UNGATED** — remaining inputs: SP plugin install (user, interactive) + CGC install location decision (currently throwaway /tmp venv → bootstrap should own it, T1 phase 2).

## 3u. PILOT RUN — steps 0–5 end-to-end on real ticket (2026-06-10 PM). COMPLETE + hardening applied.

**Run:** PILOT-1 ("payment settles → in-app notification") through `/pipeline` 0→5, slug `payment-settled-notification`, human played gates. 12 hub commits + 7 child seed commits (local-only). **Every agent caught real defects** — the pipeline earned its keep on first contact:

| Step | Catch |
|---|---|
| 0 triage | REFINE — payments→notification edge `[todo]` (knowledge=2) |
| 2 brainstorm | Ticket premise FALSE: no SETTLED status; webhook discards events; no GET /notifications; no in_app channel; no buyer↔payment link |
| 3 spec | payments `qa` base = full **Razorpay** billing service vs `main` = Stripe scaffold (brief verified on wrong tree); create-intent has ZERO estate callers |
| 3.2 impact | +datathon consumer (gitops env-wiring); webhook unreachable behind JWT'd Kong route; **root `rg` respects hub .gitignore → silently misses ALL child repos** |
| 3.3 doc-review | FAIL→PASS: expand/contract CLAIMED but enforcement sequenced BEFORE caller; body `user_id` vs Kong `X-User-Id` spoofing hole → 403 reconciliation added |
| Gate#1 | Approved; QS1=qa baseline provider-agnostic, QS2=frontend locate-or-prune |
| 4–5 branch/ready | 7/7 branched off policy bases (payments verified off origin/qa via merge-base), seeds committed in children, CGC 7/7, feature doctor 22 ok/3 warn/0 block |

**Operational lessons → HARDENED same-day (commit `8fbba11`):**
- **openspec 1.4.1 validator gotchas** (now in umbrella schema instructions): SHALL/MUST must OPEN the first requirement body line (validator.js:382 reads only that line); EVERY seed — incl. verify-only/config — needs ≥1 spec delta (minimal verification-obligation stub pattern).
- **D32.2 amendment 2:** affected.schema.json gains structured `unchecked[]` (coverage gaps surfaced at Gate#1) + repo status `blocked`.
- **D37 amendment 3 (branch-agent):** commits materialized seeds on the feature branch (scoped `openspec/`, skip-on-validate-fail); reports ACTUAL base via merge-base incl. `origin/<base>` (pilot misreported); validates+reports EVERY seed (pilot missed a gitops failure).
- **D38 amendment (runbook):** post-Gate#1 **validation-mechanics fix loop** documented — spec-agent fixes HUB seeds (canonical) + mirrors children → SCOPED doc-review must PASS (no drift vs Gate#1 baseline) → surgical branch-agent re-run. Semantic change ≠ mechanics → full step 3 + Gate#1 redo.
- **Tool lore (spec-agent + impact-validator):** explicit org-dir rg paths mandatory; CGC `find_callers` blind to Protocol/dynamic dispatch (0 ≠ none — complement with find_code); working-tree branch ≠ deploy baseline.
- **D23 amendment:** doctor superpowers check now SCOPE-AWARE (parses installed_plugins.json; plugin installed for another project no longer passes) — pilot's only wiring FAIL was exactly that.
- Resilience notes: spec-agent died mid-apply on API error → committed-state checkpoint model recovered cleanly (surgical completion run); FalkorDB socket drop mid-index → idempotent retry sufficed.

**Feature parked pre-IMPL** (step 6 executor-agent not designed). Resume: `/pipeline --resume payment-settled-notification`.

## 3v. D40 — `executor-agent` (step 9 IMPL): two-phase wave model + test layers. DESIGNED+BUILT 2026-06-10.

**Core decision: merge_order ≠ impl_order.** Contracts freeze at Gate#1 → all repos implement IN PARALLEL against the frozen hub contract drafts (contract-first payoff; separate git repos = zero file-conflict risk). Only INTEGRATION sequences by merge_order (shared dev-stack, producer-up-first).

- **Phase 1 `mode=implement`** (parallel, cap ~3): per-repo executor walks seed tasks.md in order, TDD inner loop, skips `[integration]` tasks, commits per task locally. Exit = impl-done (suite green ACTUALLY RUN, lint/type, verification checklist, self-review packet → reviewer input).
- **Phase 2 `mode=integrate`** (serial by merge_order): `make stack-up` once; integration suites + umbrella e2e after producers live. Parallel integration REJECTED (shared stack state; isolated per-repo stacks = YAGNI).
- **SP wiring (capability-coupled, probe-at-start, inline fallback per capability):** TDD→`test-driven-development` · debug→`systematic-debugging` · exit→`verification-before-completion` · review packet→`requesting-code-review`. SP planning skills SUPPRESSED in executor (tasks.md IS the plan — §3i boundary; PR#970 lesson: never hard-couple logic to skill names). Skill inventory verified against obra/superpowers 2026-06-10.
- **Test layers:** `[unit]` phase 1 · `[contract]` phase 1 (the layer that MAKES parallel safe: both sides test against the SAME commit-pinned hub contract file; git = the broker; HTTP via schema-validating stubs/schemathesis, Celery/Redis via jsonschema fixtures) · `[integration]` phase 2. Tags emitted by spec-agent (umbrella schema repo-tasks instruction amended).
- **Anti-bloat test discipline (user rule 2026-06-10, applies SP-path AND fallback):** every test must pin an AC-relevant behavior ("who breaks if deleted?"); one behavior per test, parametrize variants; no framework/getter/change-detector tests; extend before duplicating, delete tests your change made redundant; coverage = signal never target; executor exit-scan cuts valueless tests + records judgement in review packet (reviewer re-checks).
- **Contract tests OPTIONAL (user decision 2026-06-10):** spec-agent SUGGESTS `[contract]` tasks when contracts_touched non-empty; executor runs them if present; absence = `contract_coverage: none` in output → reviewer FLAGS, never blocks. Pact-broker + Specmatic REJECTED for now (infra/JVM + no Celery/Redis coverage; playbook sequences CDC machinery last) — re-eval when cross-org contract volume grows.
- **spec-mismatch = HARD STOP** (e.g. payments task-0 baseline re-verify fails): executor never improvises around a wrong spec; structured finding → D35 routing (mechanics → fix loop; semantic → step 3 + Gate#1 redo). Per-repo non-blocking; checkpoint = local commits + affected.yaml status (resume re-enters at last unticked task).
- **Pipelining:** impl-done repo flows to step 10 review immediately (reviewer-agent — still [PENDING], last unbuilt agent).

## 3w. Post-VERIFY agent roster (CLOSED 2026-06-11 — ALL 16 BUILT, D40-D49; pilot-proven through GATE P. Section kept as design record.)

User-requested + assistant-proposed agents for the back half of the spine (after step 10 VERIFY). Status PROPOSED = slot + scope sketched, NOT designed; each gets its own D-number at design time.

| Agent | Slot in spine | Scope (one-liner) | Key design questions |
|---|---|---|---|
| **doc-sync-agent** (user) | 10.5 — after VERIFY, BEFORE push/PR (docs ship in the SAME change — hard rule) | ✅ **BUILT 2026-06-11 (D42):** diff-driven detector, runs ONCE per feature post-system-review (hub edges need both sides); READ-ONLY drafts — repo docs applied by executor, hub docs (SERVICES.md/contracts/c4/ADR-promotion) by spec-agent; doc anti-bloat (only diff-invalidated docs, match repo culture, never introduce doc types); doc-only commits skip full re-review; `skipped[]` honesty trail | ~~resolved: recommender + split appliers; pulls DoD-13 feedback pre-PR (archive just confirms)~~ |
| **cleanup-agent** (user) | 10.6 pre-push (in-repo hygiene) + 13.5 post-DONE (workspace) | ✅ **BUILT 2026-06-11 (D43):** two-phase scan→DELETION-MANIFEST→human-approves-list-ONCE→apply+chore-commit+suite-re-run; diff-scoped sweep (debug residue · stray files · dead-on-arrival code · unused imports/deps · no-ticket TODOs · `.only`/skip markers→executor, never self-fixed · .gitignore proposals) + **gitleaks final net = BLOCK-PUSH on hit** (history surgery human-only); post-done: branches/worktrees/watchers/stack-down + both-level archive verify | ~~resolved: applies post-approval (mechanical hygiene ≠ validator); test-marker fixes stay executor's~~ |
| **learning-agent** (user) | 13.6 — post-DONE retro (also on ABORT) | ✅ **BUILT 2026-06-11 (D46) — knowledge compounding engine:** mines persisted run state (triage-vs-outcome eval loop, questions-vs-reality, review learning_candidates, cleanup recurrences, gate overrides, hub git timeline) · captures AI mistakes AND human/process gaps (user call) — BLAMELESS (patterns not names) · lesson bar = what+evidence+prevention, else dropped · dedup = UPDATE existing entry never clone · **promotion lifecycle: recurring/load-bearing lesson → exact rule-edit PROPOSAL (agent files/schema/CLAUDE.md/TEAMS.md), human approves, INDEX marked `→ rule`** · Write confined to docs/learnings/** · aborts capture earliest-failure-signal | ~~resolved: propose-only (agent never rewrites own rules); location docs/learnings/ (locked 06-10)~~ |
| **cross-team-notify-agent** (user) | 10.8 draft (into GATE P) + 11.5 post (after PRs) | ✅ **BUILT 2026-06-11 (D45):** channel = **PR COMMENTS + @mentions** (user call — zero infra, GitHub delivers, audit on the PR; routing.yaml dependency DROPPED, it keeps only D35 question-routing) · map = human-edited `docs/TEAMS.md` table (trigger→team→mention; `@TODO-*` placeholders to fill) · evidence-or-no-fire · GATE P approval covers posting · idempotent marker per concern · unmatched surface → manual_notify + proposed new row, never silent | ~~resolved: PR-comment channel, TEAMS.md not routing.yaml, Gate P covers permission~~ · limitation accepted: GitHub-only reach, off-GitHub teams = manual list |
| **pusher-agent** (user) | = step 11 first half, behind **GATE P (10.9)** | ✅ **BUILT 2026-06-11 (D44):** identity = THE DEVELOPER running the pipeline (SSH + gh login; D22 GitHub App demoted to Phase-2) · refuses without `gates.push_approved` (schema key added) · plain push only, never force, exactly the reviewed commits · gh authed → two-pass cross-linked PRs (base = branch-agent's recorded base; CODEOWNERS only where file exists; breaking repos get Gate#2 banner) · gh absent → push-only + manual steps · hub never pushed by agent (remote = user decision pending) | ~~resolved: auth=developer-identity, pr_target=fork base, CODEOWNERS=if-present~~ · CI-watch = step 11 second half, minimal v1 (gh pr checks → executor fix loop) |
| **security-agent** (proposed) | 10.2 — parallel with reviewer-agent | ✅ **BUILT 2026-06-11 (D47):** adversarial security-only diff review, parallel lane on the same impl-done trigger; checklist = trust boundaries · authz/IDOR · timing-safe webhooks · injection · dangerous primitives · secret semantics (flows-into-logs) · money races (TOCTOU) · dep CVEs/typosquat/downgrades (tool-assisted when present, never blocked on absence) · gitops route/plugin/secret-value checks; finding = attack story + file:line; mechanical verdict, executor fix loop max 2; **crit disclosed to human even when fixed**; BOTH reviewer+security must pass; reviewer's checklist shrunk to smell-check (dedup in security's favor) | ~~resolved: parallel-independent lane; reviewer keeps smell-check only~~ |
| **repo-onboarding-agent** (proposed) | ON-DEMAND only (user: "not always needed" — YAGNI) | ✅ **BUILT 2026-06-11 (D48), invocation stays trigger-based:** (1) user asks · (2) READY asks ONCE when affected repos lack CLAUDE.md (never auto/blocking) · (3) learning-agent proposal approved. One repo per run; §3h template; commands verified by CHEAP execution (collect-only/--help — full suite not required, expensive ones marked UNVERIFIED); owned-contracts scan cross-refs SERVICES.md (gaps → [todo] queue, reported not self-applied); refresh mode for existing files (corrections only); DRAFT marker → human curates (D24) → rides touching feature's branch | ~~resolved: built but never auto-run; ask-once at READY~~ |
| **drift-resync-agent** (proposed) | IMPL re-entry · on-demand · MANDATORY pre-review/GATE-P | ✅ **BUILT 2026-06-11 (D49):** fetch + behind-by + TOUCH-OVERLAP per affected repo → classify CLEAN (mechanical rebase, PRE-PUSH ONLY, backup ref kept, suite+validate after) · TEXTUAL (→ executor resolves under TDD) · **SEMANTIC** (upstream changed surface the spec assumes — the class git tools can't see → spec-mismatch/D35, possible impact re-run) · pushed branch = merge-needed, never rebase; review_invalidated flag → re-review; feature doctor gained cheap local-ref behind-by warn (no fetch, <3s budget — tested on pilot, 7/7 current) | ~~resolved: rebase pre-push/merge post-push; semantic drift = spec-mismatch routing; sync BEFORE review~~ |

**Judged NOT agents (orchestrator logic / tools — don't agent-ify):** run-queue + feature-overlap serialization (orchestrator state) · kill switch (hook/tool) · cost-audit (counter + report, no judgment) · checkpoint/resume (already in affected.yaml + executor resume semantics).

**SCOPE BOUNDARY (user decision 2026-06-10): agent roster ends at PUSH.** Nothing post-merge/deploy gets an agent — deploy-watch/rollback REMOVED from roster (ArgoCD rollout watching stays human/DevOps; revisit only if scope formally extends past push).

**Sequencing intent:** ~~reviewer~~ ✅ D41 · ~~doc-sync~~ ✅ D42 · ~~cleanup~~ ✅ D43 · ~~pusher + GATE P~~ ✅ D44 · ~~cross-team-notify~~ ✅ D45 · ~~learning~~ ✅ D46 — **ALL user-requested roster agents BUILT (2026-06-11)** · ~~security~~ ✅ D47 (10.2 parallel lane). Remaining proposals: repo-onboarding (§3h) · drift-resync — slot in as capacity allows. **Three human gates: Gate#1 scope · GATE P push (10.9, also covers notification posting) · Gate#2 breaking-merge.**

## 3x. D41 — `reviewer-agent` (step 10 VERIFY): acceptance gate. DESIGNED+BUILT 2026-06-11.

**The D40 split completed:** executor's green = "am I done?"; reviewer = "do we take it?" — same checks re-run INDEPENDENTLY is the safety, not waste. READ-ONLY (validator rule §3r): Bash to RUN (suite/build/diff), never to edit — findings route back, the EXECUTOR fixes (receiving-code-review), reviewer re-reviews.

- **Two modes mirror executor:** `repo` (per repo, PIPELINED as each hits impl-done) · `system` (after all repos + phase 2: cross-repo contract conformance vs the SAME hub contract files, e2e roll-up, merge_order/expand-contract integrity → the Gate#2 package).
- **Cheap-first order:** (1) independent suite+build re-run — claim mismatch = instant REJECT (gamed or env-drifted, both block) · (2) CLAIM VERIFICATION: tests_added vs real diff, ticked-boxes-have-commits, weakened-test detector (loosened/deleted/skipped existing tests = HIGH) · (3) stage A spec compliance: AC matrix file:line-traced, scope creep, frozen-seed integrity, migration/expand-contract · (4) stage B quality: correctness → security checklist (carried until §3w security-agent exists) → ops/scaling → test-value re-check (re-judges executor's anti-bloat scan) → AI-slop → style-the-linter-can't-see. Two-stage A/B = SP subagent-driven-development pattern, our implementation.
- **Mechanical verdict:** claim mismatch→REJECT · any crit/high→CHANGES-REQUIRED · med/low only→PASS-WITH-NOTES (does NOT block; notes ride to PR description + Gate#2 + learnings) · clean→PASS. MAX 2 review→fix cycles then human (doc-review bound). **CRIT SECURITY surfaced to human even when fixed cycle 1 — never silently absorbed.**
- **Special routing (not "fix it"):** scope-creep → REVERT hunks (improvement = new ticket) · pre-existing issues → never fixed in this change (atomic; "while we're here" banned) → ticket/learnings.
- **Persistence:** verdict YAMLs → `changes/<slug>/reviews/<repo>[-cycleN].yaml` (orchestrator writes+commits); `learning_candidates` field feeds docs/learnings/. Findings never disappear because they got fixed.
- Out of scope here: doc-sync (10.5 owns docs), linter-enforced style, unchanged code, praise.

## 3y. D50–D53 — cost-control stack (BUILT 2026-06-11 night; full rules in pipeline.md)

- **D50 run-metrics ledger:** orchestrator appends `{agent, model, step, repo, cycle, tokens, tool_uses, duration_ms, outcome}` to `changes/<slug>/metrics.yaml` after EVERY dispatch; rollup (per-type totals + waste ledger + per-repo cost + cycles) rendered at DONE/PARK/ABORT and fed to learning-agent. Pilot reconstructed: 45 dispatches · ~1.94M output tokens · ~$170-350 all-top-tier · 7.5% blocked-dispatch waste · 2 cap-deaths. Orchestrator's own burn NOT in ledger (invisible to itself).
- **D51 model matrix:** per-agent `model:` frontmatter — tier follows FAILURE COST of the agent's mistakes. OPUS: triage (user call) · brainstorm · spec · executor · security · learning. SONNET: impact-validator · doc-review · reviewer (mode=repo) · drift-resync · doc-sync · cleanup (user call) · pusher (user call) · cross-team-notify · repo-onboarding. HAIKU: branch. Overrides: reviewer mode=system→opus; verify-only/doc-only/mechanics dispatches→down-tier; FABLE = per-dispatch opt-in only, never default. Est. ~65% cut; A/B vs pilot ledger + reviews/* baseline. Loads at session start (fresh session required).
- **D52 verify-only batching:** pure-verification repos (change_kind: compatible AND zero code tasks in seed) → ONE batched executor + ONE batched review (pilot: 4 repos = 8 dispatches/~359k tokens for identical checks). Carve-outs: any code task → solo; gate-critical verification (Gate#2 preconditions, QS2-class) → solo; batch write scope = ticks+commits only = sole sanctioned exception to one-agent-per-repo (encoded in executor-agent identity).
- **D53 output diet:** agent→orchestrator returns YAML-only, evidence = file:line (no pasted output/code), no restating structured fields — fields stay human-readable (one-line stories; gates/audits read them). EXEMPT: cross-team-notify + learning (human-read deliverables) + all orchestrator-rendered surfaces (gate packages, reviews/*). Est. ~15% output cut.
- Combined next-run target: **$40-75** vs pilot $170-350. Same-night consistency review (fresh-eyes sonnet doc-review, $1.2) found 9 integration defects from the fast layering — all fixed (commit f256674); lesson: rule changes layered quickly need a consistency pass before the next run.

## 3z. D54 — governance + security hardening (BUILT 2026-06-12; closes playbook 04/06 gaps)

Principle established: **the user's command allowlist is ergonomics; security is the hook.** A `guard.sh` `exit 2` fires *before* the allowlist is consulted, so it cannot be eroded by "always allow" clicks — therefore we enforce dangerous *effects* in the hook and leave routine test/build/inspect commands auto-allowed (no per-command prompting). This resolved the F1 tension (stripping the 363-entry settings.local.json allowlist would have meant approving routine work constantly).

- **guard.sh hardened (F1/F2/F3), 14 test cases green:**
  - F2 — secret-file read now blocked across ALL readers/interpreters (`cat/head/tail/less/more/sed/awk/xxd/od/strings/base64/dd/python(3)/perl/ruby/node/sh` + redirections), not just the cat-family. `.env.example` exempt; existence checks (`ls`) and `docker --env-file` references are NOT treated as reads.
  - F1 — `gh auth token` blocked (prints the GitHub credential to stdout).
  - history rewrite (`git filter-branch`/`filter-repo`/`bfg`) blocked — human-only.
  - F3 — gitleaks missing on a commit → `ask` (escalate), never silent fail-open.
  - retained: protected-branch commit/push block (child repos), staged gitleaks scan.
  - Correction to the original F1 claim: `settings.json` `ask` rules are evaluated *before* `allow`, so the gate-protected mutations (`git push`/`commit`/`gh pr`) were NOT actually allowlist-bypassable — GATE P held. The real holes were the dangerous dual-use commands with no `ask`/`deny` rule, now covered by the hook regardless of allowlist.
- **Threat model:** `docs/security/threat-model.md` — STRIDE-lite over the agent tooling with an explicit L1/L2/L3 control map. Headline residual = **S1 (HIGH): a steered agent runs attacker-supplied code in an unsandboxed shell** — accepted for the dev pilot, OWNED by the durable orchestrator (sandbox). I2/SC1 (no egress/supply-chain pinning), T1/T3/R1 (state-tamper/spec-freeze/gate-audit rest on L3 convention), D1 (no hard cost ceiling) logged as accepted-for-pilot with a §5 hardening backlog → Phase 2.
- **Eval harness (F6):** `eval/check.py` + `eval/golden/payment-settled-notification.yaml` + `make eval FEATURE=<slug>`. Regression check, not byte-identity: asserts the must-catch findings (2 HIGHs, F1 cross-repo bound asymmetry) still land at ≥ their severity and the verdict class doesn't soften. Self-test 4/4 pass; negative test (stripped HIGH) → exit 1. Full A/B (re-dispatch reviewer+security on the frozen diff) documented in eval/README.md for agent/model changes.
- **Still deferred to durable orchestrator (Phase 2, D38), per threat-model §5:** sandbox (S1), append-only attributable gate log (R1/T1/F7), hard cost/token ceiling (D1), supply-chain pinning (SC1), egress allowlist (I2).

## 3aa. D55 — developer-assisted local phase-2 integration (run/test recipe). BUILT 2026-06-12.

Problem: phase-2 integrate (running modified apps together — esp. an FE↔BE seam — and testing locally) was the pilot's least-proven stage, dead-ending on D21 (no decided secret source → apps can't boot). Decision: an **interim, developer-assisted path** that decouples phase-2 from D21 and respects the §3z security boundary.

- **Division of labor:** the DEVELOPER provisions each repo's local `.env` once (humans own secret provisioning — never autonomous). The AI runs the app via documented commands; the app loads its OWN `.env` at runtime (NOT a guard violation — verified: app-startup / `--env-file` pass; only an *agent* reading `.env` values is blocked). So the AI boots and tests apps **blind to secret values**.
- **The recipe is a contract:** per-repo `CLAUDE.md` gains a "Local run & test recipe" block (template + §3h skeleton updated) — start cmd · port · readiness probe · depends-on (stack-up infra + sibling services) · required env var NAMES (→ .env.example) · integration/e2e cmd · automated-e2e? (yes/MANUAL) · teardown · logging-hygiene flag (I3). Ships in the SAME change as the code, like `.env.example`.
- **`repo-onboarding-agent` captures it** (verify command exists / `--help`; do NOT boot with real secrets — mark `run: needs-developer-env`, that's the human curation step). New `run_recipe` output field.
- **Readiness gate (executor + runbook):** before integrate, check env present + app boots per recipe. Absent/failing → `blocked_reason: needs-developer-env` → DEVELOPER HAND-OFF (ask human to provision per recipe), resume after confirm — NOT a dead-end (was: hard-block on D21). FE↔BE seam with no automated e2e → executor returns `manual_verification`, surfaced to the human; never an auto-pass.
- **Key facts:** `make stack-up` brings up INFRA only (redis/pg/mongo/keycloak/kong); apps run from source. This is distinct from the QR1 throwaway-DB probe (self-contained test backends, no real secrets). **D21 vault/doppler remains the eventual CI/scale automation** of this hand-off — not resolved here, just no longer a blocker for local runs.

## 4. Rejected options (so we don't relitigate)

- Hub location: **new neutral GitHub org** (rejected — too much setup); **federated two hubs** (rejected — divergence risk).
- **Separate `platform-docs` + `platform-specs` repos** (rejected — dual source of truth).

## 5. Open / deferred decisions

- [ ] **GitHub App** on both orgs for orchestrator/CI auth (cross-org write). Deferred.
- [x] OpenSpec version + namespace RESOLVED → see D11. Pin `@fission-ai/openspec@1.4.1`, namespace `/opsx:`, Node LTS 24.x.
- [x] ~~VERIFY D6 vs OpenSpec workspace/initiative/context-store~~ **RESOLVED by §3b research:** they are BETA, machine-LOCAL visibility only ("visibility is not change commitment") — no committed shared state/merge-ordering. D6 umbrella CONFIRMED not redundant. Re-check only on OpenSpec upgrades past 1.4.1 (re-eval trigger in §3b).
- [ ] OpenSpec **agent profile** (basic vs expanded) — still to standardize one (decide during T1 hub init).
- [x] ~~P4 per-repo OpenSpec init~~ **RESOLVED → D33** (lazy init by branch-agent on first touch).
- [x] ~~G2 spec-layer conventions~~ **RESOLVED → D32** (§3k: slug, affected.yaml schema, taxonomy, boundary rule, DoR/DoD, contracts format). **spec-agent now unblocked** (data still pending: SERVICES.md — hand-seed pilot slice as workaround).
- [x] ~~**Pilot slice**~~ **CONFIRMED + RUN 2026-06-10 (§3u):** `payment-settled-notification`, grew to 7 repos at spec time (notification/gitops/payments/frontend + 3 verify-only consumers). Parked pre-IMPL.
- [x] ~~Full **`affected.yaml` schema**~~ **RESOLVED → D32.2 + `tools/schemas/affected.schema.json`** (built, pilot-validated; `unchecked[]` + `blocked` status added post-pilot).
- [ ] **Contract enforcement / CDC tests in CI** — biggest blocker for *autonomous* cross-repo changes. Not designed.
- [ ] **Untyped Celery task + Redis key-schema contracts** — real risk; no schema files exist; agents can't see them.
- [ ] Rollout scope/order to remaining repos after pilot.
- [ ] ADR-0001 to be written (records D1–D10) before any scaffolding.

### Deferred BUILD tasks
- [x] **T1 PHASE 1 — DONE 2026-06-10, commit `e8b748a`:** workspace root git-initialized as the platform-docs repo (Option B). Created: `.gitignore` (org folders + _archive + env/worktrees/graph-DB), root `CLAUDE.md` (P1), `.claude/settings.json` (P2, **hooks omitted until guard.sh exists**), 6 agent files, `/pipeline` runbook, `openspec/` skeleton + **umbrella schema.yaml** (D32 instructions embedded), `SERVICES.md` v0, `repos-manifest.yaml`, `docs/{adr,c4,lang}`, `contracts/<org>/`, `templates/repo-CLAUDE.md`, `tools/` stubs. Verified: nested repos invisible to root git. **T1 PHASE 2 — DONE 2026-06-10 (commits `265ba25`…`88fa681`):** bootstrap/doctor/branch.sh, `affected.schema.json`, Makefile verbs, dev-stack compose, gitleaks/guard.sh + hooks, `.mcp.json` (CGC). **Still pending: GitHub remote creation + push (user's call).**
- [ ] ~~T1 — Scaffold platform-docs~~ original spec (kept for phase-2 reference):
  - `.gitignore` — exclude: `/Ostrich-AI/`, `/OstrichAI-VaultNest/` (nested clones) **+ `.env*` (allow `!.env.example`), `.worktrees/`, `.openspec-workspace/`, graph-DB files (CGC kuzu/sqlite artifacts), `.claude/settings.local.json`, `*.log`, `.DS_Store`** *(2026-06-10 review: G4 list folded in — org-folders-only was incomplete)*.
  - `CLAUDE.md` (workspace map + pipeline rules) + `.claude/settings.json` (shared allowlist/hooks) — tracked directly at root, no stub/template.
  - `tools/bootstrap.sh` — (1) prereq checks (SSH→GitHub, Node ≥20.19/LTS24); (2) install pinned tools: `@fission-ai/openspec@1.4.1` + **`pip install codegraphcontext`** (CGC); (3) read manifest, clone/pull each repo into `<root>/<org>/<repo>` (idempotent, `pull --ff-only`, **skip+warn on no-access (404)**); (4) derive root from `$SCRIPT_DIR/..`. *(Option B: root CLAUDE.md/.claude already tracked — not generated.)*
  - **`.mcp.json`** (tracked at root) — MCP server set: CGC (code-graph) + GitHub MCP + optional SERVICES/contracts query. Ships with clone.
  - **`make`/Taskfile** (tracked) — verbs: `status · test [REPO=] · lint · search · deps [REPO=] · stack-up/down · env · index-affected · watch-affected · contracts · doctor`.
  - **`tools/dev-stack/docker-compose.yml`** (D20) — Redis/Postgres/Mongo/Kong/Keycloak (Besu stubbed).
  - Per-repo **`.env.example`** convention (D21); `guard.sh` + gitleaks config (P2).
  - **`tools/doctor.sh` (`make doctor`)** — workspace + feature setup checks (D23); fail-loud, also used in CI.
  - `SessionStart` hook → `make doctor` (workspace) + `make watch-affected`; `SessionEnd` → stop watchers. Pre-`apply` → `make doctor FEATURE=<f>` (blocking gate). (D17/D23/§3d.)
  - Optional `setup-doctor` subagent for remediation (`make doctor --fix`).
  - `repos-manifest` — seed from REPOS_INVENTORY.csv (43 repos: org, repo, default-branch).
  - NOTE: deps/stack/watch are **scoped to `affected.yaml`**, not run for all 43 at bootstrap.
  - All local-only for review first; nothing pushed. (Hub repo LIVE locally since 2026-06-10; GitHub remote still parked — user call.)

### Agreed next step (analysis)
- **NEXT = Analysis A — cross-repo/cross-org dependency & contract map** (HTTP calls, Celery tasks, Redis keys, gRPC, REST/OpenAPI, gitops env-wiring → populates `SERVICES.md` + `contracts/` + untyped-payload risk list).
- **GATED ON:** developer-filled `REPOS_INVENTORY.csv` — use In-Use / Owner / Component-Type to scope the map to *active* services, not all 43. Do not start A until the CSV is returned.
- Order after A: B (verification/CDC) → C (orchestration) → D (governance/autonomy ladder).

## 6. Carry-over security TODOs (out of scope but tracked)

- [ ] **Rotate** the 2 GitHub PATs pasted in chat (compromised).
- Note: repo-level secret-rotation items are tracked in the `remote-node` hardening plan, not here.

## 7. Work already done (2026-06-09 session)

- Workspace reorg → `apps/<org>/<repo>`; 31 missing repos cloned (43 total, all clean).
- `SECURITY_HARDENING_PLAN.md`: secrets masked, committed (`56b2237`) + pushed to `Ostrich-AI/remote-node@development`.
- All local changes wiped across 43 repos (gitignored deps/`.env` preserved).
- `REPOS_INVENTORY.csv` created (awaiting developer fill).
- **No spec-layer / hub scaffolding** performed.

---

## D56 — LEARN fires on stale parks (decided 2026-06-12, post-restructure)

**Problem.** 13.6 LEARN triggered only at DONE and on ABORT. A park is non-terminal, so a parked run that is never resumed never gets its retro — the lessons sit unmined in the run state. Not hypothetical: the pilot parked at step 11 and its retro had to be run manually.

**Decision (user-approved 2026-06-12):**
1. **Park prompt gains a retro option.** When the user parks a run, the orchestrator asks "retro now, or at the end?" — retro-now dispatches learning-agent immediately; the run stays parked and fully resumable either way.
2. **Stale-park backstop, 14 days.** At every `/pipeline` invocation (start or resume of ANY feature), the orchestrator scans `openspec/changes/*/run.yaml` for `paused_reason: parked` whose last cursor commit is older than 14 days and OFFERS the retro for each. Learning-only: the run's state, branches, and resumability are untouched.
3. **Mid-run retros change nothing by themselves.** Rule proposals from a still-resumable run remain propose-only (as always), and the eventual DONE retro UPDATES the earlier entries via the existing dedup rule — no duplicate lessons, no double rules.

**Rejected alternative:** LEARN on every park — it makes a deliberately-cheap operation expensive, mines half a story (no reviews/gates yet), and risks the agent ruleset changing mid-run so one run plays under two rulesets.

**Touched in the same change:** `.claude/commands/pipeline.md` (park rule, stale-park scan, 13.6 trigger) · `.claude/agents/learning-agent.md` (trigger + parked-run procedure) · docs/PIPELINE.md, docs/AGENTS.md (text + both diagrams), docs/RESILIENCY.md, docs/GLOSSARY.md.

---

## D57 — two-track ADR registry (decided 2026-06-12, post-restructure; refines D8)

**Problem.** `docs/adr/` held one numbering sequence for two different kinds of decision: platform ADRs (hub/setup/pipeline — human-authored) and feature ADRs promoted by the pipeline at DoD. Once real development starts, product decisions would interleave with infrastructure decisions in one list.

**Decision (user-approved 2026-06-12, Option A):**
1. **`docs/adr/` stays the platform registry, unchanged** — ADR-0001–0003 keep their paths; nothing breaks.
2. **`docs/adr/product/` is the promotion target** for feature ADRs: `NNNN-<slug>-<title>.md`, its own number sequence; the slug joins each ADR to its run.
3. **Single-repo product decisions stay repo-local** — if one merits an ADR, it lives in that repo's own `docs/adr/`; the hub product track is only for decisions no single repo can own (cross-repo by nature, which is what the umbrella pipeline produces anyway).
4. The D8 lifecycle is otherwise unchanged: draft at SPEC (`openspec/changes/<slug>/adr.md`, Proposed) → ratify at Gate 1 → promote at DoD → dies with an aborted change.

**Rejected alternative:** one folder with a scope column (separation by label only — noisy at volume); pushing all product ADRs into child repos (fragments cross-repo decisions).

**Touched in the same change:** `docs/adr/README.md` (two-track convention + product table) · `docs/adr/product/` created · runbook step 13 promotion target · umbrella schema adr artifact instruction · docs/PIPELINE.md step 13 line.

---

## D58 — pilot-finding hardening + two-level automatic testing (2026-06-15)

**Context.** Retrospective on the `pipeline-test-notif-category` dry-run (parked, throwaway) surfaced agent/runbook gaps and a testing-strategy question. Fixes applied to the hub only — no service code, throwaway run untouched. Two commits: `8bd4e06` (hardening) + `c1b9b19` (testing).

**Decisions:**
1. **brainstorm** — universal-quantifier ACs (every/all/any) MUST be clarified literal-all-vs-subset before convergence (caused the pilot F1: a wrong-but-green test).
2. **role taxonomy** — `affected.schema.json` `role` is derived per-change from `contracts_touched` on the CONTRACT axis (producer=owns/serves, consumer=depends/calls), NOT SERVICES.md's static "Provider" label and NOT data-flow. doc-review must not recommend values outside a closed enum. Multi-role (a repo owning + consuming in one change) is a documented trigger, not yet built.
3. **base-branch** — `base = repos-manifest.yaml base_branch, never main` pinned across the diff-reading cluster (doc-sync, cleanup, security, cross-team-notify, reviewer), matching the mutating agents.
4. **toolchain-pin** — language-agnostic READY probe: build/test runtime must match the repo's pinned version (psycopg2/3.13 class), a READY blocker not an IMPL surprise.
5. **SERVICES.md altitude** — the map holds edges + `anchors:` only; contract-level route detail lives in `contracts/<org>/<repo>/`. Corrected a phantom GET route.
6. **config keys** — a config key is only real if some code reads it (spec-agent names the consumer or omits the key).
7. **permissions** — read-only diagnostics (`make doctor` et al.) allowlisted so AFK/brave runs stop stalling on prompts.
8. **TESTING — Level A (CDC) now MANDATORY, scoped.** `contracts_touched ≠ []` → spec-agent MUST emit `[contract]` tasks for both sides; reviewer BLOCKS on `contract_coverage: none`. **This SUPERSEDES the 2026-06-10 "contract tests optional" decision**, scoped to contract-touching changes; non-contract changes stay optional.
9. **TESTING — Level B (live integration) best-effort but NEVER silent.** Can't run (no run recipe / needs-developer-env / no e2e suite / boot-fail) → `integration_coverage: skipped` + reason, feature not blocked, surfaced at Gate P for human accept/hold. No auto-pass.

**Touched in the same change:** `.claude/agents/{brainstorm,spec,doc-review,doc-sync,cleanup,security,cross-team-notify,reviewer,executor}.md` · `.claude/commands/pipeline.md` · `.claude/settings.json` · `tools/schemas/affected.schema.json` · `SERVICES.md` · `docs/TEAMS.md` · (this docs sync: `DECISION_LOG.md`, `docs/PIPELINE.md`, `docs/AGENTS.md`, `README.md`).

**Open prerequisites (named, deferred):** stand up the contracts POINTER index (`*.ref.yaml`) — **generate-on-demand PROVEN 2026-06-16**: the notification-reply-to pilot materialized the first pointer (`notification-create.openapi.ref.yaml`), then it was REMOVED at pilot close because the feature was never shipped (the pinned ref pointed at an unmerged branch); the index is back to `.gitkeep`-only and the first *durable* pointer lands with the next contract change that actually merges. STILL OPEN: wire CDC to resolve THROUGH the pinned ref — the pilot's consumer CDC test resolved via a `parents[2]` filesystem walk into the sibling repo, not the pointer (see learnings P4); fixing that closes the disposable-path test · per-repo run recipes (unblock Level B) · real-repo `.python-version` + WeasyPrint `collect_ignore`.

---

## D59 — contracts are pointer-indexed, not copied (2026-06-15; supersedes D32.6's "registry copies at DoD")

**Problem.** Maintaining copies of 100s of OpenAPI/proto specs in the hub = duplication + guaranteed drift (the SERVICES.md phantom-route bug at scale).

**Decision.** The contract is **owned by the producer repo** and **generated-from-code where the framework allows** (FastAPI → `/openapi.json`; a `.proto` IS the contract). `contracts/<org>/<repo>/` holds **pointer files** (`<capability>.ref.yaml`: producer · contract_path|generated_from · pinned_ref), NEVER spec copies. CDC validates the consumer against the producer's contract at the pinned ref. The pointer is created/updated by the change that first touches a contract (incremental, generate-on-demand) — not pre-populated (YAGNI).

**Scale end-state (deferred):** a Pact Broker / Buf registry when API count + teams justify the infra.

**Touched:** spec-agent (DoD = update pointer; CDC target = producer ref), doc-sync (pointer not copy), SERVICES.md, docs/STRUCTURE.md. The empty `contracts/` dirs stay (`.gitkeep`) as the pointer-index home; the notification seed pointer is NOT created until a real change needs it. **UPDATE 2026-06-16:** that change arrived — the notification-reply-to pilot generated the first pointer (`notification-create.openapi.ref.yaml`, producer ref `b7330f2`), validating the generate-on-demand model. The pointer was then removed when the pilot was cleaned up unshipped (so it wouldn't dangle on a deleted branch); generate-on-demand stays proven, and the first durable pointer will land with the next contract change that actually merges. (CDC resolving *through* the pointer is still pending — see the §D58 open-prerequisites note above.)

---

## D-P3a (2026-06-18) — CGC operationalized.

Real pinned install (codegraphcontext 0.5.1) + FalkorDB Lite (embedded, no server); Pattern A (tool-in-agent); v1 consumers = impact-validator + spec-agent (reviewer v1.1, executor excluded); lifecycle A3 (incremental `index-affected` at READY, NO continuous watch); grep backstop + assist-not-truth (dynamic-dispatch false-0). Extends D-P3. Design+plan: docs/superpowers/specs|plans/2026-06-18-cgc-pipeline-integration*.

---

## D60 — pilot-finding hardening: CGC-degrade visibility + branch-prefix enforcement + flaky-harness defense (2026-06-20)

**Context.** Retrospective on the `notification-priority-reason` pilot dry-run (single-repo additive contract; PARKED at Gate P pre-push, throwaway, resumable; D56 retro-at-park). The run validated CGC's headline value — spec + impact lanes used the code graph + grep to refute the ticket's premise and collapse scope 3 repos → 1 at Gate 1 — and surfaced tooling/process gaps. Fixes applied to the HUB only (agent contracts, Makefile, branch.sh, pipeline runbook); no service code, the throwaway run untouched. Retro: `docs/learnings/notification-priority-reason.md`. Rule proposals were propose-only; this is the PARTIAL human-approved subset (P1-Tier1, P3, P4a, P4c, P5). One commit.

**Decisions (applied):**
1. **CGC index — fail loud + degrade signal (P1-Tier1).** `make index-affected` now EXITS NON-ZERO when a repo's re-index fails (the error was previously SWALLOWED via `|| true`) and prints a DEGRADE line. **CORRECTION 2026-06-20 (P2 deep-dive):** the original "left a ZERO graph, worse than before" framing was overstated — verified via `stats`/`query` that the step-7b re-index ERRORED (CGC 0.5.1 `None.split`) but did NOT wipe the graph (1559 nodes remained, stale/pre-impl). delete-then-rebuild is non-atomic so a zero graph is possible only if the rebuild crashes EARLY; the real gap this run was the SWALLOWED error, which this fix surfaces. The orchestrator must record `cgc_degraded: [<repo>]` in run.yaml and tell every subsequent spec/impact/executor/reviewer dispatch touching that repo to use grep, NOT `mcp__cgc__*`. Engine-wide unavailability still exits 0 (the existing non-blocking degrade); a per-repo index FAILURE is the case that must reach the agents.
2. **Branch-prefix enforcement (P3).** The canonical branch is `feat/<slug>` (assumed by `guard.sh:135` + executor/reviewer/pusher/drift-resync/cleanup/doc-sync). `tools/branch.sh` now BLOCKS a pre-existing non-`feat/` branch for the slug (`reason=non-feat-prefix-branch`); branch-agent MUST source the name from `branch.sh` (never hand-construct a prefix); the orchestrator asserts `^feat/<slug>$` before step 8. (A haiku branch-agent produced `feature/<slug>` this run, caught by doctor + renamed by hand.)
3. **Reviewer order-independent re-run (P4a).** For any AC asserting a PERSISTED-then-READ-BACK invariant, a single green re-run is NOT acceptance on a possibly-flaky harness — re-run ≥2× incl. against a dirty/non-empty store; an order-dependent pass is a flaky-harness FINDING. (This run: repo-lane GREEN vs an independent system-lane RED — a non-truncated shared PG + fixed idempotency_key returned a stale row. The D40 dual-lane caught it.)
4. **Executor test-isolation (P4c).** Against a shared/non-truncated test store, NEVER key a test on a fixed natural key (idempotency_key, etc.) — salt per-run (uuid), assert on the specific row by id, and read back through the app's own session, not a freshly-built engine.
5. **spec-agent prune tombstones same-pass (P5).** When applying an impact-validator prune, sweep EVERY artifact (proposal/design/tasks/specs/ACs) for stale references to the pruned slice in the SAME prune commit — not just the affected.yaml narrative — so doc-review verifies a clean state instead of a FAIL→fix cycle (this run: a prune left 5 residue findings → ~64k-tok avoidable cycle).

**Touched in the same change:** `Makefile` · `tools/branch.sh` · `.claude/agents/{branch-agent,reviewer-agent,executor-agent,spec-agent}.md` · `.claude/commands/pipeline.md` · `docs/learnings/{notification-priority-reason.md,INDEX.md}` · (this doc sync: `DECISION_LOG.md`).

**Open / deferred (named, NOT applied — need a spike or repo-infra work):** P1-Tier2 atomic build-then-swap re-index — **DROPPED 2026-06-20** (YAGNI: guards an UNOBSERVED early-crash wipe — this run's rebuild populated 1559 nodes despite the error — and there is no clean CLI path short of bundle/context machinery); KEPT only as a LOW-PRI spike: identify + upstream the CGC 0.5.1 `'NoneType'…split` crash (recurs on a 2nd repo; leaves a STALE/incomplete index — now VISIBLE via P1-Tier1, so no longer urgent) · P2 doctor graph-liveness — **DROPPED 2026-06-20** (deep-dive: the graph was not dead — 1559 nodes — and a node-count check would also false-green a STALE/partial index; P1-Tier1 covers the real case; a staleness-detection doctor check is a possible future spike) · P4b per-test-isolated test DB — **DROPPED 2026-06-20 as a pipeline rule** (wrong layer: per-test isolation is a repo `conftest` concern, not container provisioning; P4a+P4c already cover the pipeline's exposure) → RE-HOMED as a repo ticket for ostrich-notification (add txn-rollback/truncate-per-test to `conftest.py`; also stabilizes the 2 pre-existing flaky `test_notification_api.py` tests) · P6 onboarding `[fill-at-impl]` placeholders — **DROPPED 2026-06-20** (onboarding documents the repo PRE-impl and can't know feature additions; the stale facts were a feature artifact correctly caught by doc-sync — the working backstop) · P7 `eval/golden/notification-priority-reason.yaml` — **DONE 2026-06-20** (the deep-dive showed the harness only graded the VERIFY lanes, so the CGC prune was unguardable; `eval/check.py` was EXTENDED with a `planning:` lane that grades `affected.yaml` outcomes — `must_include` / `must_prune` with an evidence keyword — and the golden now guards BOTH the CGC evidence-of-absence prune AND the system-lane flaky-harness catch; verified 4 must-catch checks / 0 regressions, existing goldens back-compatible). Source run still resumable — a future DONE retro UPDATES these via dedup.

---

## Appendix: original running banner (historical, superseded)

> Moved here verbatim from the top of this file on 2026-06-12 when the head was restructured. Superseded by the "Final status snapshot" and decision index above; kept unedited for the record.

> Living reference for the spec-driven, AI-driven development pipeline across the
> Ostrich-AI + OstrichAI-VaultNest multi-repo estate. **BUILD PHASE: this root IS the
> live platform-docs hub** (local commits only, no GitHub remote yet).
>
> Last updated: 2026-06-12 (D54 governance+security; D55 dev-assisted local integration;
> D38 durable-orchestrator RIGHT-SIZED — keep Claude Code subscription, build only cursor +
> doorbell, defer API service + §5 + webhook). Prior: 2026-06-11 PM (LIVE RUN through GATE P)
>
> **▶ RESUME HERE (updated 2026-06-10 EOD — BUILD PHASE, hub is REAL):**
> Workspace root = platform-docs git repo (Option B live, ~11 local commits, NO GitHub remote yet).
> ON DISK + TESTED: bootstrap.sh (single installer, green twice, --dry-run, cold-sim proven) ·
> Makefile verbs · doctor.sh (12 ok) · branch.sh (tested: base=qa from manifest) · guard.sh + hooks
> wired · .mcp.json (CGC handshake verified server-side) · dev-stack compose · 6 agents ·
> /pipeline runbook · umbrella schema (openspec-validated) · SERVICES.md v0 (CSV-seeded) ·
> repos-manifest (27 active, per-repo base_branch) · routing.yaml · docs/lang/*.
> SPIKES 5/5 PASS (§3t) · CSV processed (§3s): 14 archived, active 29.
> ✅ 2026-06-10 PM: WIRING VERIFIED (CGC ✓ · guard ✓ · doctor ✓ · **superpowers ✗ — plugin
>    scoped to ANOTHER project; fix: `claude plugin install superpowers@claude-plugins-official`
>    here + fresh session; doctor.sh now scope-aware**) and **PILOT steps 0–5 COMPLETE** on
>    `payment-settled-notification` (7 repos branched/seeded/validated, Gate#1 approved,
>    QS1=qa-Razorpay-baseline + QS2=frontend-locate-or-prune folded, feature doctor 22ok).
>    Feature PARKED pre-IMPL. Full run state: openspec/changes/payment-settled-notification/.
> **NEXT:** 1. install superpowers for THIS workspace + fresh session ·
> 2. ✅ 2026-06-11: AGENT LIBRARY 100% — 16 agents, §3w roster CLOSED (D40–D49): executor ·
>    reviewer · doc-sync · cleanup · pusher+GATE-P · cross-team-notify · learning · security
>    (10.2 parallel lane) · repo-onboarding (on-demand) · drift-resync (+ doctor behind-by warn).
>    Three human gates: #1 scope · P push · #2 breaking-merge. NOTHING LEFT TO DESIGN pre-push.
> ✅ 2026-06-11 PM: **LIVE RUN COMPLETE THROUGH GATE P — pilot PARKED pre-push (user
>    call: "lets not push as this is a pilot")**. Steps 8→10.9 all executed on
>    payment-settled-notification: 7 repos impl'd+reviewed (dual-lane, 2 HIGHs caught:
>    payments header-trust FIXED e47452b · notification public-tier in_app ACCEPTED QR2
>    w/ pre-prod ticket), system review caught cross-repo bound asymmetry F1 (fixed
>    ffcf1de), doc-sync applied same-change, cleanup+gitleaks clean (1 FP ruled),
>    7 notify drafts staged (all manual — TEAMS.md @TODO), GATE P approved THEN push
>    withheld. Push-ready LOCAL branches: notification 30c4872 · gitops dc19a00b ·
>    payments 7f7ffc3; holds: frontend/model-orch/flockchain/datathon (checkbox-only).
>    Retro: docs/learnings/payment-settled-notification.md (18e41f7) — 8 rule promotions
>    APPLIED (pipeline.md dispatch-mechanics/test-runtime-probe/zero-diff-security ·
>    Makefile all-extras+corepack · gitleaks-FP fingerprint · baseline fingerprint ·
>    doc-sync write-as-you-go). D50 run-metrics: per-dispatch ledger
>    changes/<slug>/metrics.yaml + rollup at DONE/PARK/ABORT (orchestrator plumbing,
>    no new agent — only orchestrator sees usage blocks); pilot ledger reconstructed:
>    45 dispatches · ~1.94M subagent tokens · 7.5% blocked-dispatch waste · 2 cap-deaths.
>    D51 model matrix (cost: pilot ~$170-350 all-top-tier → est. $50-90): per-agent
>    model frontmatter — OPUS triage/brainstorm/spec/executor/security/learning ·
>    SONNET validator/doc-review/reviewer/drift/doc-sync/cleanup/pusher/notify/
>    onboarding · HAIKU branch · FABLE per-dispatch opt-in only; overrides:
>    reviewer mode=system→opus, mechanics/verify-only dispatches→down-tier.
>    Rationale + A/B protocol in pipeline.md "Model matrix". D52 verify-only
>    BATCHING: pure-verification repos → ONE batched executor + ONE batched review
>    (pilot: 4 repos = 8 dispatches/~359k tokens for identical checks → est. 2
>    dispatches/~120k on sonnet). Carve-outs: code tasks → solo; gate-critical
>    verifications (QS2-class) → solo; batch write scope = ticks+commits only
>    (sole sanctioned exception to one-agent-per-repo). D53 output diet: YAML-only
>    returns, file:line evidence (no pasted output/code), no field restating —
>    fields stay human-readable (one-line stories for gates/audits); EXEMPT
>    notify+learning+all orchestrator-rendered human surfaces (reviews/* keep
>    full context). Est. ~15% output cut. Cost stack COMPLETE: D50 measure ·
>    D51 tiers (~65%) · D52 batching · D53 diet → pilot $170-350 → est. $40-75.
>    Gate#2 blocker-candidate recorded: Kong X-User-Id
>    strip/inject evidence OPEN (plugin source repo + ostrich-user /validate/user).
> **NEXT:** resume push when ready: `/pipeline --resume payment-settled-notification`
>    → step 11 (needs `gh auth login` for PRs; SSH push verified). Phase 2 integrate +
>    e2e (6 items in reviews/system-cycle1.yaml e2e_deferred) now runnable via D55
>    developer-assisted local env (recipe + hand-off); no longer dead-ended on D21.
>    Human follow-ups: fill docs/TEAMS.md handles (P7) · QR2 pre-prod remediation ticket ·
>    notification test-DB container psn-notif-test-pg left running for resume.
> **TODAY 2026-06-12 — GOVERNANCE + SECURITY (DONE, D54):** closed playbook 04/06 gaps.
>    · guard.sh HARDENED (F1/F2/F3, tested 14 cases): secret-read now blocked across
>      ALL interpreters (python3 -c/sed/awk/xxd/base64), not just cat; `gh auth token`
>      blocked (cred leak); history-rewrite (filter-branch/repo/bfg) blocked; gitleaks
>      missing → ASK not silent-pass. Hook = authoritative L1 (exit 2 beats allowlist),
>      so the 363-entry settings.local.json allowlist stays = ergonomics, security = hook.
>    · THREAT MODEL written: docs/security/threat-model.md (STRIDE-lite, L1/L2/L3 control
>      map). Headline residual = S1 (steered agent runs attacker code in unsandboxed shell)
>      → owned by durable orchestrator. I2/SC1/T1/R1/D1 logged as accepted-for-pilot.
>    · EVAL harness: eval/check.py + eval/golden/payment-settled-notification.yaml +
>      `make eval FEATURE=<slug>` — regression check (must-catch findings + verdict class,
>      not byte-identity). Self-test passes; negative test (stripped HIGH) → exit 1.
> **DURABLE ORCHESTRATION — RIGHT-SIZED 2026-06-12 (cost-driven):** the standalone
>    API-service design is DEFERRED — it bills per-token separately from the Claude Code
>    subscription (pilot ran on subscription at ~0 marginal cost; API would meter a free
>    workload). KEEP Claude Code (subscription) as orchestrator; the right-sized build =
>    run cursor (run.yaml) + doorbell (NL resume). **BUILT 2026-06-12:** pipeline.md "State &
>    resume" now defines the `run.yaml` cursor (current_step/step_status/paused_reason/
>    last_good_commit, per-run, machine-owned), the persist-running-before-work durability
>    ordering, pause-on-cap, and the doorbell NL-resume protocol; the parked pilot got a
>    real run.yaml (cursor: step 11, paused/parked, f2c45f2). A cap/crash PAUSES → resume
>    from bookmark. DEFERRED (blueprint kept): standalone service · ALL §5 security
>    (sandbox/egress/supply-chain YAGNI for trusted input; cost-ceiling moot on flat-rate;
>    gate-log = solo polish) · webhook. Docs: durable-orchestrator.md §0 + plan banner + §3q.
>    ↓ below = the deferred full-service blueprint record.
> **(DEFERRED blueprint) Phase 2 standalone-service design DONE 2026-06-12:**
>    `docs/design/durable-orchestrator.md` (+ §3q amendment). Python; home-grown durable
>    runner over the committed-file spine (NOT Temporal — async gates out of scope); doorbell
>    (NL chat intake → confirm → launch) + worker (durable engine, SEPARATE process from agent
>    sessions = fixes the usage-cap death); commit-after-step bookmark + run cursor; swappable
>    agent-dispatcher so durability is stub-tested (kill-everywhere + exactly-once). v1 scope =
>    crash-resilience ONLY. DEFERRED increments: §5 security (sandbox/egress/cost-ceiling/gate-
>    log/supply-chain — S1/I2/D1/R1/SC1) · webhook auto-start (Home B host).
>    BUILD PLAN DONE 2026-06-12 → `docs/design/durable-orchestrator-v1-plan.md` (10 TDD tasks,
>    build-ready; cursor resolved to sibling run.yaml). EXECUTION DEFERRED to a fresh session
>    (user plan: finish all designs first; the fresh A/B pilot doubles as the Level-3 E2E test).
> **OUT OF SCOPE (user call 2026-06-11):** async human gates (D35 routing.yaml
>    owners/SLA/escalation) — gates stay interactive until further notice.
> **2026-06-11 night consistency review:** fresh-eyes doc-review (sonnet, $1.2) over
>    runbook+16 agents+schemas found 9 defects (5 HIGH: doc-sync Write contradiction,
>    security N/A verdict enum, metrics model field, executor baseline field, D52
>    verify-only criterion vs schema enum + executor ONE-repo identity) — ALL FIXED.
>    Industry check: SDD = 2026 norm (Spec Kit/Kiro); 3-gate governance ahead of market;
>    cross-org umbrella remains first-of-kind. Playbook alignment: layers 1-2 full,
>    governance partial (evals missing → tomorrow), CDC = Analysis B (deferred, known).
> PARKED: GitHub remote + push (user call) · routing.yaml owner names · pr_target/promotion
> confirm with teams · hackathon CSV anomaly (ask the platform/infra lead before deletions) · D21 secret source ·
> rotate 2 old PATs · SP boundary config (suppress docs/superpowers/specs) · Analysis-A
> code-tracing queue (SERVICES.md [todo] edges).
