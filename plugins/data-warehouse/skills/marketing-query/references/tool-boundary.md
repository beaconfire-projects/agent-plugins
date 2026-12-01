# Tool boundary

The connected `data-warehouse` server exposes these read-only tools (permission string in brackets). All of them write nothing.

| Area | Tools | Permission |
| --- | --- | --- |
| People | `list_people`, `get_person`, `get_person_options` | `hr.person::read` |
| Candidates | `search_candidates`, `get_candidate`, `list_candidate_notes`, `list_candidate_options` | `marketing.candidate::read` |
| Positions | `list_positions`, `get_position`, `list_vendors` | `marketing.position::read` |
| Companies | `list_companies`, `get_company` | `marketing.company::read` |
| Vendor AMs | `list_vendor_ams` | `marketing.vendor_am::read` |
| Submissions | `list_submissions`, `get_submission` | `marketing.submission::read` |
| Offers | `list_offers`, `get_offer`, `offer_options` | `marketing.offer::read` |
| Interviews | `list_interviews`, `get_interview`, `list_interview_options` | `marketing.interview::read` |
| On-call | `list_on_call_schedule` | `marketing.on_call::read` |
| Recruiting history | `get_recruiting_history` (person_code → recruiting candidate, applications, interviews, offer letters; no contact data) | `recruiting.recruiting_history::read` |
| Interview questions | `search_interview_questions`, `get_question_frequency`, `get_interview_document` | `marketing.interview_questions::read` (skill `interview-question-search`) |
| Matching | `match_candidates` | `marketing.candidate_matching::read` (skill `candidate-matching`) |

`hello` and `ping` only check the connection.

## Not here

These stay in the `marketing-system` plugin (tools prefixed `marketing_`): every create / update / cancel / delete / assign / send action, and
the reads that need data the warehouse does not hold: audit history (`*_history`), interview slots, assignable AMs and trainers (Authsome),
attachment and resume download links, consultant-form status, the interview overview and other statistics (metrics service), and the search
helpers of the create flows.

If a tool is missing, its permission string is missing from the user's token, or its schema differs from what the references describe, stop and
report the gap; never replace it with another tool, REST, SQL or a script.
