# Tags, comments, profile, account link

1. Find the trainee with `drill_list_trainees` (filters: `batch_id`, `tag`, `keyword`) or `drill_get_trainee`; use the returned `trainee_candidate_id` / `candidate_id`.
2. Preview the change.
3. Tools:
   - `drill_add_trainee_tag` / `drill_remove_trainee_tag`: tag 1 to 50 characters, case-insensitive; an existing or missing tag returns `UNCHANGED`.
   - `drill_list_trainee_tag_options`: the suggested tags to offer when adding one (currently Already signed, Sus, Internal, Defer). It is only a suggestion: any valid tag can still be added. Tags already in use come from `drill_list_trainee_tags`.
   - `drill_add_trainee_comment` (1 to 15000 characters), `drill_update_trainee_comment`, `drill_delete_trainee_comment` (soft delete; only the author or an admin). Get `comment_id` from `drill_list_trainee_comments`.
   - `drill_update_trainee_profile`: relocation preference only; an empty string clears it. Do not retry blindly after a timeout; read the profile back first.
   - The current location is the address from the trainee's HR onboarding (`current_location` in the warehouse). It can only be changed there, with `drill_update_onboarding_profile` (the address is replaced as a whole: `address_line1`, `city`, `state` required); do not put a location into the relocation preference instead.
   - `drill_bind_trainee_person`: links a trainee to a teaching account `person_id`; only fills an empty link unless `force=true` (ask the user explicitly before forcing). One person cannot be linked to two trainees.
