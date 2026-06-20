# Onboarding — Day 1

You're a developer joining the Ostrich AI workspace with zero context. Work through this top to bottom; by the end you'll have a healthy workspace, know how the system fits together, and be ready to operate (or observe) a pipeline run.

## 1. Access requests (do these first — some involve waiting on a human)

- [ ] GitHub membership in **both** orgs: `Ostrich-AI` and `OstrichAI-VaultNest`. Ask your admin. Without both, bootstrap will skip the repos you can't reach and doctor will block.
- [ ] An SSH key generated and registered with your GitHub account (`ssh -T git@github.com` should greet you). All clones go over SSH.
- [ ] `gh` CLI installed and `gh auth login` completed. Not needed until the push/PR step, but cheap to do now.

## 2. Machine prerequisites

- [ ] macOS with Homebrew (Linux works but is less tested — install brew-managed tools like gitleaks manually).
- [ ] git, Node ≥ 20.19, Python 3 ≥ 3.10.
- [ ] Docker Desktop — needed for phase-2 integration and test-DB probes, not for day-1 setup.
- [ ] ripgrep (`rg`) and `uv` — used by the make verbs; bootstrap does not check for them, so `brew install ripgrep uv`.
- [ ] Claude Code CLI installed, with an active subscription. The pipeline runs inside it.

## 3. Clone, bootstrap, doctor

```bash
# Get the hub workspace (clone if you have remote access — personal remote,
# since 2026-06-12; otherwise ask the current maintainer for access or a copy):
git clone git@github.com:example-org/platform-docs.git
cd ostrich-workspace  # the freshly cloned directory IS the workspace root
make bootstrap
```

Bootstrap is the **single installer** and is idempotent — safe to re-run anytime, and re-running it doubles as a workspace sync. It checks prerequisites (fail-loud), installs the pinned tools (openspec, the CGC indexer into `.venv-tools/`, gitleaks via brew), installs the Claude superpowers plugin, clones every active repo from `repos-manifest.yaml`, and validates the hub.

Then verify:

```bash
make doctor
```

Doctor is **check-only — it never installs or fixes anything; bootstrap is the fixer.** Read its output by symbol:

- `✓` ok — fine.
- `⚠` warn — noted, non-blocking (e.g. `dirty repos: …`, `gitleaks missing — secret-scan unavailable`, `superpowers plugin not installed`).
- `✗ BLOCK` — must be fixed; doctor exits 1. Typical blocks and their fixes:
  - `openspec@1.4.1 missing (run tools/bootstrap.sh)` → run `make bootstrap`.
  - `N manifest repos missing (run tools/bootstrap.sh)` → usually an org-access gap; get the grant, re-run `make bootstrap`.
  - `SSH to GitHub failing` → fix your key/agent, not the workspace.

Loop `make bootstrap` → `make doctor` until doctor reports `0 block`.

## 4. Verify the workspace

```bash
make status
```

