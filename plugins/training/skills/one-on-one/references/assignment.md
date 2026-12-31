# Trainer and DM assignment

Trainer and DM are assigned independently, in either order.

**Add a week** (a trainer of the batch, Trainer Manager or Admin): preview, then `drill_add_week(batch_id, week_no, batch_start_date, batch_end_date?)`. It creates the week's rows for every active trainee so everyone sees the week. The Trainer is left empty; the DM is copied from the trainee's latest week with a DM. Only the next week can be added.

The weekly assignment is started by a person, not by a job. Generating it is a two-step write; single changes are for corrections and exceptions.

**Generate a week** (all trainees at once)
1. `drill_list_batches` for the batch's `start_date` / `end_date`.
2. `drill_preview_week_assignment(batch_id, week_no, batch_start_date, batch_end_date?)`: read-only. It spreads the active trainees evenly over the batch's Trainers, avoids last week's Trainer where possible and prefers Trainers the trainee has met least. Show the plan (trainee, last week's Trainer, new Trainer, counts per Trainer); the user may change any Trainer.
3. It is rejected when the week already has Trainer scores or comments: only single changes (below) are possible then.
4. If the result has `has_existing_assignment: true`, tell the user that confirming **replaces the week's Trainers, including ones adjusted by hand** (DMs are kept) and ask for a second, explicit yes.
5. `drill_confirm_week_assignment(batch_id, week_no, assignments=[{trainee_candidate_id, trainer_person_id}, ...], batch_start_date, batch_end_date?, overwrite_existing?)`. Set `overwrite_existing: true` only after that second yes; without it a week that already has Trainers is rejected. Send `trainer_person_id` as a string (19 digits); `trainee_candidate_id` is a plain number.

**Trainer for a week**
1. `drill_list_week_assignments(batch_id, week_no)`: the batch's Trainers, each Trainer's trainees this week, and active trainees without a Trainer (with their DM when one is set).
2. For fairness use `drill_get_trainer_meeting_stats(batch_id)`: weeks each Trainer has already had each trainee across all batches (0 = never met). Prefer a Trainer with 0 and say why.
3. Take the batch's `start_date` and `end_date` from `drill_list_batches` (same `batch_id`).
4. Preview, then `drill_set_week_trainer(batch_id, week_no, trainee_candidate_id, trainer_person_id, batch_start_date, batch_end_date?)`. `trainer_person_id` must be a Trainer of the batch. Omit `batch_end_date` when the batch has none. Creating an assignment is only allowed for the current week or a week that is already initialized, as the server decides; show its error otherwise.

**DM of one trainee** (DM Manager or Admin): find the DM's `master.person.id` (`drill_list_assignable_ams(role_code="dm")`), preview, then `drill_set_trainee_dm(batch_id, trainee_candidate_id, dm_person_id, week_no?)`. A trainee has one DM per batch, so every week of the trainee changes, earlier weeks included; say so in the preview. `week_no` only creates that week's row when the trainee has none. No Trainer is needed.

**Auto-assign DMs** (DM Manager only, and only when the user asks; nothing runs on a schedule):
1. `drill_list_assignable_ams(role_code="dm")` for the DMs, then `drill_preview_dm_assignment(batch_id, dm_person_ids)`. It writes nothing. It fills only the weeks without a DM (`weeks`: week 1 to the latest week with data). A trainee who already has a DM keeps it; the others are split at random and as evenly as possible. No Trainer is needed.
2. Show the preview (per DM: already held, added, total; then who goes to whom) and wait for an explicit yes.
3. `drill_confirm_dm_assignment(batch_id, assignments)` with exactly the previewed pairs. It is all or nothing; on `CONFLICT` preview again.