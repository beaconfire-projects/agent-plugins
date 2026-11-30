---
name: marketing-query
description: Look up Marketing business data (read-only) through the Data Warehouse MCP - people, candidates and their notes, positions, vendors, companies, vendor AMs, submissions, interviews, offers and the on-call trainer schedule. Use for "find candidate X", "who is on call this week", "how many offers are on project for vendor Y", "show submission SUB-…". For any change (create, update, cancel, delete, assign, send) use the marketing-system plugin instead.
---

# Marketing query (Data Warehouse, read-only)

Use only the connected `data-warehouse` MCP tools listed in [tool boundary](references/tool-boundary.md). If a tool you need is missing, the
user lacks its permission string or the server is not connected: say so and stop. Never substitute REST, SQL, scripts or another server.

This skill **only reads**. The moment the user wants to create, change, cancel, delete, assign or send something, hand off to the
`marketing-system` plugin's `marketing` / `staffing` skills (their tools are prefixed `marketing_`); a code found here works there.

## Pick the workflow

| The user asks about | Read |
| --- | --- |
| a person, HR contact data, work authorization, current batch | [people.md](references/people.md) |
| a candidate: status, scores, submissions, interviews, offers, AM notes | [candidates.md](references/candidates.md) |
| a position, vendor, company or vendor AMs | [positions-companies.md](references/positions-companies.md) |
| submissions, offers | [submissions-offers.md](references/submissions-offers.md) |
| interviews (results, rounds, dates) | [interviews.md](references/interviews.md) |
| who is on call | [on-call.md](references/on-call.md) |
| shortlisting candidates for a JD | the `candidate-matching` skill |
| historical interview questions | the `interview-question-search` skill |

## Rules for every query

1. **Codes, not guesses.** Person `PER-nnnnnn`, Position `POS-…`, Company `COM-…`, Submission `SUB-…`, Interview `INT-…`, Offer `OFR-…`, Batch
   `BAT-nnnnnn`. Find a code with the matching list/search tool first; when several rows match, show them and let the user choose.
2. **Replicated data.** The Data Warehouse copies data from the Marketing System, so a change made a minute ago may not be visible yet. If the
   user says something was just changed and it is missing, say the copy may lag and offer the `marketing-system` tool for the live value.
3. **Whole-table access.** A permission string grants the whole table: there are no per-user vendor, pool or AM visibility rules here, so a
   result can include records the user could not open in the Marketing System. Share only what they asked for; keep contact data, notes and
   scores to the purpose of the question.
4. **Left out on purpose:** rates, SSN, addresses, resume and attachment links, audit history, and free text of submissions, interviews and
   offers. Do not look for them here; for history, rates or attachments use the `marketing-system` plugin.
5. **Derived values are authoritative.** Offer status (`Offered` / `On Project` / `Off Project` / `Canceled`) is computed from the dates in US
   Eastern time; do not recompute or argue with it from the raw dates.
6. **Counts and paging.** Lists return `total`; say when a result was cut by `page_size` / `limit` and offer the next page or a narrower filter.
   An empty result is a valid answer: name the filters used.
7. **Say what you did.** After answering, name the codes you relied on so the user can open them.

## Error handling

- `not_found: … not found`: the code does not exist in the warehouse (it may be new, see rule 2). Do not hunt for a way around it.
- A permission message means the user's token lacks that tool's `…::read` string; tell them which tool and stop.
- Any other tool error hides its details on purpose; the call wrote nothing, so one retry is safe. Report persistent failures.
