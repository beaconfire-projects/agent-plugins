# Verified tool boundary

Source paths below are code provenance in the `beaconfire-drill-system` and `data-warehouse-system` backends (`backend/app/`), not runtime calls or links. At runtime every tool below is called on the one `beaconfire` MCP gateway under exactly this name; which ones are listed depends on the signed-in user.

## Writes: Drill tools (4)

Source: `modules/attendance/mcp/batch_tools.py`; decorator tags `drill`, `batch`.

- `drill_create_batch`
- `drill_update_batch`
- `drill_create_batch_category`
- `drill_update_batch_category`

They forward to the training service's whitelisted batch-command endpoints (the signed-in user's login email is sent as the operator). They do **not** write the teaching tables or the audit table, and drill never touches the training Mongo. Whether the caller may use them is decided by the server; a tool the user cannot use is not in the tool list.

## Reads: drill query tools (3)

Source: `app/core/web/mcp_tools.py` in the drill backend; the data comes from `modules/batches/mcp/tools.py` in the warehouse backend. Written `drill_<name>` in the references.

- `drill_list_batch_categories`
- `drill_list_batches`
- `drill_get_batch_options`

The data is a copy of the marketing tables `master.batch_categories` and `master.batches`, filled from the training service, and lags about a minute. Details: [Query: batches](query/batches.md).
