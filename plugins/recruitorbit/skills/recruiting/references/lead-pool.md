# Lead pool, selecting by hand and target schools (admin)

For the `admin` and `recruiter_manager` roles. The **Lead pool** (客资列表) is everyone who qualifies as a Lead, assigned or not. `list_leads` is only about assignments; questions such as "还有多少可以分配的 AI 客资" or "目标学校的硕士有哪些" are about the pool.

## Find people: `list_lead_pool`

| The user says | Filter |
| --- | --- |
| 国籍 | `nationalityGroups`: a list of `CHINESE`, `KOREAN`, `VIETNAMESE`, `OTHER`, `UNKNOWN` |
| 硕士及以上 / 硕士以下 | `highestEducation`: `MASTER_UP` / `BELOW_MASTER` (`UNKNOWN`: no degree could be read) |
| 目标学校 | `targetSchool: true` (any education entry at an enabled target school); `false`: none |
| 技术栈命中 3 个及以上 / 3 个以下 | `techKeywords`: `STRONG` / `WEAK`, counted for the Lead's own direction |
| 可以圈选的 / 已圈定还没分配的 | `selection`: `AVAILABLE` / `SELECTED` |
| 方向, 等级, 状态 | `direction` (also `OTHER`, `UNKNOWN`), `grade`, `state` (`WAITING`, `ASSIGNED`, `CANDIDATE_LEAD` held back, `SELECTION_ONLY` Korean or Vietnamese waiting for a selection by hand, `REJECTED`, `FOLLOW_UP`, ...) |
| 有邮箱 / 有简历, 入池时间, 某个 Recruiter | `hasEmail`, `hasResume`, `enteredFrom` / `enteredTo` (US Eastern days, inclusive), `recruiter` |

`q` here is one piece of the name, email, phone or LinkedIn URL. Filters combine with AND; run one call per value to compare values.

Rows carry `candidateId`, `nationality` (country codes, most likely first), `highestDegree`, `targetSchools`, `techKeywords` (the words that matched), `selectable`, `selectedAt`, `selectedBy`, `state` and `holds`. A `null` in `highestDegree` or `techKeywords` means not computed yet, not "none". Take numbers from `total`, never by paging. `list_stack_words` shows which words count for each direction.

## Selecting by hand (人工圈选)

`get_lead_selection` shows the switch, the counts and the estimate.

- **On:** only selected Leads are assigned, uploaded to ATS or added to a LinkedIn Project. Everyone else waits.
- **Off:** everyone distributable goes out automatically. Korean and Vietnamese Leads never do: they go out only when selected with the switch on.

### Select people

1. Build the filter with `list_lead_pool` and `selection: AVAILABLE`, and agree on how many people (at most 5,000 at a time).
2. `preview_lead_selection` with the same `filter` and `limit` (or the `candidateIds` of the rows the user picked). A filter takes the people who entered the pool last first.
3. Show: the filter in words, `people` (and `matched`, `skipped`), and the estimate: when the first and the last are expected to be assigned per route, and those who are blocked, with the reason and date. Say it is an estimate. Wait for an explicit yes.
4. `select_leads` with the same arguments. Report `selected` from the result; it can be lower than the preview when some were assigned or held meanwhile.

If the switch is off the server refuses: say so and ask whether to turn it on; never turn it on just to make a selection work.

### Take people back

`unselect_leads` with `candidateIds`, or a `filter` with `limit` (use `total` of `list_lead_pool` with `selection: SELECTED`). Show how many and get a yes first. It works until a Lead is assigned; an upload or LinkedIn save already running may still finish.

### Turn the switch on or off

1. `get_lead_selection` first, always.
2. **Turning on:** say that distribution stops for everyone not selected. **Turning off:** say that about `available` + `selected` people, minus `availableByHandOnly` and `selectedByHandOnly`, go out automatically from then on, and that assignments cannot be undone. Wait for an explicit yes that names the switch.
3. `set_lead_manual_selection(manualSelection)`, then show the returned status.

## Target schools (目标学校)

- `list_target_schools`: every school with its aliases, exclusions, whether it is enabled, how many pool Leads it matches and the most common names behind it. `matchName` tests one school name as written in a profile.
- A name matches when it contains the school's name or an alias as whole words; an exclusion wins (New York University excludes Shanghai and Abu Dhabi). Other campuses that share a name do not count.
- `save_target_school`: without `id` adds a school, with `id` changes it. `aliases` and `excludes` **replace** the whole list: read the current ones first and send them all. `enabled: false` leaves a school out without deleting it; prefer it to `delete_target_school`.
- Show before and after and get an explicit yes. A change applies to the next query and never changes who was already selected.
