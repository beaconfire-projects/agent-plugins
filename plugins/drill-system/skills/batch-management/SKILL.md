---
name: batch-management
description: Create and change training batches and batch categories through the drill-system MCP, reading the existing ones from the Data Warehouse. Use for "create a batch / new batch for category X starting on date", "change the start or end date, name, Zoom link or type of a batch", "create / rename / deactivate a batch category", "which batches or categories exist", "is there a Java batch starting in January". Trainers and admins only; every write follows read, preview and explicit confirmation. Not for trainee, attendance or weekly 1-on-1 work (use those skills).
---

# Batch and category management

Use only the connected `drill-system` (`drill_*`) and `data-warehouse` MCP tools ([tool inventory](references/tool-boundary.md)).

| Request | Reference |
| --- | --- |
| Create or change a batch, create or change a category | [references/batches.md](references/batches.md) |
| Look up batches or categories | `list_batch_categories`, `list_batches`, `get_batch_options` (read only) |

## Rules

- Read with the Data Warehouse (`data-warehouse`) tools; write only with the `drill_*` tools of the `drill-system` server. Do not use REST, SQL, scripts or another plugin, and never invent ids.
- The write tools do **not** look anything up in the data warehouse. Take every id and date they need (`batch_id`, `person_id`, `start_date`, `zoom_meeting_id`, your own `master.person.id`) from a Data Warehouse result you just read, and say where each came from.
- Before every write, show a preview in chat (what will change, for whom, which batch) and wait for an explicit yes. Reads need no confirmation.
- Report only what the server returned. If a write returns an error code, show it as is and do not retry; after a timeout, read the current state back first (Data Warehouse data can lag about a minute) and only then decide.
- `UNCHANGED` results are not errors; say that nothing changed.
- Answer in the language the user writes in; tool arguments stay in English as the tool describes.
- `batch_id` is the Mongo batch id and `category_id` is the Mongo category id (`batch_category_id` in write tools); `code` (BAT-nnnnnn) is only for display.
- A new batch or category appears in the Data Warehouse after the sync (about a minute or more); do not conclude it failed if the read-back is still empty. Use the id the write tool returned.
