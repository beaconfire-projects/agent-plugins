# Create, update and merge a customer

All steps up to `customer_prepare_*` are read-only and write nothing. Previews are shown in chat.

## 1. Extract the draft

Fill `CustomerDraft` from the message; field names accept camelCase or snake_case.

- Customer: `displayName`, `firstName`, `lastName`, `customerType` (`ICC` or `BANK`, required for a new customer), `phones`, `emails` (all values exactly as written; several are allowed), `hasBusiness`, `isConnected`, `hasReferral` (`YES` / `NO` / `UNKNOWN`; missing knowledge is `UNKNOWN`, never `NO`).
- Explicit business wording counts as a signal: "我们合作很多年了" / "we have worked together for years" is `hasBusiness: YES`. Leave `isConnected` and `hasReferral` `UNKNOWN` unless stated.
- `employments`: `organization` (a name string or `{name, domain, aliases, legalName}`), `jobTitle`, `department` (plain text), `isCurrent`, `startedOn`, `endedOn`.
- `locations`: `type` is `RESIDENCE` (home, 住在, lives in, based in), `WORK` (office, 工作地址, works in) or `OTHER`; derive it from the wording and ask if genuinely unclear. `raw` is the place as said ("New York", "成都"); add `addressLine` only for a street or unit.
- `relations`: one entry per named third person or kinship. `role` such as `WIFE`, `HUSBAND`, `CHILD`, `PARENT`, `BOSS`, `COLLEAGUE`; `type` such as `FAMILY`, `WORK`, `FRIEND`. Give that person's own phones, emails, jobs, addresses, dates and interests inside the entry. If the person has no real name ("my wife"), leave `displayName` empty and keep the role; do not invent a name. A kinship word alone does not need confirmation.
- `interests`: stated hobbies or preferences become structured interests automatically (他喜欢钓鱼 唱歌 → `["钓鱼","唱歌"]`); do not infer them from "we discussed fishing", negations or someone else's preferences. Each person's interests go on that person's own draft. A phone number is never part of an interest.
- `notes`: only text the user explicitly asked to record. Never turn a whole meeting report into a note: the complete message is stored separately from `source_text`.
- `importantDates`: `BIRTHDAY`, `ANNIVERSARY`, `FAMILY_BIRTHDAY`, `HOLIDAY`, `OTHER` with `month` and `day` (and `year` if known). The date of the meeting itself is evidence, not an important date.

## 2. New or introduced customer

1. `customer_existence_check(draft, source_text, operation_hint)` with the hint from the route.
2. `NOT_FOUND` → `customer_create_precheck(draft, source_text)`. Statuses:
   - `READY_TO_PREPARE` → `customer_prepare_create(draft, source_text, locale)`.
   - `CONFLICT` → stop creating; follow the returned match into merge or candidate selection.
   - `NEED_MORE_INPUT` / `BLOCKED` with `issues` → ask the user only for those items, then rerun the precheck. Common issue codes: `CUSTOMER_TYPE_REQUIRED` (ask ICC or BANK), `ORGANIZATION_DOMAIN_REQUIRED` (first check with `marketing_list_companies` or `marketing_check_company` whether the company already exists, also under another name or alias: an existing company needs no domain; only ask the user for the domain of a company that really is new, and never guess it), `ORGANIZATION_CONFIRMATION_REQUIRED` (several similar companies: show them and ask), `ADDRESS_NOT_FOUND` / `GEO_UNRESOLVED` (ask only which city and state or country it is; never ask for a street), `RELATION_CONFIRMATION_REQUIRED`, `INVALID_PHONE` / `INVALID_EMAIL` / `INVALID_DATE`, `IDENTITY_REQUIRED` (a name, phone or email is needed).
3. Show the preview (customer, jobs, addresses, relations, interests, dates, resulting level, which companies will be created) and ask the user to save.
4. User says an explicit save command → `customer_confirm(confirmation_id, confirmed=true, confirmation_text=<their words>, locale)`.
5. Report `customerCode`, level and what was saved. Whoever created the customer (AM, AM Manager or Admin) is assigned as its AM automatically.
6. If the user chose "create as a new customer" despite candidates, rerun `customer_create_precheck` and `customer_prepare_create` with `allow_new_customer=true`. Only then. Never save from a candidate list.

### Companies

The company is looked up first; an existing company is linked, never changed. A company that does not exist yet is created **at save time, in the same transaction, with no Vendor or Client role** (an AM sets the roles on the company later with the marketing company tools).

