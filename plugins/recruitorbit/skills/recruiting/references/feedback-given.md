# Feedback already given

`list_lead_feedback` lists the Rejects and Follow ups already saved, newest first, with the reason, note, follow-up date, source and Recruiter. Read only. A Recruiter gets their own; an admin or recruiter manager gets everyone's, or one Recruiter's with `recruiter` (id, email or name). For people still waiting for feedback use `list_pending_feedback` ([Reject and follow up](actions.md)).

It covers platform Leads (`kind: PLATFORM`) and people created straight in ATS (`kind: ATS`). For an ATS person only the newest feedback of a Recruiter counts.

## Filters

| The user says | Argument |
| --- | --- |
| Rejected / 拒绝 / 不符合; followed up / 后续联系 / 稍后跟进 | `action`: `REJECT` or `FOLLOW_UP` |
| A reason (身份问题, 毕业时间不符, ...) | `reason`: a code from `list_reason_options`. Some codes, such as `OTHER`, exist for both actions: pass `action` too |
| Marked in LinkedIn (浏览器插件 / LinkedIn pipeline) | `source: EXTENSION` |
| Marked in Claude | `source: MCP` |
| People we distributed; people created straight in ATS | `kind`: `PLATFORM` or `ATS` |
| Direction, grade | `direction`, `grade` |
| Today, this week, a period | `feedbackFrom` / `feedbackTo`: US Eastern days **the feedback was given**, not when the Lead was assigned. Omitted: all time |
| One person | `q` |

`source` is where the feedback was given, not where the person came from: 简历 / resume people are not a filter here. Say so if the user asks for "resume rejects" and offer `source: MCP` or `kind`.

## Answer

- **Why were people rejected / 原因分布**: use `byReason.reject` and `byReason.followUp`. They count every match under the filters, not only the page, so one call with `pageSize: 1` is enough. Do not count the rows yourself.
- **Who**: a table with name, direction and grade, reason with its note, Recruiter, time, and the follow-up date for a Follow up. Say `total`, and that there are more pages when `hasMore`. Leave out email and phone unless asked. An ATS person with no `name` is not in RecruitOrbit: show the `atsCandidateId`.
- Use the English or Chinese reason label of the result, not the code.

## Limits to say when they matter

- Feedback given before 2026-12-14 has no `source` (`null`): it is in the list without `source`, and missing from `EXTENSION` and `MCP`. Compare the total with and without `source` before calling a share small.
- Archive or Change stage in LinkedIn itself is not feedback and is not here.
