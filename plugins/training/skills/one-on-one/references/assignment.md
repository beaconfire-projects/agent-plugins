# Trainer and AM assignment

The weekly assignment is started by a person, not by a job. Generating it is a two-step write; single changes are for corrections and exceptions.

**Generate a week** (all trainees at once)
1. `dw:list_batches` for the batch's `start_date` / `end_date`.
2. `drill_preview_week_assignment(batch_id, week_no, batch_start_date, batch_end_date?)`: read-only. It spreads the active trainees evenly over the batch's Trainers, avoids last week's Trainer where possible and prefers Trainers the trainee has met least. Show the plan (trainee, last week's Trainer, new Trainer, counts per Trainer); the user may change any Trainer.
3. It is rejected when the week already has scores or comments: only single changes (below) are possible then.
4. If the result has `has_existing_assignment: true`, tell the user that confirming **replaces the week's Trainers, including ones adjusted by hand** (AMs are kept) and ask for a second, explicit yes.
5. `drill_confirm_week_assignment(batch_id, week_no, assignments=[{trainee_candidate_id, trainer_person_id}, ...], batch_start_date, batch_end_date?, overwrite_existing?)`. Set `overwrite_existing: true` only after that second yes; without it a week that already has assignments is rejected. Send `trainer_person_id` as a string (19 digits); `trainee_candidate_id` is a plain number.

**Trainer for a week**
1. `dw:list_week_assignments(batch_id, week_no)`: the batch's Trainers, each Trainer's trainees this week, and active trainees without an assignment.
2. For fairness use `dw:get_trainer_meeting_stats(batch_id)`: weeks each Trainer has already had each trainee across all batches (0 = never met). Prefer a Trainer with 0 and say why.
3. Take the batch's `start_date` and `end_date` from `dw:list_batches` (same `batch_id`).
4. Preview, then `drill_set_week_trainer(batch_id, week_no, trainee_candidate_id, trainer_person_id, batch_start_date, batch_end_date?)`. `trainer_person_id` must be a Trainer of the batch. Omit `batch_end_date` when the batch has none. Creating an assignment is only allowed for the current week or later, as the server decides; show its error otherwise.

**AM of a trainee**: find the AM's `master.person.id` (`dw:list_assignable_ams`: the active application members from Authsome with their `person_id`; or `dw:list_am_dm`, or the people tools `dw:list_people` / `dw:get_person`), preview, then `drill_set_trainee_am(batch_id, trainee_candidate_id, am_person_id)`. It updates all existing weekly rows of that trainee in the batch; later weeks inherit it.
