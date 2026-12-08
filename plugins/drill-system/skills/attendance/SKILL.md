---
name: attendance
description: Show and record trainee attendance through the drill-system MCP, reading from the Data Warehouse. Use for "who attended on a date / show the attendance grid of a batch", "mark someone present or absent", "check in from today's Zoom", "set or fix a trainee's Zoom name", "add, edit or delete an attendance comment". Trainers and admins; every write follows read, preview and explicit confirmation. Not for trainee profile or weekly 1-on-1 work (use those skills).
---

# Attendance

Use only the connected `drill-system` (`drill_*`) and `data-warehouse` MCP tools ([tool inventory](references/tool-boundary.md)).

| Request | Reference |
| --- | --- |
| Manual attendance, comments | [references/attendance.md](references/attendance.md) |
| Zoom names and automatic check-in from Zoom | [references/zoom.md](references/zoom.md) |
| Look up | `get_attendance_grid`, `list_zoom_names`, `list_attendance_comments` (read only) |

## Rules

- Read with the Data Warehouse (`data-warehouse`) tools; write only with the `drill_*` tools of the `drill-system` server. Do not use REST, SQL, scripts or another plugin, and never invent ids.
- The write tools do **not** look anything up in the data warehouse. Take every id and date they need (`batch_id`, `person_id`, `start_date`, `zoom_meeting_id`, your own `master.person.id`) from a Data Warehouse result you just read, and say where each came from.
- Before every write, show a preview in chat (what will change, for whom, which batch) and wait for an explicit yes. Reads need no confirmation.
- Report only what the server returned. If a write returns an error code, show it as is and do not retry; after a timeout, read the current state back first (Data Warehouse data can lag about a minute) and only then decide.
- `UNCHANGED` results are not errors; say that nothing changed.
- Answer in the language the user writes in; tool arguments stay in English as the tool describes.
- Dates are US Eastern `YYYY-MM-DD` and must not be in the future. A day without a record counts as absent.
- `person_id` is the teaching `t_person.id` shown in the grid; `batch_id` is the Mongo batch id.
