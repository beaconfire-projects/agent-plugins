# Interviews

Tools: `list_interviews`, `get_interview`, `list_interview_options`.

- `list_interviews`: filters `candidate_code`, `result` (the stored value, case-insensitive; **`Cleared` also matches the old name `Passed`**),
  `round` (L1, L2, C1, …, Practice), `date_from` / `date_to` (the date as written on the interview, in its own time zone; for today's
  interviews give today's date in US Eastern time as both), `vendor_recruiter` (**one whole name**, case-insensitive, matched against the
  comma-separated list on the interview), `vendor` / `client` / `position` and `limit` (up to 500). Newest first; `total` is the count before the
  limit.
- `get_interview(code)`: submission, candidate, position, round and type, date, start / end time and time zone, duration, result, score and
  denominator, place, interviewer and vendor recruiter names, and the questions link. No notes, meeting link or logs.
- `list_interview_options`: the configured rounds and the results present in the data; use them for the filters.

To see what was asked in an interview, use `interview-question-search` (`get_interview_document`). Creating or changing an interview, its
history and interview slots are in the [Interview](../interview.md) workflow (`marketing_*` tools); statistics such as "interviews waiting to be scheduled" come from its metrics
service, not from here.
