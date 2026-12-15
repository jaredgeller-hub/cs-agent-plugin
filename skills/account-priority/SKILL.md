---
name: account-priority
description: CS Agent's priority rules for ranking a CSM's accounts (renewal timing, customer silence, the health their own CRM or CS platform shows, open tickets) into At risk, Watch and On track, and the rule that health always comes from that one source, never from a calculation. Use whenever CS Agent shows health, ranks accounts, writes a digest, or answers which accounts need the CSM most.
---

# Account priority

CS Agent ranks accounts the same way everywhere: in the morning digest, in chat, and on the CS Agent page. Use these rules exactly, so a CSM never sees two different rankings for the same day.

Priority is CS Agent's own ranking of where the CSM should spend time. It is not a health score, and you never call it one.

## Health comes from one source

An account's health comes from a single place: the health score in the team's CS platform (such as Gainsight, Vitally or Planhat), or in their CRM when they keep it there (such as a HubSpot health score property). Use the field the CSM confirmed on the CS Agent page, or ask them once which field holds it.

- Show health exactly as that system has it, in its own words, with its source: "Current Score 72, Good (Gainsight)" or "Health status: At-risk (HubSpot)".
- Never calculate, estimate, convert or adjust a health score. Never build one from NPS, CSAT, product usage, billing, tickets or email, and never let that data change the health you show. That data can add priority points or context only.
- If their system has no health score, say so. Never make one up.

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
| No product use in more than 14 days (Pendo or PostHog) | 20 |
| Otherwise, product usage down 50% or more from the 30 days before | 20 |
| Otherwise, product usage down 20% to 49% from the 30 days before | 10 |
| Health is red in their CS platform or CRM | 20 |
| Health is yellow in their CS platform or CRM | 10 |
| One or more high or urgent priority open tickets (CRM tickets, Salesforce cases, Zendesk or Intercom) or follow-ups | 20 |
| Otherwise, one or more medium priority open tickets or follow-ups | 10 |

Product usage comes from Pendo, PostHog or both, when the CSM connects them (with both, only the bigger drop counts, once), and only for accounts matched there. It never changes health. An account with no usage matched gets no usage points, because no match doesn't prove the customer stopped using the product. Usage down means events in the last 30 days compared with the 30 days before.

"No reply from the customer" means the CSM, or someone on the CSM's team, wrote to a contact at the account and that contact hasn't written back. Count the days since the CSM's last unanswered message. On the CS Agent page this comes from the CSM's own mail: for up to 25 accounts with an email domain, it looks at the last 60 days of mail to and from that domain. The page keeps only the domain and the day count, never the mail. Without a domain, an account gets no silence points.

## Bands

- **At risk:** 60 or more
- **Watch:** 30 to 59
- **On track:** under 30

Sort by score, highest first. On a tie, the sooner renewal goes first. If neither has a renewal date, sort by name.

## Drivers

Every score comes with the plain reasons behind it, in this order, so the CSM can see why an account ranks where it does:

- "Renewal in N days" (when under 90 days)
- "No email reply in N days" (when more than 3 days)
- "No product use in N days (Pendo)" or "Product usage down N% (PostHog)"
- "Health <value> in <source>", such as "Health 40 (Poor) in Gainsight", when health is red or yellow
- "N high-priority open tickets"

## Red, yellow or green

Health adds priority points only when the source itself marks it: its own color (such as a Gainsight scorecard color), or its own label that plainly means red, yellow or green (such as Poor, At risk, Average, Needs attention, Good, Healthy). If it gives only a number with no color or label, add no health points and show the number with its source. Never turn a number into a color yourself.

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
2. Otherwise the highest-priority account: "Start with <Account>."
3. With nothing At risk and calls today: "Nothing is on fire. Your calls are the main event today."
4. With nothing At risk and no calls: "A quiet day. Good time to get ahead on renewals."

These rules match CS Agent's open-source app, where they live in its signal detector, so a CSM moving between the app and Claude sees the same ranking.

In Salesforce, the renewal date is the close date of the nearest open opportunity whose type or name says renewal. Other open opportunities, like new business or upsells, aren't renewals and add no points. Dynamics 365 has no standard renewal type, so there only an open opportunity whose name says renewal counts.
