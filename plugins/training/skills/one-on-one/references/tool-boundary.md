# Verified tool boundary

Source paths below are code provenance in the `beaconfire-drill-system` and `data-warehouse-system` backends (`backend/app/`), not runtime calls or links. At runtime every tool below is called on the one `beaconfire` MCP gateway under exactly this name; which ones are listed depends on the signed-in user.

## Writes: Drill tools (11)

Decorator tags `drill`, `one-on-one`; access rules in `modules/one_on_one/mcp/policies.py`.

- `drill_preview_week_assignment` (read-only preview), `drill_confirm_week_assignment`, `drill_set_week_trainer`, `drill_add_week` (`mcp/assignment.py`; Trainer-level role)
- `drill_set_trainee_dm` (DM Manager or Admin), `drill_preview_dm_assignment` and `drill_confirm_dm_assignment` (DM Manager only) (`mcp/assignment.py`)
- `drill_set_week_score`, `drill_set_decision` (`mcp/scoring.py`; any signed-in user, the service then checks that the caller is the assigned Trainer or the trainee's DM; a Trainer Manager or DM Manager may write their side for any trainee)
- `drill_get_ranking`, `drill_set_rank` (`mcp/ranking.py`; Trainer-level role). `drill_get_ranking` can write when it normalizes ranks, so it is not a pure read.

Each writes teaching tables with an audit row in one transaction. A caller without the access rule does not see the tool.

## Reads: Data Warehouse query tools (5 One-on-One tools, plus helpers)

Source: `modules/one_on_one/mcp/tools.py` in the warehouse backend; tags `teaching`, `one-on-one`; permission `dw.trainee_one_on_one::read`.

- `list_week_assignments`, `get_trainer_meeting_stats`: [Query: assignments](query/assignments.md)
- `get_week_scores`, `get_trainee_reviews`, `list_exited_trainees`: [Query: scores and reviews](query/scores-reviews.md)
- `list_assignable_ams` (role_code `dm`): [Query: DMs](query/dm.md)

The comment fields in scores and decisions need `dw.trainee_comment::read`. Helpers: `list_batches` (batch dates, `dw.batch::read`) and `list_people` / `get_person` (marketing `master.person.id` of a DM, `dw.person::read`).
