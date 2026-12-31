# Zoom names and auto check-in

Auto check-in matches Zoom participants to trainees only by the trainee's Zoom names (trimmed, spaces collapsed, case-insensitive). Trainees without a Zoom name cannot be checked in.

1. Names: `drill_list_zoom_names(batch_id)`. Add or change with `drill_set_zoom_name(batch_id, trainee_candidate_id, zoom_name, zoom_name_id?)` (omit `zoom_name_id` to add, pass it to change); delete with `drill_remove_zoom_name`.
2. Check in (today only, US Eastern): read the batch with `drill_list_batches` and take its `zoom_meeting_id`. If it is empty, stop and tell the user the batch has no Zoom link (it can be set with `drill_update_batch`, see the `batch-management` skill).
3. Preview: batch, today's date, meeting id. After confirmation call `drill_auto_check_in(batch_id, zoom_meeting_id)`. The earliest join time is used and existing automatic records are never deleted. Report matched trainees and any Zoom participants that matched nobody, so the user can add Zoom names and run it again.
4. If Zoom is not configured or the meeting is not found the tool returns an error; show it, do not retry in a loop.
