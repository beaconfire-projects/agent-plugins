# AM and DM pairs, and finding staff ids (read)

- `dw:list_am_dm(am_person_id?)`: one row per AM and DM pair with names from `master.person`; `am_person_id` filters to one AM. Needs `dw.trainee_one_on_one::read`.
- AM, DM and the caller's own id are the marketing `master.person.id`, **not** the teaching `t_person.id`. Find them with `dw:list_people` / `dw:get_person` (permission `dw.person::read`) by name or email, show the matches and let the user choose when there is more than one. Never mix the two kinds of id.
- Where an AM is attached to a trainee, `dw:get_week_scores` already returns the AM's id and name.
