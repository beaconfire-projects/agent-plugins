# Reminders

A reminder has two separate outcomes: the **saved reminder** in the Marketing system, and the **notification** that actually alerts the user. The MCP server stores the reminder only; it never sends a notification. The host step below is mandatory and is a second action.

## 1. Save the reminder

1. Route (`customer_message_route`) gives `customer_reminder_precheck`.
2. Work out one concrete future time and send `remind_at` as ISO-8601 with an explicit UTC offset plus the IANA `timezone` (for example "明天下午五点提醒我联系 Provine" on 2026-08-28 in Shanghai becomes `2026-08-29T17:00:00+08:00`, `Asia/Shanghai`). Use the user's own time zone; ask if it is unknown.
3. If the user gave no time, or only "明天" / "下午" without a clock time, ask for the exact time. Never use "now" or invent one. The precheck returns `REMINDER_TIME_REQUIRED`, `INCOMPLETE_REMINDER_TIME`, `TIMEZONE_REQUIRED`, `REMINDER_TIME_IN_PAST` or `INVALID_REMINDER_TIME` in these cases: ask only for the missing part.
4. `customer_reminder_precheck(reminder)` → when it can be committed, `customer_reminder_create(reminder, source_text, locale)`. `reminder` has `remind_at`, `timezone`, `content`, optional `recurrence` (empty or `ONCE`, or `YEARLY`) and optional `reminder_person_id` (defaults to the user; reminding someone else only works for people within the caller's data scope: an am-manager their subordinates, scope All anyone). No preview or confirmation page is needed for this simple record.
5. A reminder is not linked to a customer in the database; put the customer's name and the follow-up in `content`. If the name may belong to several customers and you want the company in `content` or in the calendar title, resolve the person first with `customer_existence_check(draft={displayName}, operation_hint="VIEW")`: one match, use it; several, ask which; none, use the name as the user said it. Never create a customer for a reminder unless the user is introducing a new person ([composite](manage.md)).
6. **Relative dates.** "下周三" means the Wednesday of the next calendar week (the week starts on Monday), "这周三" the coming Wednesday of this week. Take today's date and the user's time zone from the host, then state the exact date and weekday you worked out ("周三 2026-12-09 15:00, America/New_York") in your reply and let the user correct it before you save.

## 2. Create the host notification (mandatory, never skipped)

The reminder is only a record until this step is done. Right after `customer_reminder_create` succeeds, run these steps in order, using the result's `hostNotification` (it holds `scheduleAt`, `timezone`, `body`, `customerReminderId` and a ready-made `calendarEvent` with `startAt`, `endAt`, `timeZone`, `durationMinutes`, `popupMinutesBefore`, `title`, `description`):

1. **Find the calendar tool before you decide there is none.** Connector tools are often deferred and do not show up until you load them: search for them (ToolSearch with a query such as "calendar create event", or the host's tool or connector listing) and load the one that creates Google Calendar events. Only a search that finds nothing, or a tool that is not connected, counts as "no calendar tool". Never conclude "unavailable" without searching, and never skip this step because the user did not mention a calendar.
2. **Check for a duplicate**: if the host can list or search events, look around `startAt` for an event whose description carries this `customerReminderId`; if one exists, reuse it and do not create another.
3. **Create exactly one event** from `calendarEvent`: start `startAt`, end `endAt` (the duration is exactly 15 minutes, never 30 or a full hour), time zone `timeZone`, a popup reminder `popupMinutesBefore` (10) minutes before the start. Use the title `Follow up: <Name> (<Company>)` (improve on `calendarEvent.title` with the person and company when you know them) and a description with the person, company, what was discussed, the follow-up and `Reminder ID: <customerReminderId>`. Do not also create a scheduled-task notification for the same reminder.
4. **Fallback only when step 1 found no calendar tool or step 3 failed**: use the host's native reminder, automation or scheduled-task capability for a one-time notification at `scheduleAt`, and tell the user plainly why the calendar event was not used.
5. If the host can schedule nothing at all, say the reminder is saved and the notification is unavailable, and offer to connect Google Calendar.

**Your reply is not complete until it states both outcomes, separately:** (a) the saved reminder with its ID; (b) the host notification: the calendar event you created (title, local date and time, 15 minutes), or the fallback you used, or that it was unavailable and why. A saved reminder is not a delivered notification, and a failed host notification does not undo the saved reminder. Never say the reminder is fully set until the host call has succeeded, and never end the reply with only "reminder saved".

## 3. Show or cancel reminders

"我有哪些提醒", "show my reminders": `customer_reminder_list` (the route sends these there). It lists the user's own reminders, soonest first, with their time zone and status; pass `status` (`ACTIVE`, `CANCELLED`) only when the user asks, and `page` while the total is larger than the page. Show the time in the reminder's own time zone.

"取消那个提醒": list first to find the right one, show it and ask which if there are several, then `customer_reminder_cancel(reminder_id)` once the user clearly asked to cancel it. Cancelling only changes the saved reminder: tell the user to delete the Google Calendar event that was created for it (use the calendar tool to remove it only if the user asks you to and you can find the event by its reminder ID).

## 4. Customer and reminder in one message

"创建 Carol 客户并明天提醒我联系她" (a new person plus a reminder) routes to `COMPOSITE`: see [Manage](manage.md). After the composite confirmation succeeds, create the host notification for each saved reminder, using the `hostNotification` in that operation's result.
