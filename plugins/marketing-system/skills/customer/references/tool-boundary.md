# Verified tool boundary

The customer skill uses the 32 tools below, declared in `backend/app/modules/customer/mcp/__init__.py` with the tag `customer`. Each tool declares one permission code: read tools (including every `*_precheck`, `customer_message_route`, `customer_recommend`, `customer_geo_resolve`) `dw.customer::read`; `customer_prepare_create` `::create`; `customer_prepare_update`, notes, communications, reminders and `customer_task_cancel` `::edit`; `customer_prepare_merge` `::merge`; `customer_prepare_remove` / `customer_prepare_restore` `::delete`; `customer_assign_am`, `customer_unassign_am`, `customer_list_assignable_ams` `::assign_am`; `customer_confirm` and `customer_composite_prepare` are checked against the draft's action. A user without the code does not see the tool. If a tool is missing, the backend version or the user's permissions are the cause: report it and stop. Rows follow the data scope: an AM only their assigned customers, an am-manager also their subordinates', scope All everything. Do not switch to REST, SQL, scripts, or to the candidate and person tools of the marketing skill.

Tool descriptions are the contract for parameters; this page only fixes the boundary.

## Route and checks (read only)

- `customer_message_route`
- `customer_existence_check`
- `customer_geo_resolve`
- `customer_create_precheck`
- `customer_update_precheck`
- `customer_merge_precheck`
- `customer_reminder_precheck`

## Writes (nothing is saved before `customer_confirm`, except where noted)

- `customer_prepare_create`, `customer_prepare_update`, `customer_prepare_merge`, `customer_prepare_remove`, `customer_prepare_restore`, `customer_composite_prepare`: previews only
- `customer_confirm`: the only commit for the previews above
- `customer_task_cancel`: cancels an unfinished preview
- `customer_record_communication`, `customer_add_note`: save directly, without a preview
- `customer_reminder_create`: saves a reminder directly; the host notification is a separate step
- `customer_reminder_list(status?, everyone?, page, page_size)`: read-only list of the user's reminders, soonest first (`everyone` covers the reminders within the caller's data scope)
- `customer_reminder_cancel(reminder_id)`: cancels one reminder; it stays in the list as cancelled and the calendar event the host created is not removed

## Queries (read only)

- `customer_query`, `customer_get`, `customer_history`, `customer_list_by_employer`, `customer_recommend`, `customer_location_search`, `customer_field_evidence`, `customer_evidence_get`

## Assigned AMs

- `customer_list_assigned_ams`: any caller who can see the customer
- `customer_list_assignable_ams`, `customer_assign_am`, `customer_unassign_am`: need `dw.customer::assign_am`

## Marketing tools this skill may call for companies and positions

Only read tools of the `marketing` skill, and only to resolve a company or answer a company or position question: `dw:list_companies` and `dw:list_positions` (read-only lookups of the separate `data-warehouse` plugin; if it is not connected, say so), `marketing_get_company`, `marketing_check_company`. Creating or editing companies and roles stays in the `marketing` skill; the customer flow creates a missing company itself at save time, without a role.
