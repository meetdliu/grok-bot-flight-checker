# Sample weekly report

Fiction. This is the Monday report [Flight week](../routines/weekly-scan.md) would post for the rows in [tracker-schema.md](tracker-schema.md). Names, codes, prices, and the destination airports are made up. `<HOME_AIRPORT>` is configuration, not a city.

The scan date is Monday 6 July 2026. The Southwest return time was updated in step 1 before the parking window was built, so the quote uses the new arrival.

---

Flight check for Monday 6 July 2026.

**Rebook**

- Southwest `EXSW01`, `<HOME_AIRPORT>` → DEN, `WN100`, 8 July. Paid 8,000 points per person, Wanna Get Away. The airline's own site, searched as a one-way this morning, shows 5,400 points in the Wanna Get Away column. Saving 2,600 points per person, above the 2,000-point flag. Change rule quoted from the confirmation email: this fare can be changed, and a change does not carry the companion ticket. Riley Example's separate confirmation would have to be booked again after a rebook. Nothing was changed.

**Companion**

- Riley Example has no separate confirmation on `WN100` (8 July) or `WN200` (12 July). Companion is `MISSING` on both. American `AA100` is `N/A`.

**Parking**

- `<HOME_AIRPORT>` on 8 July, returning 12 July, has no reservation.
- Live covered-lot quote, drop-off 06:10 (two hours before departure) through pick-up 16:20 (thirty minutes after the 15:50 landing): $110 with taxes and fees.
- Rideshare, signed-out estimator: $78 at the departure window and $86 at the return window, summed to $164. Method: Sum of one-ways. Checked 6 July 2026.
- Recommendation: park. The covered lot is $54 under the rideshare round trip.
- The American trip on 20 July already has parking `EXPARK1` (covered, through 23 July). No quote.

**Schedule**

- `WN200` on 12 July now departs 14:40 and arrives 15:50. The tracker had a 13:55 departure. The row is updated.

**Recorded, not flagged**

- `WN200` is 600 points under what was paid, below the 2,000-point flag.
- `AA100` is $10 per person under the $180 cash fare, below the $25 flag.

Nothing was booked, changed, canceled, reserved, or paid.

---

## When the week is clear

If companion coverage, parking, and fares need no decision and no check failed, Flight week sends one line and nothing else:

```text
Flight check: nothing needs attention.
```

## What the inbox routine would have done with this week

The inbox routine does not post this digest.

- A Southwest booking mail that synced into covered rows, with no time change, would end in silence.
- A sale email for Southwest, with Last fare check on 6 July, would end in silence through 9 July because the airline's newest check is not older than three days.
- Mail that revealed the missing companion ticket or the missing parking would post those items and stay quiet about the rest. The parking quote would be live even if some other trip had been quoted the day before.
