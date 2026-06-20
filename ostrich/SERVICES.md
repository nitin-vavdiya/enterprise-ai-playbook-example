# SERVICES.md — cross-org service map (v0, seeded 2026-06-10)

> Source of truth for "who provides / who consumes" — the lookup that turns a
> requirement into `affected.yaml` (D32). **v0 = seeded from the developer-filled
> inventory CSV descriptions.** Every edge is tagged:
> `[csv]` = stated in CSV · `[known]` = established this session · `[todo]` = needs
> code-level verification (Analysis A proper) · `[verified <date>]` = code-level verified.
> Lives in the platform-docs hub (this repo). Update in the SAME change as any contract change (DoD).

## Conventions
- Repo ids fully qualified: `<org>/<repo>`. Capability taxonomy per D32.3
  (`capabilities/<product>/<capability>`).
- Comms backbone of this estate: REST (Kong-routed) · Celery/AMQP jobs · Redis ·
  a little gRPC · blockchain (VaultNest). Contracts are owned by the producer repo (generated-from-code where possible); the hub keeps only a POINTER index at `contracts/<org>/<repo>/*.ref.yaml` (path + pinned ref), never copies (D59).
- **`anchors:`** = the capability's concrete grep-able identifiers (endpoint paths,
  queue/task names, Redis key prefixes, headers). Agents grep THESE across the estate
  instead of exploratory sweeps — keep them exact and current. `[todo]` = not yet extracted.
- **Altitude:** this is a MAP — edges, `anchors:` (bare grep identifiers), shared-state only.
  Contract-level detail (HTTP method + signature, request/response schema, status codes,
  per-route semantics, route-existence `[verified]` claims) lives in `contracts/<org>/<repo>/`;
  the map POINTS, never duplicates. A route signature in a `Surfaces:` line is a smell.
- **`shared-state:`** = coupling through a shared DB/Redis namespace/queue broker rather
  than an API edge — the blast radius API-edge tracing misses. **`external:`** = third-party
  dependencies (webhooks, SaaS) — feeds triage risk scoring and the ops rules
  (timeout/retry/idempotency). Vendor details + credentials live in `docs/INVENTORY.md` —
  an `external:` line here should have a row there.
