# Verified tool boundary

The combined capability contract lists **67 tools** (companies 5, candidates 3, consultant form and resume 5, candidate attachments 5, positions/vendors 5, Vendor AMs 3, On-Call Schedule 3, Trainer Calendar 3, submissions 10, offers 10, people 7, interviews 7, interview questions 1). The 52 entries that existed before the candidate change were individually rechecked against their actual decorators in the local backend checkout for this documentation change. This is source-contract verification, not a claim that the connected deployment has these tools. The four candidate tools were checked against the deployed backend (image 0.1.0-169): their tags include `marketing`; local declarations alone do not establish deployed availability. Allow only tools whose actual decorator tags include `marketing`. The connected deployment must expose the matching schema; stop on missing tools, unverified tags or incompatible schemas. This list does not authorize future tools solely because their names look similar.

Source paths below are code provenance under `backend/app/`, not runtime calls or relative file links.

## Companies (5)

Source: `modules/marketing/mcp/tools.py`. Each listed decorator has tags `marketing`, `companies`.

- `marketing_check_company`
- `marketing_company_capabilities`
- `marketing_create_company`
- `marketing_get_company`
- `marketing_update_company`

## Candidates (3)

Source: `modules/marketing/mcp/candidates.py` (moved from Staffing on 2026-11-22). Actual decorator tags: `staffing`, `marketing`, `candidates` (the `staffing` tag is kept for compatibility, like the shared interview tools). Every candidate tool carries an `auth=` rule on the token permissions (`candidate::view`, `create`, `edit`, `note`, `delete`, `assign_am`), so a tool is only listed for a user who holds the matching permission; the four below need `view` (search, detail) or `create` (add, search addable people).

- `marketing_add_candidate`
- `marketing_search_addable_people`
- `marketing_get_candidate_detail`

`marketing_add_candidate(candidate={...})` takes new-intake fields, or only `person_code` for existing-Person Bench conversion. The other three find and read back candidates; see [Create candidate](create-candidate.md). The candidate update, responsible-AM assignment, note and history tools carry the same tags but have no workflow in this skill, so they are not authorized here.

## Consultant form and resume (5)

Source: `modules/marketing/mcp/candidate_form.py`. Since 2026-11-22 these five are gated by token permissions too: `marketing_get_consultant_form_status` and `marketing_get_candidate_resume_status` need `candidate::view`, the other three need `candidate::edit` (they are no longer governed by role names). Actual decorator tags: `marketing`, `candidates`, `staffing` (the `staffing` tag is kept for compatibility, like the other candidate tools). Workflow: [Consultant form and resume](consultant-form-resume.md).

- `marketing_send_consultant_form_email`
- `marketing_get_consultant_form_status`
- `marketing_create_candidate_resume_upload`
- `marketing_complete_candidate_resume_upload`
- `marketing_get_candidate_resume_status`

These five were checked against their decorators in the local backend checkout; verify the tags on the connected deployment before use.

## Candidate attachments (5)

Source: `modules/marketing/mcp/attachments.py` (added 2026-11-23). Gated by token permissions: `marketing_list_candidate_attachments` and `marketing_get_candidate_attachment_download_url` need `candidate::view`; the other three need `candidate::edit`. Actual decorator tags: `marketing`, `candidates`, `staffing` (the `staffing` tag is kept for compatibility, like the other candidate tools). Workflow: [Candidate attachments](candidate-attachments.md).

- `marketing_create_candidate_attachment_upload`
- `marketing_complete_candidate_attachment_upload`
- `marketing_list_candidate_attachments`
- `marketing_get_candidate_attachment_download_url`
- `marketing_delete_candidate_attachment`

These five were checked against their decorators in the local backend checkout; verify the tags on the connected deployment before use.

## Interview questions (1)

Source: `modules/marketing/mcp/interview_questions.py`. Each listed decorator has tags `marketing`, `interview-questions`. Workflow: [Interview questions](interview-questions.md).

- `marketing_refresh_interview_questions`

## Submissions (10)

Source: `modules/marketing/mcp/submissions.py`. Each listed decorator has tags `marketing`, `submissions`.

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

Source: `modules/marketing/mcp/offers.py`. Each listed decorator has tags `marketing`, `offers`.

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

Source: `modules/staffing/mcp/tools.py`. Tags: `marketing`, `people`.

- `marketing_create_person`
- `marketing_delete_person`
- `marketing_get_person_options`
- `marketing_get_person_history`
- `marketing_get_person`
- `marketing_import_people`
- `marketing_update_person`

`marketing_get_person_history` reads Staffing-module audit records only; it cannot verify the Marketing-module candidate create/conversion or creator-assignment audit. See [Create candidate](create-candidate.md) for the resulting unknown-outcome limits.

## Interviews (7)

Source: `modules/staffing/mcp/tools.py`. Tags contain `marketing`, `interviews`; existing shared list/get/create/update/delete also retain `staffing` for compatibility.

- `marketing_search_interview_submissions`
- `marketing_get_interview_submission`
- `marketing_get_interview`
- `marketing_get_interview_history`
- `marketing_create_interview`
- `marketing_delete_interview`
- `marketing_update_interview`

Use the submission selector/context for per-position choices. No staffing option tool (`marketing_list_candidate_options`, `marketing_list_interview_options`, `marketing_list_slot_options`) fallback is needed. A shared tool's tags do not import staffing's workflow/automatic ONB rules into marketing.

