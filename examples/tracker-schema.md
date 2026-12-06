# Flight tracker schema

Sample Notion database for [flight-checker](../skills/flight-checker/SKILL.md). Create it in a private Notion workspace and tell the Bot its name (`<TRACKER_NAME>`, suggested title `Flight tracker`). The skill refers to that name. It never needs the database URL or page id, and those do not belong in this repo.

One row is one direction of one trip. A round trip is two rows.

The rows at the bottom are fiction, written so the [sample weekly report](weekly-report.md) has a tracker behind it. They are not a real itinerary.

## Properties

### Identity and status

| Property | Notion type | Values | Notes |
| --- | --- | --- | --- |
| Trip | Title | free text | Short label, e.g. `HOME to DEN`. |
| Status | Status | `Upcoming`, `Completed`, `Canceled` | Flown rows stay, with Status `Completed`. Canceled rows stay too. |
| Airline | Select | `Southwest`, `American`, `United`, `Delta`, `Alaska`, `JetBlue`, `Frontier`, `Allegiant` | Add a carrier only when you also add its domain to the skill and the inbox filter. |
| Confirmation | Text | free text | Private. The sample uses fake codes. |
| Travelers | Text | free text | Names as they appear on that confirmation. |

### Itinerary

| Property | Notion type | Notes |
| --- | --- | --- |
| Flight | Text | One flight number. The other direction is another row. |
| From | Text | Departure IATA code. |
| To | Text | Arrival IATA code. |
| Departs | Date | Include time. Local to the departure airport. |
| Arrives | Date | Include time. Local to the arrival airport. |

### Fare

| Property | Notion type | Values | Notes |
| --- | --- | --- | --- |
| Fare type | Text | as printed on the confirmation | Do not rename it to a cabin the airline did not sell. |
| Paid with | Select | `Points`, `Cash` | There is no mixed unit. |
| Paid per person | Number | plain number, not a currency format | Points and cash share this column. The unit is Paid with. A dollar format would display points as money. |
| Last fare check | Date | date | Newest successful re-price of this row. The sale-email gate reads it. |
| Current fare | Number | plain number | Same unit as Paid with. Per person. |
| Savings per person | Number | plain number | Paid minus current, after a change fee the email actually states. |
| Rebook | Select | `Flag`, `Clear` | Empty means not checked yet. `Clear` means checked and not an action. `Flag` means the saving meets the threshold and the confirmation says the fare can be changed. |

### Companion Pass

| Property | Notion type | Values | Notes |
| --- | --- | --- | --- |
| Companion | Select | `Yes`, `MISSING`, `N/A` | Southwest only. Every other airline is `N/A`. |
| Companion confirmation | Text | free text | The companion's own confirmation. Empty unless Companion is `Yes`. |

### Parking and rideshare

Parking columns are filled on the row that departs `<HOME_AIRPORT>`. The return row sets Parking to `N/A` and leaves the rest empty.

| Property | Notion type | Values | Notes |
| --- | --- | --- | --- |
| Parking | Select | `Yes`, `MISSING`, `N/A` | `Yes` only when a reservation covers departure through return. |
| Parking order | Text | free text | The provider's order number. |
| Parking lot | Text | free text | Lot type on the reservation, or the lot that was quoted. |
| Parking start | Date | date | |
| Parking end | Date | date | |
| Parking quote | Number | dollar | Total with taxes and fees. Empty until step 3 runs. |
| Rideshare estimate | Number | dollar | The round-trip figure step 3 actually compared. |
| Estimate method | Select | `Sum of one-ways`, `One-way doubled`, `Quoted round trip` | Which of the three rideshare constructions produced the estimate. |
| Quote source | Text | free text | Name of the parking result and the rideshare source. No personal link. |
| Quote checked | Date | date | When those totals were read. A reused weekly comparison cites this date. |
| Ground recommendation | Select | `Park`, `Rideshare`, `Same` | Empty when Parking is `Yes` or `N/A`. |

### Notes

| Property | Notion type | Notes |
| --- | --- | --- |
| Notes | Text | One line: a previous departure time, a weak match, another lot's total, or an incomplete check. Not an email body. |

Do not add properties for a street address, a phone number, a card, a mailbox address, or a Notion URL.

## Fictional rows

**HOME → DEN, Casey Example.** Southwest, confirmation `EXSW01`, flight `WN100`. Departs `<HOME_AIRPORT>` 8 July 2026 08:10, arrives DEN 09:35. Travelers: Casey Example. Wanna Get Away, Points, paid 8,000 per person. Companion `MISSING` (Riley Example has no separate confirmation). Parking `MISSING`. Covered-lot quote $110, rideshare $164 via `Sum of one-ways`, Ground recommendation `Park`, Quote checked 6 July 2026. Last fare check 6 July 2026, current fare 5,400 points, savings 2,600, Rebook `Flag`.

**DEN → HOME, Casey Example.** Southwest, confirmation `EXSW01`, flight `WN200`. Departs DEN 12 July 2026 14:40, arrives `<HOME_AIRPORT>` 15:50. Notes: `Was 13:55`. Wanna Get Away, Points, paid 7,600. Companion `MISSING`. Parking `N/A`. Last fare check 6 July 2026, current fare 7,000 points, savings 600, Rebook `Clear`.

**HOME → ORD, Casey Example and Riley Example.** American, confirmation `EXAA01`, flight `AA100`. Departs `<HOME_AIRPORT>` 20 July 2026 11:00, arrives ORD 14:20. Main Cabin, Cash, paid 180 per person. Companion `N/A` because this is not Southwest. Parking `Yes`, order `EXPARK1`, lot Covered, 20 July through 23 July 2026. Last fare check 6 July 2026, current fare 170, savings 10, Rebook `Clear`.

`EXSW01`, `EXAA01`, `EXPARK1`, `WN100`, `WN200`, and `AA100` are placeholder codes, not reservations. `<HOME_AIRPORT>` stays a placeholder on purpose.
