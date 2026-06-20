# Tasks — Ostrich-AI/ostrich-frontend (merge_order 4, LOW confidence — kept at Gate#1 per QS2 fold: locate-or-confirm; if unconsumed → prune + SERVICES.md note)

- [ ] 1. Locate/confirm the create-intent call flow (rg across
     admin/enterprise/candidate/components-lib; none found at spec time) —
     if absent, report back to umbrella for prune instead of inventing one
- [ ] 2. Add `user_id` to the create-intent request payload + type (per
     updated payments contract draft). The payments API already ACCEPTS it
     when this merges — expand shipped at merge 3; required-enforcement
     (422) only lands in a later payments CONTRACT step (umbrella design §4)
- [ ] 3. Test per repo conventions for the updated payload
- [ ] 4. Report the outcome to the umbrella (caller updated / endpoint
     unconsumed) — completes the QS2 fold's mechanism; the outcome is the
     Gate#2 PRECONDITION for the payments CONTRACT enforcement step
     (umbrella design §4.5)
