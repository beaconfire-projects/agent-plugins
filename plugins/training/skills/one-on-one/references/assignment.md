# Trainer and AM assignment

The weekly assignment also runs as a background job in drill (it assigns the current week); manual changes are for corrections and exceptions.

**Trainer for a week**
1. `dw:list_week_assignments(batch_id, week_no)`: the batch's Trainers, each Trainer's trainees this week, and active trainees without an assignment.
2. For fairness use `dw:get_trainer_meeting_stats(batch_id)`: weeks each Trainer has already had each trainee across all batches (0 = never met). Prefer a Trainer with 0 and say why.
3. Take the batch's `start_date` and `end_date` from `dw:list_batches` (same `batch_id`).
4. Preview, then `drill_set_week_trainer(batch_id, week_no, person_id, trainer_person_id, batch_start_date, batch_end_date?)`. `trainer_person_id` must be a Trainer of the batch. Omit `batch_end_date` when the batch has none. Creating an assignment is only allowed for the current week or later, as the server decides; show its error otherwise.

**AM of a trainee**: find the AM's `master.person.id` (`dw:list_am_dm`, or the people tools `dw:list_people` / `dw:get_person`), preview, then `drill_set_trainee_am(batch_id, person_id, am_person_id)`. It updates all existing weekly rows of that trainee in the batch; later weeks inherit it.
