# Positions, vendors, companies

Tools: `list_positions`, `get_position`, `list_vendors` (`marketing.position::read`); `list_companies`, `get_company` (`marketing.company::read`);
`list_vendor_ams` (`marketing.vendor_am::read`).

- A company is one record that can be a **Vendor**, a **Client** or both (`is_vendor`, `is_client`; also `is_own_entity`, `is_po_vendor`,
  `is_c2c_company`). Do not treat them as separate entities.
- `list_companies(q, role)`: literal substring in code, display name, legal name or domain; `role` is `vendor` or `client`. Newest first.
- `list_positions`: filters `vendor`, `client`, `position` (codes), `position_type` (`normal` real positions, `fake` practice positions) and
  `q` (every word must match code, title, client or vendor). Each row carries counts of submissions, interviews and **open offers** (not
  canceled and no actual last day) and the Levels. `get_position(code)` adds the JD fields (`original_jd`, required skills, languages, tools,
  responsibilities, visa requirement, …), allowed interview rounds and the special requirements candidates answer. No notes or history.
- `list_vendors`: every vendor with counts of clients, positions, candidates on a project (an open offer), submissions, interviews and open
  offers; vendors without positions are included.
- `list_vendor_ams`: every vendor with its account managers and client count. In the Marketing System only admins and managers see this, so
  share it deliberately.

Use these to turn a name into a code before filtering other tools by `vendor` / `client` / `position`.
