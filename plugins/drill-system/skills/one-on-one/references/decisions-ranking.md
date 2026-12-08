# Decisions and ranking

**Decisions** (`dw:get_trainee_reviews(batch_id)` shows them with the display rank): `drill_set_decision(batch_id, person_id, which, decision?, comment?, operator_person_id?)`.
- `which`: `TRAINER` (an assigned Trainer), `AM` (the trainee's AM or the AM's DMs; needs `operator_person_id`), `OVERALL` (either side).
- `decision`: `STRONG_HIRE`, `HIRE`, `WEAK_HIRE`, `PROBATION`, `CAN_LET_GO`, `MUST_LET_GO`; empty string clears. Only the fields you pass change.

**Ranking**: `drill_get_ranking(batch_id)` returns the normalized ranking (ranked active trainees ascending, then unranked) and may write when ranks need normalizing, so tell the user it is not a pure read. `drill_set_rank(batch_id, person_id, target_rank)` moves one trainee; ranked trainees move within 1..m. Preview the order before and after in a short list.
