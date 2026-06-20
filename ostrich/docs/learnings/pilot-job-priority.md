# Learnings — pilot-job-priority (Pilot 3, 2026-06-17)

Third pipeline pilot. Cross-org (OstrichAI-VaultNest producer + Ostrich-AI
consumer/FE), 3 repos / 2 contracts, the first-time typing of an Azure Service
Bus queue message. **Run PARKED at Gate P (approved, NO push — pusher never ran
per pilot directive); the run remains RESUMABLE.** This is the D56 retro-at-park —
if the feature later finishes, the DONE retro UPDATES these entries (dedup), never
clones them.

- Run state lives in `openspec/changes/pilot-job-priority/`; richest source is
  `PILOT-FINDINGS.md` (the running log). Ledger: `metrics.yaml` (35 dispatches,
  1 cap-death, ~1.89M billed tok). Run journal = hub commits through 288a9e9
  (`run.yaml last_good_commit`); 3 local feature branches committed, never pushed
  (producer c5e9716/migration · flockchain 9b406b8 final · frontend caa02240).
- Triage: GO, size M, scores 4–5, zero risk flags, zero clarifying questions —
  and the run partly REFUTED that confidence (a 3-cycle HIGH convergence + a
  mechanism the human confirmed at Gate 1 that turned out architecturally flawed).
  The triage score was right about *intake*, not about *latent design risk*.

## Mistakes / traps (each with the rule that prevents it)

