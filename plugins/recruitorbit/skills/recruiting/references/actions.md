# Reject and follow up

Both act on one of the Recruiter's **open** Leads and close it. Only when the Recruiter asks.

| Tool | Effect |
| --- | --- |
| `reject_lead(assignmentId, reason, note?)` | The person is never distributed again, to anyone. |
| `follow_up_lead(assignmentId, reason, months, note?)` | The Lead is closed now and the person returns to the pool; after `months` (1, 3, 6 or 12) they can be distributed again, possibly to another Recruiter. |

## Steps

1. Resolve exactly one Lead: take the `assignmentId` from `list_my_leads` or `get_lead`. If the Recruiter named a person, match the name in their list; several matches: show them (name, direction, assigned date) and ask which one.
2. `list_reason_options` for the codes (each has English and Chinese labels). Map the Recruiter's words to one code; if none fits or it is unclear, show the options and ask. `OTHER` requires a `note` (the Recruiter's own words, up to 1000 characters).
3. For a follow-up, the months must be 1, 3, 6 or 12. If the Recruiter said something else ("two months"), offer the nearest allowed values and ask.
4. Show what will happen: the person, the action (reject = never again; follow up = back to the pool after N months), the reason label and the note. Wait for an explicit yes.
5. Call the tool once. Report the result the server returned. If it says the Lead is not open or not found, say so; do not try another ID.

Several Leads in one request: list them with the action and reason for each, get one confirmation for the whole list, then call the tool once per Lead and report each result.
