# Admin Lead queries (read only)

For admins, who are usually not Recruiters. These tools only read; an admin cannot reject or follow up a Lead for a Recruiter (that is the Recruiter's own action).

| The admin wants | Tool |
| --- | --- |
| How many Leads each Recruiter holds, by type and direction; how many were assigned in a period (今天 / 本周分了多少) | `lead_summary(assignedFrom?, assignedTo?)` |
| The Leads of one Recruiter, or of everyone; with filters or a search | `list_leads(recruiter?, leadType?, direction?, grade?, scope?, assignedFrom?, assignedTo?, q?, page?, pageSize?)` |
| Full lists with education, positions, ATS or conversation facts | [Reports](reports.md) |
| One Lead in full, with the Recruiter who holds it | `get_any_lead(assignmentId)` (the ID from `list_leads`) |

## Details

- **Which Recruiter.** `recruiter` takes an id, an email or a name. A name that matches several Recruiters is refused with the matches listed: show them and ask which one; do not pick. A name that matches none: say so and offer `lead_summary` to see who exists.
- **Scope.** `open` (default) is what each Recruiter holds now, including LinkedIn Leads still waiting to be added to the Recruiter's Project (status `PENDING_LINKEDIN`: the Recruiter cannot see those yet). `all` adds closed ones (rejected, follow-up, expired, cancelled).
- **Type.** `DIRECT` has an email (有联系方式); `LINKEDIN` has none (没有联系方式). Omit for both.
- **Time.** `assignedFrom` / `assignedTo` are US Eastern days `YYYY-MM-DD`, both inclusive ("today" = today's US Eastern date). Results carry US Eastern times. Say which days you used.
- **Counts.** Use `lead_summary` or the `total` of `list_leads` for numbers; never count by paging through rows.
- **Contact details** are included for admins. Still show them only for the Leads the admin asked about, not in long lists, and never put them anywhere else.