- **Verified NON-edges are load-bearing facts** (e.g. "create-intent UNCONSUMED by
  frontend [verified]") — they prevent repeat investigations. Never delete one; supersede
  it with a newer `[verified <date>]` line if reality changes.

---

## Product: ostrich

### capability: identity (shared across products)
- **Provider:** `Ostrich-AI/ostrich-user` — onboarding, user mgmt, authentication, ACL, subscriptions [csv]
- **Auth infra:** `Ostrich-AI/ostrich-keycloak` — Keycloak for Admin/Studio/VaultNest-enterprise/Data Borough/Flockchain [csv]
- **Consumers:** effectively ALL services via Kong auth plugins [csv]; `Ostrich-AI/ostrich-frontend` [todo: verify endpoints]

### capability: gateway
- **Provider:** `Ostrich-AI/ostrich-kong-api-gateway` — rate-limit, user auth, ACL check, routes ALL ostrich APIs [csv]
- **Consumers:** every external client; routes to all ostrich services [csv] [todo: extract route table → contracts/]

### capability: payments
- **Provider:** `Ostrich-AI/ostrich-payments` [csv — description sparse: "payment service"]
- **Consumers:** `Ostrich-AI/ostrich-frontend` — create-intent UNCONSUMED [verified 2026-06-11:
  QS2 adversarially confirmed — endpoint constants swept across all 5 FE workspaces,
  dynamic-escape audit, no provider intent flow]; `Ostrich-AI/ostrich-user` — coupled via
  `payment-subscription-events` ASB queue (gitops env-wired) [todo: confirm qa coupling]
- **anchors:** `payment-subscription-events` (ASB queue) · `create-intent` (endpoint term)
  [todo: full endpoint paths + provider event names]
- **shared-state:** ASB queue with ostrich-user (above) [todo: confirm]
- **external:** payment-provider settle webhook (event id = the idempotency key downstream) [known]

### capability: notifications
- **Provider:** `Ostrich-AI/ostrich-notification` — email + in_app (store-only: row creation
  IS delivery) [verified 2026-06-11]
- **Surfaces:** email + in_app create (live); read-list PLANNED (not impl). Route detail →
  contracts/Ostrich-AI/ostrich-notification/ (first pointer live: `notification-create.openapi.ref.yaml` — schema NotificationCreateRequest, POST /public/notifications, pinned_ref b7330f2, added by notification-reply-to [verified 2026-06-15]).
- **Consumers (POST create):** `Ostrich-AI/ostrich-payments` — settle-webhook edge was scaffolded but is **currently INACTIVE**: `app/clients/http/notification_client.py` is 100% commented out (0 active methods, 0 callsites) → NOT a live consumer today [verified 2026-06-11 as planned; **superseded 2026-06-15**: client commented out];
  `Ostrich-AI/ostrich-model-orchestrator` [verified] (`send_templated_email`, ~5 callsites);
  `Ostrich-AI/ostrich-flockchain` — `app/integrations/ostrich_notification.py`, **2 callsites** (`app/consumers/stream.py:126`, `app/services/job.py:375`) [verified 2026-06-11 as "6 callsites"; **superseded 2026-06-15**: 2 callsites]; `Ostrich-AI/ostrich-datathon` [verified 2026-06-11, 10 callsites];
  `Ostrich-AI/ostrich-user` — confirmed live consumer: `app/clients/http/notification_client.py:21`
  (create_notification) called from `app/helper/email_notification.py:49`, URL
  `app/constants/api_endpoints.py:73` [verified 2026-06-13]; now sends `reply_to=settings.support_email` (default `support@ostrich-ai.com`) [reply_to added 2026-06-15];
  `Ostrich-AI/ostrich-dataset-manager` — confirmed live consumer:
  `app/clients/http/notification_client.py:52` (POST CREATE_NOTIFICATION) [verified 2026-06-13]
- **Consumers (GET list):** none yet
- **anchors:** `/public/notifications` (POST, live) · `/notification/api/protected/notifications`
  (GET — PLANNED, not impl) · `X-User-Id` (Kong-injected header) · `idempotency_key`
- **external:** email delivery provider [todo: which]

### capability: datasets
- **Provider:** `Ostrich-AI/ostrich-dataset-manager` — data-connectors, dataset creation/mgmt, compliance-law mapping [csv]
- **Related:** `OstrichAI-VaultNest/vaultnest-subprocessor` — region-wise dataset/connector storage + usage restriction [csv] [todo: edge direction]
- **Consumers:** `Ostrich-AI/ostrich-frontend` (Data Borough) [todo]

### capability: datathon
- **Provider:** `Ostrich-AI/ostrich-datathon` — hosting, participants, quizzes, VM launching [csv]
- **Scripts:** `Ostrich-AI/datathon-ec2-files` — launch-instance scripts, user creation, submit results (Azure VM + remote node) [csv]
- **Consumers:** `Ostrich-AI/ostrich-frontend` [todo]

### capability: model-execution
- **Orchestrator:** `Ostrich-AI/ostrich-model-orchestrator` [csv — purpose blank; known: Celery-heavy] [todo: purpose + edges]
- **Inference:** `Ostrich-AI/ostrich-model-inference` — runs CoreML+GenAI workloads from git/docker repos [csv]
- **Edges:** orchestrator → inference [todo: verify mechanism]

### capability: frontend-apps
- `Ostrich-AI/ostrich-frontend` — Ostrich Admin, Ostrich Studio, VaultNest-enterprise, Data Borough [csv] — consumes most BE APIs [todo: per-app API map]
- `Ostrich-AI/ostrich-flockchain-dashboard` — flockchain webapp [csv]

### capability: remote-node-fleet  (CROSS-ORG — the known hot path)
- **Job producer:** `OstrichAI-VaultNest/vaultnest-job-producer` — core queuing engine; schedules deployment/inferencing jobs from ostrich; pushes jobs to queue for remote-nodes [csv]
- **Job consumer / fleet mgr:** `Ostrich-AI/ostrich-flockchain` — manages remote-nodes; CONSUMES jobs pushed by vaultnest-job-producer; primary communicator with remote-node [csv] ← **cross-org producer→consumer edge, CSV-confirmed**
- **Edge device:** `Ostrich-AI/remote-node` — Go/Wails desktop app (cross-platform) [csv]; talks to flockchain [known: login/VPN-check/Redis from prior session]
- **Dashboard:** `Ostrich-AI/ostrich-flockchain-dashboard` [csv]
- **Docs/utilities:** `Ostrich-AI/flockchain-setup` [csv]
- **Contracts:** Azure Service Bus queue (`static-job-processor`) message on the producer→flockchain edge — transport is ASB, NOT Celery/Redis [verified 2026-06-17]; message schema untyped in the registry [todo]
- **anchors:** `static-job-processor` (ASB queue name) [verified 2026-06-17] · [todo: message schema fields]
- **shared-state:** Azure Service Bus queue (`static-job-processor`) on job-producer → flockchain;
  flockchain → remote-node is HTTP. Cross-org; message untyped in registry [known; schema todo]

---

## Product: vaultnest

### capability: vaultnest-core-platform
- **Provider:** `OstrichAI-VaultNest/vaultnest-core` — users, datasets, models, remote-nodes, ROPA logs; main interactor with engine [csv]
- **Consumers:** `Ostrich-AI/ostrich-frontend` (VaultNest-enterprise app) [csv] [todo]

### capability: blockchain
- **Interaction layer:** `OstrichAI-VaultNest/vaultnest-engine` — bridge between blockchain and core (Python) service [csv]
- **Contracts mgmt:** `OstrichAI-VaultNest/vaultnest-smartcontract` [csv]
- **Indexer:** `OstrichAI-VaultNest/vaultnest-blockchain-indexer` — listens to chain, stores to DB for fast retrieval [csv]
- **Edges:** core ↔ engine ↔ chain; indexer → DB [csv] [todo: verify protocols]

### capability: gateway (vaultnest)
- **Provider:** `OstrichAI-VaultNest/vaultnest-kong-api-gateway` — rate-limit, auth, routes all vaultnest APIs [csv]

### capability: identity (vaultnest)
- **Auth infra:** `OstrichAI-VaultNest/vaultnest-keycloak` [csv — sparse]

---

## Infra (both products) — `role: config` consumers in affected.yaml
- `Ostrich-AI/ostrich-gitops` / `OstrichAI-VaultNest/vaultnest-gitops` — Helm charts + ArgoCD apps; helm-values wire service-to-service URLs/env [csv+known]
- `Ostrich-AI/ostrich-infra` / `OstrichAI-VaultNest/vaultnest-infra` — Terraform/Terragrunt [csv]

## Ambiguous (not in active set — confirm)
- `OstrichAI-VaultNest/python-backend` [csv blank]
- `Ostrich-AI/ostrich-remote-node-benchmarking` [csv blank]

---

## Reverse index — repo → capabilities (all 27 active repos; derived from the map above, update BOTH in the same change)

Answers "I'm touching repo X — what does it sit in?" in one read. A repo appearing here in zero capabilities would be a blast-radius hole — none today.

| Repo | Provides / role | Consumes |
|---|---|---|
| `Ostrich-AI/ostrich-user` | identity | payments (ASB queue [todo]) · notifications POST [verified 2026-06-13] |
| `Ostrich-AI/ostrich-payments` | payments | notifications POST — **INACTIVE** (client commented out) [superseded 2026-06-15] |
| `Ostrich-AI/ostrich-notification` | notifications | — |
| `Ostrich-AI/ostrich-dataset-manager` | datasets | notifications POST [verified 2026-06-13] |
| `Ostrich-AI/ostrich-datathon` | datathon | notifications POST [verified] |
| `Ostrich-AI/ostrich-flockchain` | remote-node-fleet (fleet mgr) | jobs from vaultnest-job-producer [csv] · notifications POST [verified] |
| `Ostrich-AI/ostrich-model-orchestrator` | model-execution (orchestrator) | notifications POST [verified] · inference [todo: mechanism] |
| `Ostrich-AI/ostrich-kong-api-gateway` | gateway | — (routes everything) |
| `Ostrich-AI/ostrich-model-inference` | model-execution (inference) | — |
| `Ostrich-AI/ostrich-frontend` | frontend-apps (4 apps) | identity · datasets · datathon · vaultnest-core [mostly todo]; payments create-intent = verified NON-edge |
| `Ostrich-AI/ostrich-flockchain-dashboard` | frontend-apps · remote-node-fleet (dashboard) | flockchain [todo] |
| `Ostrich-AI/remote-node` | remote-node-fleet (edge device) | flockchain (login/VPN-check/Redis) [known] |
| `Ostrich-AI/ostrich-keycloak` | identity (auth infra) | — |
| `Ostrich-AI/datathon-ec2-files` | datathon (VM scripts) | — |
| `Ostrich-AI/flockchain-setup` | remote-node-fleet (docs/utilities) | — |
| `Ostrich-AI/ostrich-gitops` | infra (`role: config` — wires ostrich service URLs/env) | — |
| `Ostrich-AI/ostrich-infra` | infra (Terraform) | — |
| `OstrichAI-VaultNest/vaultnest-core` | vaultnest-core-platform | engine (blockchain bridge) [csv] |
| `OstrichAI-VaultNest/vaultnest-job-producer` | remote-node-fleet (job producer, CROSS-ORG) | — |
| `OstrichAI-VaultNest/vaultnest-engine` | blockchain (bridge) | chain · core [csv] |
| `OstrichAI-VaultNest/vaultnest-blockchain-indexer` | blockchain (indexer) | chain events [csv] |
| `OstrichAI-VaultNest/vaultnest-smartcontract` | blockchain (contracts) | — |
| `OstrichAI-VaultNest/vaultnest-subprocessor` | datasets (region-wise storage) [todo: edge direction] | — |
| `OstrichAI-VaultNest/vaultnest-kong-api-gateway` | gateway (vaultnest) | — |
| `OstrichAI-VaultNest/vaultnest-keycloak` | identity (vaultnest, auth infra) | — |
| `OstrichAI-VaultNest/vaultnest-gitops` | infra (`role: config` — wires vaultnest URLs/env) | — |
| `OstrichAI-VaultNest/vaultnest-infra` | infra (Terraform) | — |

---

## Analysis-A TODO (code-level verification queue, priority order)
1. remote-node-fleet path contracts: job-producer → flockchain (Azure Service Bus `static-job-processor` queue) → remote-node (HTTP) — untyped, highest risk
2. Kong route tables (both) → contracts/ as the API consumer map
3. notification consumers — RESOLVED for POST-create. Originally mapped 2026-06-11
   (payment-settled-notification doc-sync); `ostrich-user` AND `ostrich-dataset-manager`
   added 2026-06-13 (impact-validator standalone-test catch — both were live POST consumers
   the pilot's affected.yaml under-scoped; callsites verified, see notifications capability)
4. payments edges — create-intent confirmed UNCONSUMED by ostrich-frontend (QS2, 2026-06-11);
   remaining: ostrich-user ASB-queue coupling (sparse CSV description)
5. frontend per-app → BE API map (4 apps in one repo)
6. model-orchestrator purpose + edges (CSV blank)
7. helm-values env-wiring extraction (gitops × both) → config-consumer edges
