# Routine: Flight inbox

Event trigger. Airline and airport-parking mail is classified, then a narrow slice of [flight-checker](../skills/flight-checker/SKILL.md) runs. The routine stays quiet when the mail does not change a decision.

Gmail is the only trigger. Grok Bot does not allow a Gmail trigger to share a routine with a schedule or another app.

## Trigger

| | |
| --- | --- |
| Type | Gmail |
| Account | `<MAILBOX>`, the Gmail account connected to the Bot |
| Other triggers | None |
| Sender filter | The host of the From address matches the pattern below, case-insensitive, subdomains included |

Apply the pattern to the sender's domain, the host after `@`. Do not widen it to a subject keyword.

```text
(^|\.)((southwest|aa|united|delta|alaskaair|jetblue|flyfrontier|allegiantair)\.com|<PARKING_PROVIDER_DOMAIN>)$
```

`reservations.southwest.com` matches. `notaa.com` does not match `aa.com`. Replace `<PARKING_PROVIDER_DOMAIN>` with the parking company's domain before saving the routine. If parking mail is out of scope, delete the `|<PARKING_PROVIDER_DOMAIN>` alternative rather than leaving the placeholder in the live filter.

Keep the airline list identical to `<AIRLINE_DOMAINS>` in the skill. Adding an airline means editing both.

## Classifier

The sender filter is not enough. Promo mail shares those domains with real reservations. Grok Bot can check each event against a description before the run starts. Use this description:

> A booking or e-ticket, a schedule change or other change to a booked flight, a cancellation, a parking reservation (including a change or cancellation of one), or a fare or points sale from an airline already being tracked. Not a survey, a credit-card pitch, a newsletter that is not a sale, a hotel or car cross-sell, a trip-rating request, a password reset, or mail about a trip already flown.

Events that fail this description do not start a run.

## What a run does

**Booking, change, cancellation, or parking reservation**

- Steps 1 and 2.
- Step 3 only when an upcoming departure from `<HOME_AIRPORT>` still has Parking `MISSING` after step 2. Quote live. Do not set `reuse_parking_comparison_if_newer_than_days`.
- Do not run step 4. Sale mail is the fare path; a booking is not.
- `quiet_if_clear: true`, and `lead_with: this-message`.

A cancellation still runs steps 1 and 2 so the row becomes `Canceled` and coverage is recomputed. Step 3 does not quote a trip that is no longer an upcoming home-airport departure.

**Fare or points sale**

- Do not sync, and do not quote parking.
- Step 4 for that airline only, with the skill's sale-email age gate (`<FARE_SALE_MAX_AGE_DAYS>`, default 3). The gate looks at the newest Last fare check on that airline's upcoming rows. On the cutoff date or later, skip the re-price and send no message.
- `quiet_if_clear: true`.

Needs attention is defined in the skill. A clean new booking that is already covered produces no chat message. The Monday routine is what proves a quiet week; this routine's proof is the mail that woke it.

## Prompt

Fill the two placeholders, then send this in a one-to-one chat with the Bot that should own the routine.

```text
Set up a routine on this Bot named "Flight inbox".

When to run: Gmail on my connected mailbox, and no other trigger.
Sender filter, applied to the sender's domain, case-insensitive, subdomains included:

(^|\.)((southwest|aa|united|delta|alaskaair|jetblue|flyfrontier|allegiantair)\.com|<PARKING_PROVIDER_DOMAIN>)$

Classifier, checked before a run starts: booking or e-ticket, schedule change or other change to a booked flight, cancellation, parking reservation (including a change or cancellation of one), or a fare or points sale. Skip surveys, credit-card offers, newsletters that are not a sale, hotel or car cross-sell, trip-rating requests, password resets, and mail about a trip already flown.

Instruction: Use the flight-checker skill.

- If the message is a booking, change, cancellation, or parking reservation, run steps 1 and 2. Run step 3 only when an upcoming departure from <HOME_AIRPORT> still has parking MISSING. Quote live. Do not reuse a stored parking comparison. Do not re-price fares.
- If the message is a fare or points sale, skip steps 1 to 3. Run step 4 for that airline only when its newest fare check is missing or earlier than today minus 3 calendar days. If that check is on the cutoff date or later, stop with no message.
- Stay quiet when nothing needs attention. Something needs attention when a future trip was canceled, a future flight's time changed, companion coverage is MISSING, parking is MISSING, a rebook is flagged, or a check you were supposed to finish did not finish.
- Read only on the web. You may update the Flight tracker in Notion. Do not book, reserve, cancel, pay, send mail, or enter personal or payment details.

After you save it, show me When to run in your own words and the instruction you stored. Gmail should be the only trigger.
```

## Check after saving

Open the routine and read **When to run** (on the phone, **Schedule**).

- It names Gmail and `<MAILBOX>`.
- It is the routine's only trigger.
- The sender pattern is the one above, with a real parking domain or with that alternative removed.
- The classifier text is present, so a newsletter from an airline domain does not start a run.
- The instruction points at the `flight-checker` skill and keeps purchases behind a yes.

Triggers fire for mail that arrives after the routine exists. A test performs real reads and can update the tracker. Use a message you already understand. The test must not reserve parking or touch a booking.
