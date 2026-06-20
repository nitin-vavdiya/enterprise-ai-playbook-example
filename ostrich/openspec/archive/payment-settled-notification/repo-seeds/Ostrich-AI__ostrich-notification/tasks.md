# Tasks — Ostrich-AI/ostrich-notification (merge_order 1)

- [ ] 1. Failing tests first: in_app create persists row+user_id; in_app
     without user_id → 422; duplicate idempotency_key → no second row;
     email-transactional path unchanged (tests/ — follow existing
     test_notification_api.py patterns)
- [ ] 2. Add `IN_APP = "in_app"` to Channel (app/constants/enum.py)
- [ ] 3. Request schema: optional `user_id` on NotificationCreateRequest;
     validate required-when-in_app (app/schema/request/notification_request.py)
- [ ] 4. Alembic migration (pg_migrations/): nullable `user_id` String on
     notifications + downgrade
- [ ] 5. Service in_app path (app/services/notification_service.py):
     store-only, terminal status on insert, idempotency-key conflict →
     return existing row
- [ ] 6. Failing tests: GET scoping (user A vs B), 401 without X-User-Id,
     empty list 200
- [ ] 7. Protected GET controller under `{api_base_path}/protected/notifications`
     reading X-User-Id; newest-first, limit 20/max 100; repository query
     filters channel=in_app AND user_id
- [ ] 8. Update docs/api-reference.md (same-change rule)
