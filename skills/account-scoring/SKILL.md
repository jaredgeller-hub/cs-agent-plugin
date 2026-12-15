---
name: account-scoring
description: CS Agent's urgency rules for ranking a CSM's accounts (renewal timing, customer silence, CRM health, open tickets) into At risk, Watch and On track. Use whenever CS Agent ranks accounts, writes a digest, or answers which accounts need the CSM most.
---

# Account scoring

CS Agent ranks accounts the same way everywhere: in the morning digest, in chat, and on the CS Agent page. Use these rules exactly, so a CSM never sees two different rankings for the same day.

Score only the accounts assigned to the CSM, as the cs-agent-assistant skill describes. Never score accounts you can't confirm are theirs.

## The score

Start each account at 0 and add points. Each line adds points once.

| Signal | Points |
| --- | --- |
| Renewal in under 30 days | 30 |
| Renewal in 30 to 59 days | 20 |
| Renewal in 60 to 89 days | 10 |
| No reply from the customer for more than 14 days | 30 |
| No reply from the customer for 8 to 14 days | 20 |
| No reply from the customer for 4 to 7 days | 10 |
| CRM health is red | 20 |
| CRM health is yellow | 10 |
| One or more high or urgent priority open tickets or follow-ups | 20 |
| Otherwise, one or more medium priority open tickets or follow-ups | 10 |

"No reply from the customer" means the CSM, or someone on the CSM's team, wrote to a contact at the account and that contact hasn't written back. Count the days since the CSM's last unanswered message.

## Bands

- **At risk:** 60 or more
- **Watch:** 30 to 59
- **On track:** under 30

Sort by score, highest first. On a tie, the sooner renewal goes first. If neither has a renewal date, sort by name.

## Drivers

Every score comes with the plain reasons behind it, in this order, so the CSM can see why an account ranks where it does:

- "Renewal in N days" (when under 90 days)
- "No email reply in N days" (when more than 3 days)
- "Health score declining (red)" or "Health score concerning (yellow)"
- "N high-priority open tickets"

## Health in each app's own words

Use the health color or status the CRM itself gives: a Gainsight score color, a HubSpot health property, a Vitally or Planhat status. Show it in the app's own words with its source, such as "Overall Score 72 (Gainsight)" or "Health: Green (Planhat)".

Never convert one app's number into another scale. If the app gives only a number with no color or status, add no health points and show the number with its source.

## Missing data

When a value isn't in the CSM's data, it adds 0 points and shows as "not found". Never guess a renewal date, a health color or a ticket priority. If a whole source couldn't be read, say which one, so the CSM knows the score is partial.

## Recommended next step

Give each At risk or Watch account one suggested next step, taken from its strongest signal, in this order:

1. Customer silence: "Reach out to <contact>, no reply in N days", adding "renewal in N days" when the renewal is under 90 days. If the CSM has a call with that account today: "Worth raising the N-day silence from <contact> on today's call."
2. An overdue follow-up or CTA: "Finish the overdue follow-up: <title>."
3. No product logins (when the CS platform shows them) for more than 14 days: "No logins in N days, worth a check-in."

## Where to start today

The one-line focus for the day is, in order:

1. An At risk account the CSM meets today: "<Account> is your top priority today (renews in N days)."
2. Otherwise the highest-scoring account: "Start with <Account>."
3. With nothing At risk and calls today: "Nothing is on fire. Your calls are the main event today."
4. With nothing At risk and no calls: "A quiet day. Good time to get ahead on renewals."

These rules match CS Agent's open-source app, where they live in its signal detector, so a CSM moving between the app and Claude sees the same ranking.
