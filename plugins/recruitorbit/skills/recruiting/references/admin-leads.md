# Admin Lead queries (read only)

For admins, who are usually not Recruiters. These tools only read; an admin cannot reject or follow up a Lead for a Recruiter (that is the Recruiter's own action).

| The admin wants | Tool |
| --- | --- |
| How many Leads each Recruiter holds, by type and direction; how many were assigned in a period (今天 / 本周分了多少) | `lead_summary(assignedFrom?, assignedTo?)` |
| The Leads of one Recruiter, or of everyone; with filters or a search | `list_leads(recruiter?, leadType?, direction?, grade?, graduation?, scope?, assignedFrom?, assignedTo?, channel?, q?, page?, pageSize?)` |
| Full lists with education, positions, ATS or conversation facts | [Reports](reports.md) |
| One Lead in full, with the Recruiter who holds it | `get_any_lead(assignmentId)` (the ID from `list_leads`) |

## Details

- **Which Recruiter.** `recruiter` takes an id, an email or a name. A name that matches several Recruiters is refused with the matches listed: show them and ask which one; do not pick. A name that matches none: say so and offer `lead_summary` to see who exists.
- **Scope.** `open` (default) is what each Recruiter holds now, including LinkedIn Leads still waiting to be added to the Recruiter's Project (status `PENDING_LINKEDIN`: the Recruiter cannot see those yet). `all` adds closed ones (rejected, follow-up, expired, cancelled).
- **Type.** `DIRECT` has an email (有联系方式); `LINKEDIN` has none (没有联系方式). Omit for both.
- **Time.** `assignedFrom` / `assignedTo` are US Eastern days `YYYY-MM-DD`, both inclusive ("today" = today's US Eastern date). Results carry US Eastern times. Say which days you used.
- **Graduation.** `graduation` filters by US Eastern calendar months relative to graduation: `within3` (距离毕业 3 个月内, 0–3m ahead), `from4to6` (距离毕业 3-6 个月, 4–6m ahead), `within6` (0–6m ahead), `graduatedWithin12` (已经毕业 1 年内, 1–12m ago), `graduated13to18` (已经毕业 1 年-1 年半, 13–18m ago), `graduated` (any past graduation), `unknown`.
- **Real assignment.** With `assignedFrom` / `assignedTo`, `lead_summary` (`assignedInRange.byType`: `LINKEDIN`, `ATS`, `DIRECT_NOT_IN_ATS`) and `list_leads` count the same three groups: LinkedIn Project adds, people ATS holds for the Recruiter (including ones created straight in ATS), and Direct Leads with an email and no resume file (`notInAts.reason: NO_RESUME`). `total` is their sum; give the parts too. Without dates they are only what Recruiters hold now. `channel` (`LINKEDIN` / `ATS` / `DIRECT_NOT_IN_ATS`, one or a list) keeps only those groups, with `total` and `byRecruiter` following it; it needs `assignedFrom` / `assignedTo`. For "Direct Leads with an email and no resume" pass `channel: DIRECT_NOT_IN_ATS`.
- **Counts.** Use `lead_summary`, or the `total` and `byRecruiter` (count per Recruiter under the current filters) of `list_leads` / the reports; never count by paging through rows.
- **Contact details** are included for admins. Still show them only for the Leads the admin asked about, not in long lists, and never put them anywhere else.
