# Reject and follow up

Feedback is **Reject** or **Follow up**. Only for the Recruiter's own people, and only when the Recruiter asks. Nothing is written to ATS: the person keeps their ATS status there.

| Tool | Use |
| --- | --- |
| `list_pending_feedback(q?, assignedFrom?, assignedTo?, page?, pageSize?)` | People with a resume that still need feedback, newest first. |
| `list_lead_feedback(...)` | People **already** rejected or followed up, by reason, source and date: [Feedback already given](feedback-given.md). Read only. |
| `submit_lead_feedback(items)` | Feedback on 1 to 50 people in one call. Use it for people from the pending list and whenever there is more than one person. |
| `reject_lead` / `follow_up_lead` | One open Lead by `assignmentId`, with or without a resume. |

## What each action does

| | Lead of the platform (`kind: PLATFORM`, `assignmentId`) | Created straight in ATS (`kind: ATS`, `atsCandidateId`) |
| --- | --- | --- |
| Reject | Closed; never distributed again, to anyone. **Cannot be undone.** | Never distributed by the platform. A new feedback replaces it. |
| Follow up (1, 3, 6 or 12 months) | Closed now. After the months a person our upload created in ATS comes back to the same Recruiter; anyone else is distributed again, to another Recruiter. **Cannot be undone.** | A reminder: the person is on the pending list again on the date. A new feedback replaces it. |

## Give feedback on the people with a resume

1. `list_pending_feedback`. Without dates it covers the last 30 US Eastern days plus every follow-up whose date has come (`followUpDue`). Say `total`, and whether `atsAvailable` is false (people created in ATS may be missing) or `moreDueFollowUps` is true (more come after these are done).
2. Show a numbered table: number, name, direction or major, ATS status and resume result, assigned date. Leave out email, phone and ids. Keep the number-to-person mapping of what you showed; "1、3" means those rows.
3. Turn the Recruiter's words into one action and one reason code per person with `list_reason_options` (English and Chinese labels). Ask when it is unclear; never choose a reason yourself. `OTHER` needs a `note` in the Recruiter's own words. Follow-up months are 1, 3, 6 or 12: offer the nearest for anything else.
4. Show the whole batch before saving: person, action, reason label, months, note, and that feedback on platform Leads cannot be undone. Wait for one explicit yes for the list. If anything changes, show it again.
5. Call `submit_lead_feedback` once with one item per person: `assignmentId` **or** `atsCandidateId`, exactly as the list returned it. More than 50 people: several calls, each after its own confirmation.
6. Report `saved` and `failed`, and name every failed person with the server's message. Do not send the saved ones again.

People not mentioned stay pending: never give feedback on them. There is no "suitable" feedback; progress is recorded in ATS.

## One Lead

Take the `assignmentId` from `list_my_leads` or `get_lead`. If several people match a name, show them and ask which one. Then steps 3 and 4, and call `reject_lead` or `follow_up_lead` once. If the server says the Lead is not open or not found, say so; do not try another ID.
