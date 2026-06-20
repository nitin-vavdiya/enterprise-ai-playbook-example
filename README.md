# Enterprise AI Playbook — worked example (private)

> **Private companion** to the public [enterprise-ai-playbook](https://github.com/nitin-vavdiya/enterprise-ai-playbook).
> Keep this repo **private** — it contains a real estate's org names, repo names, service
> architecture, decision log, and pilot history. The public playbook is generic and carries
> none of this.

The public playbook holds the vendor-neutral theory, the project-agnostic templates, and the
implementation guides. **This repo holds the one thing that can't be public: a real, filled-in
example** — the actual deployment the templates were extracted from. Use it to see what every
blank template and guide step looks like once filled in for a real, multi-org estate.

## Layout

| Path | What it is |
|------|-----------|
| `ostrich/` | The complete worked example: `SERVICES.md`, `repos-manifest.yaml`, the decision log, four pilot retrospectives, three eval goldens, a full archived pipeline run (umbrella, per-repo seeds, contracts, per-cycle reviews, metrics, run cursor), ADRs, and the threat model. Start at `ostrich/README.md`. |
| `CHANGES.md` | The extraction report — how the public playbook was generalized from this example (what was kept verbatim, generalized, or excluded, plus the validation results). |

## Hygiene already applied

- **Personal names** were replaced with role labels ("Payments lead", "Platform/Infra lead").
- **No secrets, keys, tokens, passwords, hostnames, IPs, or account IDs** appear here — where
  the docs mention credentials, they record only that a rotation was *completed*, never a value.
- Org/repo/service names are intentionally kept (a worked example needs them) — which is exactly
  why this repo is private.

## Relationship to the live workspace

This is a frozen, scrubbed teaching snapshot. The live implementation is the separate
`ostrich-workspace` hub; this repo is a curated example, not that working repo.
