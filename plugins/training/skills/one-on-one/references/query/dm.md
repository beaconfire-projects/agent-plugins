# Finding DMs and staff ids (read)

- DMs are the members of the role `dm`: `dw:list_assignable_ams(role_code="dm")` returns them with their `person_id`.
- DM ids are the marketing `master.person.id`, **not** the teaching `t_person.id`. `dw:list_people` / `dw:get_person` (permission `dw.person::read`) also find a person by name or email; show the matches and let the user choose when there is more than one. Never mix the two kinds of id.
- Where a DM is attached to a trainee, `dw:get_week_scores` and `dw:list_week_assignments` already return the DM's id and name.
