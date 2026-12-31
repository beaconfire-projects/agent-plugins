# Manual attendance and comments

1. `drill_get_attendance_grid(batch_id)` to find the trainee row (`trainee_candidate_id`), the dates and the current state (source AUTO or MANUAL).
2. Preview: trainee, date, present or absent.
3. `drill_set_attendance(batch_id, trainee_candidate_id, class_date, present)`. Saving again for the same day updates the manual record (its check-in time becomes now). Manual and automatic records are separate; an AUTO record is not removed by a manual one.

Comments: `drill_add_attendance_comment` (1 to 15000 characters, any number per day, also without an attendance record); `drill_update_attendance_comment` and `drill_delete_attendance_comment` (soft delete) work only for the author or an admin. Get `comment_id` from `drill_list_attendance_comments` (needs the comment permission).