This sweeps `git status` across all 27 child repos (the hub's own git is blind to them) and prints one line per repo: id, current branch, clean/DIRTY. On a fresh setup everything should be clean and on each repo's default branch. `make help` lists every other verb.

Optional: CGC (CodeGraphContext) is the code-graph indexer bootstrap installs into `.venv-tools/`. It's optional day-1 — the pipeline indexes the affected repos itself (`make index-affected FEATURE=<slug>`) when a run needs it, and the make targets skip gracefully if CGC is absent.

- **Smoke-test it day-1 (optional).** `make index-affected` needs an active feature (`openspec/changes/<slug>/affected.yaml`), so on a fresh setup there's nothing to point it at. To confirm CGC actually indexes, run the binary directly against any cloned repo: `.venv-tools/bin/codegraphcontext index "$PWD/Ostrich-AI/<repo>"`, then `.venv-tools/bin/codegraphcontext list` to see it registered. `bootstrap` also runs a one-shot CGC health probe after install, so a clean bootstrap already means the DB backend works.
- **The graph is machine-global, not per-workspace.** CGC stores its graph in `~/.codegraphcontext` (FalkorDB-Lite/redislite on `:6379`), shared by *every* workspace clone on the machine — `codegraphcontext list` shows repos from all of them. Entries are keyed by absolute path so they don't collide, but two checkouts co-mingle in one `list`. This is intentional and harmless for the normal one-developer / one-workspace case; if you keep multiple clones, disambiguate by path. (To wipe a stale entry: `ALLOW_DB_DELETION=true .venv-tools/bin/codegraphcontext delete <abs-path>`.)

## 5. Understand the system (reading path, ~2 hours total)

Read in this order:

1. [README.md](../README.md) — what this is, the gates, the doc map. *(~10 min)*
2. [docs/EXECUTIVE_SUMMARY.md](EXECUTIVE_SUMMARY.md) — the why, for orientation. *(~10 min)*
3. [docs/PIPELINE.md](PIPELINE.md) — how a run actually proceeds and how you operate it. *(~30 min)*
4. [docs/AGENTS.md](AGENTS.md) — the 16 agents and the detailed flow diagram. *(~30 min)*
5. [docs/GLOSSARY.md](GLOSSARY.md) — skim now, return whenever a term stumps you. *(~10 min)*

Then skim the pilot run — [`openspec/archive/payment-settled-notification/`](../openspec/archive/payment-settled-notification/) — the one feature that has been run end-to-end. It's the reference for what every artifact looks like in practice. Look at, in order: *(~30 min)*

- `triage.yaml` — the intake verdict (this one came back REFINE, with the three questions that reshaped the ticket).
- `affected.yaml` — the cross-repo manifest and run-state spine: 7 repos with roles, merge_order, evidence, per-repo status, and the gate records (including the park note).
- `reviews/` — the dual-lane verdicts per repo per cycle, plus the cross-repo `system-cycle1.yaml`. Notice notification took 2 review cycles and payments 3 — the third was the orchestrator-sanctioned fix for the cross-repo finding from the system review; its verdict is recorded in `metrics.yaml` (`review_cycles`), not as a third `reviews/` file.
- `metrics.yaml` — the cost ledger: every agent dispatch with tokens and outcome, including the waste (blocked/retried rows) the run learned from.
- `run.yaml` — the resume cursor: parked at step 11 (push), with the resume note.

Also worth a scan: [docs/learnings/INDEX.md](learnings/INDEX.md) — one line per past run's sharpest lesson.

## 6. Your first run

The operator guide in [docs/PIPELINE.md](PIPELINE.md) walks a run start to finish. Expectation-setting:

- You sit at the terminal with Claude Code open at the workspace root. The pipeline is `/pipeline <request text>` — there's no ticket-system integration yet, so paste the request as text.
- You'll be answering **gate prompts** (Gate 1 scope, Gate P push, Gate 2 breaking merges), agents' clarifying questions, and Claude Code's own **permission prompts**. The run does not proceed past a gate without you.
- Runs pause — on gates, on usage caps, or when you say park — and resume exactly where they stopped: `/pipeline --resume <slug>`, or just describe the run in plain words and the doorbell will find it and confirm.
- A full feature run costs meaningful Claude quota. Don't start one casually; read the cost notes in PIPELINE.md first.

## 7. What you will still need a human for

Honest list — the system can't self-serve these:

- **Org access grants** — only an org admin can add you to `Ostrich-AI` / `OstrichAI-VaultNest`.
- **`.env` values for phase-2 integration** — the secret-source decision (D21) is still open, so secrets are developer-provisioned. When a run reaches phase-2 integrate and a repo's env is missing, it pauses with a developer hand-off: a human fills that repo's `.env` per its recipe, then the run resumes. Agents never read the values.
- **Filling [docs/TEAMS.md](TEAMS.md) handles** — the cross-team notification map still has `@TODO-*` placeholder mentions; until real GitHub usernames are filled in, every team notification is flagged for manual delivery.
