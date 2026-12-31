# Exit status

`drill_set_trainee_departure`: `status` is `QUIT`, `FILTER` or `NONE` (undo). QUIT and FILTER need `departure_at` (`2026-12-10` or `2026-12-10T12:00:00`, no time zone); `reason` and `quit_reason` are optional; NONE takes no date.

Identify the row by `trainee_batch_id`, or by a trainee (`trainee_candidate_id` or `candidate_id`) plus `batch_id`. Read the trainee first (`drill_get_trainee` lists every batch row) so the right batch is changed; a trainee can have several batch rows.

This changes the offer pipeline in recruiting, which has its own history; the change reaches the Data Warehouse after the sync. Always confirm with the user: it affects the trainee's status everywhere.
