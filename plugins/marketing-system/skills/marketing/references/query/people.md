# People

Tools: `list_people`, `get_person`, `get_person_options`.

- `list_people`: `query` searches Person ID, first / middle / last / preferred name, email, phone and WeCom ID; **every word must match**,
  order and case do not matter, and with several words a single letter (middle initial) is ignored. Filters `batch` (BAT-…), `visa_type`,
  `batch_stack` and `employment_status` are AND-ed together, several values inside one filter are OR, and each accepts `Not set`. Choices come
  from `get_person_options`; never invent a value. Newest person first; `page_size` up to 500.
- `get_person(code)`: name, display name, contact emails and phones, birth date, YOE (whole years from the work start month), work
  authorizations, consultant information, HR fields (employment status, recruiter, POCs, W2 start, termination reason, WeCom ID) and the
  current batch. SSN last 4, addresses and HR free-text notes come back only if the user's field permissions allow them.
- For someone's recruiting-system history (applications, interviews, offer letters) use `get_recruiting_history(person_code)`.

A person is not necessarily a candidate: `marketing_get_candidate_detail` returns not found for people who are not Candidates, and for candidates the user is not allowed to see. Contact data and birth dates are
personal; give them only when the user asked for them.
