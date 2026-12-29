# Verified tool boundary

Source paths below are code provenance in the `beaconfire-drill-system` and `data-warehouse-system` backends (`backend/app/`), not runtime calls or links. At runtime every tool below is called on the one `beaconfire` MCP gateway under exactly this name; which ones are listed depends on the signed-in user.

## Writes: Drill tools (7)

Source: `modules/attendance/mcp/tools.py`; decorator tags `drill`, `attendance`; the access rule is a Trainer-level role check, so a caller without it does not see the tools.

- `drill_set_attendance`
- `drill_auto_check_in`
- `drill_set_zoom_name`, `drill_remove_zoom_name`
- `drill_add_attendance_comment`, `drill_update_attendance_comment`, `drill_delete_attendance_comment`

Each writes teaching tables with an audit row in one transaction. `drill_auto_check_in` is the only one that calls an outside service (Zoom); it takes the `zoom_meeting_id` from the caller and does not look it up.

## Reads: Data Warehouse query tools (3, plus one from batches)

Source: `modules/trainee_attendance/mcp/tools.py` in the warehouse backend; tags `teaching`, `attendance`.

- `get_attendance_grid`, `list_zoom_names`: `dw.trainee_attendance::read`
- `list_attendance_comments`: `dw.trainee_comment::read`
- `list_batches` (batches module, `dw.batch::read`): only to read a batch's `zoom_meeting_id` for automatic check-in. See the batch-management skill.

Details: [Query: attendance](query/attendance.md).
