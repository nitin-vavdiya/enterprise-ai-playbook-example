# Learnings — notification-priority-reason (Pilot dry-run, CGC-integration shakedown, 2026-06-19)

A deliberately small **single-repo additive contract change** run as a PILOT dry-run
to exercise the full pipeline end-to-end on the freshly-merged CGC integration
(real CGC 0.5.1 + FalkorDB Lite, see MEMORY `cgc-integration-parked`). The ticket
asked to add an optional `priority_reason` enum to the notification event payload
across **3 repos** (ostrich-notification, ostrich-frontend, vaultnest-job-producer);
CGC + grep evidence collapsed it to **1 repo** at Gate 1. The run reached a clean
PASS (non-breaking, additive) and **PARKED at Gate P pre-push per the pilot
directive — no push, no PR, no merge; local-only.** Retro-at-park (D56).

- Run state: `openspec/changes/notification-priority-reason/`; richest sources are
  `metrics.yaml` (17 dispatches + 3 embedded RETRO FINDING comment blocks), the
  step-10-system `reviews/ostrich-notification-cycle1.yaml`, `doc-sync-draft.yaml`,
  `notify/drafts.yaml`, `affected.yaml` (the prune narrative), `questions.yaml`.
- Run journal = hub commits for the slug; the local feature branch
  (`feat/notification-priority-reason`, impl `6b7ee7f`, test-fix `f0838c2`,
  doc-only `3b64772`) was committed locally and **never pushed** (pilot).
- Triage: REFINE (completeness/clarity/testability all 3), size M, zero risk flags.
  The REFINE verdict was RIGHT — the ticket's transport/carrier ambiguity and the
  missing per-repo ACs were exactly what brainstorm Q1 + the impact lane then
  collapsed. A thin ticket caught at intake, resolved by evidence, not assumption.
- **Source run still resumable** — if this feature is later shipped, the DONE retro
  UPDATES these entries (dedup rule), never clones them. Rule proposals below carry
  the "source run still resumable" note for the human.

## Mistakes / traps (each with the rule that prevents it)

1. **CGC re-index is NON-ATOMIC and crashed on this repo — a failed refresh left
   ostrich-notification with ZERO graph (worse than before the refresh).** ⚠ **OVERSTATED — see the ★ CORRECTION after trap 2: the graph was NOT wiped (1559 nodes verified); it errored but stayed populated/stale.** ★ The
   run's most actionable tooling finding. At step 7 the orchestrator's follow-up
   `make index-affected FEATURE=notification-priority-reason` chose the `update`
   verb (the repo was already in the FalkorDB `list`), DELETED the old index, then
   the rebuild crashed with `'NoneType' object has no attribute 'split'` — leaving
   the repo with no graph at all. The engine binary stayed healthy; only the graph
   was gone. This is the SAME class as the known v0.5.1 whole-dir bug recorded in
   MEMORY `cgc-integration-parked` as flockchain-only — it now **reproduces on a
   second repo** (ostrich-notification), so it is not flockchain-specific.
   Two distinct sub-defects:
   (a) the CGC `update`/`index` crash itself (upstream 0.5.1 bug);
   (b) `make index-affected` is **delete-then-rebuild, not build-then-swap** — the
   Makefile (`index-affected:`, lines 88–90) runs the index verb and on the
   "an error occurred" grep only PRINTS a manual-recovery hint (`delete <repo> &&
   re-index`); it neither fails the target nor restores the prior graph, so a
   crashed refresh is strictly destructive.
   IMPACT was contained: A3 degrade-to-grep held, IMPL was TDD+grep, and crucially
   **spec-agent + impact-validator had a working CGC graph EARLIER in the run**
   (the pre-refresh index still existed at steps 3–4 — that is when the scope-prune
   evidence was gathered). The headline CGC win happened BEFORE the index broke.
   Evidence: `metrics.yaml` RETRO FINDING (step 7 re-index); Makefile:88-90.
   → **Rule (tooling): `make index-affected` MUST refresh atomically —
   build-into-a-temp/new-graph then atomically swap, so a failed rebuild leaves the
   PRIOR graph intact (never delete-then-fail). AND the target must FAIL LOUD
   (non-zero) on "an error occurred", not just print a hint — a silent zero-graph
   is exactly the degrade the run shouldn't mask. Separately, pin/upstream-fix the
   CGC 0.5.1 `'NoneType'...split` crash now that it reproduces on a 2nd repo.**
   (proposal P1)

