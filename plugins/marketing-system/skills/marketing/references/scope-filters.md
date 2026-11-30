# Scope options, filters and search (shared by every list tool)

**What you may see.** Admin and Manager see every Vendor, Client and Position; an AM sees only the Vendors they are assigned to. Positions without a Primary Vendor are visible to Admin / Manager only. Every list and read tool applies this scope on the server, so never try to widen it.

**Choices for filters.** Call `marketing_list_scope_options()` once: it returns the visible `positions` (code, title, vendor, client), `vendors` and `clients` (a client lists the `vendor_codes` it has positions under). Use these exact codes in filters. A code outside your scope returns an empty result, not an error.

**The three filters.** `vendor`, `client` and `position` are arrays of codes (`COM-…`, `COM-…`, `POS-…`); several values in one filter are OR, the three filters together are AND. They exist on `dw:search_candidates`, `dw:list_submissions`, `dw:list_offers`, `dw:list_interviews`, `marketing_list_slots`, `dw:list_positions` and the interview overview. For a candidate they keep people who have, or ever had, a submission, interview or offer on those positions; for every other record they match the record's own position.

**Position is never injected.** Tools no longer accept a hidden "current position". Where a write targets one position (creating or holding slots) pass `position_code`; everywhere else `position` is only a filter. (The interview-progress filter `current_status` is no longer offered by any list tool; read a candidate's progress with `marketing_get_candidate` and a `position_code`.)

**Search (`q` / `query`).** Send the user's words as typed; do not split them yourself.
- Words are separated by spaces, every word must match somewhere in the record (code, name, title, Vendor, Client, email where the tool says so); order and case do not matter, so `hawkins andrew` finds Andrew S Hawkins.
- With several words a single letter (a middle initial) is ignored; a single-letter query on its own is still searched.
- With a search, results are ordered by relevance (exact code, then words that start a value, then the rest); without one, newest first.
