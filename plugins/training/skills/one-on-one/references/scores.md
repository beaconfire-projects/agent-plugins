# Weekly scores

1. `drill_get_week_scores(batch_id, week_no?, trainee_candidate_id?)` for the current values (communication, behavior, tech, comments, the week's Trainer, the trainee's DM).
2. Levels are `EXCELLENT`, `GOOD`, `AVERAGE`, `POOR`, `BAD`; an empty string clears a field.
3. Preview the changed fields only, then `drill_set_week_score(batch_id, trainee_candidate_id, week_no, side, ...)`:
   - `side = TRAINER`: the Trainer assigned for that week; writes communication, behavior, tech and comment.
   - `side = DM`: the trainee's DM, or a DM Manager for any trainee (an Admin without that role cannot); writes communication, behavior and comment (no tech). The server identifies the caller from the login; do not pass or ask for an id. If it answers that the login could not be matched to a person, tell the user to ask an admin.
4. Only the fields you pass change; comments are up to 7000 characters.
