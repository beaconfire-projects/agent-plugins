# AM and DM pairs

`dw:list_am_dm(am_person_id?)` shows the pairs with names. `drill_add_am_dm(am_person_id, dm_person_id)` declares that a DM works under an AM (ids are `master.person.id`; they cannot be the same person; an existing pair returns `created=false`). `drill_remove_am_dm` deletes the pair (history stays in the audit log; a missing pair changes nothing). Always preview names and ids before writing.
