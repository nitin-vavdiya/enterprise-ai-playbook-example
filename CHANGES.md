# CHANGES — what this restructure did

> This is the extraction report for the public [enterprise-ai-playbook](https://github.com/nitin-vavdiya/enterprise-ai-playbook).
> It lives in the private companion repo because it narrates the real "Ostrich" estate by name.
> Paths below like `samples/ostrich/` describe the layout at extraction time; that worked
> example now lives in this repo under [`ostrich/`](ostrich/).

This playbook was extended from a set of vendor-neutral theory chapters into a single source of
truth that holds **both** the theory and a working, project-agnostic implementation, extracted
from a real two-org, ~27-repo deployment ("Ostrich"). This is the document to read first if you
are reviewing the change.

## New structure

```
README.md            navigation hub (entry point)
GLOSSARY.md          playbook/pipeline terms
CHANGES.md           this file
theory/              the 00–07 chapters (9 files; 02 is split into 02a/02b), moved here unchanged in substance
implementation/
  README.md          TL;DR / Quickstart + prerequisites + nav
  ai-ready-setup/    Guide 1 — make an org/repo/environment AI-ready (8 docs)
  pipeline/          Guide 2 — build/run/deploy/operate the agent pipeline (10 docs)
templates/           the working, fill-in-the-blank files to copy into your hub
samples/ostrich/     a complete worked example (the source of the templates)
```

The theory chapters moved into `theory/` (via `git mv`, history preserved); their substance is
unchanged. Everything else under `implementation/`, `templates/`, and `samples/` is new.

## What was generalized (and how)

The Ostrich working files were copied verbatim, then **only project-coupled tokens** were
changed — never instructions, checks, or flow:

- **`Makefile`** — the `search` target hardcoded two org dirs; now it derives org dirs from
  `repos-manifest.yaml` (`MANIFEST_ORGS`). Header comments degenericized.
- **`tools/bootstrap.sh`** — "Ostrich workspace" → "workspace" in two strings. Logic unchanged
  (still manifest-driven, version pins kept — see below).
- **`tools/test-guard.sh`** — hardcoded `Ostrich-AI/*/ OstrichAI-VaultNest/*/` globs → portable
  `*/*/`; example `.env` paths neutralized; the chained-`cd` case derives org/sub dynamically.
- **`tools/check-docs.sh`** — was coupled to Ostrich's exact doc set and an exact agent count
  (16). Now scans the curated doc set, skips missing files instead of erroring, and relaxes the
  count to "≥1" while keeping the valuable agent↔runbook step-id cross-check. (Validated: green
  on a fresh project with no DECISION_LOG.)
- **`tools/schemas/affected.schema.json`** — the repo-`id` regex `^(Ostrich-AI|OstrichAI-VaultNest)/…`
  → `^<org>/<repo>$`; the `products` enum → any lowercase token. Field intent preserved.
- **Agent files** (`.claude/agents/`) — **15 of 16 were already fully generic and were left
  untouched.** Only `spec-agent.md` and `impact-validator.md` carried literal org-dir examples
  (`rg … Ostrich-AI/ OstrichAI-VaultNest/`) → `<org-1>/ <org-2>/`. In `executor`, `reviewer`,
  `security`, `spec`, and `triage`, inline pilot anecdotes had project slugs/repo/endpoint names
  neutralized (e.g. "notification-reply-to pilot: ostrich-user committed `--no-verify`" → "Pilot:
  a repo committed `--no-verify`"); **the rule and its rationale are preserved verbatim** — only
  the proprietary identifiers were swapped.
- **`.claude/commands/pipeline.md`** — the runbook body (steps 0–13.6) is **verbatim**; only the
  top run-status HTML comment (pilot names, token counts, dates) was replaced with a generic
  orientation that points to the sample. The load-bearing STEP NUMBERING and MAINTENANCE notes
  were kept.
- **`docs/lang/solidity.md`**, **`tools/dev-stack/docker-compose.yml`**, **`templates/repo-CLAUDE.md`**,
  **`eval/README.md`** — small project-name swaps; behavior unchanged.

New fill-in scaffolds were written so a fresh project has everything it needs:
`CLAUDE.md` (root operating manual), `repos-manifest.yaml`, `SERVICES.md`, `GLOSSARY.md`,
`docs/TEAMS.md`, `.gitignore`, `.claude/settings.local.json.example`, `contracts/` and
`openspec/changes/` keep-dirs, and `templates/README.md`.

## What was kept verbatim (and why)

- **Tool version pins** in `bootstrap.sh` (openspec, the code-graph engine + its tree-sitter
  pins, FalkorDB) — these are verified-working versions; loosening them re-introduces the exact
  break the comments document. A user can bump them, but the defaults stay known-good.
- **Decision-ID tags** (D17, D32, D58…) and **rule tags** (P1–P8) inside agents/scripts/schema —
  retained as provenance breadcrumbs. They reference the sample's `DECISION_LOG.md`; they carry
  no proprietary data and stripping them across every file would risk altering meaning.
- **The 16 agents' instructions, checks, output contracts, and the runbook steps** — the whole
  point of requirement #4: do not reword/reorder/simplify. Only coupled tokens changed.

## What was excluded as Ostrich-specific

- **`settings.local.json`** (the real one) — full of hardcoded absolute home paths and org
  repo paths. Shipped only as `settings.local.json.example` (placeholders); the real one is not
  shipped, and the template's own `.gitignore` keeps a user's real copy untracked.
- **`docs/reports/`** (internal review reports) — not reusable.
- The real **`SERVICES.md`, `repos-manifest.yaml`, `TEAMS.md`, `INVENTORY.md`, learnings,
  goldens, `DECISION_LOG.md`, ADRs, and a full archived run** were **moved into
  `samples/ostrich/`** as the worked example, not deleted — with personal names scrubbed.

## Assumptions made

- **Mermaid over ASCII.** The original playbook convention preferred ASCII diagrams ("survive
  renders that strip Mermaid"). Requirement #6 mandates Mermaid, so all load-bearing diagrams
  were converted and `CLAUDE.md`'s editing rule was reversed accordingly. Source is in-repo.
- **Org/repo names stay in the sample.** A worked example needs concrete names to be legible, so
  `samples/ostrich/` keeps `Ostrich-AI`/`ostrich-*` etc. — but **personal names were replaced
  with role labels** ("Payments lead", "Platform/Infra lead") and **no secret values appear**.
- **Subscription deployment model.** The pipeline orchestrator is documented as an interactive
  Claude Code session on a flat-rate plan; the standalone durable-orchestrator service remains
  deferred (its blueprint is in the sample). This matches the source's stated, pilot-validated
  posture — stated honestly as built-vs-designed.

## Validation results

Validated by copying `templates/` into a temp project (`/tmp/…`) and running the tooling there —
never against the real repos. **Note:** this sandbox ships a shimmed `python3` that only prints
its version; a real interpreter (`/usr/bin/python3`) was used for the python-dependent checks.

| Check | Result |
|-------|--------|
| `make help` | ✅ lists all verbs |
| `make guard-test` (security hook, 36 cases) | ✅ **29 passed, 0 failed**; the protected-branch/feature-branch cases skip on a fresh project (no child repos yet) — they run once repos are cloned |
| `make check-docs` | ✅ all checks green; the DECISION_LOG check correctly **skips** when absent (portability fix verified) |
| `tools/bootstrap.sh --dry-run` | ✅ prereq gate fires correctly (it fail-loud'd on python 3.9 < 3.10 — the intended behavior); no installs performed |
| manifest awk-parsing (`MANIFEST_REPOS`/`MANIFEST_ORGS`) | ✅ extracts the example repos + derives org dirs. **Found & fixed a real bug:** a commented `# - id:` example under `repos:` was still matched by the parser; the template no longer leaves commented `- id:` lines under `repos:`. |
| `eval/check.py` (against the sample golden + archived reviews) | ✅ **4 must-catch checks, 0 regressions** |
| JSON validity (`affected.schema.json`, `.mcp.json`, `settings.json`, `settings.local.json.example`) | ✅ all parse |
| Mermaid integrity (20 blocks) | ✅ 18 clean; 2 flagged are a `sequenceDiagram` and an `erDiagram` in the verbatim sample (valid Mermaid; flowchart heuristic false-positives) |
| Relative-link resolution (whole repo) | ✅ resolved after fixes (removed redundant `README.hub.md`; created this `CHANGES.md`) |

Things a fresh user must still do before a real run (by design, not gaps): install Python ≥3.10,
fill `repos-manifest.yaml` + `CLAUDE.md`, and run `make bootstrap` (which installs the pinned
toolchain and clones the repos).
