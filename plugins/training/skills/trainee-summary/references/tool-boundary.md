# Verified tool boundary

Source paths below are code provenance in the `beaconfire-drill-system` and `data-warehouse-system` backends (`backend/app/`), not runtime calls or links.

## Writes: `drill-system` MCP (13)

Decorator tags `drill`, `trainee-summary`.

Source `modules/trainee_summary/mcp/trainee_tools.py` (9):
- `drill_add_trainee_tag`, `drill_remove_trainee_tag`
- `drill_list_trainee_tag_options` (read-only: the suggested tags, from drill's configuration)
- `drill_add_trainee_comment`, `drill_update_trainee_comment`, `drill_delete_trainee_comment`
- `drill_update_trainee_profile`
- `drill_bind_trainee_person`
- `drill_set_trainee_departure`

Source `modules/trainee_summary/mcp/avatar_tools.py` (4):
- `drill_create_avatar_upload`, `drill_complete_avatar_upload`, `drill_delete_avatar`, `drill_get_avatar_urls`

Every one of them needs a Trainer-level role, so a caller without it does not see them. The tools that change data write teaching tables in one transaction together with an audit row (`t_audit_log`); `drill_get_avatar_urls` only signs read links and `drill_list_trainee_tag_options` only reads configuration. **`drill_set_trainee_departure` is different**: it only forwards to recruiting's whitelisted offer-pipeline endpoint and writes neither teaching nor the audit table (recruiting keeps its own log). A trainee's batch membership is created by recruiting's signed-offer sync, not by any tool here.

## Reads: `data-warehouse` MCP (5)

Source: `modules/trainees/mcp/tools.py` in the warehouse backend; tags `teaching`, `trainee`. Written `dw:<name>` in the references.

- `dw:list_trainees`, `dw:get_trainee`, `dw:list_trainee_tags`: `dw.trainee::read`. See [Query: trainees](query/trainees.md).
- `dw:list_trainee_comments`: `dw.trainee_comment::read`.
- `dw:list_trainee_audit_log`: `dw.trainee_audit::read`. See [Query: comments and audit](query/comments-audit.md).

The avatar object key is returned only with `dw.trainee_avatar::read`. There is no per-user visibility rule for trainees and no phone number.
