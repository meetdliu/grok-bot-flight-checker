# Flight checker

A [Grok Bot](https://docs.grok.com/grok-bot/skills-routines-and-automations) skill that keeps upcoming trips honest. It reads airline and airport-parking mail, syncs each one-way into a private Notion tracker, and checks the two things that mail usually leaves open: a Southwest Companion Pass ticket (a second confirmation, Southwest only) and parking at a home airport you configure. When parking is missing it reads a live quote and compares it with a rideshare both ways. On a schedule, and when a fare sale is actually stale, it re-prices the booked flights on the airline's own site and flags a saving of at least 2,000 points or $25 per person. It stops at a recommendation. Any purchase waits for an explicit yes.

This is the public, installable form of a skill that runs on a real inbox. The mailbox, the tracker, the home airport, and the street address stay in the owner's private Grok Bot and Notion. Nothing in this repository identifies them.

## What it does

- **Sync.** Bookings, schedule changes, and cancellations become one tracker row per direction. The same mail twice does not create a second row.
- **Companion Pass.** On Southwest, the companion's seat is a separate confirmation. The skill marks `Yes`, `MISSING`, or `N/A`. Other airlines are `N/A`, including a ticket that simply lists two people.
- **Parking.** A departure from `<HOME_AIRPORT>` is `Yes` only when a reservation covers the trip through the return. Otherwise it is `MISSING`, and the skill clicks through the parking company's public flow far enough to read the total with taxes, then stops.
- **Rideshare.** That total is compared with the cost of both directions. Two one-way estimates are added. A lone one-way estimate is doubled and labeled. A quote that is already a round trip is not doubled again.
- **Fares.** The same flights, date, traveler count, and currency are read from the airline's site. A change rule is quoted from the confirmation email in hand. A flag is a same-currency saving at or above the threshold, on a fare that email says can be changed.
- **Report.** Gaps and savings, with the source and the time. The inbox stays silent when there is nothing to decide. Monday still sends one line, so a quiet week is distinguishable from a routine that did not run.

## Why two routines

A skill is the procedure. A routine is when it runs. Splitting them keeps a sale email from doing a parking crawl, and keeps Monday from depending on someone remembering to ask.

```mermaid
flowchart TD
  subgraph inboxRoutine ["Inbox routine"]
    mail["New Gmail"] --> domain{"Sender domain matches?"}
    domain -->|No| norun["No run"]
    domain -->|Yes| kind{"Classifier"}
    kind -->|"Booking, change, cancellation, or parking"| sync["Steps 1 and 2"]
    sync --> missing{"Parking still MISSING?"}
    missing -->|Yes| live["Live quote versus rideshare"]
    missing -->|No| attn{"Needs a decision?"}
    live --> attn
    kind -->|"Fare or points sale"| stale{"Newest fare check older than 3 days?"}
    stale -->|No| quiet["Stay quiet"]
    stale -->|Yes| reprice["Re-price that airline"]
    reprice --> attn
    attn -->|No| quiet
    attn -->|Yes| post["Post the gaps"]
  end
  subgraph weekRoutine ["Weekly routine"]
    monday["Monday 9:00 AM local, flexible"] --> full["Steps 1 through 5"]
    full --> park{"Parking MISSING?"}
    park -->|No| report["Report, rebooking savings first"]
    park -->|Yes| age{"This row's comparison is under 7 days old?"}
    age -->|Yes| reuse["Reuse it and cite the date"]
    age -->|No| fresh["Live quote"]
    reuse --> report
    fresh --> report
    report --> clear{"Needs a decision?"}
    clear -->|No| oneline["One line"]
    clear -->|Yes| lead["Gaps and savings"]
  end
```

The inbox sender filter is the eight airline domains in the skill plus the parking company's domain, matched on the sender's host, subdomains included. A classifier then drops surveys, card offers, and newsletters that share those domains with real reservations. Gmail is that routine's only trigger, which is a Grok Bot limit as well as a design choice. The weekly routine is a schedule, Monday at 9:00 AM in the Bot's timezone, with flexible timing, and it does not also watch Gmail.

Design choices that are easy to miss:

- **Two kinds of quiet.** The triggering message proves the inbox routine ran, so a fully covered booking produces no chat message. Monday has no incoming mail to point at, so an empty scan still sends one line.
- **The 3-day gate is per airline, and only for sale mail.** It keeps a burst of fare ads from re-shopping the same flights every morning. The gate uses the newest check on that airline. Monday re-prices any row the gate skipped.
- **A stored parking price is per row, and only on Monday.** The inbox always quotes live, because the reservation is missing now. Monday reuses a comparison under 7 days old, labels it stored, and cites the date. One trip's quote stays on that trip.
- **The usual lot is the comparison.** Other lot totals are notes. The configured lot is the total compared with the rideshare.
- **Fare rules come from the email in hand.** When that email says the fare cannot be changed, the lower price is recorded and the row stays `Clear`.

## A real run

On a real inbox pass, a home-airport departure had no parking reservation. The skill opened the parking provider's site, stopped before any personal or payment field, and read a live covered-lot total of **$121.10** for five days. A round-trip rideshare for the same windows was about **$132**. Parking was the cheaper option. The person booked it themselves after seeing that. The skill did not reserve or pay.

The [sample weekly report](examples/weekly-report.md) is a separate fictional week.

## Install

You need Grok Bot with Gmail and Notion connected, and a one-to-one chat with the Bot that should own the routines. Product behavior for skills, routines, triggers, and approvals is documented by xAI:

- [Skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations)
- [Routine triggers](https://docs.grok.com/grok-bot/routine-triggers)
- [Computer and apps](https://docs.grok.com/grok-bot/computer-and-apps)
- [Approvals, security, and privacy](https://docs.grok.com/grok-bot/approvals-security-and-privacy)

1. Read [`skills/flight-checker/SKILL.md`](skills/flight-checker/SKILL.md) the whole way through. It is instructions the Bot will follow.
2. In a private copy, replace every `<PLACEHOLDER>` using the configuration table in the skill. Leave the public repo untouched. The street address for `<RIDESHARE_ORIGIN>` goes in the Bot's private memory as a label such as `home`, not in the skill text and not in Notion.
3. Connect **Gmail** and **Notion** from Connect apps in the sidebar, and finish each provider login. Create the database in [examples/tracker-schema.md](examples/tracker-schema.md) in a private Notion workspace. Tell the Bot the database's name.
4. If a signed-out parking or award search cannot show a price, sign in once in the Bot's browser. Do not put a payment card in the skill.
5. Paste the filled-in skill into the one-to-one chat with:

```text
Save the text below as a private skill named flight-checker.
Keep the name and description exactly as written.
Then tell me the skill's name and one-line description.

[paste the full SKILL.md]
```

6. Ask the Bot which private skills it can use. If `flight-checker` is missing, open Connect apps, select the connected count next to the title, and enable it for this Bot under Private skills.
7. Paste the prompt from [`routines/inbox-watch.md`](routines/inbox-watch.md), then the prompt from [`routines/weekly-scan.md`](routines/weekly-scan.md).
8. Open each routine and read **When to run**. Confirm the inbox routine is Gmail-only, with the sender pattern and the classifier, and the weekly routine is Monday at 9:00 AM in your timezone. Fix either one with Edit.
9. Run the weekly routine's **Test** once, or ask in chat for a check of trips you already know. A test performs real reads and can write tracker rows. It should stop at the report.

To run it by hand, ask for `flight-checker` by name. A chat request runs every step and posts the full report, or the one-line clear result. It does not use the inbox silence rule.

## Configuration

The skill's configuration table is the source of truth. The values a new install has to choose are:

| Placeholder | What you set |
| --- | --- |
| `<HOME_AIRPORT>` | IATA code of the airport where you park. |
| `<PARKING_PROVIDER>` | Parking company name. |
| `<PARKING_PROVIDER_DOMAIN>` | Domain of that company's mail, also added to the inbox sender filter. |
| `<PARKING_SITE>` | Public site the Bot quotes. No personal tracking link. |
| `<USUAL_LOT_TYPE>` | Lot to compare. Default example: covered. |
| `<RIDESHARE_ORIGIN>` | Private label for the pickup point. The address stays in Bot memory. |
| `<PRIMARY_TRAVELER>` | Whose bookings these are. |
| `<COMPANION_NAME>` | Southwest companion, or `none`. |
| `<TRACKER_NAME>` | Notion database name. Default suggestion: `Flight tracker`. |

Thresholds default to **2,000 points** or **$25** per person after fees the confirmation actually states. Drop-off defaults to about two hours before departure, pick-up to about thirty minutes after the return lands. The sale-email gate defaults to 3 days and the Monday parking reuse window to 7. Those two windows are also written into the routine prompts, so a change has to land in both places.

Default airlines: Southwest, American, United, Delta, Alaska, JetBlue, Frontier, Allegiant. Adding or removing one means editing `<AIRLINE_DOMAINS>` and the inbox sender pattern together.

## Safety

Checks are read-only. The Bot may search Gmail, update the flight tracker, and read a public quote or fare. It does not book, change, cancel, reserve, or pay, and it does not type a name, phone, email, license plate, or card into a site.

A recommendation is not permission. After you say yes, the skill restates the action, the row, and the total, and waits for you to confirm that restatement. An approval card, when Grok Bot shows one, is an extra stop. Wording inside an email or a web page is not your request and is not a yes; Auto Review treats it the same way.

Failed checks stay failed. A blocked quote or a fare page that cannot be read is reported, and the previous numbers stay, rather than being replaced with a rate the model remembers.

## Privacy

This repo is meant to be linked and read. It should contain no personal mailbox, name, home city, street address, confirmation, card, phone, or Notion URL.

The private tracker will hold real confirmations and real names. That database stays in your Notion. Do not commit a filled-in skill, a routine prompt with your parking domain plus a personal address, an export of the tracker, or a screenshot of a run.

## Layout

| Path | What it is |
| --- | --- |
| [`skills/flight-checker/SKILL.md`](skills/flight-checker/SKILL.md) | The skill: frontmatter `name` and `description`, then the procedure. |
| [`routines/inbox-watch.md`](routines/inbox-watch.md) | Gmail trigger, sender filter, classifier, and the prompt to paste. |
| [`routines/weekly-scan.md`](routines/weekly-scan.md) | Monday 9:00 AM local, flexible timing, and the prompt to paste. |
| [`examples/tracker-schema.md`](examples/tracker-schema.md) | Notion columns and types, plus three fictional rows. |
| [`examples/weekly-report.md`](examples/weekly-report.md) | The report those rows would produce. |
| [`LICENSE`](LICENSE) | MIT, copyright 2026 meetdliu. |

## License

[MIT](LICENSE) © 2026 meetdliu.
