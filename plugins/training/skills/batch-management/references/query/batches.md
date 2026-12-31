# Batches and categories (read)

Tools: `drill_list_batch_categories`, `drill_list_batches`, `drill_get_batch_options`. They need access to any Training page and only read; a Trainer only gets the batches they train.

- `drill_list_batch_categories(include_inactive?, limit?, offset?)`: the course or track a batch belongs to, with the number of batches in each. The returned `category_id` is the **Mongo category id**: it is what `drill_create_batch` takes as `batch_category_id` and what `drill_update_batch_category` takes.
- `drill_list_batches(category_id?, keyword?, start_from?, start_to?, include_inactive?, limit?, offset?)`: newest start date first, with category, start date, end date and Zoom meeting. `keyword` is part of the batch name or of the `BAT-` code; dates are `YYYY-MM-DD`. The returned `batch_id` is the **Mongo batch id** used by `drill_update_batch` and by every trainee, attendance and one-on-one query.
- `drill_get_batch_options`: every category with all of its batches in one call, no paging; categories without batches are included, so a new batch can be created in them. Use it to fill a two-level dropdown.

Good to know:
- `end_date`, `zoom_meeting_id` and `zoom_link` come from the training service and are **empty until someone sets them** with `drill_update_batch`. Empty is a valid answer: do not invent a Zoom meeting id. Without `zoom_meeting_id` automatic check-in cannot run (see the attendance skill).
- Template batches are not copied to the warehouse, and only rows that have a Mongo id are returned.
- Take `batch_id`, `category_id`, the start date and the Zoom meeting from the row you just read and say where each came from. The write tools do not look anything up.
