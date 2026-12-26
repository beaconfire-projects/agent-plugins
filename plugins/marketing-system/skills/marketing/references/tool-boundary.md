# Verified tool boundary

The combined capability contract lists **70 tools** (companies 5, candidates 3, consultant form and resume 5, candidate attachments 5, trainer resume links 3, positions/vendors 5, Vendor AMs 3, On-Call Schedule 3, Trainer Calendar 3, submissions 10, offers 10, people 7, interviews 7, interview questions 1). The 52 entries that existed before the candidate change were individually rechecked against their actual decorators in the local backend checkout for this documentation change. This is source-contract verification, not a claim that the connected deployment has these tools. The four candidate tools were checked against the deployed backend (image 0.1.0-169): their tags include `marketing`; local declarations alone do not establish deployed availability. Allow only tools whose actual decorator tags include `marketing`. The connected deployment must expose the matching schema; stop on missing tools, unverified tags or incompatible schemas. This list does not authorize future tools solely because their names look similar.

Source paths below are code provenance under `backend/app/`, not runtime calls or relative file links.

**Permission codes.** Every tool declares an Authsome permission code (`@mcp.tool(auth=...)`): `dw.<resource>::<action>` for most tools, and `marketing.candidate::<action>` for finding, reading, editing and adding candidates and assigning their DMs once the new candidate rules are switched on: a user without the code does not see the tool in the tool list and a call is rejected. Codes per group are given below; roles are configured in Authsome and are not part of this contract. If a needed tool is missing, say which code is missing and stop. Rows are further limited by the data scope (an AM: their own Vendors; an am-manager: own and subordinates' Vendors; scope All: every Vendor), see [Scope filters](scope-filters.md).

## Companies (5)

Source: `modules/marketing/mcp/tools.py`. Each listed decorator has tags `marketing`, `companies`. Codes: `dw.company::read` (check, capabilities, get), `::create`, `::edit`.

- `marketing_check_company`
- `marketing_company_capabilities`
- `marketing_create_company`
- `marketing_get_company`
- `marketing_update_company`

## Candidates (7)

Source: `modules/marketing/mcp/candidates.py` (moved from Staffing on 2026-11-22). Actual decorator tags: `staffing`, `marketing`, `candidates` (the `staffing` tag is kept for compatibility, like the shared interview tools). Every candidate tool carries an `auth=` rule on its permission code, so a tool is only listed for a user who holds it. Search, detail, options, history, creating, editing and assigning DMs have their own permissions (`marketing.candidate::*`), separate from the `dw.candidate::*` codes that still gate notes, resumes, attachments, forms and links. Do not name a missing code to the user: a tool that is not listed means the user does not have that permission.

- `marketing_search_candidates`
- `marketing_get_candidate_detail`
- `marketing_list_candidate_options`
- `marketing_get_history` (`kind="candidate"`)
- `marketing_add_candidate`
- `marketing_search_addable_people`
- `marketing_add_candidate_from_bench`

`marketing_add_candidate(candidate={...})` creates a new person; `marketing_add_candidate_from_bench(person_code)` adds someone from the Bench list. See [Create candidate](create-candidate.md). The candidate update, DM assignment and note tools carry the same tags but have no workflow in this skill, so they are not authorized here.

## Consultant form and resume (5)

Source: `modules/marketing/mcp/candidate_form.py`. Since 2026-11-22 these five are gated by token permissions too: the two status tools need `dw.candidate::read`, the other three need `dw.candidate::edit`. Actual decorator tags: `marketing`, `candidates`, `staffing` (the `staffing` tag is kept for compatibility, like the other candidate tools). Workflow: [Consultant form and resume](consultant-form-resume.md).

- `marketing_send_consultant_form_email`
- `marketing_get_consultant_form_status`
- `marketing_create_candidate_resume_upload` (optional `kind` = `base` (default) / `submission`; for `submission` `vendor_name` is required, `client_name` and `tech_stack` optional, each max 40 characters; `position_code` is rejected)
- `marketing_complete_candidate_resume_upload`
- `marketing_get_candidate_resume_status` (optional `kind` filter; rows carry `kind`, `vendor_name`, `client_name`, `tech_stack`)

The tool count is unchanged: the resume kinds are new optional parameters of existing tools, and `marketing_create_submission` now needs a `submission_resume_id`: one of the candidate's uploaded Submission Resumes, picked by the creator (`submission_resume_invalid` otherwise); the frozen copy is only visible as `submitted_resume` in `marketing_get_workspace_submission`.
These five were checked against their decorators in the local backend checkout; verify the tags on the connected deployment before use.

## Candidate attachments (5)

Source: `modules/marketing/mcp/attachments.py` (added 2026-11-23). All five need `dw.candidate::attachment` (the same code as the web; reading no longer needs only the candidate read code). Actual decorator tags: `marketing`, `candidates`, `staffing` (the `staffing` tag is kept for compatibility, like the other candidate tools). Workflow: [Candidate attachments](candidate-attachments.md).

- `marketing_create_candidate_attachment_upload`
- `marketing_complete_candidate_attachment_upload`
- `marketing_list_candidate_attachments`
- `marketing_get_candidate_attachment_download_url`
- `marketing_delete_candidate_attachment`

These five were checked against their decorators in the local backend checkout; verify the tags on the connected deployment before use.

## Trainer resume links (3)

Source: `modules/marketing/mcp/candidates.py` (added 2026-12-15). Actual decorator tags: `marketing`, `candidates`, `staffing` (the `staffing` tag is kept for compatibility, like the other candidate tools). Codes: `dw.candidate::read` (list), `dw.candidate::edit` (add, remove). Workflow: [Candidate trainer resume links](candidate-trainer-resume-links.md).

- `marketing_list_trainer_resume_links`
- `marketing_add_trainer_resume_link`
- `marketing_remove_trainer_resume_link`

These three were checked against their decorators in the local backend checkout; verify the tags on the connected deployment before use.

## Interview questions (1)

Source: `modules/marketing/mcp/interview_questions.py`. Each listed decorator has tags `marketing`, `interview-questions`. Code: `dw.interview_questions::edit` (refresh). Workflow: [Interview questions](interview-questions.md).

- `marketing_refresh_interview_questions`

## Submissions (10)

Source: `modules/marketing/mcp/submissions.py`. Each listed decorator has tags `marketing`, `submissions`. Codes: `dw.submission::read` / `::create` / `::edit` (reject and reopen are `edit`).

- `marketing_check_submission`
- `marketing_create_submission`
- `marketing_get_workspace_submission`
- `marketing_reject_submission`
- `marketing_reopen_submission`
- `marketing_search_submission_candidates`
- `marketing_search_submission_employers`
- `marketing_list_scope_options`
- `marketing_search_submission_positions`
- `marketing_submission_options`
- `marketing_update_workspace_submission`

## Offers (10)

Source: `modules/marketing/mcp/offers.py`. Each listed decorator has tags `marketing`, `offers`. Codes: `dw.offer::read` / `::create` / `::edit` (cancel and undo are `edit`); which offer fields may be changed is decided by field permissions (`denied_fields` error).

- `marketing_create_offer`
- `marketing_get_offer`
- `marketing_get_offer_history`
- `marketing_offer_options`
- `marketing_preview_offer_submission`
- `marketing_search_offer_po_vendors`
- `marketing_search_offer_submissions`
- `marketing_undo_cancel_offer`
- `marketing_update_offer`
- `marketing_cancel_offer`

## People (7)

Source: `modules/staffing/mcp/tools.py`. Tags: `marketing`, `people`. Codes: `dw.person::read` / `::create` / `::edit` / `::delete` / `::import`.

- `marketing_create_person`
- `marketing_delete_person`
- `marketing_get_person_options`
- `marketing_get_person_history`
- `marketing_get_person`
- `marketing_import_people`
- `marketing_update_person`

`marketing_get_person_history` reads Staffing-module audit records only; it cannot verify the Marketing-module candidate create/conversion or creator-assignment audit. See [Create candidate](create-candidate.md) for the resulting unknown-outcome limits.

## Interviews (7)

Source: `modules/staffing/mcp/tools.py`. Tags contain `marketing`, `interviews`; existing shared list/get/create/update/delete also retain `staffing` for compatibility. Codes: `dw.interview::read` / `::create` / `::edit` / `::delete`.

- `marketing_search_interview_submissions`
- `marketing_get_interview_submission`
- `marketing_get_interview`
- `marketing_get_interview_history`
- `marketing_create_interview`
- `marketing_delete_interview`
- `marketing_update_interview`

Use the submission selector/context for per-position choices. No staffing option tool (`marketing_list_candidate_options`, `marketing_list_interview_options`, `marketing_list_slot_options`) fallback is needed. A shared tool's tags do not import staffing's workflow/automatic ONB rules into marketing.

## Positions and Vendor selection (5)

Source: `modules/marketing/mcp/position_tools.py`; each listed decorator checked. Position tags: `marketing`, `positions`; Vendor list tags: `marketing`, `vendors`. Codes: `dw.position::read` (incl. JD parse and scope options) / `::create` / `::edit`.

- `marketing_list_position_clients`
- `marketing_get_position`
- `marketing_create_position`
- `marketing_update_position`
- `marketing_parse_position_jd`

These names previously belonged to Staffing; require the deployed Marketing tags before using them. Vendor queries now have independent Marketing service/repository ownership.

## Vendor AMs (3)

Source: `modules/marketing/mcp/vendor_ams.py`; each listed decorator checked: tags `marketing`, `vendors`, and the permission codes `dw.vendor_am::read` (list) / `dw.vendor_am::edit` (assign, unassign), so users without them do not see them. See [Vendor AMs](vendor-am.md).

- `marketing_list_vendor_ams`
- `marketing_assign_vendor_ams`
- `marketing_unassign_vendor_ams`

## On-Call Schedule (3)

Source: `modules/marketing/mcp/on_call.py` (added 2026-11-24); each listed decorator checked: tags `marketing`, `on-call`. `marketing_list_on_call_schedule` needs `dw.on_call::read`; the other two need `dw.on_call::edit`, so users without it do not see them. See [On-Call Schedule](on-call.md).

- `marketing_list_on_call_schedule`
- `marketing_set_on_call_week`
- `marketing_clear_on_call_week`

## Trainer Calendar (3)

Source: `modules/marketing/mcp/trainer_calendar.py` (added 2026-12-02); each listed decorator checked: tags `marketing`, `trainer-calendar`, read-only, permission code `dw.trainer_calendar::read`, so users without it do not see them. Event details (titles, descriptions, locations, attendees, meeting links) also need `dw.trainer_calendar::read_detail`. See [Trainer Calendar](trainer-calendar.md).

- `marketing_list_trainer_calendar_members`
- `marketing_list_trainer_calendar`
- `marketing_find_available_trainers`

## Explicit exclusions

Staffing options, candidate update / DM assignment / note tools (not part of any workflow in this skill), Slot, legacy ONB/offboarding, old submission, generic history, ingest, other delete and staffing-only position-management tools do not qualify merely because their names begin `marketing_`. Insights/statistics are outside this boundary. Do not load staffing or call REST/SQL/scripts to bypass a missing marketing capability. Person and Interview tools listed above qualify because their decorators explicitly include `marketing`, despite their source module name.

Only single Person/Interview deletion is included. There is no bulk delete, candidate deletion, offer deletion or batch-create tool in this inventory. Dependency orchestration uses multiple existing calls, not a new nested/batch-create tool; see [Create orchestration](create-orchestration.md). The legacy staffing onboarding / offboarding tools were removed; formal OFR offers use the tools above. See [Interview](interview.md), [Person](person.md), and [Offer](offer.md) for each workflow's explicit confirmation and field requirements.

## Submission, interview and offer reads

These records are read only through this server; the warehouse no longer serves them. Each tool needs `marketing.<resource>::read` once the new record
rules are switched on (`dw.<resource>::read` before) and returns only the records the user may see.

| Area | Tools |
| --- | --- |
| Submissions | `marketing_list_submissions`, `marketing_get_workspace_submission`, `marketing_submission_options` |
| Interviews | `marketing_list_interviews`, `marketing_get_interview`, `marketing_list_interview_options`, `marketing_get_interview_overview` |
| Offers | `marketing_list_offers`, `marketing_get_offer`, `marketing_offer_options` |

## Data Warehouse read tools (`dw:<name>`)

Other lookups are no longer served by this server's `marketing_` query tools. Read them from the `data-warehouse` MCP server (read-only; this skill
writes each as `dw:<name>`, the old name without the `marketing_` prefix). Each tool needs its `dw.<resource>::read` code (DW slot tools: `dw.slot::read`) and applies the same data scope and field permissions as the Marketing System; a tool the user lacks is not listed.

