# Tags, comments, profile, account link

1. Find the trainee with `dw:list_trainees` (filters: `batch_id`, `tag`, `keyword`) or `dw:get_trainee`; use the returned `trainee_candidate_id` / `candidate_id`.
2. Preview the change.
3. Tools:
   - `drill_add_trainee_tag` / `drill_remove_trainee_tag`: tag 1 to 50 characters, case-insensitive; an existing or missing tag returns `UNCHANGED`.
   - `drill_list_trainee_tag_options`: the suggested tags to offer when adding one (currently Already signed, Sus, Internal, Defer). It is only a suggestion: any valid tag can still be added. Tags already in use come from `dw:list_trainee_tags`.
   - `drill_add_trainee_comment` (1 to 4000 characters), `drill_update_trainee_comment`, `drill_delete_trainee_comment` (soft delete; only the author or an admin). Get `comment_id` from `dw:list_trainee_comments`.
   - `drill_update_trainee_profile`: current location and relocation preference; only passed fields change, an empty string clears. Do not retry blindly after a timeout; read the profile back first.
   - `drill_bind_trainee_person`: links a trainee to a teaching account `person_id`; only fills an empty link unless `force=true` (ask the user explicitly before forcing). One person cannot be linked to two trainees.
