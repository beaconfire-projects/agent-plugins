---
name: trainee-summary
description: Look up and maintain trainee (学员) summary data through the drill-system MCP, reading from the Data Warehouse. Use for "show the trainees of a batch / who quit in week N / trainees with tag X", "add or remove a tag", "add, edit or delete a trainer comment", "update a trainee's location or relocation preference", "upload or remove an avatar", "link a trainee to a teaching account", "mark a trainee as quit / filtered or undo it". Every write follows read, preview and explicit confirmation. Not for batches, attendance or weekly 1-on-1 scoring (use those skills).
---

# Trainee summary

Use only the connected `drill-system` (`drill_*`) and `data-warehouse` MCP tools ([tool inventory](references/tool-boundary.md)).

| Request | Reference |
| --- | --- |
| Tags, comments, profile fields, teaching-account link | [references/profile.md](references/profile.md) |
| Avatar upload, delete, read links | [references/avatar.md](references/avatar.md) |
| Exit status (quit / filter / undo) | [references/departure.md](references/departure.md) |
| Look up trainees | `list_trainees`, `get_trainee`, `list_trainee_tags`, `list_trainee_comments`, `list_trainee_audit_log` (read only) |

## Rules

- Read with the Data Warehouse (`data-warehouse`) tools; write only with the `drill_*` tools of the `drill-system` server. Do not use REST, SQL, scripts or another plugin, and never invent ids.
- The write tools do **not** look anything up in the data warehouse. Take every id and date they need (`batch_id`, `person_id`, `start_date`, `zoom_meeting_id`, your own `master.person.id`) from a Data Warehouse result you just read, and say where each came from.
- Before every write, show a preview in chat (what will change, for whom, which batch) and wait for an explicit yes. Reads need no confirmation.
- Report only what the server returned. If a write returns an error code, show it as is and do not retry; after a timeout, read the current state back first (Data Warehouse data can lag about a minute) and only then decide.
- `UNCHANGED` results are not errors; say that nothing changed.
- Answer in the language the user writes in; tool arguments stay in English as the tool describes.
- A trainee is identified by `trainee_candidate_id` or the recruiting `candidate_id` (give one, not both) in profile tools; `person_id` (teaching `t_person.id`) is for avatar and account-link tools. Training status is computed by the Data Warehouse; the write tools never store it.
- Comment text, avatar keys and audit changes can need extra read permissions; if a field is missing from a DW result, say you may not have the permission, do not guess it.
