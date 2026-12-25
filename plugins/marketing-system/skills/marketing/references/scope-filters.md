# Scope options, filters and search (shared by every list tool)

**Row scope (Authsome data scope).** An AM only sees and changes data of the Vendors they are assigned to (Vendor AM); an am-manager sees their own Vendors and those of their subordinate AMs (the Authsome org chart); users whose data scope is All see every Vendor. Positions without a Primary Vendor, and their submissions, interviews, slots and offers, are visible only with scope All. Every list, read and write tool applies this scope on the server (out of scope = `Not found`), so never try to widen it. **Candidates follow their own rule**: an AM sees every In Marketing candidate, plus candidates with an Offered or On Project offer at their Vendors; a submission alone does not count. An AM who needs someone else asks a DM Manager. Without `dw.position::view_all_types` a user only sees `fake` positions and their records.

**Choices for filters.** Call `marketing_list_scope_options()` once: it returns the visible `positions` (code, title, vendor, client), `vendors` and `clients` (a client lists the `vendor_codes` it has positions under). Use these exact codes in filters. A code outside your scope returns an empty result, not an error.

**The three filters.** `vendor`, `client` and `position` are arrays of codes (`COM-…`, `COM-…`, `POS-…`); several values in one filter are OR, the three filters together are AND. They exist on `marketing_search_candidates`, `dw:list_submissions`, `dw:list_offers`, `dw:list_interviews`, `marketing_list_slots`, `dw:list_positions` and the interview overview. For a candidate they keep people who have, or ever had, a submission, interview or offer on those positions; for every other record they match the record's own position.

**Position is never injected.** Tools no longer accept a hidden "current position". Where a write targets one position (creating or holding slots) pass `position_code`; everywhere else `position` is only a filter. (The interview-progress filter `current_status` is no longer offered by any list tool; read a candidate's progress with `marketing_get_candidate` and a `position_code`.)

**Search (`q` / `query`).** Send the user's words as typed; do not split them yourself.
- Words are separated by spaces, every word must match somewhere in the record (code, name, title, Vendor, Client, email where the tool says so); order and case do not matter, so `hawkins andrew` finds Andrew S Hawkins.
- With several words a single letter (a middle initial) is ignored; a single-letter query on its own is still searched.
- With a search, results are ordered by relevance (exact code, then words that start a value, then the rest); without one, newest first.
