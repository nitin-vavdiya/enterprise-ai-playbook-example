# Backlog — open items, one place

The index of everything actually outstanding, with a pointer to its source of truth. This file holds POINTERS, not copies — the detail lives at the source; an item is done when you delete its line (and the source reflects it). Deliberately-not-doing items are NOT here — that's `OUT_OF_SCOPE.md` (with revival triggers).

## NEXT SESSION — the plan (in order)

1. **Test the fresh setup** — validate the cold-start path end to end: clean machine/clone → README → `make bootstrap` → `make doctor` green → `docs/ONBOARDING.md` holds up against reality. Fix whatever the live run contradicts (the docs were validated by simulation, never by a real cold start).
2. **Then the fresh pipeline run** — `/pipeline` from the `pilot-zero-state` baseline (same ticket/slug as the pilot): the D51 model-matrix A/B with `make eval` against the pilot golden, the durable-resume E2E, and the first live exercise of steps 11+ if it goes that far. Pre-run human items: `gh auth login` · `.env` provisioning when phase 2 asks · TEAMS.md handles still `@TODO` = manual notifications.

## Security / credentials (owner: the platform lead)

| Item | Source |
|---|---|
| Hub remote settings: confirm repo PRIVATE · branch-protect `main` · enable GitHub secret scanning | new since the 2026-06-12 push (`docs/security/SECURITY.md` §6) |
| Decide D21 — the secrets source (vault / doppler / 1password); INVENTORY's credential column is the input | `DECISION_LOG.md` D21 |

## Confirm with teams (owner: the platform lead → teams)

| Item | Source |
|---|---|
| `pr_target_rule: same-as-base` is an assumption — confirm the PR-target flow | `repos-manifest.yaml` defaults |
| `ostrich-model-inference` base = `main` (corrected 2026-06-12) — confirm with AIML team | `repos-manifest.yaml` |
| `vaultnest-keycloak` base = `main` was assumed (CSV blank) | `repos-manifest.yaml` |
| Fill `docs/TEAMS.md` `@TODO-*` handles (P7) — until then ALL notifications are manual | `docs/TEAMS.md` · learnings P7 |
| Ambiguous repos: `python-backend`, `ostrich-remote-node-benchmarking` — confirm, then activate or archive | `repos-manifest.yaml` §ambiguous |

## Analysis A — code-level verification queues (owner: a future analysis run)

| Item | Source |
|---|---|
| Service-side queue (7 items: fleet-path contracts, Kong route tables, …) | `SERVICES.md` §Analysis-A TODO |
| Technology-side queue (5 items: vendor names, broker type, cloud map, DB ownership, versions) | `docs/INVENTORY.md` §Analysis-A additions |

## Pipeline / next milestone (owner: the platform lead)

| Item | Source |
|---|---|
| Fresh-setup test, then the fresh pilot — see NEXT SESSION plan above | this file §NEXT SESSION |
| `gh auth login` before any run reaches step 11 (push/PR) | `README.md` prerequisites |
| Push the `pilot-zero-state` tag + branch to the hub remote (currently local-only) | local git |
| Archived-pilot follow-ups: QR2 pre-prod remediation ticket · Kong X-User-Id config evidence (a Gate 2 precondition if that change ever ships) | `openspec/archive/payment-settled-notification/` |
| Prune `_archive/` once confident nothing in it is needed | `docs/STRUCTURE.md` §Local-only |

## Parked ideas (revisit after the fresh pilot)

| Item | Source |
|---|---|
| Estate C4 container diagram — now derivable from SERVICES.md edges + reverse index | `docs/c4/` (empty) |
| Cross-run metrics index — one line per run, the D51 A/B comparison surface | per-run `metrics.yaml` |
