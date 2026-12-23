---
name: results-check
description: Summarise how a Replyinger account is doing, with DMs sent, new leads, link clicks and the best and weakest automations. Use when the user asks for their Replyinger numbers, leads, results, clicks, or a weekly or monthly report.
---

# Check the results

This only reads. It changes nothing.

1. Call `get_account_overview` for the last 30 days: DMs sent, runs, completion rate, live automations, contacts and leads.
2. Call `list_automations` and compare each one's numbers. For the best one and the weakest live one, call `list_link_insights` to see how many people opened the link.
3. For leads, call `list_leads` for the latest few, or `list_contacts` with `has: "lead"` to page through more. Show contact details only when the user asked for them.

## Report it

- Start with one sentence that answers the question.
- Then a short table: automation, status, runs, DMs sent, leads, people who opened the link.
- End with at most two suggestions, each tied to a number in the table.

Say which period each number covers. The overview and automation numbers are the last 30 days, while contacts and leads are all time. Replyinger has no ready-made weekly view, so if the user asks for a week, use the daily numbers from `get_automation_activity` and say so. With few runs, say it is too early to judge.
