# Routine: Flight week

Schedule trigger. Monday morning, every step of [flight-checker](../skills/flight-checker/SKILL.md) runs. A parking comparison under seven days old is reused. The report leads with rebooking savings. When nothing needs a decision, the run still says so in one line, because a weekly scan has no incoming mail to prove it happened.

## Trigger

| | |
| --- | --- |
| Type | Schedule only. Do not add Gmail or any other trigger. |
| When | Every Monday at 9:00 AM |
| Timezone | The Bot timezone in Settings, under Bot, labeled Timezone. "Local" means that zone, not a zone named in this repo. |
| Timing | Flexible. Ask for flexible timing so the run is Monday morning around 9:00 rather than pinned to a second. |
| First run | A new schedule waits for the next Monday. It does not run at the moment you create it. Use Test to try it sooner. |

When Grok Bot is busy, a scheduled run can start a little late on its own. Flexible timing is an extra request; confirm whatever wording landed in When to run.

## What a run does

- Steps 1 through 5 for every upcoming trip in `<TRACKER_NAME>`.
- `reuse_parking_comparison_if_newer_than_days: 7`. Reuse is per row. A comparison later than today minus 7 calendar days is reported with that date and called stored. A missing comparison, or one on that boundary or earlier, gets a live quote in step 3. With today 6 July, 30 June is reused and 29 June is quoted live.
- The sale-email age gate does not apply. Monday re-prices even if a sale email ran last week.
- `lead_with: rebooking`.
- `quiet_if_clear` is not set. Zero findings produce exactly `Flight check: nothing needs attention.`

Needs attention is defined in the skill: a cancellation, a time change, companion `MISSING`, parking `MISSING`, a flagged rebook, or a check that did not finish.

## Prompt

Send this in a one-to-one chat with the Bot that should own the routine, after the skill is saved.

```text
Set up a routine on this Bot named "Flight week".

When to run: every Monday at 9:00 AM in this Bot's timezone, with flexible timing. Schedule only. Do not add a Gmail trigger or any other trigger.

Instruction: Use the flight-checker skill and run steps 1 through 5 on every upcoming trip.

- When parking is MISSING and that same row's parking comparison was checked under 7 calendar days ago, reuse the stored totals, name the method, cite the date, and say it is not a new quote.
- When parking is MISSING and the comparison is missing or 7 days old or older, get a live quote. Do not reuse another trip's price.
- Re-price every upcoming paid fare. Do not apply the 3-day sale-email skip on this run.
- Lead the report with rebooking savings, then missing companion bookings, then missing parking, then cancellations and time changes.
- If nothing needs attention, reply with exactly one line: Flight check: nothing needs attention.
- Read only on the web. You may update the Flight tracker in Notion. Do not book, reserve, cancel, pay, send mail, or enter personal or payment details.

After you save it, show me When to run in your own words, including the timezone and whether timing is flexible.
```

## Check after saving

Open the routine and read **When to run**.

- It says Monday at 9:00 AM.
- The timezone is the one you expect. Fix it with Edit if the routine picked a different zone.
- Flexible timing shows up in that wording when the product accepted it. If the saved schedule is a different clock time, Edit the routine and restate Monday at 9:00 AM local, flexible.
- Gmail is not a trigger on this routine.
- The instruction points at `flight-checker`, reuses only a comparison under 7 days old, and keeps purchases behind a yes.

Use Test once before you depend on it. A test does the real scan, including live browser reads when a quote is due, and it spends usage. It must stop at the report.