| Area | Tools |
| --- | --- |
| People | `dw:list_people`, `dw:get_person`, `dw:get_person_options` |
| Candidates | `dw:list_candidate_notes` only; search, detail and options are `marketing_` tools (see Candidates above) |
| Positions | `dw:list_positions`, `dw:get_position`, `dw:list_vendors` |
| Companies | `dw:list_companies`, `dw:get_company` |
| Vendor AMs | `dw:list_vendor_ams` |
| On-call | `dw:list_on_call_schedule` |
| Recruiting history | `dw:get_recruiting_history` (person_code → recruiting candidate, applications, interviews, offer letters) |
| Interview questions | `dw:search_interview_questions`, `dw:get_question_frequency`, `dw:get_interview_document` (skill `interview-question-search`) |
| Matching | `dw:match_candidates` (skill `candidate-matching`) |

`hello` and `ping` only check the connection.

**Use a `dw:` tool for** finding a code, listing, searching and plain reads. **Stay on the `marketing_` tool for** the `version` of a record you are
about to change, the read-back after a write (the copy lags by about a minute), and what the warehouse does not hold: trainer calendars (the three Trainer Calendar tools above are the only way to read them), audit history (`*_history`),
interview slots, assignable AMs and trainers (Authsome), attachment and resume download links, consultant-form status, the interview overview and
other statistics (metrics service), and the search helpers of the create flows.

If a `dw:` tool is missing, the user lacks its permission, or its schema differs from what the references describe, stop and report the gap;
never replace it with REST, SQL or a script.
