# Distribution weights (admin)

Each direction (`DE`, `AI`, `BACKEND`) shares its Leads between its member Recruiters by weight: a member with weight 2 receives twice as many as a member with weight 1; weight 0 receives none (the member stays in the direction). Shares are counted per direction only, not per grade, and there is no balancing across directions. The default is 1 for everyone. A member with `linkedinLeads: false` has no LinkedIn Project in that direction and receives Direct Leads only.

## Show

`get_distribution_policy(direction?)`: omit `direction` for all three. Show each direction as a table of member name, weight and share (weight / sum of weights in that direction, as a percentage), plus `countedSince`.

## Change

1. `get_distribution_policy(direction)` first, always: use the current members and their `recruiterId`; never guess IDs from names.
2. Map what the admin asked to members. "AI 2211" or "AI 2:2:1:1" lists weights in the order the admin gives; if the order of names is not stated, ask which person gets which weight rather than assuming the table order. Weights are whole numbers from 0 to 100. Only members of that direction can be changed; adding or removing members is done on the Distribution page of the website, not here.
3. Show before and after for every member of the direction (weight and share), and say that saving restarts the share count of that direction from now. Wait for an explicit yes.
4. `set_distribution_weights(direction, weights)` with only the members whose weight changes (`[{ recruiterId, weight }]`); members not given keep their weight.
5. Show the result the tool returned (it returns the direction after the change). If the server refuses (for example a Recruiter that is not a member), quote the message; nothing was changed.

One request may change several directions: confirm all of them together, then call the tool once per direction.
