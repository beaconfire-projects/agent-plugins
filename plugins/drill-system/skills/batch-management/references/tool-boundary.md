# Tool inventory

Write (`drill-system`): `drill_create_batch`, `drill_update_batch`, `drill_create_batch_category`, `drill_update_batch_category`.

Read (`data-warehouse`): `list_batch_categories`, `list_batches`, `get_batch_options`.

The write tools forward to the training service; they do not write the teaching tables. Whether the caller may use them is decided by the server.
