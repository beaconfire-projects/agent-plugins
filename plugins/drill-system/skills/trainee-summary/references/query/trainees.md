# Trainees (read)

Tools: `dw:list_trainees`, `dw:get_trainee`, `dw:list_trainee_tags`. Permission `dw.trainee::read`; they only read.

- `dw:list_trainees`: the Summary rows of a batch, one trainee per row. Give `batch_id` or `batch_name` (exact, case-insensitive). Filters: `training_status` (any of `ACTIVE`, `QUIT`, `FILTERED`, `TRANSFERRED`; default `ACTIVE` and `QUIT`), `tag`, `keyword` (every word must match the name or email), `quit_week_no` (0 = before the batch started), and the offer pipeline filters `offer_status`, `orientation_status`, `exit_status` (`NONE` / `QUIT` / `FILTER`), `quit_phase` (`PRE_BATCH` / `POST_BATCH`), `contract_status`, and the date ranges `offer_sent_*`, `offer_deadline_*`, `offer_signed_*`, `contract_signed_*` (US Eastern). `limit` up to the server maximum (default 50) and `offset`. ACTIVE trainees come first, then QUIT by quit week.
- `dw:get_trainee(trainee_candidate_id | candidate_id)`: person-level data (name, email, gender, location, relocation preference, tags) and the status row of **every batch** the trainee has been in, including FILTERED and TRANSFERRED ones. A trainee can have several batch rows; read this before any exit-status change.
- `dw:list_trainee_tags(scope?)`: the tags in use (only scope `TRAINER` exists) with how many trainees have each; use it for dropdown choices.

Good to know:
- **Training status is computed when you read, never stored.** It comes from the recruiting offer pipeline record of that batch row. Do not recompute it; report what the warehouse returns. To change it use `drill_set_trainee_departure`, and read it back after the sync.
- Ids: `trainee_candidate_id` is `t_trainee_profile.id`; `candidate_id` is the recruiting candidate id; the teaching account is `person_id` (`t_person.id`). Pass one of the first two to the profile tools.
- There is **no phone number** in the warehouse and no per-user visibility rule for trainees. The avatar object key is returned only to callers with `dw.trainee_avatar::read`; without it the whole `avatar` field is missing (not null), which is not the same as "no avatar".
- A trainee appears only after recruiting has synced the signed offer into drill. A person who just signed may not be listed yet.
