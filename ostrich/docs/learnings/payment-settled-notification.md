# Learnings — payment-settled-notification (pilot, 2026-06-10 → 06-11)

First end-to-end run of /pipeline. Part 1 (steps 0–5) written manually
2026-06-10 (learning-agent not yet built); Part 2 (steps 6–10.9) added by
learning-agent at the 13.6 retro. Run PARKED at pre-push by user choice
("pilot") — treated as a completed phase-1 run, not a failure. 3 branches
push-ready local (notification 30c4872 · gitops dc19a00b · payments 7f7ffc3).
Full run record: DECISION_LOG.md §3u; run journal = affected.yaml
status comments + hub commits cfac188..f2c45f2.

## Part 1 — spec phase (steps 0–5): mistakes / traps (and the rule that prevents each)

1. **Verified code facts on the wrong branch.** Brief was grounded on the
   checked-out `main` (Stripe scaffold); the deploy baseline `qa` is a Razorpay
   billing service. → Rule: evidence from a working tree must state WHICH branch;
   re-verify on the manifest base_branch (executor task-0 pattern; agent-file
   caveats added). *Recurrence check at run time: QS1 fold held — provider-agnostic
   impl on qa machinery shipped clean (questions.yaml QS1, reviews/ostrich-payments-cycle1.yaml).*
2. **Root `rg` silently missed every child repo** (hub .gitignore ignores org
   dirs). → Rule: always grep explicit org-dir paths (encoded in spec-agent +
   impact-validator).
3. **CGC `find_callers` = 0 is not "no callers"** (Protocol/dynamic dispatch
   invisible). → Rule: complement with `find_code` + grep before concluding.
4. **"expand/contract" was claimed but not sequenced** (enforcement before
   caller). Doc-review caught it. → Rule: breaking change = explicit
   expand→caller→contract steps with the gate ON the contract step. *Run-time
   payoff: system review verified the CONTRACT step ABSENT from the expand merge
   (reviews/system-cycle1.yaml gate2_package) — the sequencing rule held end-to-end.*
5. **openspec 1.4.1 validator quirks** cost a fix cycle: SHALL must open the
   first requirement body line; every seed needs ≥1 delta (verify-only repos
   get a stub). → Now canonical in umbrella schema instructions.
6. **Agent reports drifted from reality** (branch-agent echoed assumed bases;
   missed a validation failure). → Rule: report DERIVED facts (merge-base),
   never inputs echoed back; validate every artifact, including config-only.

## Part 2 — run phase (steps 6–10.9): mistakes / traps (and the prevention each)

### Harness traps (cost real dispatches/time; none corrupted state)

7. **Background subagents get Bash auto-denied** — no permission-prompt channel
   exists for backgrounded dispatches; 3 dispatches wasted before switching to
   foreground (orchestrator run log; re-dispatch visible at 7f6e518). → Rule:
   dispatch pipeline subagents FOREGROUND only; parallelism comes from
   parallel foreground Task calls, never background mode.
8. **Subagents inherit the orchestrator shell cwd as sandbox scope.** One `cd`
   into the frontend repo (for yarn) poisoned a wave of dispatches scoped to
   the wrong root (orchestrator run log). → Rule: orchestrator never changes
   its own cwd — absolute paths everywhere; any `cd` lives inside a subshell
   in the command string.
