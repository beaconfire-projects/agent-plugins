# Interviews

Tools (marketing-system, not the warehouse): `marketing_list_interviews`, `marketing_get_interview`, `marketing_list_interview_options`.

- `marketing_list_interviews`: filters `candidate_code`, `result` (the stored value, case-insensitive; **`Cleared` also matches the old name `Passed`**),
  `round` (L1, L2, C1, …, Practice), `date_from` / `date_to` (the date as written on the interview, in its own time zone; for today's
  interviews give today's date in US Eastern time as both), `vendor_recruiter` (**one whole name**, case-insensitive, matched against the
  comma-separated list on the interview), `vendor` / `client` / `position` and `limit` (up to 500). Newest first, or oldest
  first with `date_from`. There is no total: when exactly `limit` rows come back, say the list may be cut off.
- `marketing_get_interview(code)`: submission, candidate, position, round and type, date, start / end time and time zone, duration, result, score and
  denominator, place, interviewer and vendor recruiter names, and the questions link.
  Submission fields are absent for people who may not see the submission (for example a Trainer); say it is not visible, not that there is none.
- `marketing_list_interview_options`: the configured rounds and the results present in the data; use them for the filters.

To see what was asked in an interview, use `interview-question-search` (`get_interview_document`). Creating or changing an interview, its
history and interview slots are in the [Interview](../interview.md) workflow (`marketing_*` tools); statistics such as "interviews waiting to be scheduled" come from its metrics
service, not from here.
