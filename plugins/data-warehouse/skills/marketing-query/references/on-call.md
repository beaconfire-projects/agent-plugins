# On-call trainer schedule

Tool: `list_on_call_schedule` (`marketing.on_call::read`).

One row per week, Monday to Sunday in America/New_York, with the primary trainer, the optional secondary trainer (login emails, and the name
when the email belongs to a person in the data) and a note. With no dates it returns this week; with `date_from` / `date_to` it returns every
week that overlaps the range (at most 800 days). **A week that is not in the result is not scheduled**: say that rather than guessing.

Setting or clearing a week is in the `marketing-system` plugin (admins and trainers only).