9. **Agent deaths on session usage caps are survivable iff state is on disk.**
   notification executor died at 69 tool-uses — work survived AS COMMITS,
   resumed surgically (cc1cf49 "notification 7/8 resume state"); doc-sync died
   at 42 tool-uses with NOTHING written — total loss, full re-run (d12b96d is
   the re-run's output). → Rule: every agent writes/commits work products
   INCREMENTALLY as derived, never batched at the end; a death must lose only
   the in-flight item. (Extends the Part-1 "committed-state checkpoints" win —
   second occurrence, now both directions proven.)
10. **`make deps` npm fallback broke on a yarn4/`packageManager` repo** —
    Node 25 dropped bundled corepack; fixed mid-run by global corepack
    install (frontend deps "in flight" at READY, affected.yaml status
    cfac188). → Rule: JS deps must respect the repo's `packageManager`
    field/lockfile (corepack+yarn), and doctor should warn when
    `packageManager` is set but corepack is absent. (Makefile proposal.)
11. **`uv sync` does not install `[project.optional-dependencies].dev`
    extras** — notification had no pytest until the orchestrator ran
    `uv sync --extra dev` manually. → Rule: deps step installs extras
    (`uv sync --all-extras`) so the READY guarantee "executors never install
    deps" actually holds. (Makefile proposal.)

### Process gaps

12. **READY verified deps/index/drift but not TEST RUNTIME.** notification's
    suite is DB-backed (real asyncpg engine in conftest); no test DB existed →
    executor env-blocked mid-wave (7f6e518), QR1 human round-trip, orchestrator
    provisioned throwaway Postgres `psn-notif-test-pg` mid-IMPL
    (questions.yaml QR1). → Rule: READY probes each affected repo's test
    runtime (DB/queue-backed conftest, no testcontainers) and provisions
    throwaway containers BEFORE fan-out.
13. **TEAMS.md @TODO handles made ALL notifications manual.** Every one of 5
    teams across 7 drafts fell to `manual_notify` because every TEAMS.md row
    carries `@TODO-*` and no repo has CODEOWNERS (notify/drafts.yaml). The
    triage `knowledge: 2` score (SERVICES.md `[todo]` edges) predicted exactly
    where this debt would land. → Rule: knowledge debt is a measurable run
    cost — fill TEAMS.md handles / add CODEOWNERS before the next cross-team
    feature (human task; proposal below).
14. **gitleaks false positive (docs example) cost a GATE P round-trip** — no
    .gitleaksignore baseline existed, so a known-benign docs example reached
    the human gate (affected.yaml gates.push_approved note: "ruled FALSE
    POSITIVE → .gitleaksignore fingerprint"). → Rule: a human-ruled FP gets
    its fingerprint written to .gitleaksignore in the same cleanup pass, so
    the identical hit never re-fires at a gate.
15. **Security lane had no rule for zero-source-diff repos** — 5 ad-hoc "N/A —
    documented deviation" rulings in one run (frontend, model-orchestrator,
    flockchain, datathon checkbox-only; gitops 1-line config —
    reviews/ostrich-notification-cycle2.yaml verify_only_security_ruling,
    reviews/ostrich-gitops-cycle1.yaml). → Rule: codify it — zero-source-diff
    repo ⇒ security lane N/A by rule, reviewer lane still verifies claims.
16. **Pre-existing red baseline taxed every review cycle.** payments qa
    carries 13 red tests; each review cycle re-proved "identical baseline set"
    from scratch (cycle 1: throwaway-worktree reproduction at seed 12f5910;
    cycle 2 again — reviews/ostrich-payments-cycle*.yaml). → Rule: record the
    baseline suite fingerprint (counts + failing test ids @ base SHA) ONCE at
    branch step; reviewers diff against the recorded fingerprint instead of
    re-deriving it.

## What worked (keep doing)

- **Frozen contracts at Gate#1 → safe parallel impl** (D40 exists because of
  this). Held for the full run: 7 repos coded in parallel, zero merge
  conflicts, contract drift handled without unfreezing (next bullet).
- **D35 mechanics lane absorbed contract drift 3× without unfreezing specs**
  (payments webhook path/header d704374; notification schema documents
  deployed reality 930c382; "mechanics fix #2" for downstream consumer gaps —
  model-orch/flockchain/datathon reviews). Spec stayed the source of truth;
  no Gate#1 redo needed.
- **Committed-state checkpoints survived agent deaths — again** (2 deaths this
  run on usage caps; the one with commits resumed cheaply, the one without
  was a total loss → lesson 9). Second feature-run proof.
- **Adversarial independence pays, now with a second lane of evidence**: the
  parallel security lane found 2 HIGHs the reviewer lane rated low/med or
  missed (payments header-absent trust — reviewer had it low, security stated
  the exploit; notification anonymous in_app create — reviewer med, security
  HIGH → QR2). Dual-lane per-repo review is load-bearing, not redundancy.
- **System-mode review catches what NO repo-scoped review can**: F1
  cross-repo bound asymmetry (unbounded create-intent user_id vs notification
  max_length=100 → 422→5xx→permanent redelivery loop) — invisible from either
  repo alone (reviews/system-cycle1.yaml F1).
- **Verify-only slices are real reviews, not checkbox theater**: flipped one
  spec-time assumption (datathon = REAL consumer, 10 callsites — was
  "prune-candidate") and adversarially confirmed another (frontend
  create-intent unconsumed — Gate#2 precondition now rests on it). Fail-toward
  over-inclusion in affected.yaml remains correct: low-confidence rows were
  wrong in BOTH directions and cheap to resolve.
- **Pipelined per-repo reviews** (each repo enters step 10 at impl-done; don't
  wait for the slowest executor) — kept 7 repos moving through 2 review cycles
  in a single day.
- **questions.yaml as the mid-run human channel works**: QR1 (test DB) and
  QR2 (HIGH accepted-for-pilot with pre-prod ticket as condition) folded
  cleanly into state, gates, drafts, and PR text with zero ambiguity later.
- **Mechanical verdicts prevented benefit-of-the-doubt drift** (triage
  formula, doc-review matrix, review verdict routing) — held in Part 2 too:
  CHANGES-REQUIRED → scoped fix cycle → cycle-2 re-probe, twice, no
  litigation.
