# Platform Inventory — tools, infra, cloud, and third-party services

The technology-centric companion to `SERVICES.md`: that file answers "who calls whom"; this one answers "we're changing/rotating/upgrading X — what's affected?". One row per component: what it is, who uses it, what credentials it needs and where they live, and the risk/ops notes that matter.

Conventions (same as SERVICES.md): `[verified <date>]` = checked against code/config · `[todo]` = a slot to fill, never a guess. **Verified facts only — an unnamed vendor stays `[todo]` until someone reads the code or config that names it.** Update in the SAME change as the dependency it describes (doc-sync flags diffs that add an external call with no row here). Credential VALUES never appear anywhere — class, location, and rotation owner only.

## 1. Platform & AI tooling (the hub's own stack — verified from bootstrap/doctor/Makefile)

| Component | Used for | Credentials | Notes |
|---|---|---|---|
| git + SSH key | All repo operations; bootstrap clones 27 repos over SSH | Developer's SSH key, registered with both GitHub orgs | Hard-fail check in bootstrap |
| Node ≥ 20.19 | openspec CLI runtime | — | Major version < 20 hard-fails; LTS 24 recommended |
| Python 3 ≥ 3.10 | Hub tooling venv, eval harness, guard helpers | — | Presence-checked |
| `@fission-ai/openspec` **1.4.1 (pinned)** | Spec-driven change format + validation | — | Installed by bootstrap; doctor BLOCKs if absent |
| CodeGraphContext (CGC) | Within-repo code-graph queries for impact-validator + spec-agent (`make index-affected`; A3 — no continuous watch) | — | Real pinned 0.5.1 + FalkorDB Lite in `.venv-tools/`; assist-not-truth (grep backstop); degrades to grep if absent |
| gitleaks | Secret scanning — pre-push net (step 10.6) + history scans | — | brew-installed by bootstrap; a hit = BLOCK-PUSH |
| Docker Desktop | dev-stack (phase-2 integration) + throwaway test-DB probes | — | Not needed for phase-1 work |
| `gh` CLI | Push/PR step (11): PR creation, CI watch, notify comments | Developer's `gh auth login` token | Unauthenticated = push-only mode; `gh auth token` reads are guard-blocked |
| Claude Code + subscription | The orchestrator session + all 16 agents (D38/ADR-0002) | Developer's Anthropic account | Usage caps are a planned failure mode (cap-death + resume) |
| Superpowers plugin | Process skills (TDD, debugging, verification) for agents | — | Probed at agent start; inline fallbacks if absent — never a hard dependency |
| ripgrep, uv | `make search` / fast Python deps | — | Optional with fallbacks; not bootstrap-verified |
| GitHub (2 orgs) | `Ostrich-AI`, `OstrichAI-VaultNest` + the hub's personal remote | SSH keys, gh tokens | Org membership is the access boundary; hub remote is personal (2026-06-12) |

## 2. Self-hosted runtime infra (the estate's shared components)

| Component | Used by | Credentials | Notes |
|---|---|---|---|
| Kong API gateway | ALL routed APIs, both products (`ostrich-` / `vaultnest-kong-api-gateway`) | Admin API access [todo: where managed] | ACL/auth plugins = `risk: high`; route tables → contracts/ is Analysis-A #2 |
| Keycloak | Identity for Admin/Studio/VaultNest-enterprise/Data Borough/Flockchain (both products) | Admin credentials [todo: store] | `risk: high` (auth config) |
| Redis | Caching + remote-node-fleet path (flockchain ↔ remote-node) | [todo] | Fleet-path keys UNTYPED — Analysis-A #1 |
| PostgreSQL · MongoDB | Service databases (per-service ownership [todo: which service → which DB]) | Per-service `.env` (developer-provisioned, D55) | dev-stack mirrors: redis/postgres/mongo/keycloak/kong |
| Celery + AMQP broker | Async jobs (model-orchestrator, flockchain, job-producer) | [todo] | **Broker type/location [todo]** — task schemas untyped, Analysis-A #1 |
| Kubernetes + ArgoCD + Helm | All deployments; helm-values wire service URLs/env | Cluster + ArgoCD access [todo: account map] | gitops repos = `risk: high`; rolling deploys ⇒ expand/contract migrations |
| Terraform + Terragrunt | Infrastructure as code (`ostrich-infra`, `vaultnest-infra`) | Cloud provider credentials [todo] | `risk: high` |
| Blockchain node/network | VaultNest chain (engine ↔ chain, indexer listens) | [todo: keys/endpoints] | Current network [todo] — Hyperledger Besu was the archived previous phase |

## 3. Cloud services

| Service | Used by | Credentials | Notes |
|---|---|---|---|
| Azure Service Bus | `payment-subscription-events` queue (payments ↔ user) [csv+gitops] | Connection string in gitops env wiring [todo: secret store] | The payments↔user coupling — see SERVICES.md payments `shared-state:` |
| Azure VMs | Datathon instance launching (`ostrich-datathon` + `datathon-ec2-files` scripts) | Azure account/service principal [todo] | Repo name says ec2, CSV says Azure VM — [todo: confirm which cloud] |
| Kubernetes hosting | The clusters ArgoCD deploys to | [todo] | **Cloud provider + account map [todo]** |

## 4. Third-party SaaS

| Service | Used by | Credentials | Notes |
|---|---|---|---|
| Payment provider **[todo: name]** | `ostrich-payments` — settle webhook in; provider event id = downstream idempotency key [verified 2026-06-11] | API keys + webhook secret [todo: store + rotation owner] | Money movement = the headline triage HUMAN-ONLY surface |
| Email delivery provider **[todo: name]** | `ostrich-notification` (email channel) | API key [todo] | in_app channel is store-only (no third party) |
| IPQS (IP quality/VPN check) | `remote-node` login VPN detection [known: prior session] | API key [todo: store + rotation owner] | Client↔server message-string contract on this path |

## Known pending credential actions

- D21 (the secrets SOURCE: vault/doppler/1password) is still undecided — `.env` is developer-provisioned (D55) until it lands. This inventory's credential column is the input that decision needs.
- (The 2026-06-12 carry-over rotations — 2 GitHub PATs, IPQS key, Redis password — were completed 2026-06-13; closure recorded in the security acceptance log.)

## Analysis-A additions (technology-side queue)

1. Name the payment + email providers from code/config; fill their credential rows.
2. Broker type + location for Celery (RabbitMQ vs ASB vs other) — same pass as the task-schema extraction (#1 in SERVICES.md).
3. Cloud account map: k8s hosting, Azure subscription(s), the datathon VM cloud.
4. Per-service DB ownership map (which service → which postgres/mongo).
5. Versions for the shared components (Kong, Keycloak) → enables CVE watch (threat model SC1).
