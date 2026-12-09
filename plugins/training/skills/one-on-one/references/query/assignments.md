# Weekly assignments and meeting counts (read)

Tools: `dw:list_week_assignments`, `dw:get_trainer_meeting_stats`. Permission `dw.trainee_one_on_one::read`; they only read.

- `dw:list_week_assignments(batch_id, week_no)`: who has whom in one week (weeks start at 1): the batch's Trainer list, the students of each Trainer, and the students on the roster (trial students included) that have **no assignment** this week. Quit students are not in the assignment lists.
- `dw:get_trainer_meeting_stats(batch_id, person_id?)`: for every Trainer of the batch and every student currently on the roster, the number of weeks that Trainer has had the student **across all batches**. `0` means never met. Use it to choose a Trainer fairly before `drill_set_week_trainer`.

Good to know:
- `person_id` and `trainer_person_id` are teaching `t_person.id`; the batch's `start_date` / `end_date` for `drill_set_week_trainer` come from `dw:list_batches` (same `batch_id`), not from this tool.
- The weekly assignment also runs as a background job in drill (it assigns the current week), so a row you just read can change; read again right before a manual change.
