---
name: one-on-one
description: Run the weekly One-on-One meetings of a batch through the drill-system MCP, reading from the Data Warehouse. Use for "who meets whom this week / which trainees have no trainer", "assign or change a trainee's trainer for week N", "set a trainee's AM", "score a trainee's week (Trainer or AM side)", "set the Trainer / AM / Overall decision", "show or change the ranking", "add or remove an AM-DM pair", "show scores, reviews or trainees who left". Every write follows read, preview and explicit confirmation. Not for batches, attendance or trainee profile work (use those skills).
---

# One-on-One

Use only the connected `drill-system` (`drill_*`) and `data-warehouse` MCP tools ([tool inventory](references/tool-boundary.md)).

| Request | Reference |
| --- | --- |
| Weekly Trainer assignment and AM of a trainee | [references/assignment.md](references/assignment.md) |
| Weekly scores | [references/scores.md](references/scores.md) |
| Decisions and ranking | [references/decisions-ranking.md](references/decisions-ranking.md) |
| AM and DM pairs | [references/am-dm.md](references/am-dm.md) |
| Look up | `list_week_assignments`, `get_week_scores`, `get_trainer_meeting_stats`, `get_trainee_reviews`, `list_exited_trainees`, `list_am_dm` (read only) |

## Rules

- Read with the Data Warehouse (`data-warehouse`) tools; write only with the `drill_*` tools of the `drill-system` server. Do not use REST, SQL, scripts or another plugin, and never invent ids.
- The write tools do **not** look anything up in the data warehouse. Take every id and date they need (`batch_id`, `person_id`, `start_date`, `zoom_meeting_id`, your own `master.person.id`) from a Data Warehouse result you just read, and say where each came from.
- Before every write, show a preview in chat (what will change, for whom, which batch) and wait for an explicit yes. Reads need no confirmation.
- Report only what the server returned. If a write returns an error code, show it as is and do not retry; after a timeout, read the current state back first (Data Warehouse data can lag about a minute) and only then decide.
- `UNCHANGED` results are not errors; say that nothing changed.
- Answer in the language the user writes in; tool arguments stay in English as the tool describes.
- Ids: `batch_id` Mongo batch id; `person_id` / `trainer_person_id` teaching `t_person.id`; `am_person_id`, `dm_person_id`, `operator_person_id` marketing `master.person.id`. Never mix the two kinds.
- Weeks start at 1. The roster only has active trainees (trial students included); quit trainees appear in `list_exited_trainees`.