2. **`make doctor` reported "CGC indexed ✓" for a repo with ZERO live graph —
   false-green that masks the degrade.** ⚠ **OVERSTATED — see CORRECTION below: the graph had 1559 nodes, so doctor's "CGC indexed ✓" was correct, NOT a false-green over a dead graph.** Directly downstream of trap 1: after the
   step-7 re-index deleted+failed, `make doctor FEATURE=notification-priority-reason`
   still showed `ok "ostrich-notification: CGC indexed"`. The probe
   (`tools/doctor.sh:99`) does `codegraphcontext --db falkordb list | grep -qE
   "<repo-name>"` — it asserts the repo NAME APPEARS in the list, i.e. a marker, not
   that the graph has any nodes. A deleted-then-empty graph can still surface its
   name. So the one check meant to catch the degrade reported healthy.
   Evidence: `metrics.yaml` RETRO FINDING (step 8 READY); tools/doctor.sh:98-100.
   → **Rule (tooling): doctor's per-repo CGC check must verify graph LIVENESS
   (node/relationship count > 0 for the repo), not just name-presence in the
   `list`. A zero-node graph is `warn: indexed-but-empty (re-index)`, not `ok`.**
   This sharpens pilot-job-priority lesson-8 (doctor should distinguish "CGC daemon
   down" from "this feature not indexed") with a THIRD state the marker-probe can't
   see: "name present but graph empty." (proposal P2)

   **★ CORRECTION (2026-06-20, P2 deep-dive — VERIFIED against the live graph):** traps 1 & 2
   OVERSTATED the incident. `stats` / `query` on the ostrich-notification graph show **1559 nodes
   (126 files / 395 functions), NOT zero** — and it lacks the impl-commit symbol `PriorityReason`
   (control query for the pre-existing `NotificationCreateRequest` returns nodes, so the query is
   sound), confirming it is the step-7b index: the re-index ERRORED on a file (`None.split`) but did
   **NOT wipe** the graph. Therefore: (a) "ZERO graph / strictly destructive / worse than before" is
   WRONG — the rebuild populated the graph; the zero-graph risk is real only if the rebuild crashes
   EARLY (not observed this run); (b) `make doctor`'s "CGC indexed ✓" was **correct** (1559 nodes) —
   it did NOT false-green a dead graph; (c) **P2 (node-count liveness) is DROPPED** — a `count>0`
   check would ALSO have passed (1559>0); the real failure mode was STALENESS / partial-error, which
   **P1-Tier1 (fail-loud at index time) already catches**. Root cause of the bad claim: a run-time
   "zero graph" INFERENCE from the `✓ Deleted old index` log line + the error, never verified with
   `stats` (a verify-before-asserting miss). P1's "strictly destructive" wording is softened; a
   staleness-detecting doctor check (index errored / predates HEAD) remains a possible future spike.

3. **branch-agent (HAIKU) created `feature/<slug>` but the canonical convention is
   `feat/<slug>` — a precise-string miss that broke the convention seven downstream
   consumers assume.** The branch name `feat/<slug>` is hard-coded in branch-agent's
   OWN contract (`branch-agent.md:20,50`), is BUILT DETERMINISTICALLY by
   `tools/branch.sh:28` (`branch="feat/$FEATURE"`), enforced by `guard.sh:135`
   (blocks protected-branch commits, message says "use feat/<slug>"), and ASSUMED
   by executor preflight, reviewer diff-scope, pusher, drift-resync, cleanup, and
   doc-sync. The HAIKU branch-agent produced `feature/...` anyway — it constructed
   the name from the prose instruction rather than invoking `branch.sh`, which would
   have made the name correct by construction. Doctor (FEATURE scope) caught the
   drift; the orchestrator renamed `feature/→feat/` to unblock — a manual recovery
   that should never have been needed.
   Evidence: `metrics.yaml` RETRO FINDING (step 8 READY); branch-agent.md:20,50;
   tools/branch.sh:28; guard.sh:135.
   → **Rule (deterministic, preferred): the branch-agent MUST obtain the branch name
   from `tools/branch.sh` (which already emits `feat/$FEATURE`) — never construct
   the prefix from a prose instruction. Belt-and-suspenders: `branch.sh` should
   REJECT/NORMALIZE any pre-existing branch whose prefix is not `feat/` for the
   slug, and the orchestrator's READY preflight should assert the created branch
   matches `^feat/<slug>$` before fan-out. Reconsider keeping branch-CREATE on haiku
   (D51) given a haiku miss on a precise-string instruction cost a manual rename.**
   (proposal P3)

4. **A single reviewer re-run is INSUFFICIENT acceptance evidence for a
   DB-persistence AC on a flaky harness — the dual-lane caught a 3-way
   disagreement the repo lane alone PASSED.** ★ The run's most important quality
   finding. The same code produced three different results: executor self-reported
   22 pass / 2 skip / 1 fail; the repo-lane reviewer re-ran and confirmed exact-match
   GREEN; the system-lane reviewer re-ran independently and got 18 pass / 2 skip /
   **5 fail RED**. Root cause (system reviewer + executor cycle-2 trace): the shared
   throwaway Postgres was **never truncated between process runs**, and the service's
   `idempotency_key` short-circuit returned a STALE row from a prior run instead of
   persisting the new one → read-backs asserted against stale data; the truncated-DB
   vs dirty-DB starting state exercised DIFFERENT code paths, so result depended on
   run order. (A secondary factor in the first trace was a conftest autouse engine
   dispose/recreate making a committed write invisible to a fresh `connect()`.)
   The PRODUCTION write path was verified correct by all three agents — a
   TEST-ISOLATION defect, not a feature bug. Fix was **test-only** (per-run
   uuid-salted idempotency keys + read-back via the app's own session keyed on row
   id), proven deterministic across 6 runs including 5 dirty-DB runs; `weakened_tests=0`.
   Evidence: `metrics.yaml` RETRO FINDING (step 10 system) + rows step-10-system
   cycle1 (`blocked` RED) vs cycle2 (`done` PASS, 14 pass x6 order-independent);
   step-10-fix executor cycle2 (`f0838c2`).
   → **Three rules:**
   (a) **(reviewer-agent)** a single re-run is NOT acceptance evidence for a
       DB/persistence AC on a non-deterministic harness — for any AC asserting a
       persisted-then-read-back invariant, the reviewer re-run MUST be
       ORDER-INDEPENDENT (run the suite at least twice, including against a
       dirty/non-empty DB) before a GREEN verdict.
   (b) **(orchestrator READY probe)** the test-runtime DB provisioned at READY must
       support PER-TEST ISOLATION (transaction-rollback-per-test or
       truncate-per-test fixture), NOT just a shared container — a shared
       never-truncated DB makes persistence ACs order-dependent.
   (c) **(executor-agent test-authoring)** fixed/static `idempotency_key`s (or any
       natural unique key) in tests against a non-truncated shared DB is an
       ANTI-PATTERN — salt per-run (uuid) so a re-run can't collide with a prior
       run's row; read back through the app's own session, not a fresh engine.
   (proposal P4) This is also the strongest evidence YET that the D40 dual-lane /
   independent-rerun design is load-bearing — see "What worked".

5. **The doc-review FAIL→fix cycle was spent entirely on prune-residue — the first
   spec pass left no tombstones for the scope it pruned.** spec-agent applied the
   impact-validator prune at step-4 cycle-1 (3 repos → 1), but the step-5 doc-review
   then FAILED with **5 prune-residue findings** (artifacts still referencing the
   pruned vaultnest-job-producer / ostrich-frontend slices), forcing a spec cycle-1
   fix (`metrics.yaml` step-5: doc-review cycle0 FAIL → spec cycle1 fix → doc-review
   cycle2 PASS). The prune was correct; the COST was that the residue wasn't cleaned
   in the same pass that did the prune.
   Evidence: `metrics.yaml` rows step-4 cycle1 (apply prune) → step-5 cycle0 (FAIL,
   5 prune-residue) → step-5 cycle1 (fix 5 findings) → step-5 cycle2 (PASS).
   → **Rule (spec-agent): when a prune removes a repo/slice from scope, emit
   pruned-scope TOMBSTONES in the SAME pass — the prune narrative belongs in
   affected.yaml `unchecked[]`/`PRUNED` (it does here) AND every other artifact
   (proposal.md / design.md / tasks.md / ACs) must be swept for stale references to
   the pruned slice IN THE PRUNE COMMIT, so doc-review verifies a clean state
   instead of a FAIL→fix loop.** (proposal P5; cost ~64k tok of avoidable cycle)

6. **D59 contract registry pointer (`notification-create.openapi.ref.yaml`) was
   again DIR-MISSING — correctly deferred to push/step-13 (which a pilot never
   reaches).** The pointer's `pinned_ref` must be a merged SHA; a pilot parks
   pre-push so creating it would dangle. doc-sync handled this exactly right
   (`deferred: D1`, owner `push-archive-step (step 13)`) and the H1 SERVICES.md
   draft notes the existing `pinned_ref b7330f2` is now `[stale]` so the map stays
   honest without the file. This is the THIRD consecutive pilot where the D59
   pointer was absent for a first-touched contract (notification-reply-to,
   pilot-job-priority, now this) — but here the deferral was correct-by-design, not
   a gap. The existing D59 owner assignment (created at the merge SHA at step 13)
   held; the recurrence is just that a pilot can never exercise the step-13 half.
   Evidence: `doc-sync-draft.yaml` deferred D1 + hub_task H1; `affected.yaml`
   contracts[].
   → **No new rule** (the owner exists and behaved correctly). RECORDED as the
   third recurrence to strengthen pilot-job-priority lesson-5 / notification-reply-to
   P4: the D59 step-13 pointer-creation half is STRUCTURALLY un-exercisable by a
   pilot — note this so a future "the pointer is missing" observation on a parked
   pilot is recognized as expected, not a defect.

7. **Executor cap-death mid-cycle-2 resumed cleanly via fresh re-dispatch (zero
   progress, clean tree → not a SendMessage-resume).** The first cycle-2 executor
   died on an API `Connection closed` after 3 tool-uses, BEFORE any edit (clean
   tree). The orchestrator detected the clean tree and re-dispatched FRESH rather
   than resuming a partial session; tokens recorded `lost` per D50. The re-dispatch
   completed the test-only fix. Confirms cap-death handling works AND the
   partial-vs-zero-progress distinction (clean tree → fresh; dirty/committed → resume).
   Evidence: `metrics.yaml` rows step-10-fix cycle2 (`cap-death`, tool_uses 3,
   clean tree) then cycle2 (`done`, `f0838c2`).
   → **No new rule** — keep-doing (see below); fourth proof of the cap-death
   resilience pattern (payment-settled L9, pilot-job-priority keep-doing).

8. **Missing per-repo CLAUDE.md triggered the step-8 ask-once scaffold; the
   scaffold-before-impl ordering left 2 micro-doc-gaps that doc-sync then caught.**
   ostrich-notification had no CLAUDE.md, so the repo-onboarding-agent scaffolded one
   on the branch (commit `7e09e5e`) — worked as designed. But the scaffold was
   written BEFORE the impl commit (`6b7ee7f`), so two facts that only became final in
   impl were stale in the scaffold: (a) the enum.py member list omitted the new
   `PriorityReason`; (b) no Gotchas entry for the context-smuggle guard. doc-sync
   caught both (R2 Patch A/B). Net: the system self-corrected, but the ordering
   guarantees a predictable stale-scaffold class.
   Evidence: `metrics.yaml` step-8 onboarding row; `doc-sync-draft.yaml` R2 Patch A/B.
   → **Rule (low severity, process): the onboarding-agent's feature-awareness
   section should mark impl-dependent facts (new enum members, new gotchas) as
   `[fill-at-impl]` placeholders, OR the orchestrator should treat doc-sync as the
   reliable backstop for scaffold-vs-impl drift (it was here). Prefer the placeholder
   so doc-sync verifies rather than discovers.** (proposal P6, low)

## What worked (keep doing)

- **★ CGC + grep REFUTED the ticket's premise and collapsed scope 3 repos → 1 at
  Gate 1 — the cross-repo impact value CGC was integrated for.** spec-agent (step 3,
  CGC) and impact-validator (step 4, CGC, independent confirm) used the code graph +
  grep to prove EVIDENCE OF ABSENCE: vaultnest-job-producer has NO
  `/public/notifications` POST callsite (its only clients are
  `vaultnest_core_client.py` + `vaultnest_engine_job_client.py`; `api_routes.py` has
  zero notification routes; the only "notification" is an internal Azure SB
  termination message at `job_scheduler_service.py:1249`), and ostrich-frontend has
  NO notification read surface in any of its 4 workspaces (create response is
  `{id,status}`, the in_app read-list is PLANNED-not-impl per SERVICES.md). The two
  "set the field" and "render the field" slices were pruned because the data path
  for them DOES NOT EXIST. **What made it work:** (1) the CGC graph was healthy at
  steps 3–4 (the index broke only at the step-7 refresh, AFTER scope was decided);
  (2) the impact lane RE-RAN the spec's grep independently rather than trusting it;
  (3) brainstorm Q1 had already forced the carrier question, so spec arrived
  knowing what to verify. This is the same "impact lane refutes thin tickets"
  pattern as pilot-job-priority — now with CGC graph evidence, not just grep.
  Evidence: `questions.yaml` q1-producer-caller + q2-fe-surface (both PRUNE,
  proposed_default applied); `affected.yaml` PRUNED narrative + `unchecked[]`.
  → **Reusable pattern: on a cross-repo ticket that NAMES a producing/consuming
  repo, the spec/impact lanes verify the named callsite/data-path with CGC+grep
  BEFORE accepting the repo into scope — a named repo is a hypothesis, not a fact.
  Evidence-of-absence prunes a repo branch.** (This is the affirmative case behind
  the CGC integration; worth a golden — see proposals.)

- **Dual-lane / independent system re-run earned its cost a FOURTH time — it caught
  the flaky-harness false-GREEN the repo lane PASSED.** The repo-lane reviewer
  re-ran and confirmed GREEN; only the independent system-lane re-run (different
  process, different DB state) surfaced the RED. A single-lane pipeline would have
  shipped a test suite whose green was an artifact of run order. Load-bearing across
  four pilots now (payment-settled, notification-reply-to, pilot-job-priority, this).
  Evidence: `metrics.yaml` step-10-system cycle1 vs repo-lane cycle1.

- **Park-aware doc-sync discipline held (no dangling hub edits applied).** doc-sync
  drafted high-quality repo edits (R1 api-reference row, R2 CLAUDE.md enum+gotcha,
  applied on-branch `3b64772`) but the H1 SERVICES.md hub edit and the D59 D1 pointer
  were DRAFTED-NOT-APPLIED — applying a `[stale→re-pin]` annotation or a pointer with
  a never-to-happen merge SHA would dangle. Same correct restraint as the prior two
  pilots. Evidence: `doc-sync-draft.yaml` H1 (`drafted-not-applied`), D1 (deferred).

- **cross-team-notify caught a real queue-payload shape change.** The notify lane
  flagged that `notification_service.py:77` adds a `priority_reason` key to the
  dispatch/enqueue `data` dict — a queue message-contract change — and drafted an
  Infra notice to re-validate that queue consumers tolerate the new nullable key,
  plus a DBA notice for the migration. It also correctly distinguished "existing
  queue, new key" from "new queue." Evidence: `notify/drafts.yaml`
  infra-queue-payload + dba-migration.

- **The security context-smuggle guard was verified, not assumed.** The security lane
  confirmed `priority_reason` is sourced ONLY from the validated top-level field
  (`notification_service.py:62-66`), never from a colliding `context` dict key — the
  exact free-form-dict-bypass class the notification-reply-to P1 rule was written
  for. The rule's prevention pattern was applied proactively this run (guard present
  in the impl) and the reviewer verified it holds. Evidence:
  `reviews/ostrich-notification-cycle1.yaml` security.context_smuggle_guard.

