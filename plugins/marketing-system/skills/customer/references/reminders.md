# Reminders

A reminder has two separate outcomes: the **saved reminder** in the Marketing system, and the **notification** that actually alerts the user. The MCP server stores the reminder only; it never sends a notification. The host step below is mandatory and is a second action.

## 1. Save the reminder

1. Route (`customer_message_route`) gives `customer_reminder_precheck`.
2. Work out one concrete future time and send `remind_at` as ISO-8601 with an explicit UTC offset plus the IANA `timezone` (for example "明天下午五点提醒我联系 Provine" on 2026-08-28 in Shanghai becomes `2026-08-29T17:00:00+08:00`, `Asia/Shanghai`). Use the user's own time zone; ask if it is unknown.
3. If the user gave no time, or only "明天" / "下午" without a clock time, ask for the exact time. Never use "now" or invent one. The precheck returns `REMINDER_TIME_REQUIRED`, `INCOMPLETE_REMINDER_TIME`, `TIMEZONE_REQUIRED`, `REMINDER_TIME_IN_PAST` or `INVALID_REMINDER_TIME` in these cases: ask only for the missing part.
4. `customer_reminder_precheck(reminder)` → when it can be committed, `customer_reminder_create(reminder, source_text, locale)`. `reminder` has `remind_at`, `timezone`, `content`, optional `recurrence` (empty or `ONCE`, or `YEARLY`) and optional `reminder_person_id` (defaults to the user; only Admin and AM Manager may remind someone else). No preview or confirmation page is needed for this simple record.
5. A reminder is not linked to a customer in the database; put the customer's name and the follow-up in `content`. If the name may belong to several customers and you want the company in `content` or in the calendar title, resolve the person first with `customer_existence_check(draft={displayName}, operation_hint="VIEW")`: one match, use it; several, ask which; none, use the name as the user said it. Never create a customer for a reminder unless the user is introducing a new person ([composite](manage.md)).
6. **Relative dates.** "下周三" means the Wednesday of the next calendar week (the week starts on Monday), "这周三" the coming Wednesday of this week. Take today's date and the user's time zone from the host, then state the exact date and weekday you worked out ("周三 2026-12-09 15:00, America/New_York") in your reply and let the user correct it before you save.

## 2. Create the host notification (mandatory)

Right after `customer_reminder_create` succeeds, use the result's `hostNotification` (it holds `scheduleAt`, the time zone, the content and the reminder ID):

1. **Google Calendar is the default.** If a calendar tool that creates events is available, create one event: start at `scheduleAt` in the given time zone, duration exactly 15 minutes, title like `Follow up: <Name> (<Company>)`, a description with the person, company, what was discussed, the follow-up and the reminder ID, and a popup reminder about 10 minutes before. Do not also create a scheduled-task notification for the same reminder.
2. **Fallback**: with no calendar tool, or if the event fails, use the host's native reminder, automation or scheduled-task capability for a one-time notification at `scheduleAt`, and tell the user plainly why the calendar event was not used.
3. Reuse an existing event or notification if the host can list them and the same reminder and time already exist; never create duplicates after an uncertain response.
4. If the host can schedule nothing, say the reminder is saved and the notification is unavailable.

Report the two outcomes separately: the saved reminder (with its ID) and the host notification result. A saved reminder is not a delivered notification, and a failed host notification does not undo the saved reminder. Do not say the reminder is fully set until the host call has succeeded.

## 3. Customer and reminder in one message

"创建 Carol 客户并明天提醒我联系她" (a new person plus a reminder) routes to `COMPOSITE`: see [Manage](manage.md). After the composite confirmation succeeds, create the host notification for each saved reminder, using the `hostNotification` in that operation's result.
