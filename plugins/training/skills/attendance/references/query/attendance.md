# Attendance, Zoom names and comments (read)

Tools: `dw:get_attendance_grid`, `dw:list_zoom_names`, `dw:list_attendance_comments`. They only read.

- `dw:get_attendance_grid(batch_id)`: needs `dw.trainee_attendance::read`. Returns the list of days and, per student on the roster (every trainee of the batch in `t_trainee_batch`, with the name as `Last, First (Preferred)`), the Zoom names and for each day whether the student attended, when, whether the check-in came from Zoom (`AUTO`) or a trainer (`MANUAL`), and the number of comments. The `trainee_candidate_id` of each row is what the write tools take.
- `dw:list_zoom_names(batch_id, trainee_candidate_id?)`: the Zoom names trainers set for the students (a student can have several). Take `zoom_name_id` from here for `drill_set_zoom_name` (change) and `drill_remove_zoom_name`.
- `dw:list_attendance_comments(batch_id, trainee_candidate_id?, class_date?, limit?)`: notes on a student's day, newest first, with the commenter's id and name. Needs `dw.trainee_comment::read`. Take `comment_id` from here for the update and delete tools.

Good to know:
- **Days.** They run from the batch start date to its end date; with no end date, to the last day that has any attendance record; with no record at all, only the start date. If the batch has no start date the `dates` list is empty and you only get the roster.
- **A day without a record counts as absent.** Anyone with a present row counts as attended. When a day has an `AUTO` row its time is used.
- The avatar key is returned only to callers with `dw.trainee_avatar::read`; otherwise the field is missing.
- Roster = trainees currently on the batch. Quit trainees are not in the grid.
