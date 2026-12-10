# Weekly scores, decisions and exited trainees (read)

Tools: `dw:get_week_scores`, `dw:get_trainee_reviews`, `dw:list_exited_trainees`. Permission `dw.trainee_one_on_one::read`; they only read.

- `dw:get_week_scores(batch_id, week_no?, trainee_candidate_id?)`: per student and week the Trainer scores (communication, behavior, tech) and the AM-side scores (communication, behavior), with the week's Trainer name and the student's AM id and name. Omit `week_no` for all weeks, `trainee_candidate_id` for all students.
- `dw:get_trainee_reviews(batch_id)`: the Trainer, AM and Overall Decisions of the students currently on the roster, with the **display rank** (the roster numbered 1..n by stored rank, so students who quit leave no gap).
- `dw:list_exited_trainees(batch_id)`: students who have assignment, score or review rows in the batch but are no longer on its roster (quit or fired), with the exit status, date and reason when the Summary knows them.

Good to know:
- The comments (each week's comment and the three Decision comments) are returned only to callers with `dw.trainee_comment::read`. Without it the comment fields are **missing**, which does not mean there is no comment.
- Score levels are `EXCELLENT`, `GOOD`, `AVERAGE`, `POOR`, `BAD`; decisions are `STRONG_HIRE`, `HIRE`, `WEAK_HIRE`, `PROBATION`, `CAN_LET_GO`, `MUST_LET_GO`.
- The display rank is derived; the stored rank can differ. `drill_get_ranking` normalizes stored ranks and may write, so it is not a read: use `dw:get_trainee_reviews` for a plain look.
