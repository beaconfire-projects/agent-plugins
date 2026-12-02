# Tool boundary

The connected `data-warehouse` server exposes these read-only tools. All of them write nothing.

| Area | Tools |
| --- | --- |
| People | `list_people`, `get_person`, `get_person_options` |
| Candidates | `search_candidates`, `get_candidate`, `list_candidate_notes`, `list_candidate_options` |
| Positions | `list_positions`, `get_position`, `list_vendors` |
| Companies | `list_companies`, `get_company` |
| Vendor AMs | `list_vendor_ams` |
| Submissions | `list_submissions`, `get_submission` |
| Offers | `list_offers`, `get_offer`, `offer_options` |
| Interviews | `list_interviews`, `get_interview`, `list_interview_options` |
| On-call | `list_on_call_schedule` |
| Recruiting history | `get_recruiting_history` (person_code → recruiting candidate, applications, interviews, offer letters; no contact data) |
| Interview questions | `search_interview_questions`, `get_question_frequency`, `get_interview_document` (skill `interview-question-search`) |
| Matching | `match_candidates` (skill `candidate-matching`) |

`hello` and `ping` only check the connection.

## Not here

These stay in the `marketing-system` plugin (tools prefixed `marketing_`): every create / update / cancel / delete / assign / send action, and
the reads that need data the warehouse does not hold: audit history (`*_history`), interview slots, assignable AMs and trainers (Authsome),
attachment and resume download links, consultant-form status, the interview overview and other statistics (metrics service), and the search
helpers of the create flows.

If a tool is missing, the user lacks its permission, or its schema differs from what the references describe, stop and
report the gap; never replace it with another tool, REST, SQL or a script.
