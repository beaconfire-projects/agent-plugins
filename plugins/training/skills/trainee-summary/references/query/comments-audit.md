# Trainer comments and the audit log (read)

Tools: `dw:list_trainee_comments`, `dw:list_trainee_audit_log`. Both only read.

- `dw:list_trainee_comments(trainee_candidate_id, comment_type?, limit?)`: the long-term Trainer comments, newest first, with the commenter's id and name (only the id when the commenter is not in teaching). Needs `dw.trainee_comment::read`. Take `comment_id` from here for `drill_update_trainee_comment` and `drill_delete_trainee_comment`.
- `dw:list_trainee_audit_log(...)`: who changed what, when, newest first, with `changes` as `{"field": [old, new]}`. Filters: `trainee_candidate_id`, `person_id` (attendance and one-on-one records), `batch_id`, `entity` (for example `trainee_batch`, `trainee_tag`, `trainee_comment`, `week_score`), `entity_id`, `actor_id`, `time_from`, `time_to` (UTC when no offset), `limit`, `offset`. Needs `dw.trainee_audit::read`.

Good to know:
- Comment text and avatar keys appear inside the audit `changes`, so the audit needs its own permission. If the call is denied, say so and stop; do not read comments through another tool.
- The audit log holds what drill wrote. A change made by recruiting (for example an exit status) is not here; it has its own history in recruiting.
- Quote only what the user asked for; comments can contain personal information.
