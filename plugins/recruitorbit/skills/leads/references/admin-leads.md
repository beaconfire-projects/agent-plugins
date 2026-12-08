# Admin Lead queries (read only)

For admins, who are usually not Recruiters. These tools only read; an admin cannot reject or follow up a Lead for a Recruiter (that is the Recruiter's own action).

| The admin wants | Tool |
| --- | --- |
| How many Leads each Recruiter holds, by type and direction; how many were assigned in a period (今天 / 本周分了多少) | `lead_summary(assignedSince?, assignedBefore?)` |
| The Leads of one Recruiter, or of everyone; with filters | `list_leads(recruiter?, leadType?, direction?, grade?, scope?, assignedSince?, assignedBefore?, page?, pageSize?)` |
| One Lead in full, with the Recruiter who holds it | `get_any_lead(assignmentId)` (the ID from `list_leads`) |

## Details

- **Which Recruiter.** `recruiter` takes an id, an email or a name. A name that matches several Recruiters is refused with the matches listed: show them and ask which one; do not pick. A name that matches none: say so and offer `lead_summary` to see who exists.
- **Scope.** `open` (default) is what each Recruiter holds now, including LinkedIn Leads still waiting to be added to the Recruiter's Project (status `PENDING_LINKEDIN`: the Recruiter cannot see those yet). `all` adds closed ones (rejected, follow-up, expired, cancelled).
- **Type.** `DIRECT` has an email (有联系方式); `LINKEDIN` has none (没有联系方式). Omit for both.
- **Time.** `assignedSince` / `assignedBefore` are ISO times with an offset. The team means days in Asia/Shanghai: "today" is `YYYY-MM-DDT00:00:00+08:00` to the next day's midnight `+08:00`. Say which time zone you used.
- **Counts.** Use `lead_summary` or the `total` of `list_leads` for numbers; never count by paging through rows.
- **Contact details** are included for admins. Still show them only for the Leads the admin asked about, not in long lists, and never put them anywhere else.
