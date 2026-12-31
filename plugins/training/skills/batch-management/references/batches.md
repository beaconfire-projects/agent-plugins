# Batches and categories

## Create a batch

1. `drill_list_batch_categories` (or `drill_get_batch_options`) to find the category; pass its `category_id` as `batch_category_id`. If the category does not exist, offer to create it first (below).
2. Optionally `drill_list_batches` for that category to warn about a batch with the same start date or one that overlaps the category's cool-down days.
3. Preview: category, start date, name (defaults to the start date), end date, Zoom link, type (`live` default, or `recorded`). Dates are `YYYY-MM-DD`.
4. After confirmation call `drill_create_batch`. Report the returned batch id.

## Change a batch

1. Find it with `drill_list_batches` (use the returned `batch_id`) and show the current values.
2. Preview only the fields that change. Changing the start date also recalculates dependent dates on the training side; say so.
3. `drill_update_batch` with only the changed fields. An empty string clears `end_date` or `zoom_link`.

## Create a category

Name must be unique (check `drill_list_batch_categories` first); `cool_down_days` is the minimum gap between two batches (default 30). Preview, then `drill_create_batch_category`; report the returned category id.

## Change or deactivate a category

`drill_update_batch_category` with only the changed fields. A category can be deactivated only when all of its batches are closed; if the server refuses, show the reason.
