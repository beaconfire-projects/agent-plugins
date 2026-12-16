# Lead reports and conversations (read only)

Three tools for full lists and for pages. They work for both roles: a Recruiter sees only their own Leads (passing `recruiter` is refused); an admin sees every Recruiter's, or one Recruiter's with `recruiter` (id, email or a name matching one Recruiter, as in `list_leads`).

| The user wants | Tool |
| --- | --- |
| The people uploaded to ATS (上传 ATS 的名单 / 有联系方式的客资), with education, positions, phone, ATS id | `ats_leads_report` |
| LinkedIn Leads with their contact status, replies, last message, LinkedIn resumes (谁回复了 / 谁发了简历 / 联系了没有) | `linkedin_leads_report` |
| The chat of one Lead (聊天记录) | `get_lead_conversation(assignmentId)` |
| A page or a shareable list | [Lead pages](pages.md) |

## `ats_leads_report`

Direct Leads (with an email) whose person was uploaded to ATS. The Direct Leads we assigned that ATS does not hold yet (mostly no resume) are in `directNotInAts` (`count`, and `items` with name, email, Recruiter, `reason`): they are the third group of a real assignment, counted together with the ATS people (see the section "What \"assigned\" means" in the skill).

- Filters: `scope` (`open` default: held now; `all`), `recruiter` (admin), `direction`, `grade`, `uploadedFrom` / `uploadedTo`, `assignedFrom` / `assignedTo`, `phone` (`real` / `placeholder`), `graduation` (`within3`: 距离毕业3个月内, `from4to6`: 距离毕业3-6个月, `within6`: 0-6个月, `graduatedWithin12`: 已经毕业1年内, `graduated13to18`: 已经毕业1年-1年半, `graduated`, `unknown`), `maxAge`, `q`.
- `sort`: `uploaded` (default, newest first), `grade` (A first, then soonest graduation), `graduation`, `age`, `name`.
- Per row: contact; `phone` is the number sent to ATS; `placeholderPhone: true` means the person had no usable US phone and we sent a made-up number (造的号), `originalPhone` is the unusable one; grade, direction, age, `graduation` (`month`, `monthsToGraduation`: negative = graduated that many months ago, `monthAssumed`, `estimated`), `degree`, `major`, `relatedMajor`, `education[]`, `positions[]` (up to 8), nationality, location, work authorization, Recruiter, `ats` (`candidateId`, `uploadedAt`, `recruiterSync`), `unverified` facts, `hasResume`.

## `linkedin_leads_report`

LinkedIn Leads (no email; added to the Recruiter's LinkedIn Project).

- Filters: as above (no phone or upload dates) plus `project` (name contains), `contact` (`CONTACTED`, `NOT_CONTACTED`, `UNKNOWN`), `replied` (true / false), `hasResume`, `lastMessageFrom` / `lastMessageTo`. For an admin `scope=open` also includes Leads still waiting for the LinkedIn add.
- `sort`: `assigned` (default), `lastMessage`, `deadline`, `grade`, `graduation`, `name`.
- Per row: the profile fields, `linkedin` (`project`, `addedAt`, `deadlineAt`), `contact` (`status`, `lastProjectMessageAt`, `projectReadAt`), `conversation` (`messages`, `fromPerson`, `replied`, `firstReplyAt`, `lastMessageAt`, `lastMessage` with `from` person / recruiter and the first 200 characters), `linkedinResumes` (`count`, `newestAt`).
- What the numbers mean (say it when it matters):
  - Conversation numbers count only messages the LinkedIn extension synced, in conversations of the holder's LinkedIn Account, since the assignment. 0 messages means none synced, not necessarily none sent.
  - `contact.status` comes from the read of the Recruiter's own Project. `UNKNOWN` means that Project was not read in the last 24 hours; the admin can start a read with "Sync Project contact status" on the Distribution page.

## `get_lead_conversation`

One Lead's synced messages, newest first, paged: time, `from` (person / recruiter), sender name, text, attachment names, and `resume` when an attachment was stored as a resume (fetch it with `get_lead_resume`). Show the messages the user asked for; do not paste a long conversation unless asked, summarize instead.

## Answering

- Numbers: use `total` (and for admins, `byRecruiter` for each Recruiter's count under the current filters) with filters (for example `replied=true`, `contact=NOT_CONTACTED`, `graduation=graduatedWithin12`), never count by paging. `byRecruiter` is returned for admins only.
- Lists in chat: name, grade, direction and the facts asked about; contact details only for the people the user asked about.
- A full list of more than about 20 people belongs on a page, not in chat: offer [Lead pages](pages.md).
