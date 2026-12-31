# Weekly scores, decisions and exited trainees (read)

Tools: `drill_get_week_scores`, `drill_get_trainee_reviews`, `drill_list_exited_trainees`. They need One-on-One read and only read.

- `drill_get_week_scores(batch_id, week_no?, trainee_candidate_id?)`: per student and week the Trainer scores (communication, behavior, tech) and the DM scores (communication, behavior), with the week's Trainer name and the student's DM id and name. Omit `week_no` for all weeks, `trainee_candidate_id` for all students.
- `drill_get_trainee_reviews(batch_id)`: the Trainer, DM and Overall Decisions of the students currently on the roster, with the **display rank** (the roster numbered 1..n by stored rank, so students who quit leave no gap).
- `drill_list_exited_trainees(batch_id)`: students who have assignment, score or review rows in the batch but are no longer on its roster (quit or fired), with the exit status, date and reason when the Summary knows them.

Good to know:
- Week comments and the three Decision comments come with One-on-One read. A scoped role only gets rows of its own trainees.
- Score levels are `EXCELLENT`, `GOOD`, `AVERAGE`, `POOR`, `BAD`; decisions are `STRONG_HIRE`, `HIRE`, `WEAK_HIRE`, `PROBATION`, `CAN_LET_GO`, `MUST_LET_GO`.
- The display rank is derived; the stored rank can differ. `drill_get_ranking` normalizes stored ranks and may write, so it is not a read: use `drill_get_trainee_reviews` for a plain look.
