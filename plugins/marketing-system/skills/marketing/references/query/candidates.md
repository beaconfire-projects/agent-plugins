# Candidates

Tools: `search_candidates`, `get_candidate`, `list_candidate_notes`, `list_candidate_options`. A Candidate is a person marked
`is_candidate`.

- `search_candidates`: `query` is words of the ID, name, email or phone (all words must match). Filters: `vendor` / `client` / `position`
  (people with a submission, interview or offer on those positions, now or in the past), `candidate_type` (a category Bench / Skip Training /
  Staffing, a full value, or `Not set`), `batch`, `batch_stack`, `marketability` (High, Mid, Low, None), `assigned_am` (login emails, or
  `Unassigned`), `marketing_status`, `yoe_min` / `yoe_max` (people without a start month are left out). Choices come from
  `list_candidate_options`. Not available here: the `current_status` and `lead` filters (read a candidate's progress with `marketing_get_candidate_detail` and a `position_code` instead).
- **`marketing_status` is one value per person** (In Preparation, Pause Marketing, In Marketing, On Hold, Offer, On Project, Remap, Quit,
  Fired and the legacy Off Project, Pause, Withdrawn / MIA). The interview progress of one submission is a different thing: read it from
  `get_candidate` submissions.
- **Marketability** is computed from the trainers' scores: High = Tech ≥ 4.0 and Comm ≥ 3.3; Mid = Tech ≥ 3.5 and Comm ≥ 3.0 but not High;
  Low = either below that; None = a score is missing. It describes training scores, not hiring odds.
- `get_candidate(code)`: profile fields plus the candidate's submissions (with vendor and client), interviews and offers (derived status).
- `list_candidate_notes(code)`: AM notes, newest first, deleted ones excluded. Notes are free text and may contain personal information: read
  them only when the user asks, and quote what is needed.

To shortlist candidates for a JD use `candidate-matching`, not repeated searches.