- **Verdict routing + baseline-failure handling stayed disciplined.** The 2
  pre-existing baseline failures were reproduced on base and labeled pre-existing
  (not litigated); PASS-WITH-NOTES with no crit/high rode to Gate P without a fix
  cycle. Same discipline as the prior pilots.

## Cost / waste ledger (D50 — `metrics.yaml`, 17 dispatches)

- **17 dispatches; 1 cap-death (tokens `lost`, unreported per D50).** Recorded total
  across the reported rows ≈ **1.04M tok / ~625 tool-uses** (excludes the cap-death
  row and the learn step). Heaviest: executor cycle-0 impl (106k tok / 73 tools) and
  spec-agent cycle-0 (94k tok / 58 tools / ~42 min wall).
- **Avoidable waste this run:**
  - **doc-review prune-residue cycle ≈ 64k tok** (step-5 doc-review cycle0 FAIL 33.8k
    + spec cycle1 fix 31.6k) — preventable if the prune pass had emitted tombstones
    (trap 5 / proposal P5). This is the single clearest waste row.
  - **cap-death** (step-10-fix cycle2, 3 tool-uses then API connection closed,
    tokens `lost`) — true loss but bounded (clean tree, fresh re-dispatch, no rework).
  - The flaky-harness RED→fix (system cycle1 blocked + executor cycle2 + system
    cycle2) was ~150k tok but is NOT waste — it caught and fixed a real test-isolation
    defect that would otherwise have shipped a falsely-green suite.
- **Model matrix (D51 held):** opus on triage/brainstorm/spec-c0/executor/security/
  system-review; sonnet on impact/reviewer/doc-review/doc-sync/cleanup/notify/
  spec-cycles; haiku on branch-agent — and the haiku branch step is exactly where
  the precise-string miss happened (trap 3), the one place the matrix may be one
  tier too low for a string-exact instruction.
- **vs prior pilots:** the SMALLEST run yet (1 repo, 17 dispatches, ~1.04M tok) vs
  payment-settled (7 repos), notification-reply-to (2 repos / 25 disp / ~1.17M),
  pilot-job-priority (3 repos / 35 disp / ~1.89M). The token floor for a trivial
  single-repo additive change is still ~1M — driven by spec + executor + the
  dual-lane, not repo count. Honest read: the pipeline has a fixed per-feature
  overhead; this run shows what that floor looks like on the easiest possible change.
