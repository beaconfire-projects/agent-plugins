# Delete, restore, record, notes, composite, AMs

## Save a conversation with no field change

The message talks about an existing customer but adds nothing new (`NO_PERSISTENT_CHANGE` from an update or merge precheck): call `customer_record_communication(customer_id, source_text, locale)` with the complete original message. No preview, no confirmation, no operation log; the original text appears in the customer's history. Do not open a create or update flow for it.

## Save only a note or interest

Use when `customer_update_precheck` returned `DIRECT_NOTE` (only notes or interests changed): `customer_add_note(customer_id, source_text, notes?, interests?, locale)` saves immediately without a preview.

- `notes` are only text the user explicitly asked to record ("备注", "记下来", "add a note: ..."). `interests` are hobbies identified in the conversation; no "save this interest" wording is needed. Send only the extracted text, never the whole story; the original message goes in `source_text`.
- Do not put employment, meeting facts, age, education or addresses into notes.

## Delete and restore

- `customer_prepare_remove(customer_id, source_text, target_table="customers", target_record_id?)`. Default removes the whole customer; to remove one record pass `target_table` (`customer_address_links`, `customer_employments`, `customer_notes`, `customer_relations`, `customer_important_dates`) and its `target_record_id` from `customer_get`. It is a **soft delete** and writes nothing until `customer_confirm`.
- Show what will be removed, ask for an explicit command ("确认删除", "confirm delete"), then `customer_confirm`. A generic "yes" is not enough.
- `customer_prepare_restore(...)` takes the same arguments and brings a deleted customer or record back. Use it only when the user explicitly asks to restore. Find a deleted customer with `customer_get(include_deleted=true)` when you have its ID.
- Deleting a relation also removes the reverse relation on the other person.

## Cancel a preview

`customer_task_cancel(task_id)` cancels an unfinished preview the user no longer wants. Nothing was written, so nothing is undone. A preview that is simply not confirmed expires by itself.

## Several operations in one message

When the route returns `COMPOSITE`, extract the operations in order and call `customer_composite_prepare(operations, source_text, locale)`. Only two kinds are supported: `{type: "CREATE_CUSTOMER", draft: {...}}` and `{type: "CREATE_REMINDER", reminder: {...}}`. Any other operation (update, merge, remove, recommend) is reported as `UNSUPPORTED_COMPOSITE_OPERATION`: say so, never drop it silently, and run it separately through its own flow after the user reviews and confirms it.

- The whole composite is previewed once; each operation is checked first (`READY` or `BLOCKED` with issues). If any operation is blocked the result is `NEED_MORE_INPUT`: ask for what is missing, then prepare again.
- One `customer_confirm` saves it. Operations succeed or fail independently (not a transaction): the result is `COMMITTED`, `PARTIAL_COMMITTED` or `COMPOSITE_FAILED` with a status for each operation. Report each operation's outcome separately, and never say "all saved" on a partial result.
- After a successful reminder inside a composite, create its host notification ([Reminders](reminders.md)).

## Assigned AMs (needs `dw.customer::assign_am`)

An AM's access to a customer comes from the assignment. Assigning and unassigning need `dw.customer::assign_am`; without it the tools are not in the tool list: say so and stop.

- `customer_list_assigned_ams(customer_id)`: who is assigned (any caller who can see the customer).
- `customer_list_assignable_ams(refresh?)`: members that can be assigned, from Authsome. If it reports `AMS_UNAVAILABLE`, tell the user the member list cannot be read now and that nothing changed; do not guess an email.
- `customer_assign_am(customer_id, emails)` adds one to 50 AMs; `customer_unassign_am(customer_id, emails)` removes them. Use the email shown by the assignable list. Confirm the target customer and the emails with the user before removing; removing the last AM hides the customer from everyone whose data scope is not All. Assigning an email that is not an active member returns `AM_NOT_ASSIGNABLE`.
- Read back with `customer_list_assigned_ams`.
