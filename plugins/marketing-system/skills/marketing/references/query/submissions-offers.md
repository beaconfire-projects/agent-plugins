# Submissions and offers

Tools: `list_submissions`, `get_submission`; `list_offers`, `get_offer`, `offer_options`.

## Submissions

- `list_submissions`: `q` (every word must match submission code, candidate code or name, position code or title), `vendor`, `client`,
  `position`, `status` (the stored value, for example Active or Rejected), `rejected_by` (Candidate, Company, Unknown = a legacy rejection
  with no recorded party) and `offer` (the state of the **best non-canceled offer created from the submission**: On Project, then Offered,
  then Off Project; `None` = no such offer). A candidate-position pair submitted twice appears as two rows.
- `get_submission(code)`: level, lead flag, current round, hold level, availability and relocation answers, same-client history, plus its linked
  interviews (code, round, date, result) and offers (code, derived status). **No pay rates, AM notes, trainee message or C2C contact** here.

## Offers

- Status is **derived**, never stored: canceled wins; an actual last day before today (US Eastern) is `Off Project`; an actual start day today
  or earlier is `On Project`; otherwise `Offered`. A person-only offer has no position or submission. One submission may have several offers.
- `list_offers`: `q`, `candidate_code`, `position` and `status` filters, paged. `get_offer(code)`: dates (expected and actual start, expected
  and actual last day), work location, offboarding status / reason / next step, and the cancellation (`cancel_party` Candidate or Company,
  reason, time). Offboarding free-text notes are not returned. `offer_options` lists the statuses and the offboarding values in use.

Offer **history, creation, dates and cancellation** are in the [Offer](../offer.md) and [Offer lifecycle](../offer-lifecycle.md) workflows (`marketing_*` tools).
