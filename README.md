# CS Agent for Claude

A customer success assistant, by a CSM for CSMs.

CS Agent tells you which of your accounts need you today, writes your weekday morning digest, and drafts your call recaps, all from your own mail, calendar and CRM. It drafts. You approve. Always. Nothing goes to a customer, a teammate or your CRM until you say so.

This plugin carries CS Agent's know-how into Claude. It has no server, no code and no account of its own. It runs in your own Claude account, with your own connectors.

## What it does

| Skill | What you get |
| --- | --- |
| `cs-agent-setup` | A ten-minute walkthrough: your own copy of the CS Agent page, your connectors, and your weekday digest |
| `account-priority` | One priority ranking of your accounts, At risk, Watch or On track, with the reasons behind each. Health always comes from your CS platform or CRM |
| `morning-digest` | A short weekday digest: urgent accounts, today's calls, overdue follow-ups, mail that needs you |
| `call-recap` | A recap, a CRM timeline entry and a follow-up email, drafted from a transcript or your notes |
| `cs-agent-assistant` | Answers about your accounts in plain language, and drafts that wait for your approval |

## What you need

- A paid Claude plan: Pro, Max, Ultra, Team or Enterprise
- Gmail and Google Calendar, or Outlook mail and calendar through Microsoft 365 (a work or school account; your Microsoft admin approves the connector once)
- Optional: Slack or Microsoft Teams
- Optional: Pendo or PostHog, to see 30 days of product usage on each account (read-only; never part of health, but a big drop raises an account's priority)
- Optional: your CRM or CS platform in Claude's connectors directory. All of them show health from your own health field. Gainsight and HubSpot also show renewals and open work. Pipedrive, Attio, Affinity, Day AI, Nutshell, Zoho CRM, Vitally and Clarify show account names and health for now.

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

The self-hosted CS Agent app is a separate project under the PolyForm Small Business license. For a commercial license to self-host it, contact hello@alwaison.com.

## Questions and issues

Open an issue in this repository.
