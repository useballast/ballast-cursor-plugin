---
name: ballast-outreach
description: >-
  Manage cold email outreach in Ballast over MCP: inspect campaign analytics,
  read and reply to Unibox threads, check SPF/DKIM/DMARC domain health,
  manage lead lists and suppressions, and draft sequences safely. Use when the
  user mentions Ballast, cold email campaigns, Unibox replies, or domain DNS
  deliverability checks.
---

# Ballast Outreach Workflow

Use the `ballast` MCP server to inspect and operate the user's connected Ballast workspace.

## Core Guardrails

1. **Never bypass two-step confirmation.** Destructive or sending actions (`launch_campaign`, `send_reply`, `import_leads`, `add_suppressions`) return a preview/confirmation token first. Always show the user the exact summary (lead count, mailboxes, recipients, or email body) and wait for explicit approval before calling the tool again to confirm.
2. **Respect what Ballast does not do.** Ballast does not scrape contact emails or send one-off emails to arbitrary addresses outside a campaign or an existing reply thread. Do not invent email addresses or lead data.
3. **Check domain health before launching.** Before helping launch a new campaign, run `check_domain` or `get_launch_checklist` so SPF, DKIM, DMARC, MX, and blacklist issues are caught early.

## Common Workflows

### 1. Campaign Performance & Analytics
- Call `get_overview` for 30-day workspace totals (sent, replies, positive replies, bounces).
- Call `list_campaigns` and `get_campaign_stats` / `get_campaign_analytics` for campaign-level breakdowns.

### 2. Reading & Answering Replies (Unibox)
- Call `get_inbox_filters` and `list_threads` to filter replies by intent (`Interested`, `Meeting booked`, `Out of office`, `Not interested`).
- Call `get_thread` before drafting a reply so tone and thread context match.
- Use `label_thread` to classify replies, and `send_reply` only after the user approves the exact reply text.

### 3. Building a Draft Campaign Safely
- Verify available senders with `list_mailboxes` and `list_domains` (or `check_domain` on a sending domain).
- Check lead lists with `list_lead_lists` / `list_leads`, or import a user-provided list with `import_leads`.
- Create the campaign (`create_campaign`), attach steps (`set_sequence` or `write_sequence`), attach leads (`add_leads_to_campaign`), and call `preview_campaign` to render the first email for a real lead before asking to launch.