## Positions and Vendor selection (5)

Source: `modules/marketing/mcp/position_tools.py`; each listed decorator checked. Position tags: `marketing`, `positions`; Vendor list tags: `marketing`, `vendors`.

- `marketing_list_position_clients`
- `marketing_get_position`
- `marketing_create_position`
- `marketing_update_position`
- `marketing_parse_position_jd`

These names previously belonged to Staffing; require the deployed Marketing tags before using them. Vendor queries now have independent Marketing service/repository ownership.

## Vendor AMs (3)

Source: `modules/marketing/mcp/vendor_ams.py`; each listed decorator checked: tags `marketing`, `vendors`, and the tool-level auth `VENDOR_AM_ACCESS` (role codes `admin` or `am-manager`), so other users do not see them. See [Vendor AMs](vendor-am.md).

- `marketing_list_vendor_ams`
- `marketing_assign_vendor_ams`
- `marketing_unassign_vendor_ams`

## On-Call Schedule (3)

Source: `modules/marketing/mcp/on_call.py` (added 2026-11-24); each listed decorator checked: tags `marketing`, `on-call`. `marketing_list_on_call_schedule` has no role rule (any signed-in user); the other two carry the tool-level auth `ON_CALL_MANAGE` (role codes `admin` or `trainer`), so other users do not see them. See [On-Call Schedule](on-call.md).

- `marketing_list_on_call_schedule`
- `marketing_set_on_call_week`
- `marketing_clear_on_call_week`

## Trainer Calendar (3)

Source: `modules/marketing/mcp/trainer_calendar.py` (added 2026-12-02); each listed decorator checked: tags `marketing`, `trainer-calendar`, read-only, tool-level auth `TRAINER_CALENDAR_ACCESS` (role codes `admin`, `trainer` or `am-manager`), so other users do not see them. Event titles, descriptions, locations, attendees and meeting links are returned to those roles. See [Trainer Calendar](trainer-calendar.md).

- `marketing_list_trainer_calendar_members`
- `marketing_list_trainer_calendar`
- `marketing_find_available_trainers`

## Explicit exclusions

Staffing options, candidate update / responsible-AM / note / history tools (not part of any workflow in this skill), Slot, legacy ONB/offboarding, old submission, generic history, ingest, other delete and staffing-only position-management tools do not qualify merely because their names begin `marketing_`. Insights/statistics are outside this boundary. Do not load staffing or call REST/SQL/scripts to bypass a missing marketing capability. Person and Interview tools listed above qualify because their decorators explicitly include `marketing`, despite their source module name.

Only single Person/Interview deletion is included. There is no bulk delete, candidate deletion, offer deletion or batch-create tool in this inventory. Dependency orchestration uses multiple existing calls, not a new nested/batch-create tool; see [Create orchestration](create-orchestration.md). The legacy staffing onboarding / offboarding tools were removed; formal OFR offers use the tools above. See [Interview](interview.md), [Person](person.md), and [Offer](offer.md) for each workflow's explicit confirmation and field requirements.

## Data Warehouse read tools (`dw:<name>`)

Lookups are no longer served by this server's `marketing_` query tools. Read them from the `data-warehouse` MCP server (read-only; this skill
writes each as `dw:<name>`, the old name without the `marketing_` prefix). Each tool needs its own permission; a tool the user lacks is rejected.

| Area | Tools |
| --- | --- |
| People | `dw:list_people`, `dw:get_person`, `dw:get_person_options` |
| Candidates | `dw:search_candidates`, `dw:get_candidate`, `dw:list_candidate_notes`, `dw:list_candidate_options` |
| Positions | `dw:list_positions`, `dw:get_position`, `dw:list_vendors` |
| Companies | `dw:list_companies`, `dw:get_company` |
| Vendor AMs | `dw:list_vendor_ams` |
| Submissions | `dw:list_submissions`, `dw:get_submission` |
| Offers | `dw:list_offers`, `dw:get_offer`, `dw:offer_options` |
| Interviews | `dw:list_interviews`, `dw:get_interview`, `dw:list_interview_options` |
| On-call | `dw:list_on_call_schedule` |
| Recruiting history | `dw:get_recruiting_history` (person_code → recruiting candidate, applications, interviews, offer letters) |
| Interview questions | `dw:search_interview_questions`, `dw:get_question_frequency`, `dw:get_interview_document` (skill `interview-question-search`) |
| Matching | `dw:match_candidates` (skill `candidate-matching`) |

`hello` and `ping` only check the connection.

**Use a `dw:` tool for** finding a code, listing, searching and plain reads. **Stay on the `marketing_` tool for** the `version` of a record you are
about to change, the read-back after a write (the copy lags by about a minute), and what the warehouse does not hold: trainer calendars (the three Trainer Calendar tools above are the only way to read them), audit history (`*_history`),
interview slots, assignable AMs and trainers (Authsome), attachment and resume download links, consultant-form status, the interview overview and
other statistics (metrics service), and the search helpers of the create flows. `dw:search_candidates` has no `current_status` or `lead` filter:
read a candidate's progress with `marketing_get_candidate_detail` and a `position_code`.

If a `dw:` tool is missing, the user lacks its permission, or its schema differs from what the references describe, stop and report the gap;
never replace it with REST, SQL or a script.
