# Finding DMs and staff ids (read)

- DMs are the members of the role `dm`: `drill_list_assignable_ams(role_code="dm")` returns them with their `person_id`.
- DM ids are the marketing `master.person.id`, **not** the teaching `t_person.id`. `drill_list_assignable_ams` with `role_code` `dm` lists the DMs (organization role in Authsome) with their person id; show the matches and let the user choose when there is more than one. Never mix the two kinds of id.
- Where a DM is attached to a trainee, `drill_get_week_scores` and `drill_list_week_assignments` already return the DM's id and name.