- **`organization.domain` is required for a company that does not exist yet** (for example `acme.com`). Look it up or ask the user; never guess. The domain identifies the company and prevents duplicates. A company that already exists is found by name or alias and needs no domain.
- Leave `organization.roles` empty. Pass `["client"]` or `["vendor"]` only when the user explicitly says the company is one. A Vendor needs the same permission as `marketing_create_company` (role code `am`, `admin` or `am-manager`); if the server refuses, report it and do not retry with another role.
- Several existing companies match the name: show them and let the user choose (`ORGANIZATION_CONFIRMATION_REQUIRED`).

### Addresses

`customer_geo_resolve(raw_location)` checks one place against the standard geo database (China and US) and can be used to confirm a city before drafting. `NOT_FOUND` means the address cannot be saved yet: ask for a more concrete place. **The street is always optional: never ask for a street, unit or full address.** When the user only names a place ("works in New York", "lives in Brooklyn", a district), pass it as `raw` with no `addressLine`; it is saved at city level (the preview shows `precision: CITY`). Add `addressLine` only when the user volunteered one.

**Show the resolved place and check it against the context.** After every precheck that contains an address, put the resolved place from the result in your message (`geo_name`, and `google_address.formatted_address`) so the user sees what will be saved. A bare place name can resolve to the wrong state or country (for example "Brooklyn" to Brooklyn, Ohio when the user is in New York). When the resolved state or country is not what the user implied or said earlier, do not carry on silently: ask "Brooklyn, NY?" (or the state or country that fits), then rerun the precheck with the state in `raw` (for example "Brooklyn, New York"), and send no old `google_address` or `google_address_proof` along. If it did resolve to what the user meant, just show it in the preview.

A city-only address is allowed. The precheck verifies new addresses through Google and returns the verified result; echo `google_address` and `google_address_proof` unchanged if you must resubmit, and never invent them. Changing an address's text needs a new precheck.

## 3. Existing customer: merge or update

- **The route's `operationHint` decides the path after the person is identified.** `UPDATE` (the message reports a change to an existing person: changed company, new phone, a hobby) goes to `customer_update_precheck`, and `CREATE_OR_MERGE` (introducing someone) goes to `customer_merge_precheck`. After the user chooses among candidates, follow the `afterSelection` tool the server returned.
- One match from the create flow (default `CREATE_OR_MERGE`): `customer_merge_precheck(target_customer_id, draft, source_text)` → `customer_prepare_merge(...)` → show the preview → `customer_confirm`. A merge only **appends new facts**: nothing is overwritten or deleted, duplicates are ignored. `NO_PERSISTENT_CHANGE` means nothing new: call `customer_record_communication` instead ([Manage](manage.md)).
- A request that clearly targets one customer to change data ("给 Alice 加一个电话", "Alice 换了公司"): `customer_update_precheck(customer_id, changes)` → `customer_prepare_update(...)` → preview showing old → new for each changed field → `customer_confirm`.
  - `changes`: `set` (`display_name`, `first_name`, `last_name`, `customer_type`, `has_business`, `is_connected`, `has_referral`), `phones` / `emails` to add, `remove_phones` / `remove_emails`, `employments`, `locations`, `relations`, `notes`, `interests`, `important_dates` (add; include `id` to edit a saved one), and `remove_*_ids`. Omitting something never deletes it; delete only what the user explicitly asks to remove, using the IDs from `customer_get`.
  - **Changed company or job**: add the new job (`isCurrent` true) and end the old current job by its `id` (`isCurrent` false); add `endedOn` only when the user gave a date, never invent one. If the company already exists as a past job of this person, edit that job by `id` instead of adding a duplicate. Reading the IDs with `customer_get` first is fine here.
  - `DIRECT_NOTE` (only notes or interests): `customer_add_note`; `NO_PERSISTENT_CHANGE`: `customer_record_communication`. See [Manage](manage.md).
- If the customer changed after the preview, confirming fails with `REVISION_CONFLICT`: re-read, prepare a new preview and ask again. A preview that was not confirmed in time returns `CONFIRMATION_EXPIRED`: prepare again.
- Need the target first? Several candidates → ask the user to choose (rule 3 in the main skill); `UPDATE` or `VIEW` with no match says the customer was not found: do not create unless the user asks.

## 4. After the save

Read back with `customer_get(customer_id)` only when the user wants to see the result; the confirm result already carries the saved identifiers. Offer a follow-up (a reminder, assigning another AM) only if the user would plausibly want it; do not do it unasked.
