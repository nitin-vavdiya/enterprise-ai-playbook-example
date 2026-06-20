# Sample — the "Ostrich" worked example

This directory is a **real, filled-in implementation** of the pipeline, for a fictional-ish
multi-product estate called **Ostrich** (two GitHub orgs, ~27 repos). It is the project the
[`../../templates/`](https://github.com/nitin-vavdiya/enterprise-ai-playbook/tree/main/templates) were extracted from. Use it to see what every blank
template looks like once filled in for a real system.

> **This is reference, not a starting point.** Don't copy from here — copy from `../../templates/`
> and follow [`../../implementation/`](https://github.com/nitin-vavdiya/enterprise-ai-playbook/tree/main/implementation). This sample is here to show you
> the *shape* of a healthy result and to carry the pilot learnings that hardened the pipeline.

## Scrubbing note (read before reusing anything)

- **Org/repo/service names are kept on purpose** — a worked example needs concrete names to be
  legible. `Ostrich-AI`, `OstrichAI-VaultNest`, `ostrich-payments`, etc. are this sample's estate.
- **Personal names were replaced with role labels** (e.g. "Payments lead", "Platform/Infra lead").
- **No secrets, keys, tokens, passwords, hostnames, IPs, or account IDs** appear here. Where the
  docs mention credentials, they only record that a rotation was *completed* — never a value.

## What's inside (each maps to a template you fill in)

| Sample file | Fills in the template | Shows |
|-------------|----------------------|-------|
| `SERVICES.md` | `templates/SERVICES.md` | A real service/blast-radius map with verified edges |
| `repos-manifest.yaml` | `templates/repos-manifest.yaml` | 27 repos, per-repo base-branch policy, risk flags |
| `docs/TEAMS.md` | `templates/docs/TEAMS.md` | Cross-team notification triggers |
| `docs/INVENTORY.md` | (project-specific) | Platform/tool/infra inventory |
| `eval/golden/*.yaml` | `templates/eval/` goldens | Three frozen regression baselines from real pilots |
| `openspec/archive/payment-settled-notification/` | `templates/openspec/changes/` | A COMPLETE run: umbrella, affected.yaml, seeds, contracts, per-cycle reviews, metrics, run cursor |
| `docs/learnings/` | (produced by learning-agent) | The four pilot retrospectives — the "why the files changed" |
| `DECISION_LOG.md` | (project-specific) | D1–D60, the full design rationale |
| `docs/PIPELINE.md`, `docs/AGENTS.md`, `docs/EXECUTIVE_SUMMARY.md`, `docs/RESILIENCY.md` | (narrative docs) | How this estate documented its own pipeline for humans |
| `docs/adr/`, `docs/security/` | (project-specific) | The three platform ADRs + the STRIDE-lite threat model |
| `docs/design/` | (deferred blueprints) | The durable-orchestrator design kept for a later phase |

## Where the pilot learnings live

The four runs in `docs/learnings/` (and their `INDEX.md`) are the source of most of the
hardening rules now baked into the templates. The generic write-up of *what changed and why*
is in [`../../implementation/pipeline/08-pilot-learnings.md`](https://github.com/nitin-vavdiya/enterprise-ai-playbook/blob/main/implementation/pipeline/08-pilot-learnings.md);
the raw retros here are the primary record behind it.
