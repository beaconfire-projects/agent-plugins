# Candidates

Tools of `marketing-system`: `marketing_search_candidates`, `marketing_get_candidate_detail`, `marketing_list_candidate_options`,
`marketing_get_history` (`kind="candidate"`). Comments: `marketing_list_candidate_comments`. A Candidate is a person marked `is_candidate`.

Every tool returns only the candidates the user is allowed to see. An empty result or `Not found` therefore does not prove that the person
is absent: say "not found among the candidates you can see", and never look for the person through another tool to get around it.

- `marketing_search_candidates`: `query` is words of the ID, name, email or phone (all words must match). Filters: `vendor` / `client` / `position`
  (people with a submission, interview or offer on those positions, now or in the past), `candidate_type` (a category Bench / Skip Training /
  Staffing, a full value, or `Not set`), `batch`, `batch_stack`, `marketability` (High, Mid, Low, None), `assigned_am` (login emails, or
  `Unassigned`; the field keeps its old name but holds the responsible DMs), `assigned_trainer` (trainer person IDs, or `Unassigned`), `marketing_status`, `yoe_min` / `yoe_max` (people without a start month are left out). Choices come from
  `marketing_list_candidate_options`. `lead` keeps people chosen for a lead position; `current_status` (interview progress, for example
  `L2 Cleared`) needs one `position`.
- **`marketing_status` is one value per person** (In Preparation, Pause Marketing, In Marketing, On Hold, Offer, On Project, Remap, Quit,
  Fired and the legacy Off Project, Pause, Withdrawn / MIA). The interview progress of one submission is a different thing: read it from
  the submissions of `marketing_get_candidate_detail`.
- **Marketability** is computed from the trainers' scores: High = Tech ≥ 4.0 and Comm ≥ 3.3; Mid = Tech ≥ 3.5 and Comm ≥ 3.0 but not High;
  Low = either below that; None = a score is missing. It describes training scores, not hiring odds.
- `marketing_get_candidate_detail(code)`: profile fields plus the candidate's submissions (with vendor and client), interviews and offers
  (derived status). `level` belongs to a submission, not to the person. `can_edit` says whether the user may edit the profile, `can_change_marketing_status` whether they may
  change the marketing status (a DM may not). `assigned_trainers` lists the trainers, `is_primary` marks the primary ones; assigning them: the
  `staffing` skill, `references/candidate.md`.
- `marketing_get_history(kind="candidate", code)`: who changed what and when.
- `marketing_list_candidate_comments(code)`: comments of the types the user may read (AM, DM, Trainer, Staffing Recruiter), newest first, plus
  `legacy_notes`, the read-only notes written before comments had types. A type missing from `readable_types` may have comments the user is not
  allowed to see: say so, never "there are no comments". They are free text and may contain personal information: read them only when the user
  asks, and quote what is needed. Writing them: the `staffing` skill, `references/candidate.md`.

To shortlist candidates for a JD use `candidate-matching`, not repeated searches.
