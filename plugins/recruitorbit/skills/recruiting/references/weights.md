# Distribution weights and daily caps (admin)

Each direction (`DE`, `AI`, `BACKEND`) shares its Leads between its member Recruiters by weight, and **separately for two channels**:

- **Resume channel (`directWeight`)**: Leads whose person has an email (Direct Leads). They are handed to the Recruiter at once and ATS follows the holder.
- **LinkedIn channel (`linkedinWeight`)**: Leads without an email, added to the member's LinkedIn Project. A member with `linkedinLeads: false` has no LinkedIn Project in that direction, so it is not in this channel whatever its `linkedinWeight`.

A member with weight 2 receives twice as many as a member with weight 1 **in that channel**; weight 0 receives none of that channel (the member stays in the direction and in the other channel). Shares are counted per direction and channel only, not per grade, and there is no balancing across directions or between the two channels. The default is 1 for everyone.

Each Recruiter also has two **daily caps**, `directDailyCap` (Resume channel) and `linkedinDailyCap` (LinkedIn channel), counted per US Eastern day over all directions; `null` means no cap, the default is 200. A Recruiter at the cap of one channel still receives the other channel.

## Show

`get_distribution_policy(direction?)`: omit `direction` for all three. Show each direction as a table of member name, Resume weight and share, LinkedIn weight and share (weight / sum of the weights in that channel, as a percentage; for LinkedIn only among members with `linkedinLeads: true`), the two caps with today's counts (`assignedTodayDirect`, `assignedTodayLinkedin`), plus `countedSince.direct` and `countedSince.linkedin`.

## Change weights

1. `get_distribution_policy(direction)` first, always: use the current members and their `recruiterId`; never guess IDs from names.
2. Find out **which channel** the admin means: "简历渠道 / resume / Direct / 有 email" is `directWeight`, "LinkedIn 渠道" is `linkedinWeight`. If the admin does not say, ask; do not change both by assumption. "AI 2211" or "AI 2:2:1:1" lists weights in the order the admin gives; if the order of names is not stated, ask which person gets which weight rather than assuming the table order. Weights are whole numbers from 0 to 100. Only members of that direction can be changed; adding or removing members is done on the Distribution page of the website, not here.
3. Show before and after for every member of the direction (weight and share of that channel), and say that saving restarts the share count of **that channel only**, from now: assignments made before the change are not counted, the next Lead already follows the new ratio, the other channel is untouched. Wait for an explicit yes.
4. `set_distribution_weights(direction, weights)` with only the members and channels that change (`[{ recruiterId, directWeight }]` or `[{ recruiterId, linkedinWeight }]`; `weight` alone would set both channels, use it only when the admin asked for both); members and channels not given keep their weight.
5. Show the result the tool returned (it returns the direction after the change and `restartedChannels`, the channels whose count restarted). If the server refuses (for example a Recruiter that is not a member), quote the message; nothing was changed.

One request may change several directions: confirm all of them together, then call the tool once per direction.

## Change daily caps

1. `get_distribution_policy` (or the member rows it returns) shows the current caps and today's counts.
2. Show the Recruiter, which cap (Resume or LinkedIn), the old and new value (a number from 1, or "no cap"), and that it applies from the next distribution run and never recalls an assignment. Wait for an explicit yes.
3. `set_distribution_caps(recruiterId, directDailyCap?, linkedinDailyCap?)`: a number sets the cap, `null` removes it, a cap not given is unchanged (`dailyCap` alone sets both). One Recruiter per call.
4. Show the result the tool returned.
