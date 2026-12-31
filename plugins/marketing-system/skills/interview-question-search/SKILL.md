---
name: interview-question-search
description: Search historical interview questions, see which questions are asked most often, and read the stored question document of one interview, with the Data Warehouse tools on the `beaconfire` MCP gateway. Use for "what do they ask for Kafka / Java L2", "most common questions for this vendor", "what was asked in INT-0123". Read-only; it never changes an interview or its link.
---

# Interview question search

Use only the Data Warehouse tools of the connected `beaconfire` MCP gateway: `search_interview_questions`, `get_question_frequency` and `get_interview_document`
(all tagged `interview-questions`). If one is missing, the user lacks the permission or
the gateway is not connected: say so and stop. Do not use `marketing_*` tools, REST, SQL or scripts as a substitute.

Re-fetching a document and changing an interview's link are **writes**: they belong to the `marketing` skill
(`marketing_refresh_interview_questions`, the Interview workflow), not here.

## Where the data comes from

When an interview has an **Interview Questions Link** (a Google Doc), the Marketing System fetches it in the background, keeps its two
sections (`Question List` → `non_code`, `Code Question List` → `code`), splits them into questions and embeds each one. The Data Warehouse
holds a replicated copy, so a document fetched a moment ago may not be here yet.

## Tools and order

| Goal | Call |
| --- | --- |
| Find questions by wording, topic or filters | `search_interview_questions` |
| Most frequently asked questions | `get_question_frequency` |
| Full stored text and fetch status of one interview | `get_interview_document(interview_code)` |

1. **Search.** `q` is literal text. `query_text` ranks by meaning (for example "kafka consumer lag"); it sends only that text, with emails,
   URLs and phone numbers removed, to OpenAI. Combine with `question_type` (`code` / `non_code`), `tech` (text in the position's tech family
   or stack), `round_type`, `candidate_code`, `date_from` / `date_to`, and `vendor` / `client` / `position` company or position codes.
   Look up an unknown code first with `list_vendors`, `list_companies` or `list_positions` (see the `marketing` skill's [query references](../marketing/references/query/positions-companies.md)); never guess one.
2. **Read `mode` and `notes`.** `semantic` = ranked by similarity (only questions that already have an embedding take part). `keyword` =
   filter matches, newest interview first. If the embedding service was unavailable the tool falls back to keyword and explains it in
   `notes`; tell the user the ranking is not semantic in that case.
3. **Frequency.** A question counts once per interview. Questions merge only when identical after lowercasing and removing numbering,
   punctuation and extra spaces, so rewordings are separate rows; say so when presenting counts. `min_interviews` defaults to 2.
4. **One interview.** Use the `interview_code` (`INT-…`) from a hit. `status` is `success`, `pending` (not fetched yet), `failed` (reason in
   `last_error`) or `none` (never fetched). Show the two source sections when the user wants the original text.

## Business constraints

- Questions are historical material for preparation; never present one as a guaranteed future question, and never infer a candidate's
  performance from the questions asked.
- `failed` with a 403/404 message means the Marketing System cannot read that Google Doc. Re-fetching will not help; ask the owner to share
  the document with the service account or correct the link on the interview (Marketing System).
- Questions and links can be business-sensitive. Quote what is needed and do not copy question text into other tools.
- These Data Warehouse tools have no per-user visibility rules: a result can include interviews the user could not open in the Marketing System. Share
  only what the user asked for.

## Error handling

- `not_found: Interview not found`: the code does not exist. Do not look for a way around it.
- An empty result is a valid answer. Say which filters were applied and suggest loosening them; do not guess missing data.
