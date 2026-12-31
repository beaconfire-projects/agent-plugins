# Avatar

Upload is two steps, both need the trainee's `trainee_candidate_id` (`drill_get_trainee` / grid rows):

1. `drill_create_avatar_upload` (`content_type` image/jpeg or image/png, `size_bytes` at most 1048576). It returns a presigned PUT url (valid 10 minutes), the object `key` and the headers the upload must send.
2. The user (or the page) uploads the file to the url with exactly those headers, then call `drill_complete_avatar_upload` with the `key`.

`drill_delete_avatar` removes it (`UNCHANGED` if none). `drill_get_avatar_urls` returns 30-minute read links for up to 100 `trainee_candidate_id` values. Never write the presigned url into notes or logs.
