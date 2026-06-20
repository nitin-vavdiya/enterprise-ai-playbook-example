# Executive Summary

**Summary.** We taught AI to ship software the way our team does — across 27 repositories and 2 organizations — without giving up control. 

A team of 16 AI agents turns a ticket into specified, implemented, reviewed, push-ready code; a human approves just three things: the plan, the push, and any breaking change. 

Nothing is taken on trust: a second agent re-tests every claim, security rules are enforced by code, and every step is saved to git so any crash resumes exactly where it stopped. 

Each run also feeds its lessons back into the agents' rules, so the pipeline improves with every feature. Two real features have already gone end-to-end.

---

This workspace does two things. First, it makes a 27-repo, 2-organization codebase **ready for AI**: an AI agent dropped into it can find what it needs, run the right commands, and is physically prevented from doing dangerous things. Second, it runs an **agentic development pipeline** on top of that foundation: a team of 16 specialized AI agents takes a ticket from raw text to reviewed, push-ready code, with a human approving at exactly three points.

Two real features have been run through the pipeline end-to-end (the pilots — see section 6).

---

## 1. AI readiness — preparing the workspace for AI

An AI agent is like a new contractor: capable, but it knows nothing about your company. Before letting it work across 27 repositories, four problems must be solved — **where is everything**, **how do I work here**, **what must I never do**, and **how does it stay good over time**. Every answer is a concrete artifact in this repo:

**Knowing the estate — where is everything?**


| Artifact                             | What it does                                                                                                                                                                                             |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The **hub repo** (this root)         | One entry point holding the specs, contracts, decisions, run history, and all the agent machinery. Child repos live beneath it as independent git repos — the AI always knows which git it is acting on. |
| `SERVICES.md` — the service map      | Who calls who, who consumes which API/event, with a confidence tag on every edge. This is what turns "change the payments API" into a checkable list of affected consumers instead of a guess.           |
| `contracts/` — the contract registry | The API/event surface each service owns, referenced by location (never by secret values).                                                                                                                |
| `repos-manifest.yaml`                | The machine-readable list of every repo with its branch policy. Backend repos branch from `qa`, frontend from `development` — the AI never assumes `main`.                                               |
| A `CLAUDE.md` per repo               | A one-page card per repo: stack, verified commands, contracts it owns, how to run it locally. Templated, so every card looks the same.                                                                   |
| Code search + code graph             | `make search` (text) and an indexed code graph (`make index-affected`) let agents trace a function's within-repo callers/consumers — an *assist* for impact analysis (grep stays the backstop; dynamic dispatch isn't in the graph). Cross-repo seams are mapped via SERVICES.md + contracts, not the graph.                           |


**Working in the estate — how do I do things here?**


