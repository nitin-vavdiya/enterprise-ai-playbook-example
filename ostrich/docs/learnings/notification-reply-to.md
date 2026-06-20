# Learnings — notification-reply-to (D58/D59 hardened-machinery pilot, 2026-06-15)

First real pilot validating the hardened pipeline: D58 mandatory CDC, D59
contract pointer (materialized for the first time), role-derivation, and the
gate-visible integration-coverage rule. **PILOT CLOSED 2026-06-16 as
validation-complete** — the D58/D59 machinery was exercised end-to-end and its
4 rule proposals applied (see STATUS block below). The feature itself was NEVER
SHIPPED: it remains PARKED pre-push at Gate P (both repos `review-passed`,
branches committed locally, never pushed/PR'd/merged to qa). Branches retained +
resumable if the feature is later shipped. **Retro-at-park (D56)** — because the
run never reached pipeline-DONE (merged), there is no separate DONE retro to fold
in; this file is the closing record.

- Run state: the per-step artifacts (`triage`/`brief`/`affected`/`reviews`/`metrics`/…)
  lived in `openspec/changes/notification-reply-to/` during the run; **cleaned up
  2026-06-16 at pilot close** — the headline numbers are inlined in the cost rollup
  below, and the full per-step history stays in the hub git commits.
- Run journal = hub commits e4dc728 → 99143e7 (+ close commits 3d848c2, 64558b1);
  the local feature branches (notification d3dc147 · user d22ba10) were **deleted in
  the close cleanup** — the feature was never shipped, so nothing was pushed or merged.
- Triage: GO, size S, all scores 4–5, zero risk flags. The run vindicated that
  score — no scope surprises, one (cheap, expected) security cycle.

## Mistakes / traps (each with the rule that prevents it)

1. **Spec assumed a queue-backed field "rides context" automatically — it
   doesn't.** Initial spec claimed `reply_to` would survive the
   azure_service_bus path for free; in reality `notification_service` builds an
   explicit named-key row dict and `queue_worker_service` re-hydrates from the
   persisted DB row and calls `send_email` with a fixed param list — the field
   would have been silently dropped in ASB mode. Caught by impact-validator at
   step 4 (forced a spec cycle-2: metrics.yaml step-4 cycle-1
   `applied-impact-recommendations`, +56,717 tokens / 49 tool-uses). Resolved by
   making context pack/unpack explicit (Q1 path b).
   → **Rule: for any field added to a queue-backed / persisted-then-rehydrated
   flow, the spec MUST trace the serialization and re-hydration boundaries
   (persist dict keys, worker re-load, provider call signature) — never assume
   in-memory pass-through.** (Recurrence: this is the second pilot where the ASB
   round-trip was the load-bearing risk; payment-settled hit a related
   422→redelivery cross-repo bound. The ASB/queue boundary is a standing trap.)

2. **A validator on a typed field was bypassable via a sibling free-form dict
   key — and not re-validated after re-hydration.** Security lane (cycle 1)
   found `reply_to` was validated only on the top-level field, so a caller could
   smuggle `context={'reply_to': '<unvalidated>'}` (omitting the typed field) and
   the worker forwarded it raw to `Mail.reply_to` — making the documented
   invalid→400 guarantee (AC#3) bypassable. Separately, the worker read
   `reply_to` from the persisted context JSON and passed it on with **no
   re-validation** (a service↔storage trust boundary).
   Evidence: `reviews/ostrich-notification-cycle1.yaml` (2 MED), fixed cycle 2
   (`reviews/ostrich-notification-cycle2.yaml` SEC-1/2/3 closed, fix d3dc147).
   Fix: `context.pop('reply_to')` at persist (validated field is the only
   source); re-validate at the worker via a **shared `is_valid_reply_to()`
   helper**; tightened regex (null/control bytes, angle brackets, RFC2047).
   → **Rule (recurring class): when a typed field is co-located with a free-form
   metadata dict (context/extra/meta), STRIP the colliding key from the dict and
   source the value only from the validated field — a free-form sibling key is a
   validator-bypass vector. And: a persisted-then-rehydrated value crossing a
   queue/DB is an UNTRUSTED boundary — re-validate it there with the SAME shared
   helper, never a copied regex.** This is the natural companion to the D58
   contract rule; promote to the security-agent checklist (proposal P1).

3. **Schema↔runbook inconsistency on `gates.scope_approved`.** In
   `tools/schemas/affected.schema.json`, `scope_approved` is a bare
   `$ref gateRecord` (line 31) while `push_approved`/`breaking_approved` are
   `oneOf[gateRecord, null]` (lines 32–38). The `gates` object has no `required`
   array, so keys are optional — so the natural `scope_approved: null`
   pre-approval placeholder FAILS strict validation. spec-agent worked
   around it by OMITTING the key (this run set a real gateRecord once approved;
   the pre-approval state could not use a `null` placeholder).
   CORRECTION (2026-06-16): the original seed/retro claimed "pipeline.md shows
   `scope_approved: null`" — VERIFIED FALSE. No literal `scope_approved: null`
   example exists anywhere in the repo (pipeline.md:85 only says "Record
   `gates.scope_approved`"). The defect is a latent SCHEMA asymmetry, not an
   active runbook contradiction tripping runs — severity stays low/cosmetic.
   Evidence: `learnings-seed.yaml` finding 1; schema lines 31–38.
   → **Rule: gate fields must be symmetric — make `scope_approved`
   `oneOf[gateRecord, null]` so the documented `null` placeholder validates;
   OR fix every runbook example to never show `scope_approved: null`. One source
   of truth.** (proposal P2)

4. **`--no-verify` blanket-bypassed the repo's detect-secrets pre-commit hook.**
   The ostrich-user executor committed with `git commit --no-verify` (commit
   d22ba10) to avoid the hook scanning untracked `.claude`/`.cursor` dirs + a
   cross-repo fixture path. Independent gitleaks (security lane) confirmed clean
   and 10.6 re-scanned pre-push, so no harm — but blanket-bypassing the secret
   scanner is exactly the action a real leak would also take.
   Evidence: `reviews/ostrich-user-impl.yaml` (MED self-flag),
   `reviews/ostrich-user-cycle1.yaml` (reviewer + security LOW, gitleaks clean).
   → **Rule: executors SCOPE the commit (`git add <explicit paths>`) instead of
   blanket `--no-verify`; if a hook must be skipped, name the reason in the
   commit body, and the gate/cleanup lane MUST independently re-scan any observed
   bypass before push.** (proposal P3; 10.6 net already enforces the re-scan
   half — codify the executor half.)

5. **D59 contract pointer is durable, but the CDC test's producer-snapshot
   resolution is fragile.** The consumer CDC test reads the producer's generated
   OpenAPI snapshot via a relative on-disk path (`parents[2]/ostrich-notification/
   contracts/...`), which couples the test to the workspace directory layout.
   The D59 `*.ref.yaml` pointer is the durable contract; the file-path resolution
   is not. Also: the CDC test validates structurally (properties/required/types)
   because `jsonschema` is not a repo dep — `maxLength`/`format` not enforced
   (sufficient for an additive field, but a known gap).
   Evidence: `reviews/system.yaml` notes; `reviews/ostrich-user-impl.yaml`
   finding (test-dep).
   → **Rule: a CDC test must resolve the producer contract via a stable mechanism
   (the D59 pinned_ref / a vendored snapshot keyed by pinned_ref), not a relative
   `parents[N]` walk into a sibling repo's working tree — workspace layout is not
   a contract.** (proposal P4)

6. **CDC validator comment claimed a producer guarantee the producer doesn't
   give.** The consumer CDC test comment claimed the producer's Pydantic model
   rejects unknown fields; `NotificationCreateRequest` has no `extra='forbid'`
   (it silently ignores them). The validator was *stricter* than the producer
   (safe for an additive change) but the comment misled.
   Evidence: `reviews/ostrich-user-cycle1.yaml` (LOW, ai-slop).
   → **Rule: a CDC/contract-test comment must state what it actually asserts and
   cite the producer behavior it relies on (with a path:line), not a presumed
   guarantee — verify producer strictness before claiming it.** (Folds into the
   reviewer "claims vs reality" checklist; not load-bearing enough for its own
   rule — noted for the reviewer lane.)

### Pre-existing repo gaps surfaced by READY (not regressions — tickets, below)

7. **`uv sync` (make deps) PRUNES greenlet** — an undeclared SQLAlchemy-async
   runtime dep — breaking the entire DB-backed suite ("No module named
   'greenlet'"). Restored env-only at READY. (`ready-env.yaml` venv_fix;
   `learnings-seed.yaml` finding 2.) → ticket T1.
8. **WeasyPrint eager native import + no toolchain pin** — `libgobject-2.0`
   loads at module import, ERRORing 2 ostrich-user test files at collection on
   any box lacking GTK/pango; the unpushed `chore/py312-pin-weasyprint-lazy`
   branch fixes it via lazy import. ostrich-user also has no `.python-version`
   (only a `>=3.12.3` floor). (`learnings-seed.yaml` finding 3.) → ticket T2.
9. **`test_kyb.py` patch-target drift** — 2 tests patch
   `admin_service.EmailNotificationDBService`, which no longer exists (refactor
   left the patch behind). (`learnings-seed.yaml` finding 4.) → ticket T3.
10. **`application.py:37` reflects the caller's rejected input back to that same
    caller** (RequestValidationError handler `jsonable_encoder(errors)`) —
    self-reflection, not a cross-tenant leak, but worth a hardening pass.
    (`reviews/ostrich-notification-cycle2.yaml` pre_existing_note.) → ticket T4.
11. **3–4 tests call the LIVE SendGrid API** (need a real key the AI won't
    provision). New `reply_to` tests correctly MOCK the SendGrid client; the
    pre-existing live tests were left as-is. (`ready-env.yaml`
    baseline_failures.) → optional ticket T5.

## What worked (keep doing)

- **READY provisioning held the "executors never install deps" guarantee.** The
  greenlet prune and the WeasyPrint collection error were caught and worked
  around at READY (throwaway Postgres on :55433, `--ignore` for the 2 weasyprint
  files, env-only greenlet install) BEFORE fan-out — so neither executor stalled
  mid-wave. This is the payment-settled lesson-12 rule (test-runtime probe)
  paying off on its second run. Keep it.
- **Dual-lane review earned its cost again.** The reviewer lane PASSed cycle 1;
  the independent security lane found the 2 MED bypass/trust-boundary findings
  that became the only real fix cycle. A single-lane review would have shipped
  the bypass. (Second pilot where the security lane caught what the reviewer
  lane did not — load-bearing, not redundancy.)
- **Recorded baseline fingerprint stopped baseline-failure litigation.**
  `ready-env.yaml` listed the exact pre-existing failures; every reviewer rerun
  diffed against that fingerprint ("15 passed / 4 failed — exact baseline") instead
  of re-deriving it. The payment-settled lesson-16 rule held.
- **System-mode review verified the contract seam end-to-end** — anyOf[string,null]
  optional, consumer sends a valid string, CDC 2/2 green, schema MD5 identical
  across the cycle-2 logic-only fix (b7330f2 vs d3dc147), ASB round-trip ok.
  Caught the only structural risk (the CDC path-coupling note). (`reviews/system.yaml`)
- **Targeted 422→400 handler contained the blast radius.** The executor made the
  RequestValidationError→400 conversion fire ONLY when `reply_to` is the invalid
  loc, preserving 422 for every other field — verified independently. Right call
  on a shared error handler.
- **Mechanical verdict routing held.** PASS-WITH-NOTES with only MEDs → scoped
  cycle-2 fix → re-probe-closed, no litigation; LOW-only consumer notes rode to
  Gate P. Same disciplined routing as the first pilot.

## Cost rollup (D50 ledger — metrics.yaml, 25 dispatches)

- **Total ≈ 1.17M tokens, ~658 tool-uses across 25 dispatches** (full ledger incl.
  doc-sync/cleanup/notify/learn; ~23 through system review — the earlier "23/1.16M/408"
  figure undercounted the tail lanes). Heaviest: producer executor cycle 0
  (112k tok / 80 tools / ~10 min) and spec-agent (77k + 56k across 2 cycles).
- **Model matrix (validates D51 on a real run):** opus on judgment-heavy lanes
  (triage, brainstorm, spec, both executors, security — all 3 security dispatches
  opus, system review opus); sonnet on impact-validator, reviewer, doc-review,
  drift-resync, doc-sync, cleanup, notify; haiku on branch-agent. The split held —
  no lane was visibly under- or over-powered.
- **The only "waste" was load-bearing rework, not thrash:** the spec cycle-2
  (impact-validator findings, ~57k tok) prevented a silent ASB field-drop; the
  producer review cycle-2 (~74k tok executor + ~82k tok re-review) closed 3 real
  security findings. One fix cycle on the producer; zero on the consumer; zero
  cap-deaths; zero blocked/retried dispatches. Clean run.

## Rule proposals (human-gated)

> **STATUS: APPLIED 2026-06-16 (human-approved, all 4).**
> P1 → `.claude/agents/security-agent.md` (2 checklist items under trust boundaries).
> P2 → `tools/schemas/affected.schema.json` (`scope_approved` now `oneOf[gateRecord, null]`).
> P3 → `.claude/agents/executor-agent.md` (Hard rules: `--no-verify` ban).
> P4 → `.claude/agents/spec-agent.md` (MANDATORY CONTRACT TESTS rule extended: stable pinned_ref/vendored resolution + comment-accuracy).
> INDEX line marked `→ rule`. (P2 evidence corrected below — see note.)

### P1 — security-agent.md (priority P1, severity high) — the run's only real fix cycle
Add to the security-agent checklist (input-validation / trust-boundary):
```
- FREE-FORM-DICT BYPASS: when a typed/validated field is co-located with a free-form
  metadata dict (context / extra / meta / payload JSON), check whether a colliding key
  inside that dict reaches the same sink WITHOUT the validator. If so it is a bypass of
  the field's documented guarantee. Required fix: STRIP the colliding key at the boundary
  (pop it) and source the value ONLY from the validated field — never trust the sibling.
- REHYDRATION RE-VALIDATION: a value persisted then re-hydrated across a queue/DB
  (worker re-reads a row, ASB/Celery re-builds a message) crosses a service↔storage TRUST
  BOUNDARY. It MUST be re-validated at the consuming boundary using the SAME shared
  validator the producer used — never a copied/forked regex, never "trusted because we
  wrote it." Flag any rehydrated value forwarded to a sink (provider call, header, exec)
  with no re-validation.
```
Evidence: reviews/ostrich-notification-cycle1.yaml (2 MED) → fixed cycle 2 (SEC-1/2/3) → ostrich-notification-cycle2.yaml (closed). Recurred class + cost a full review+fix cycle.

### P2 — tools/schemas/affected.schema.json (priority P2, severity low)
Make `scope_approved` symmetric with the other gate fields (~line 31):
```
OLD:  "scope_approved": { "$ref": "#/$defs/gateRecord" },
NEW:  "scope_approved": {
        "oneOf": [{ "$ref": "#/$defs/gateRecord" }, { "type": "null" }],
        "description": "Gate 1 (scope) approval; null before approval"
      },
```
(Alt was "fix every runbook example showing `scope_approved: null`" — MOOT: no such example exists, verified 2026-06-16.)
Evidence: spec-agent had to OMIT the key to pass strict validation. Latent schema asymmetry (gate fields inconsistent), NOT a runbook contradiction — no `scope_approved: null` example exists to trip runs. Fixed for symmetry/footgun removal, low severity.

### P3 — executor-agent.md (priority P3, severity med)
Add to executor commit guidance:
```
- DO NOT blanket `git commit --no-verify`. If pre-commit hooks fire on untracked/unrelated
  paths (.claude/.cursor, cross-repo fixtures), SCOPE the commit with explicit
  `git add <paths>` so the hook only sees your intended diff. If a hook genuinely must be
  skipped, name the exact reason in the commit body. Bypassing the SECRET scanner
  (detect-secrets/gitleaks) is the one action a real leak also takes — step 10.6 MUST
  independently re-scan the commit range of any observed bypass before push.
```
Evidence: ostrich-user commit d22ba10 (--no-verify); 10.6 gitleaks re-scan came back clean. Codify the executor habit so the net is defense-in-depth, not the only line.

### P4 — spec-agent.md / CDC guidance in pipeline.md + umbrella schema (priority P4, severity med)
Add to CDC / contract-test authoring guidance (consumer side):
```
- A consumer CDC test MUST resolve the producer contract through a STABLE mechanism: the
  D59 pinned_ref recorded in the hub *.ref.yaml, or a snapshot VENDORED into the consumer
  repo keyed by that pinned_ref. Do NOT resolve it via a relative on-disk walk into a
  sibling repo's working tree (Path(__file__).parents[N]/<other-repo>/contracts/...):
  workspace layout is not a contract and breaks CI / non-monorepo checkouts.
- State in the test comment exactly what the assertion checks and cite the producer
  behavior (path:line). Do not claim a producer guarantee (e.g. rejects unknown fields)
  the producer does not give — verify producer strictness first.
```
Evidence: reviews/system.yaml (parents[2] coupling note) + ostrich-user-cycle1.yaml (ai-slop comment claimed extra='forbid' the producer lacks). FIRST materialized D59 CDC — fix before feature #2 copies the pattern.

### Also proposed (not rule edits)
- **Golden**: add `eval/golden/notification-reply-to.yaml` capturing the dual-lane catch (security found what reviewer passed) + the impact-validator ASB-boundary catch. (eval/ outside learning-agent write scope.)
- **Tickets** (pre-existing repo gaps, see "Pre-existing repo gaps" section above): greenlet dep (notification pyproject) · weasyprint lazy-import + exact .python-version on qa (user) · test_kyb stale patch target (user) · application.py error-echo hardening (notification) · convert live-SendGrid tests to mock (notification).
