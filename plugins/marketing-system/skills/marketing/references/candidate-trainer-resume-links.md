# Candidate trainer resume links (original resume given to the Trainer)

Use this reference when the user wants to (1) record the **original resume the candidate gave to the Trainer** as a public Google Drive / Google Docs link, (2) see which links a candidate has, or (3) remove one. It is not the candidate's Base Resume or Submission Resume (those are uploaded files, see [Consultant form and resume](consultant-form-resume.md)); nothing is uploaded or copied here, only links are stored. It uses only the three tools listed under "Trainer resume links" in [Tool boundary](tool-boundary.md), all carrying the `marketing` tag. If one is missing, its tag cannot be verified or its schema differs, stop and report the gap; never fall back to staffing tools, REST, SQL or scripts.

## What the backend does

- **Accepted links.** Only `https` links whose host is `drive.google.com` or `docs.google.com`. Anything else (other domains, `http`, a link with a port or a user name, spaces) is rejected with an invalid-value error: tell the user why and ask for a Google link; never edit or "fix" the link yourself beyond trimming spaces.
- **Public access is not checked.** The server cannot verify that a link is shared as "Anyone with the link". Remind the user to share it that way, so the Trainer can open it.
- **Limits.** At most **10 links per candidate**; the same link cannot be added twice (the host is compared in lower case). An optional title (up to 100 characters, for example the file name) can be given.
- **Order and audit.** Links come back in the order they were added with who added them and when. Add and remove are audited; a removed link cannot be restored (the old value stays in the audit log only).

## Prerequisites

- The candidate must exist and be visible to the caller (otherwise `not_found`). **Permissions come from the token:** listing needs `dw.candidate::read`; adding and removing need `dw.candidate::edit`. A tool that is not in the tool list means the user was not granted that code: say so and stop. For writes the caller must also be allowed to edit this candidate (with an open offer only the AMs of the offer's Vendor, otherwise the assigned AMs; the server decides); otherwise `forbidden` with the reason.

## Tools and order

| Goal | Call |
| --- | --- |
| List links | `marketing_list_trainer_resume_links(code)` |
| Add a link | `marketing_add_trainer_resume_link(code, link_url, link_title?)` |
| Remove a link | `marketing_remove_trainer_resume_link(code, link_id)` |

1. Resolve the candidate to a `PER-` code (use the lookup in [Query: candidates](query/candidates.md); never guess a code).
2. **Add:** list first when the user is adding several links or a duplicate is possible; show the candidate, the link and the title and confirm, then call add once per link. The response is the full updated list; report it. Do not retry an add that failed with "already on the list" or "at most 10 links": tell the user, and for the limit ask which link to remove.
3. **Remove:** list, show the exact link (and title) to be removed, get explicit confirmation, then call remove with its `id`. It cannot be undone.
4. **List:** show each link as a clickable link with its title, who added it and when. The links may lead to personal information: do not copy their content or paste them anywhere else.

## Errors

| Situation | What to do |
| --- | --- |
| Invalid link / not a Google domain | Explain the accepted hosts and ask for a corrected link |
| Duplicate link | Tell the user it is already on the list |
| 10 links reached | Ask which link to remove first |
| `not_found` | The candidate (or link) does not exist or is not visible; do not probe another identity |
| `forbidden` | Report the server's reason (offer / assignment rule); do not look for another way |