| Artifact                             | What it does                                                                                                                                                                                     |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `make bootstrap` + `make doctor`     | Bootstrap installs everything and clones all repos; doctor checks the setup and says exactly what is wrong (it never installs — fixing is bootstrap's job).                                      |
| Unified `make` verbs                 | `make test REPO=…`, `lint`, `build`, `deps` work identically whether the repo is Python, Node, or Go — the AI never guesses a repo's tooling.                                                    |
| `make stack-up` — the dev stack      | One command brings up the shared local infrastructure (redis, postgres, mongo, keycloak, kong) for integration testing.                                                                          |
| The change format (OpenSpec schemas) | A machine-checkable shape for every change: the umbrella spec, per-repo seeds, and `affected.yaml` (validated against a JSON schema). Agents fill in a known structure instead of inventing one. |
| `docs/lang/` — language norms        | Per-language best practices (Python, Node/TS, Go, Solidity) so generated code matches house style.                                                                                               |
| `.env.example` convention            | Every repo documents the env var NAMES it needs; humans provide the values. The AI can see what configuration exists without ever seeing a secret.                                               |


**Rules and safety — what must I never do?**


| Artifact                                    | What it does                                                                                                                                                                                                           |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The root `CLAUDE.md` — the operating manual | The always-loaded rulebook: the git model (never commit child code through the hub), the blast-radius rule (any contract change must list every consumer), engineering principles, and hard nos.                       |
| `guard.sh` — the security hook              | Code, not prompts: blocks reading secrets, leaking credentials, rewriting git history, and committing to protected branches — even if the AI is tricked into trying. Has its own regression suite (`make guard-test`). |
| Permission rules + per-agent tool limits    | Each agent gets only the tools its job needs (a reviewer cannot edit files; a brancher cannot push), and the workspace permission rules deny/escalate the dangerous command shapes.                                    |


**Staying good over time — how does quality hold?**


| Artifact                        | What it does                                                                                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The eval harness (`make eval`)  | A "golden" baseline of what a good review caught; future runs are checked against it, so nobody quietly makes the agents worse.                              |
| `docs/learnings/`               | Lessons from every past run, one line each, scanned before a new run starts — the institutional memory.                                                      |
| `DECISION_LOG.md` + `docs/adr/` | Every platform decision recorded and indexed, with formal records for the major ones — the AI (and any human) can look up *why* things are the way they are. |
| `docs/TEAMS.md`                 | Which team cares about which kind of change — the basis for automatic cross-team notifications.                                                              |


The principle behind all of it: **structure over instructions.** Anything that matters is enforced by files, schemas, hooks, and tests — not by asking the AI nicely.

---

## 2. The agentic pipeline — how a ticket becomes code

The pipeline is **spec-first**: no agent writes a line of code until a written specification of the change — which repos, which contracts, which acceptance criteria — has been adversarially checked and approved by a human. After that approval the spec is **frozen**, which is what makes it safe for many repos to be implemented in parallel.

A human stays in control at exactly **three gates**, chosen because they are the three irreversible moments:

- **Gate 1 — scope.** "Is this the right change, in the right repos?" Approving freezes the spec.
- **Gate P — push.** Nothing leaves the machine (no push, no PR, no notification) without this approval.
- **Gate 2 — breaking merge.** A contract-breaking change never merges without an explicit human decision.

Everything else runs autonomously — but every step's result is committed to git before the next step starts. That is the **state spine**: if the session crashes, hits a usage cap, or the laptop dies, a fresh session reads the saved state and resumes exactly where it stopped (you can even just say *"resume yesterday's payment notification thing"* — the "doorbell" finds the run and confirms before continuing).

### The flow in detail

```mermaid
flowchart TD
    subgraph INTAKE["Phase 1 — Understand the ask"]
        T["0 TRIAGE<br>Is this ticket fit for AI at all?"]
        REF["2 REFINE<br>turn the ticket into a requirement brief<br>(asks the human one question at a time)"]
    end

    subgraph SPEC["Phase 2 — Specify and challenge"]
        SP["3 SPEC<br>umbrella spec + a seed per affected repo<br>+ affected.yaml (the blast-radius list)"]
        IV["4 IMPACT CHECK<br>a second agent tries to DISPROVE<br>the repo list"]
        DR["5 DOC REVIEW<br>fresh-eyes check of the whole package<br>(max 2 fix loops)"]
    end

    G1{"GATE 1 — human<br>approve scope, SPEC FREEZES"}

    subgraph BUILD["Phase 3 — Build"]
        BR["7 BRANCH<br>feature branch in every affected repo,<br>off each repo's policy base"]
        RDY["8 READY<br>install deps, provision test databases,<br>check local-run recipes"]
        IMPL["9 IMPLEMENT<br>one executor per repo, in parallel,<br>test-driven, against the frozen spec"]
        INTG["9 INTEGRATE<br>start the local stack, run the repos together,<br>end-to-end checks (serial)"]
    end

    subgraph VERIFY["Phase 4 — Verify (nothing is taken on trust)"]
        RV["10 REVIEW<br>re-runs every test and build itself,<br>checks every claim the executor made"]
        SEC["10.2 SECURITY<br>separate adversarial security review,<br>same code, independent eyes"]
        FIX["executor fixes findings<br>(max 2 cycles, then a human decides)"]
        SYS["10 SYSTEM REVIEW<br>cross-repo pass: do the pieces<br>actually fit together?"]
        DS["10.5 DOC SYNC<br>update every doc the change invalidated,<br>in the same change"]
        CL["10.6 CLEANUP<br>leftover-artifact sweep + final secret scan"]
        ND["10.8 NOTIFY DRAFTS<br>draft the messages other teams should see"]
    end

    GP{"GATE P — human<br>approve push + PRs + notifications"}

    subgraph SHIP["Phase 5 — Ship"]
        PU["11 PUSH + PRs<br>cross-linked PRs with merge-order warnings;<br>CI watched, failures routed back"]
        NP["11.5 NOTIFY<br>post the approved team notifications"]
    end

    G2{"GATE 2 — human<br>approve any breaking merge"}

    subgraph CLOSE["Phase 6 — Close and learn"]
        DN["13 MERGE + ARCHIVE<br>merge in safe order, archive the run"]
        LRN["13.6 LEARN<br>mine the whole run for lessons;<br>propose rule improvements (human approves)"]
    end

    T --> REF --> SP --> IV --> DR --> G1
    G1 --> BR --> RDY --> IMPL --> INTG
    IMPL -->|"per repo, as each finishes"| RV
    IMPL -->|"same trigger"| SEC
    RV --> FIX
    SEC --> FIX
    FIX -.->|"re-review"| RV
    RV --> SYS
    INTG --> SYS
    SYS --> DS --> CL --> ND --> GP
    GP --> PU --> NP --> G2 --> DN --> LRN

    classDef gate fill:#fff3cd,stroke:#b8860b,stroke-width:2px
    class G1,GP,G2 gate
```



Reading the diagram: work flows top to bottom; the three yellow diamonds are the human gates; review and security run **in parallel on the same code**; every fix loop is capped at 2 attempts before a human is asked. Steps 0–10.9 are pilot-proven; the ship/close steps are built but haven't run live yet (both pilots stopped at push, on purpose).

---

## 3. The agents — who does what

Sixteen agents, each with one job, its own tool permissions, and a model tier matched to how expensive its mistakes are (top tier for judgment, cheaper tiers for procedure). Grouped by phase:

**Understanding the ask**

- **triage-agent** — the gatekeeper. Scores the raw ticket (clarity, scope, risk, testability…) and rules GO / REFINE / HUMAN-ONLY. High-risk areas like authentication or money-movement logic are human-only regardless of score. A bad ticket is stopped before it can poison an expensive run.
- **brainstorm-agent** — the requirements analyst. Turns a thin ticket into a requirement brief by asking the human one question at a time, each with a proposed default answer. It defines WHAT is needed, never HOW. In the pilot it killed a false premise in the original ticket before any code depended on it.

**Specifying and challenging**

- **spec-agent** — the architect of the change. Produces the umbrella spec, a seed (mini-spec + task list) for every affected repo, and `affected.yaml` — the explicit list of every repo the change touches, with evidence for each inclusion. Seed quality decides how smoothly everything downstream goes.
- **impact-validator** — the skeptic. Independently tries to *refute* the repo list: prove an included repo doesn't belong, and hunt for consumers the spec-agent missed. Catching a missed consumer here costs minutes; catching it in production costs an incident.
- **doc-review-agent** — fresh eyes. Cross-checks the whole spec package against the requirement and its acceptance criteria before the human sees it at Gate 1. Deliberately independent of the spec-agent so it can't share its blind spots.

**Building**

- **branch-agent** — the mechanic. Creates the feature branch in every approved repo off that repo's policy base branch, copies the seeds in, validates, commits. Local only; it can't push.
- **repo-onboarding-agent** (on demand) — writes a missing repo's `CLAUDE.md` card, verifying every command by actually running its cheap form. Drafts are human-curated, never auto-applied.
- **drift-resync-agent** — the base-branch watchdog. Base branches move daily; this agent detects when a feature branch has fallen behind and classifies the drift: clean (rebase mechanically), conflicting (route to the executor), or semantic (the spec itself is now wrong — back through the gate). Mandatory before any review, because reviewing against a stale base produces a worthless verdict.
- **executor-agent** — the builder, and the only agent that writes production code. One executor per repo, strictly inside that repo, test-first (write the failing test, then the code), committing per task. If reality contradicts the frozen spec it stops and reports — it never improvises around a wrong spec. A second mode runs cross-repo integration on the live local stack.

**Verifying**

- **reviewer-agent** — acceptance. Trusts nothing: re-runs the full test suite and build itself, then verifies every claim in the executor's report against the actual diff. Also runs the cross-repo system pass, checking the repos against each other's contracts — which is where purely repo-scoped review goes blind.
- **security-agent** — the adversary. A security-only review of the same diff, in parallel with the reviewer, with independent context: it thinks in exploits, not in style. In the first pilot it caught two high-severity issues the general review lane had underrated or missed; in the second, the only real fix cycle — a validator bypassable by smuggling the value through a free-form metadata field. In both pilots the security lane found what the reviewer lane did not.
- **doc-sync-agent** — the librarian. Diffs the change against the documentation and finds every doc the change just made wrong — service maps, contracts, README claims — and drafts the updates so docs ship in the *same* change, not "later".
- **cleanup-agent** — the janitor with a security badge. Sweeps the diff for debug residue, dead code, and stray files (deletions are proposed as a manifest the human approves once), and runs the final secret scan. A secret hit blocks the push outright.

**Shipping**

- **cross-team-notify-agent** — the diplomat. Works out which other teams are affected (from the diff and the team-trigger map) and drafts one PR comment per concern. Drafts are shown at Gate P; only approved drafts are posted. No silent skips — if a team can't be reached automatically, the human gets a manual-notify list.
- **pusher-agent** — the courier. After Gate P approval only: pushes the approved branches and creates cross-linked PRs (each PR lists its siblings and the safe merge order). It never merges, never force-pushes, and refuses to act without the recorded gate approval.

**Learning**

- **learning-agent** — the memory. After every run — including aborted ones — it mines the full run history: what was predicted vs what happened, what reviews caught, what the run cost, where it died. Output: a lessons file plus *proposed* edits to the agent rules themselves, which a human approves. Twelve pilot lessons are now permanent pipeline rules (eight from the first pilot, four from the second); a throwaway dry-run between them drove the mandatory-CDC and contract-pointer hardening the second pilot then validated. This is how the system gets better with every feature instead of repeating its mistakes.

Full contracts (exact inputs, outputs, hand-offs, hard limits): `docs/AGENTS.md`.

---

## 4. Innovations — what a first-pass design would miss

Lessons built into this system that "give an LLM a prompt and a shell" does not have:

1. **Security is code, not prompts.** A prompt rule like "never push" can be talked around. Here, dangerous actions (reading secrets, pushing to protected branches, rewriting history) are blocked by a hook — and the hook has its own test suite, because we found a real hole in it once.
2. **Every step is saved to git.** Crash, usage cap, power cut — nothing is lost. A fresh session resumes at the exact step, even from a plain request like "resume yesterday's run".
3. **Freeze the spec, then work in parallel.** Once a human approves the spec, it is frozen. That is why 7 repos could be implemented at the same time with zero conflicts.
4. **Never trust what an agent claims.** The reviewer re-runs all tests itself, a separate security agent attacks the same code, and a system pass checks the repos against each other. This redundancy caught real bugs in both pilots.
5. **One writer for state.** Agents only report; the orchestrator alone writes the record. A confused agent can propose nonsense but cannot corrupt the state or approve itself.
6. **Cost is managed by design.** Every agent call is metered; expensive models are used only where mistakes are expensive. Estimated effect: a ~$170–350 run brought down to ~$50–90, with a test proving quality did not drop.
7. **"The spec is wrong" is a planned outcome.** If reality contradicts the spec, the agent stops and reports instead of improvising around it. Small issues take a cheap fix lane; real changes go back to the human.
8. **Human attention only where it matters.** Routine questions come with a proposed default (one click). Humans decide only the three irreversible things: scope, push, breaking merge.
9. **The system learns from every run.** Each run ends by mining its own mistakes into proposed rule changes, which a human approves. Twelve pilot lessons are now permanent rules across the two pilots, with a dry-run between them that hardened the contract-testing machinery.
10. **Secrets have a hard wall.** Humans provide credentials; the AI can run an app but is physically blocked from reading the secret values — by the hook, not by a promise.

## 5. Governance, security, resiliency, and learning

**Governance — humans stay in charge.** The AI proposes; humans decide. Three gates cover the irreversible moments (plan, push, breaking merge), and every approval is recorded with who and when. Agents cannot write the run record or change their own rules — they can only suggest.

**Security — enforced by code, not promises.** An agent cannot read a secret, leak a credential, rewrite git history, or push without approval — a hook blocks these even if the agent is tricked. Remaining risks are written down and accepted knowingly, not discovered later. (Details: `docs/security/SECURITY.md`.)

**Resiliency — failure is planned for.** Every step is saved to git, so the worst any crash or usage cap can cost is one re-run step. Fix loops stop after two attempts and ask a human instead of thrashing. (Details: `docs/RESILIENCY.md`.)

**Learning — every run improves the next.** After each feature, a learning agent mines the run for mistakes and proposes rule improvements; a human approves, and the rule becomes permanent. The first pilot turned 16 mistakes into 8 standing rules; a throwaway dry-run then stress-tested all 16 agents and drove the mandatory-CDC + contract-pointer hardening; the second pilot validated that hardening and added 4 more. A saved baseline (`make eval`) proves later changes didn't make the agents worse.

---

## 6. The pilots — in brief

Two real features have run the full pipeline end-to-end, each deliberately parked at Gate P (no push, by choice).

**Pilot 1 — `payment-settled-notification` (7 repositories).** Parallel implementation with zero merge conflicts, dual-lane review that caught **2 high-severity security issues** plus **1 cross-repo bug** no single-repo review could see, docs synced in the same change, push approval granted at Gate P — then parked. Roughly 45 agent dispatches and ~1.9M tokens, surviving two mid-run session deaths thanks to the committed state. Full retrospective (16 mistakes, each paired with the rule that now prevents it): `docs/learnings/payment-settled-notification.md`; the run is preserved in `openspec/archive/payment-settled-notification/` as a worked example.

**Pilot 2 — `notification-reply-to` (2 repositories).** A smaller, contract-focused change (an optional `reply_to` on the notification create contract) that validated the machinery hardened after pilot 1: mandatory consumer-driven contract testing, the first generate-on-demand contract pointer, role-derivation from the touched contract, and a toolchain-pin readiness probe. The dual-lane review earned its keep again — the security lane caught the only real fix (a validator bypassable by smuggling the value through a free-form metadata field, plus a value re-read across the queue without re-validation), and the impact-validator caught a field that would have been silently dropped on the async-queue path *before any code was written*. Roughly 25 agent dispatches and ~1.17M tokens, one fix cycle, zero crashes. Closed as validation-complete (the feature itself was not shipped); its retrospective promoted 4 more lessons into permanent rules. Full retro: `docs/learnings/notification-reply-to.md`.

Between the two, a throwaway **dry-run** (`pipeline-test-notif-category`, 3 repos) stress-tested all 16 agents without shipping anything — and its findings drove the mandatory-CDC and contract-pointer hardening that pilot 2 then validated. Across both real pilots, the security lane caught what the general review lane missed: the redundancy is load-bearing, not waste.

---

*Where to go deeper: `docs/PIPELINE.md` (full walkthrough + operator guide) · `docs/AGENTS.md` (agent contracts + detailed diagram) · `docs/security/SECURITY.md` (controls and accepted risks) · `docs/OUT_OF_SCOPE.md` (what is deliberately deferred, and what would revive it) · `DECISION_LOG.md` (every decision, indexed).*