1. **A green test suite ran on a DISHONEST fake of a stateful broker — and a
   reviewer that only re-ran the suite was fooled by it.** ★ The run's headline.
   On flockchain the cycle-2 fix ("leave non-winners unsettled instead of
   abandoning them") shipped with a regression test asserting `loser.delivery_count
   == 0`. But the test's `FakeReceiver.__anext__` never increments
   `delivery_count` on iteration — so the assertion only proved `abandon` wasn't
   called, NOT that the count stays unpoisoned. The sonnet reviewer PASSed on the
   green suite; the opus security lane reasoned about the REAL system (ASB PEEK_LOCK
   increments DeliveryCount at *delivery* time, not just on abandon — so a
   repeatedly out-prioritized job still hits MAX_DELIVERY_COUNT=3 → auto-DLQ →
   silent loss) and returned CHANGES-REQUIRED, escalated to HIGH.
   Evidence: `reviews/ostrich-flockchain-cycle2.yaml` (`lanes_disagree: true`,
   `test_quality_finding`, `asb_truth`), `metrics.yaml` cycle-2 reviewer note
   ("fooled by inadequate FakeReceiver").
   → **Rule (reviewer-agent + executor-agent): when a test uses a fake/double/stub
   for a STATEFUL external system (broker / queue / DB / cache), the review MUST
   verify the fake's semantics match the real system for the property under test —
   a green suite on a naive fake is NOT assurance. Acceptable proofs: (a) a
   documented-semantics contract test, (b) a live-broker/DB integration test, or
   (c) the executor demonstrating the fake's honesty by running the OLD (buggy)
   code under the SAME fake and showing it FAILS.** The cycle-3 reviewer did
   exactly (c) and it worked (`ostrich-flockchain-cycle3.yaml`
   `fake_receiver_honest: yes` "verified by executing cycle-2 prod under cycle-3
   fake → fails"). Promote to a rule. (proposal P1)

2. **The Gate-1 mechanism the human confirmed was architecturally impossible on a
   broker FIFO.** Doc-review cycle-1 F1 correctly flagged that the destructive
   `receive_message_conditional` can't peek+sort; the fix locked
   "peek-then-receive-by-sequence" and the human CONFIRMED it at Gate 1. But you
   cannot cherry-pick a non-head message from an ASB queue without
   delivering/deferring (DeliveryCount-bumping) the ones ahead of it — the
   confirmed mechanism was wrong, and neither spec, doc-review, nor impact caught
   it. Only adversarial security review at the code level (cycle 2) did; the real
   fix (ASB `defer_message` + receive-winner-by-sequence) is a *different*
   primitive (cycle 3, commit 9b406b8).
   Evidence: `PILOT-FINDINGS.md` Gate-1 ("peek-then-receive-by-sequence mechanism
   CONFIRMED") vs Step-10 cycle-2 `architectural_note`; `questions.yaml` q-thread.
   → **Rule: a Gate-1 "mechanism confirmation" that depends on broker/queue
   ordering or delivery semantics (peek vs receive, redelivery, DLQ, dedup,
   ordering guarantees) MUST be backed by a broker-semantics check (cite the SDK
   docstring / delivery-count rule) OR deferred to a spike — a human confirming a
   plausible-sounding mechanism is not a substitute for verifying the broker can
   actually do it.** (proposal P2)

3. **The FE↔BE seam was mapped one endpoint too shallow — spec AND the adversarial
   impact lane both assumed the wrong producing endpoint.** AC1 ("priority visible
   wherever job detail is shown") was implemented against flockchain `JobItem`
   (the list API). But the admin job-detail card actually fetches
   `getJobDetails → /ropa-logs/by-job → BlockchainJobDetailsPayload` (fields derive
   from `ropa_logs[0]`), which carries NO priority — so the card would always show
   'normal'. Spec, doc-review, AND impact-validator all missed it; only hands-on
   impl (the frontend executor's grounded read of the real data path) caught it.
   Evidence: `PILOT-FINDINGS.md` Step 9 + Gate 1.5; `questions.yaml` q5;
   `reviews/ostrich-frontend-cycle1.yaml` notes_to_pr; `metrics.yaml` frontend
   executor row (`blocked`, SEMANTIC spec-mismatch).
   → **Rule (spec-agent + impact-validator): when a UI consumer is added for an
   AC "visible/displayed" requirement, TRACE the actual FE data-fetch call chain
   (component → hook/service → HTTP path → producing endpoint's response model) to
   the endpoint that FEEDS the surface — do not assume the obvious/eponymous
   response model. The endpoint that the surface reads is the contract target, not
   the model that shares the entity's name.** (proposal P3)

4. **doc-review-agent's first dispatch returned invalid output — it trailed off
   mid-investigation before emitting the contract YAML verdict, forcing a
   re-invoke.** Cost a blocked dispatch (36,319 tok). When instructed to emit the
   verdict FIRST on the cycle-2 re-review, it produced valid output cheaply (26.6k).
   Evidence: `metrics.yaml` step-5 cycle-1 row (`outcome: blocked,
   "invalid-output: trailed off before final YAML verdict"`) vs cycle-2 row
   ("verdict-first discipline worked").
   → **Rule (doc-review-agent): emit the YAML verdict block FIRST (verdict +
   coverage counts), THEN the evidence/findings prose — so a long investigative
   turn that exhausts its budget still returns a parseable contract.** (proposal P4)

5. **The two D59 contract POINTERS (`*.ref.yaml`) did not exist in the hub registry
   for either contract — the registry directories were entirely absent.** Both
   `contracts/OstrichAI-VaultNest/vaultnest-job-producer/` and
   `contracts/Ostrich-AI/ostrich-flockchain/` are DIR-MISSING; `design.md:134` and
   `affected.yaml` name the pointer paths as the DoD artifact, but nothing created
   them. (At park they were correctly NOT created — a `pinned_ref` of a never-merged
   SHA would dangle — but the gap is that pointer creation has no checklist owner.)
   Evidence: `notify/doc-sync-draft.yaml` H2/H3 (`DIR-MISSING`),
   `same_change_violations` (must-fix-before-push).
   → **Rule (spec-agent DoR/DoD): "create the D59 `*.ref.yaml` registry pointer
   per typed contract (with `pinned_ref` filled at the merge SHA)" is an explicit
   DoD checklist item — the registry pointer is the durable contract record and
   was missing for BOTH first-time-typed contracts this run.** This is the same
   D59-resolution class flagged in notification-reply-to (P4 there) — recurrence.
   (proposal P5)

6. **SERVICES.md mislabels the producer→flockchain transport as Celery/Redis when
   it is Azure Service Bus.** Standing hub-accuracy defect, independent of this
   feature. SERVICES.md:98-101 + line 14 + Analysis-A TODO #1 all describe the
   remote-node-fleet hot path as Celery/Redis; the diff proves it is the ASB
   `static-job-processor` queue. The Analysis-A #1 [todo] (the named "highest
   risk" untyped path) was premised on a refuted Celery assumption.
   Evidence: `notify/doc-sync-draft.yaml` H1 (CORRECTION 1–3); first flagged
   observation 6954 (2026-06-17). → **Apply the SERVICES.md ASB correction to the
   hub independent of whether this feature ships** (proposal P6 — it is a fact
   correction, not feature-specific edge data).

7. **TEAMS.md had no trigger row for 3 surfaces this run exposed** → all fell to
   `manual_notify`. (a) ASB queue-contract changes; (b) fleet job-selection/
   dispatch behavior changes (no owner — `@TODO-fleet-ops-handle`); (c) code-level
   security findings on PRE-EXISTING defects (the existing ACL/Security row fires
   only on Kong/auth CONFIG changes, not on a review-surfaced IDOR).
   Evidence: `notify/drafts.yaml` `proposed_teams_md_rows` + `manual_notify`.
   This is the SAME knowledge-debt class as payment-settled lesson-13 and
   notification-reply-to (TEAMS handles) — third recurrence; the cost is that
   every relevant notify falls to manual. → **Add the 3 rows; fill the fleet-ops
   handle (human).** (proposal P7)

8. **READY's CGC-indexed check reads as a per-feature failure when the CGC DB is
   simply not running** (environment-wide bootstrap gap, not a feature gap).
   `make index-affected` / `watch-affected` no-op without the CGC daemon; executors
   use Grep/Glob/Read so it's non-blocking, but the doctor signal is misleading.
   Evidence: `PILOT-FINDINGS.md` Step 8 (CGC index warn). → **doctor should
   distinguish "CGC daemon down" (env-wide) from "this feature not indexed."**
   (Minor; folded into proposal P8 doctor-signal cluster, low severity.)

9. **affected.schema has no slot for a branch commit SHA or a gate decision note**
   — the orchestrator hit `additionalProperties:false` folding branch results
   (`commit:` not permitted on a repo item; `decision/notes` not permitted on a
   gateRecord; `ready` is not a status enum). Durable record fell to commit
   messages / PILOT-FINDINGS instead.
   Evidence: `PILOT-FINDINGS.md` Step 7 "Orchestrator schema-fold friction."
   → **Schema gap to consider: a `branch_commit` field on the repo item and an
   optional `note` on gateRecord** (low severity; the data survives in commits).
   (proposal P8, deferred/low)

## What worked (keep doing)

- **★ Dual-lane review vindicated THREE ways in one run.** (1) Security out-caught
  the reviewer on the original abandon/DeliveryCount silent-loss finding (cycle 1);
  (2) security REFUTED a plausible-but-wrong fix the reviewer PASSED (the
  lock-expiry premise, cycle 2); (3) the miss traced to a dishonest test fake,
  which the cycle-3 reviewer then learned to verify (swap old code under the new
  fake). The adversarial reasoning lane caught what suite-re-running structurally
  cannot. Third consecutive pilot where the security lane is load-bearing, not
  redundancy. Evidence: `reviews/ostrich-flockchain-cycle{1,2,3}.yaml`.
- **The IMPACT lane earns its keep on thin tickets.** Impact-validator (sonnet)
  REFUTED 2 of spec's 4 repos with evidence-of-absence (remote-node is a Go HTTP
  repo that doesn't touch the ASB queue → the ticket's expected "Go/Python
  cross-language friction first" DID NOT EXIST; vaultnest-core submit path is a
  4-line stub) and ADDED the missed FE↔BE read-API seam + the 3rd publish site.
  A delta-scoped re-validation was ~4.4× cheaper than the full first pass (28k vs
  124k) — a real cost lever. Evidence: `PILOT-FINDINGS.md` Steps 4/4b/4c.
- **The TOOLCHAIN-PIN probe at READY paid off.** Producer declared only
  `requires-python >=3.11` (a floor, no pin) — the documented psycopg2/3.13 native
  break risk; READY pinned the run to 3.12 (`.python-version`, committed on the
  feature branch) and deps built cleanly. Same class as notification-reply-to's
  weasyprint/no-pin gap — the probe is now twice-proven. Evidence: Step 8.
- **Cap-death mid-cycle-3 resumed cleanly with ZERO corruption** — session cap
  hit, HEAD stayed at af84bc9 (nothing committed), `step_status:running` re-ran the
  step on re-dispatch. Validates run.yaml durability + the "commit incrementally,
  a death loses only the in-flight item" rule (payment-settled lesson-9), third
  proof. Evidence: `metrics.yaml` cycle-3 cap-death row (`tokens: lost`).
- **Cross-org expand/contract sequencing computed correctly** and the per-contract
  multi-role split handled a dual-role repo without choking (flockchain = ASB
  consumer/selector AND read-API producer, represented as two per-contract entries
  at merge_order 2; the single-valued role enum did not block it). System-mode
  review confirmed both wire seams aligned, expand/contract safe both directions,
  Gate 2 not required. Evidence: `reviews/system-cycle1.yaml`; `PILOT-FINDINGS.md`
  Steps 4b/10-system.
- **Mixed base branches handled without assumption error** — qa for the 2 Python
  BE repos, development for the React FE; flockchain was 40 commits behind
  origin/qa and the branch-agent fast-forwarded to the tip before branching (clean
  base, no drift). Evidence: `PILOT-FINDINGS.md` Step 7.
- **Park-aware doc-sync discipline.** doc-sync drafted high-quality hub edits but
  the orchestrator correctly did NOT apply them — applying SERVICES.md "typed by
  pilot-job-priority → pointer <merge SHA>" and the D59 pointers (whose pinned_ref
  is a never-to-happen merge SHA) would create dangling references to unmerged
  work. Only the generalizable SERVICES.md ASB *fact* correction is worth applying
  independent of the merge (proposal P6). Same trap notification-reply-to avoided.
  Evidence: `PILOT-FINDINGS.md` Step 10.5; `notify/doc-sync-draft.yaml`.

## Honesty limits (recorded, not hidden)

- **Per-agent token SPLIT (input / output / cache-read) is NOT observable from the
  Agent tool result** — only TOTAL `subagent_tokens`, `tool_uses`, `duration_ms`.
  So real-$ cannot be derived this run; `metrics.yaml` records totals only. This is
  a HARNESS limitation, recorded at the top of `metrics.yaml` and `PILOT-FINDINGS`.
  → propose recording this limitation in the runbook so future cost asks don't
  expect a split the harness can't give (proposal P8 cluster). Orchestrator's own
  context burn is not in the ledger (user checks `/cost`); cap-death tokens are
  `lost` (unreported).
- **Phase-2 live integration was honestly NOT runnable** here (no local Azure
  Service Bus; producer alembic migration needs a provisioned Postgres; flockchain
  app-boot needs `.env`; FE has no e2e). Recorded as `integration_coverage:
  skipped (needs-developer-env)` and surfaced at Gate P, NEVER silent — Level-A CDC
  (both sides, both contracts) is the standing contract guarantee in lieu of live.
  Keep this honest hand-off pattern (D55).

## Cost rollup (D50 ledger — `metrics.yaml`, 35 dispatches)

- **35 dispatches · 1 cap-death · ~1,892,581 billed tok (ex cap-death).** Waste
  ledger 85,198 tok (4.5%) = doc-review invalid re-invoke (36,319) + frontend
  executor `blocked` row (48,879). NUANCE: the frontend tokens were NOT truly
  wasted — its production code was accepted and kept; the only truly-lost work was
  the cycle-3 cap-death. Real waste ≈ <2.5% (the 36k invalid doc-review + cap-death
  overhead).
- **By tier (D51 matrix held):** opus 1.07M (x16 — triage/brainstorm/spec/executor/
  security/system) · sonnet 757k (x15 — impact/review/doc/cleanup/notify) · haiku
  67k (x3 — branch). No lane visibly under/over-powered.
- **vs prior pilots:** payment-settled (7 repos, all-top-tier) · notification-reply-to
  (2 repos, 25 dispatches, ~1.17M tok). This run: 3 repos / 2 contracts / cross-org /
  35 dispatches / ~1.89M tok — MORE dispatches & tokens than pilot-2 despite FEWER
  repos. Driver: the 3-cycle HIGH convergence + the cap-override + a genuinely
  harder algorithm (ASB selection), NOT repo count. Honest read: algorithmic
  complexity + a real defect convergence cost more than repo-count would predict.
- **Review-cycle counts:** flockchain 3 (the HIGH convergence) · producer 1 ·
  frontend 1 · doc-review 1 fix-loop (FAIL→PASS) · impact 1 re-validate · system 1.
- **Human-touch count: 4** — back-compat q1 · Gate 1 scope · Gate 1.5 FE blockers ·
  Gate P + flockchain cap-override (asked together). All genuine decisions; brave/AFK
  mode produced zero tool-permission-prompt breakthroughs.

## Tickets / follow-ups (not rule edits)

- **flockchain follow-up (REQUIRED for full AC1):** expose `priority` on the
  `/ropa-logs/by-job` response so the admin BlockchainExplorerDetails card shows
  real priority (deferred at Gate 1.5; the FE field is forward-safe but reads
  'normal' until this ships). `questions.yaml` q5; `notify/drafts.yaml` manual_notify.
- **Pre-existing IDOR in flockchain `get_remote_node_jobs`** — TICKETED, not fixed
  (pre-existing-issues-never-fixed-here). Notify ACL/Security to verify the ticket.
- **ostrich-frontend has NO test infrastructure** in any of its 5 workspaces (no
  vitest/jest/testing-library/jsdom) — the 3 mandated FE tests couldn't be written;
  gated on build+lint+testid by human decision. Recurring repo-readiness gap (FE
  no-test-infra). Stand up a test stack or codify the FE-gate exception.
- **producer should COMMIT an exact `.python-version`** on qa (it only declares a
  `>=3.11` floor; the run-time pin rode the feature branch). Same class as
  notification-reply-to's ostrich-user no-pin ticket.
- **openspec init creates `.claude/`/`.cursor/` IDE files** in each repo every
  fresh-init (branch-agents correctly excluded them) — add a `.gitignore` entry at
  init. Recurring artifact noise.
