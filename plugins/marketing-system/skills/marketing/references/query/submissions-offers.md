# Submissions and offers

Tools (marketing-system, not the warehouse): `marketing_list_submissions`, `marketing_get_workspace_submission`; `marketing_list_offers`, `marketing_get_offer`,
`marketing_offer_options`.

## Submissions

- `marketing_list_submissions`: `q` (every word must match submission code, candidate code or name, position code or title), `vendor`, `client`,
  `position`, `status` (the stored value, for example Active or Rejected), `rejected_by` (Candidate, Company, Unknown = a legacy rejection
  with no recorded party) and `offer` (the state of the **best non-canceled offer created from the submission**: On Project, then Offered,
  then Off Project; `None` = no such offer). A candidate-position pair submitted twice appears as two rows.
- `marketing_get_workspace_submission(code)`: level, lead flag, current round, hold level, availability and relocation answers, same-client history, plus its linked
  interviews (code, round, date, result) and offers (code, derived status). Pay rates and the C2C contact show as
  `***` unless the submission is under the user's own Vendors; only the interviews and offers the user may see are listed.

## Offers

- Status is **derived**, never stored: canceled wins; an actual last day before today (US Eastern) is `Off Project`; an actual start day today
  or earlier is `On Project`; otherwise `Offered`. A person-only offer has no position or submission. One submission may have several offers.
- `marketing_list_offers(query={…})`: `q` (also takes a candidate code), `vendor`, `client`, `position` and `status` filters, paged. `marketing_get_offer(code)`: dates (expected and actual start, expected
  and actual last day), work location, offboarding status / reason / next step, and the cancellation (`cancel_party` Candidate or Company,
  reason, time). `marketing_offer_options` lists the statuses and the offboarding values in use.

Offer **history, creation, dates and cancellation** are in the [Offer](../offer.md) and [Offer lifecycle](../offer-lifecycle.md) workflows (`marketing_*` tools).
