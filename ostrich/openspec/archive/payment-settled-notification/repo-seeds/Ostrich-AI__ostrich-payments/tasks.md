# Tasks — Ostrich-AI/ostrich-payments (merge_order 3) — BREAKING end-state; this merge ships only the compatible EXPAND half. The CONTRACT step (task 10) is Gate#2 gated.

- [ ] 0. Per umbrella QS1 fold (Gate#1): re-verify webhook/provider/persistence
     facts on the actual base branch (qa); adapt task targets below to qa
     structure (webhook_controller.py / webhook_events) if confirmed
- [ ] 1. Failing tests (EXPAND): create-intent without user_id → accepted +
     WARN logged; with user_id → provider metadata contains it (mock provider
     client); body user_id ≠ Kong-forwarded X-User-Id (header present) → 403
- [ ] 2. EXPAND: `CreatePaymentIntentRequest.user_id` OPTIONAL
     (`str | None`, min_length 1 when present); when present merge {user_id}
     into provider metadata in the payment service; when absent log WARN
     (settle notification will be skipped); when the Kong-forwarded
     X-User-Id header AND a body user_id are both present they MUST match —
     mismatch → 403 (body user_id is untrusted input; umbrella payments spec
     scenario). Do NOT enforce required here — that is task 10.
- [ ] 3. Failing tests: verified success webhook → notification client called
     once (channel in_app, idempotency_key = provider event/payment id);
     duplicate event → no second call; invalid signature → 4xx, nothing
     persisted; missing metadata user_id → anomaly logged, no call, 200 ack
- [ ] 4. Migration: minimal processed-event idempotency state (new table on
     scaffold baseline / reuse webhook_events on qa) + downgrade
- [ ] 5. Notification HTTP client (new dep e.g. httpx): POST create, 5s
     timeout, 1 retry, fail-loud → handler returns 5xx for provider redelivery
- [ ] 6. Wire settle handler into the webhook controller path — COMPOSE with
     qa's existing webhook machinery (webhook_controller / webhook_events +
     the payment-subscription-events ASB emission consumed by ostrich-user);
     do NOT add a parallel/bypass webhook path (umbrella design §7 R2, QS1)
- [ ] 7. Webhook mount path: gateway exposes /payments/api behind
     custom-jwt-auth and provider webhooks carry no JWT — mount the webhook
     so its gateway path falls under the JWT-free /payments/api/public
     prefix (coordinate with the gitops slice route verification); update
     the umbrella payments contract draft if the documented path moves
     (umbrella design §7 R1)
- [ ] 8. .env.example: add NOTIFICATION_SERVICE_BASE_URL (gitops carries the
     deploy value — same-change config rule)
- [ ] 9. Integration test: webhook fixture → notification row → visible via
     GET (dev-stack or test double)
- [ ] 10. CONTRACT step — SEPARATE PR, gated AFTER the frontend caller merge
     (umbrella merge_order 4) AND Gate#2 breaking approval (Gate#2
     precondition per QS2 fold = frontend task 4.1 outcome: caller confirmed
     updated, or create-intent confirmed unconsumed): enforce `user_id`
     REQUIRED → 422 when missing;
     flip the expand-phase tests (accepted+WARN → 422). Rollback = revert
     the enforcement commit (re-accept optional user_id) — pure validation
     change, no migration (umbrella design §4.5–4.6)
