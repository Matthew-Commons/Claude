# Daily Calendar Summary — Scheduled Prompt

## Schedule
Cron: `0 10 * * *` (5:00 AM ET / 10:00 AM UTC, daily)

## Calendars
- `matthew.commons@equilibriumenergy.com` (primary / Equilibrium)
- `matthew@commons.partners` (Commons Partners)
- `matthew.commons@gmail.com` (Personal)

## Slack Recipient
- User ID: `U0A80BKFHGW` (matthew.commons@equilibriumenergy.com)
- Workspace: equilibriumenergy.slack.com

## Prompt

Check Google Calendar for today's events across these three calendars:
- matthew.commons@equilibriumenergy.com
- matthew@commons.partners
- matthew.commons@gmail.com

Use `America/New_York` timezone. Fetch all events for today (from midnight to 11:59 PM ET).

Compose a clean daily summary message and send it as a Slack DM to user `U0A80BKFHGW`.

Format the message as follows:
- Header: "Good morning! Your daily summary for [Weekday, Month DD, YYYY]"
- List all events in chronological order, each on its own line:
  `*HH:MM – HH:MM AM/PM* — [Event Title] · [attendees or notes if relevant]`
- If an event appears on multiple calendars, show it only once
- If an event has a video link or location, include it
- If there are no events, say "You have a clear calendar today."
- End with: "Have a great day!"
