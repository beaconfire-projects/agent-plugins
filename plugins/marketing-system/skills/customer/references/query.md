# Query customers

All tools here are read-only and need `dw.customer::read` and only see customers the caller may see (assigned AM; an am-manager also their subordinates'; data scope All sees all). Results are shown in chat as short cards: name, level, phones, emails, company and title, address, and for recommendations why it matched. Deleted customers are excluded unless `include_deleted` is set.

## One named person ("查看 Provine", "look up Alice")

1. Route with `mode="view"` (or let the route decide), then `customer_existence_check(draft={displayName}, operation_hint="VIEW")`. No `source_text` is needed for a view.
2. One match → `customer_get(customer_id)`. Several candidates → list them and ask which one. No match → say the customer was not found; do not create one.
3. `customer_get` returns the facts, assigned AMs, `canEdit` and the first page of original conversations; it also returns the IDs of jobs, addresses, notes, relations and dates that an update or removal needs. Use it for an explicit detail request, not as a step before an update.

## Search and list ("列出纽约 Google 的客户")

`customer_query(q, customer_type?, limit, offset)`. It matches name, phone, email, company, address, notes, important dates, original conversations and related persons' names. Pass `customer_type` (`ICC` or `BANK`) only when the user asks; omitted means both. Exactly one result carries `nextAction: customer_get`: follow it. Several results: show them and let the user choose. Keep the default page size; when `hasMore` is true tell the user there are more and pass `offset` for the next page; when false, the list is complete.

## Customers of a company

Resolve the company with the marketing tools first (`dw:list_companies` or `marketing_check_company`). When several companies match, list them with the one whose display name equals the user's words first, marked as the likely one, and also show a related company whose legal name mentions it (a rebranded company, for example Tenarai, previously Infogain); ask which one, and the answer "both" means one call for each. Then `customer_list_by_employer(company_id)` with the company's decimal-string `company_id`. It lists customers who currently or previously worked there. Zero results is a normal answer, not an error. It has `hasMore` and `offset` like `customer_query`; say that the list covers the customers the user can see.

## Companies and positions

These belong to the marketing tools, not to customer tools. A company's information: `dw:list_companies` then `marketing_get_company`. A company's positions: `dw:list_positions` (see the `marketing` skill's position and scope-filter references). Never answer a named company's positions from a web search; if the marketing tools are unavailable, say it is a connection or tool availability problem.

## Recommendations and places

- "Who can I meet in New York?": `customer_recommend(conditions, limit)` once. `conditions` (all ANDed): `location`, `company`, `job_title`, `interest`, `level` (A to D), `has_business`, `is_connected`, `has_referral`, `customer_type`. Default 3 results; use the number the user asks for. Recommendations include related persons (spouses, colleagues) as well as primary customers. Do not call `customer_query` or `customer_get` first. `customer_type` is the customer type (ICC or BANK), not an industry: use it only when the user says ICC or BANK; for "the banking industry" filter by `company` or `job_title`, or tell the user that the type cannot express an industry. The result has no total and no `hasMore`: say these are the top matches and offer more or narrower conditions. The tools know nothing about availability or dates: filter by place only, and say so when the user mentioned a time. Words like "already in touch" map to `is_connected` `"YES"`.
- "Customers in Seattle": `customer_location_search(raw_location, limit, conditions?)`. The place is normalized first; `NOT_FOUND` means it is not in the standard geo database: ask for a more concrete place instead of showing an empty list.

## Conversations and evidence

- `customer_history(customer_id, cursor?, limit)`: the user's original messages about this customer, newest first, line breaks kept. Pass `nextCursor` while `hasMore`.
- `customer_field_evidence(customer_id, field_name)`: for one field (`display_name`, `first_name`, `last_name`, `customer_type`, `has_business`, `is_connected`, `has_referral`, `phones`, `emails`): current value, the latest recorded change with before and after, and the user's original words behind it. A missing before or after value is shown as `-`.
- `customer_evidence_get(customer_id, fact_type, fact_id?)`: the same for a detail row (`EMPLOYMENT`, `LOCATION`, `RELATION`, `NOTE`, `IMPORTANT_DATE`); without `fact_id` it returns recent operations on the customer.

Quote evidence sparingly; it can contain private details the user already shared.
