# CS Agent for Claude

A customer success assistant, by a CSM for CSMs.

CS Agent tells you which of your accounts need you today, preps you before customer calls, drafts your call recaps, and checks in at the start, middle and end of your day, all from your own mail, calendar and CRM. It drafts. You approve. Always. Nothing goes to a customer, a teammate or your CRM until you say so.

**[See the demo](https://claude.ai/artifact/GEStSecnNo2M8kUAosvKAz)**: click through a CSM's day with made-up accounts. Nothing to install, and nothing connects to your apps.

This plugin carries CS Agent's know-how into Claude. It has no server, no code and no account of its own. It runs in your own Claude account, with your own connectors.

## What it does

| Skill | What you get |
| --- | --- |
| `cs-agent-setup` | A ten-minute walkthrough: your own copy of the CS Agent page, your connectors, and your scheduled runs |
| `account-priority` | One priority ranking of your accounts, At risk, Watch or On track, with the reasons behind each. Health always comes from your CS platform or CRM |
| `morning-digest` | A short weekday digest: urgent accounts, today's calls, overdue follow-ups, mail that needs you |
| `call-prep` | A one-minute brief before a customer call: who's on it, where the account stands, what happened since last time, and what to cover |
| `call-recap` | A recap, a CRM timeline entry and a follow-up email, drafted from a transcript or your notes |
| `midday-check` | A short weekday look at the afternoon: what changed since the morning and what still needs you |
| `end-of-day` | What you got done, what's still waiting, and where to start tomorrow |
| `background-watch` | An hourly check that drafts a recap after each customer call from its Zoom, call recorder or Google Meet notes, and leaves nudges about new customer activity in mail, Slack, Teams, Drive, Zoom, your CRM and product usage |
| `cs-agent-assistant` | Answers about your accounts in plain language, and drafts that wait for your approval |

## How it works through your day

CS Agent runs as scheduled tasks in your own Claude account, each one you turn on yourself: a morning digest, a midday check, an end-of-day summary, and an hourly background watch for recaps and nudges. Results land on your own copy of the CS Agent page. Scheduled tasks run at most once an hour, so a recap or nudge can arrive up to an hour after the event. While the page is open, it also checks your mail and calendar every few minutes, offers a prep before each customer call and a recap right after it.

Every run uses your own Claude usage. The hourly watch uses the most, and it does nothing outside weekdays 7 AM to 7 PM.

## What you need

- A paid Claude plan: Pro, Max, Ultra, Team or Enterprise
- Gmail and Google Calendar, or Outlook mail and calendar through Microsoft 365 (a work or school account; your Microsoft admin approves the connector once)
- Optional: Slack or Microsoft Teams
- Optional, for automatic recaps: Zoom for Claude (meeting summary or Smart Recording on; your Zoom admin may need to approve the app) a call recorder (Fathom, Fireflies, Granola, Otter.ai or Read AI), or Google Meet transcripts in Google Drive
- Optional: Zendesk or Intercom, to see each account's open support tickets (read-only)
- Optional: Jira (through Atlassian) or Linear, to see open bugs that mention each account (read-only)
- Optional: Confluence, Notion or Google Drive, so chat can answer from your product docs
- Optional: Pendo or PostHog, to see 30 days of product usage on each account (read-only; never part of health, but a big drop raises an account's priority)
- Optional: your CRM or CS platform in Claude's connectors directory. All of them show health from your own health field. Gainsight, HubSpot, Salesforce and Dynamics 365 also show renewals and open work (CTAs, tickets or cases). Pipedrive, Attio, Affinity, Day AI, Nutshell, Zoho CRM, Vitally, Clarify and Close show account names and health for now.

On Team and Enterprise plans, your admin needs artifacts, connectors in artifacts and scheduled tasks turned on.

## Install

**Claude on the web or desktop**

1. Go to Customize, then Plugins, then Add, then Add marketplace.
2. Enter `https://github.com/jaredgeller-hub/cs-agent-plugin` and add it.
3. Install **CS Agent**.

**Claude Code**

```
claude plugin marketplace add jaredgeller-hub/cs-agent-plugin
claude plugin install cs-agent@jaredgeller
```

Then start a new chat and say **"Set up CS Agent."** The setup skill walks you through the rest, including your own copy of the CS Agent page:

CS Agent page: https://claude.ai/artifact/NkqbbBy2J4H5j6b8FDtH9h

## Try it

Three prompts to start with:

1. "Set up CS Agent." Claude checks your plan, gives you the page to copy, lists the connectors to add, and offers to schedule your weekday digest for you to confirm.
2. "Which of my accounts need me most this week, and why?" Claude ranks only the accounts assigned to you, with the reasons for each, such as "Renewal in 24 days" or "No email reply in 9 days."
3. "Write a recap of my call with Acme from this transcript." Claude drafts the recap, a CRM timeline entry and an optional follow-up email. Nothing is logged or sent until you approve.

## How it ranks your accounts

CS Agent never calculates a health score. Health comes from one source, the health score in your CS platform or CRM, and it's shown exactly as that system has it.

What CS Agent does calculate is priority: where to spend your time. Each account gets points for an upcoming renewal (up to 30), customer silence (up to 30), a drop in product usage (up to 20), health your system marks red or yellow (up to 20) and open high or medium priority tickets (up to 20). 60 or more is At risk, 30 or more is Watch. The full rules are in `skills/account-priority/SKILL.md`.

## Your data

- **What it reads:** only what your own connectors return to Claude, signed in as you: your mail, your calendar, your CRM or CS platform, your product usage app, and meeting transcripts if you connect them. It only shows accounts assigned to you, and shows nothing if it can't confirm which those are.
- **What it sends:** nothing on its own. Every email, Slack or Teams message and CRM change is a draft until you approve it. Save draft puts an email in your Gmail or Outlook drafts and copies a chat message for you to paste. If you turn on "Let CS Agent write and send on your behalf", Approve and send sends it through your own connector, as you.
- **Where it's kept:** in your own Claude account and your own copy of the CS Agent page. The plugin's author never sees or receives your data. There is no CS Agent server.
- **Who it's for:** people at work, 18 and older.

Full privacy policy: [PRIVACY.md](PRIVACY.md).

## License

The plugin is free under the [MIT License](LICENSE). Jared Geller is its author.

The self-hosted CS Agent app is a separate project under the PolyForm Small Business license. For a commercial license to self-host it, contact hello@jared-geller.com.

## Report an issue or request a feature

CS Agent is a side project, built by a CSM for CSMs. If something breaks or you'd like it to do more, tell me with this short form, no sign-in needed:

**[Report an issue or request a feature](https://docs.google.com/forms/d/1GQhMZa58_Hof55yTPE_CaF8QIMDwlYI76I4uS-xJy1U/viewform)**

I look at every report as soon as I can, but there's no set timeline for fixes. Problems that many people run into move to the top of the list. If the form doesn't work for you, email hello@jared-geller.com.
