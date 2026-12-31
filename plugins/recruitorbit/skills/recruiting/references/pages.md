# Lead pages (claude.ai Artifact with live RecruitOrbit calls)

For "做一个页面 / 名单页面 / 给同事看的列表" of the Leads uploaded to ATS or of the LinkedIn Leads. The page holds **no Lead data**: it is an Artifact that calls RecruitOrbit tools through the `beaconfire` MCP gateway of whoever opens it, with that person's own sign-in. A Recruiter opening it sees their own Leads, an admin everyone's; someone without access sees nothing. So the page can be shared, and Lead data never passes through this conversation.

Never paste rows you fetched in chat into the page, and never embed sample rows taken from real results.

## Publish

1. Find the gateway server in this session: the segment between `mcp__` and the next `__` of the RecruitOrbit tools such as `ats_leads_report` (for example `claude_ai_beaconfire` or `plugin_recruitorbit_beaconfire`). If no such tools are present, tell the user to install the `recruitorbit` plugin and authenticate `beaconfire`, then stop.
2. Publish with the Artifact tool and declare only what the page calls:
   - ATS page: `capabilities: {mcp: {servers: [{server: "<segment>", tools: ["ats_leads_report", "get_lead_resume", "lead_summary"]}]}, downloads: true}`
   - LinkedIn page: `capabilities: {mcp: {servers: [{server: "<segment>", tools: ["linkedin_leads_report", "get_lead_conversation", "get_lead_resume", "lead_summary"]}]}, downloads: true}`
3. The publish result states the connector's display name for that segment. Every `callTool` in the page uses that exact display name; if it differs from what the page uses, fix the page and publish again.
4. Tell the user: each viewer opens the page, allows the `beaconfire` connector when asked, and sees what their own account may see.

## Page behaviour

- `const mcp = await claude.use("mcp")`. `null`: show "需要在 Claude 中安装并登录 RecruitOrbit 插件" and nothing else.
- One `callTool(server, "<report>", input)` per page load, filter change, search (debounced, at least 2 characters) or page change; `input` holds only the filters set, `page` and `pageSize` (50; the tool allows 100). Read `result.payload`: `{total, page, pageSize, hasMore, items, recruiter, timeZone}` (the LinkedIn report adds `note`: show it under the title).
- Filters, as the report tools take them (see [reports](reports.md)): search `q`, grade, direction, graduation window, `maxAge`, sort; ATS page also phone (real / 造的号) and upload dates; LinkedIn page also Project, contact status, replied, has resume, last message dates. Recruiter filter for admins: call `lead_summary` once at load; when it succeeds, fill a Recruiter select from `recruiters[].name` and pass the chosen `recruiterId` as the string `recruiter`; when it fails (a Recruiter), hide the select.
- Layout of the 2026-12-03 ATS list: sticky header with the filters and the count (`total`), a header row, one row per person (grade badge, name and current position, email / phone with a "造的号" chip when `placeholderPhone`, direction, age, graduation month with "还有 N 个月" / "已毕业 N 个月", degree and major), a button per row for the resume, and a click to expand education, positions (with descriptions) and the other facts (nationality, location, work authorization, Recruiter, ATS id, upload time, LinkedIn link). LinkedIn page columns: grade, name, Project, contact status, replied, last message (time and first words), LinkedIn resumes, assigned and deadline; the expanded row adds "查看聊天记录".
- Resume: on click, `callTool(server, "get_lead_resume", {assignmentId})`, open `payload.url` in a new tab only if it starts with `https://`. "This Lead has no resume": show it on the row.
- Conversation: on click, `get_lead_conversation({assignmentId, page})`, newest first, "更多" for the next page.
- Times are already US Eastern with the New York offset (`2026-12-08T09:30:00-05:00`): show `YYYY-MM-DD HH:mm` cut from the string (do not convert to the viewer's zone) and say "时间均为美东时间" in the header.
- CSV export: a button that loads every page of the current filters one by one (100 per call, a progress count, stop on error), then saves with `(await claude.use("downloads"))?.save({filename, data})`; hide the button when `downloads` is `null`.
- Values are never markup: set them with `textContent` or escape `& < > " '`; link only to `https://` URLs.

## Errors (branch on `error.code`)

| Code | Show |
| --- | --- |
| `server_not_connected`, `needs_reauth`, `selection_required` | "请在 Claude 中安装 RecruitOrbit 插件并登录（或重新登录）后刷新页面" |
| `not_in_manifest`, `approval_required` | "需要允许本页面使用 RecruitOrbit" with a button that repeats the same call once |
| `tool_error` | the server's message (for example a missing role, or "No active Recruiter is registered for this email") |
| `server_unavailable` (`retryable`) | retry once after a short random delay, then "RecruitOrbit 暂时不可用，请稍后刷新" |
| `response_too_large` | lower `pageSize` to 20 and call again once |
| other | "加载失败" with the code, keep the last data shown |

Keep the last good data visible on an error. Never call in a loop.
