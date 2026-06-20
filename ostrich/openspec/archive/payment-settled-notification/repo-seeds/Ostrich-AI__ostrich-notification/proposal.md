# Proposal: payment-settled-notification (repo slice — Ostrich-AI/ostrich-notification)

Umbrella: platform-docs `openspec/changes/payment-settled-notification/` (join key = slug).
Role: producer · merge_order 1 of 7 · base branch: qa · change_kind: additive.

## Why
Buyers must see an in-app notification when their payment settles. This
service today is email-only (Channel enum: email/sms/push/whatsapp), has no
user linkage on the Notification model, hard-rejects non-transactional-email
creates, and exposes no read endpoint.

## What Changes (this repo)
1. `in_app` Channel value + optional `user_id` on the create request
   (REQUIRED when channel=in_app).
2. Migration: nullable `user_id` column on `notifications` (expand-only).
3. Service in_app path: store-only (the row IS the delivery; terminal status
   on insert; no provider dispatch, no ASB hop); duplicate `idempotency_key`
   returns the existing row (column is already UNIQUE).
4. NEW Kong-authenticated `GET {api_base_path}/protected/notifications`:
   scoped to the Kong-forwarded `X-User-Id`, in_app only, newest-first,
   limit 20 (max 100); 401 without a valid forwarded identity.
   (Gateway protected-route prefix already applies custom-jwt-auth — no
   gateway change.)

## Out of Scope (this repo)
Read/unread state · preferences · other channels · FE rendering.

## Acceptance (repo slice)
- in_app create persists exactly one row linked to user_id; 422 without user_id.
- Duplicate idempotency_key → no second row.
- GET returns only the caller's in_app rows; 401 without forwarded identity.
- Existing email-transactional behavior unchanged (existing POST consumers:
  ostrich-model-orchestrator, ostrich-flockchain — additive delta, must stay green).
