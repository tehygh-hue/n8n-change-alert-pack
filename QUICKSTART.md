# QUICKSTART — Free Starter Pack (2 n8n workflows)

Two working n8n workflows that put U.S. regulatory and recall changes on your Slack.
Free starter pack — full 12-workflow Pro Pack ($19): waitlist https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1 (checkout opening soon)

## What's in this ZIP

| File | Trigger | What it does |
| --- | --- | --- |
| `workflows/free/01_federal-register-daily-change-alert.json` | Daily 08:00 (Asia/Seoul) | Pulls significant Federal Register rules / proposed rules through the live Federal Register Change Monitor Apify actor and posts a Slack digest. |
| `workflows/free/02_us-recall-daily-new-alert.json` | Daily 09:00 (Asia/Seoul) | Pulls only-new recalls from openFDA food/drug/device + CPSC + NHTSA through the live US Recall Monitor Apify actor and posts a severity-ranked Slack alert. |

## Install in 3 steps

1. **Import** — In n8n open **Workflows → Add workflow → Import from File** and select both JSON files. Save each workflow. (n8n 1.x; core `n8n-nodes-base.*` nodes only, no community nodes.)
2. **Credentials** — Create and attach:
   - **Query Auth** (`httpQueryAuth`) named `Apify API Token (Query Auth)`: **Name** = `token`, **Value** = your Apify API token (`apify_api_…`). Free Apify signup needs no card; beyond the free monthly allowance the actors bill per event (Federal Register $0.003/run + $0.0015/doc · US Recall $0.002/run + $0.0018/recall).
   - **Slack OAuth2 API** (`slackApi`) for your workspace.
   - Open each node showing "Credential not set" and pick the credential you created (the `pack-cred-*` ids in the JSON are placeholders by design — no secrets are stored in any file).
3. **Config → Activate** — Open the `Config` node in each workflow and set:
   - F1: `slackChannel` (e.g. `#regulatory-alerts`), `lookbackHours`, `maxItemsToShow`
   - F2: `slackChannel`, `lookbackDays`
   Then click **Active** and run **Execute workflow** once to test.

## Requirements

- n8n 1.x (Cloud, self-hosted or desktop)
- Apify account + API token (free signup, no card)
- Slack workspace where you can add the n8n Slack app (swap the Slack node for email if you prefer)
- No API keys for FederalRegister.gov / openFDA / CPSC / NHTSA — the live Apify actors wrap those public sources.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Credential not set" / "Credential with ID … not found" | Open the node → select the credential you created in Step 2 (ids are placeholders). |
| Apify HTTP node returns 401 | Query Auth credential must have **Name** `token` (lowercase) and **Value** = your Apify API token. |
| Apify returns an empty array | Normal when nothing changed. |
| Slack node "channel not found" | `channelId` is a channel-name lookup — use a channel the bot is a member of, or switch to channel ID mode. |

## Upgrade — Pro Pack ($19)

The full **Compliance & Change-Alert Automation Pack** adds 10 more production workflows (delay & correction radar, comment-deadline countdown, RIN watchlist briefing, SKU batch recall screening, watched brands, weekly compliance digest, Hacker News monitor, Mastodon monitor, arXiv + PubMed AI summary digest, Pipedream export audit webhook), plus the full README, manifest and validation reports:

**Waitlist (checkout opening soon): https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1**

Agency License (unlimited client projects, $49): same waitlist — https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1

---

*Independent product. Not affiliated with n8n, Apify, the U.S. Government, FDA, CPSC, NHTSA, arXiv or NCBI. Informational only — not legal or compliance advice.*
