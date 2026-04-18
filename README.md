# Gmail → AI Summary → Daily Digest

A production-ready [n8n](https://n8n.io) workflow that reads your Gmail inbox every morning, summarizes every unread thread with Claude, and sends you a single digest email so you can triage your day in 30 seconds instead of 30 minutes.

> Part of my Fiverr gig series — demo workflows that show what I build.
> Need something like this, custom? → [Order on Fiverr](https://www.fiverr.com/bigloudshop/build-you-a-custom-n8n-automation-to-save-you-hours-of-manual-work)

---

## What it does

```
┌──────────────┐    ┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│  Cron 8am    │──▶ │ Gmail Fetch │──▶ │ Claude Sum.  │──▶ │ Digest Email │
│  Mon–Fri     │    │ unread 24h  │    │ one-per-thrd │    │ to yourself  │
└──────────────┘    └─────────────┘    └──────────────┘    └──────────────┘
```

- Runs at 8:00 AM every weekday
- Grabs every unread Gmail thread from the last 24 hours
- Passes each thread through Claude (or OpenAI — swap the model node) with a "give me the 1-sentence point + any action needed" prompt
- Compiles everything into a single HTML email with threads grouped by urgency
- Drops it in your inbox. Marks originals as read if you want (toggle in workflow).

## Why it's useful

- Cuts morning email triage from 30 min to 3 min
- Never miss a message buried under newsletters
- Works with shared inboxes too (info@, support@, hello@)
- Zero ongoing SaaS cost — your own Gmail + your own API key

## Import + setup

1. In your n8n instance: **Workflows → Import from File** → pick `workflow.json`
2. Set credentials on these nodes:
   - **Gmail (OAuth2)** — create a Google Cloud project + OAuth client, paste into n8n's Gmail credential
   - **Anthropic Claude (API key)** — paste into n8n's HTTP node auth header (or install the official Anthropic node from the community)
3. Open the **Schedule Trigger** node and adjust the cron if you don't want 8am ET
4. Open the **Send Email** node and set the recipient to your own address
5. Click **Execute Workflow** once to test, then toggle **Active** on

## Required credentials

| Service | What you need | How to get it |
|---|---|---|
| Gmail | OAuth2 token | [Google Cloud Console](https://console.cloud.google.com) → create project → enable Gmail API → OAuth client (Web) → paste redirect URI from n8n |
| Anthropic | API key | [console.anthropic.com](https://console.anthropic.com) → Settings → API Keys |

Both have free tiers that cover personal use.

## Run cost

- Gmail: free
- Claude Haiku @ ~$0.25 per million tokens: typically under **$0.02 per digest** for someone with 20–50 emails

## Variations I've built for clients

- Slack instead of email (posts to a `#morning-inbox` channel)
- Filter by sender or label (only boss + customers)
- Separate digest per email label (work vs personal)
- Adds emoji priority markers (🔥 urgent, ✅ informational, 👀 FYI)

If you want any of these — or something completely different — drop me a message on [my Fiverr gig](https://www.fiverr.com/bigloudshop/build-you-a-custom-n8n-automation-to-save-you-hours-of-manual-work) and we'll scope it.

## License

MIT — use, fork, remix freely.
