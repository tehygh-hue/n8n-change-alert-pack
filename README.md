# Compliance & Change-Alert — n8n Workflow Pack

**Free starter pack (2 workflows) + Pro Pack (10 more workflows)** that turn official U.S. regulatory, recall, research and tech-signal data into scheduled Slack / email / webhook alerts — wired to live, maintained Apify Actors and REST APIs (no scraper to babysit, no API keys for the government data sources).

- 🆓 **Free Starter Pack** — 2 workflows in [`workflows/free/`](workflows/free/) (this repository, free to use)
- ⚡ **Pro Pack — $19** (all 12 workflows, README, manifest, validation reports) — **waitlist: https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1** (checkout opening soon)
- 🏢 **Agency License — $49** (unlimited client projects) — **waitlist: https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1**
- 🗂 **Full catalog:** https://tehygh-hue.github.io/b2b-api-mcp-hub/

![Compliance & Change-Alert — 12 Production n8n Workflows](covers/cover-pro.png)

> Independent product. Not affiliated with n8n, Apify, the U.S. Government, FDA, CPSC, NHTSA, arXiv or NCBI. Informational only — not legal advice.

---

## What's in this repository (free)

| # | File | Trigger | Live data source | Action |
| --- | --- | --- | --- | --- |
| F1 | [`workflows/free/01_federal-register-daily-change-alert.json`](workflows/free/01_federal-register-daily-change-alert.json) | Daily 08:00 | Apify `ecru_jaguar/federal-register-change-monitor` (significant RULE / PRORULE) | Slack digest |
| F2 | [`workflows/free/02_us-recall-daily-new-alert.json`](workflows/free/02_us-recall-daily-new-alert.json) | Daily 09:00 | Apify `ecru_jaguar/us-recall-monitor` (FDA food/drug/device + CPSC + NHTSA, `onlyNew`) | Slack alert |

Setup steps, credentials and Config fields are in **[QUICKSTART.md](QUICKSTART.md)**. In short:

1. **Import** the JSON files into n8n (Workflows → Add workflow → Import from File). n8n 1.x, core `n8n-nodes-base.*` nodes only.
2. **Credentials** — add an Apify API token as a **Query Auth** credential (`token` = `apify_api_…`) and a **Slack OAuth2** credential; attach them to the nodes showing "Credential not set". The `pack-cred-*` ids in the JSON are placeholders — no secrets are stored in any file.
3. **Config** — open the `Config` node (`slackChannel`, `lookbackHours`/`lookbackDays`, `maxItemsToShow`), then activate and run once to test.

Requirements: n8n 1.x (Cloud, self-hosted or desktop) · Apify account + API token (free signup, no card; Free plan monthly allowance, then pay-per-event: Federal Register $0.003/run + $0.0015/doc · US Recall $0.002/run + $0.0018/recall) · a Slack workspace where you can add the n8n Slack app.

## The full pack — 12 production n8n workflows ($19)

The Pro Pack adds 10 more import-ready workflows (all wired to live endpoints) plus the full README, manifest and validation reports:

| # | Workflow | Trigger | Live source → action |
| --- | --- | --- | --- |
| P1 | Federal Register Delay & Correction Radar | Daily 07:30 | Federal Register actor (`delaySignalsOnly` + `trackChanges`) → Slack + HTML email |
| P2 | Federal Register Comment Deadline Countdown (D-14 → D-0) | Daily 08:15 | Federal Register actor → Slack + HTML email, deduped in workflow static data |
| P3 | Federal Register RIN & Docket Watchlist Briefing | Mondays 07:00 | Federal Register actor (`rinIds` / `dockets`) → Slack + HTML email |
| P4 | US Recall SKU Batch Screener | Daily 06:30 | Compliance Risk API `POST /v1/batch-screen` (1–50 SKUs) → Slack + HTML email on high/critical |
| P5 | US Recall Watched Brands Monitor | Every 4 h | US Recall actor (`onlyNew`) → Slack |
| P6 | US Recall Weekly Compliance Digest | Mondays 06:00 | US Recall actor → HTML email report |
| P7 | Hacker News Brand & Competitor Monitor | Every 2 h | Hacker News actor (Algolia, `onlyNew`) → Slack digest + urgent alert |
| P8 | Mastodon / Fediverse Brand Monitor | Every 30 min | Mastodon actor (`onlyNew`) → Slack + conditional webhook |
| P9 | arXiv + PubMed AI Summary Digest | Daily 07:00 | Research Paper actor → Slack + HTML email (optional AI summary node, off by default) |
| P10 | Pipedream Export ZIP → Risk Audit Webhook | Webhook `POST /webhook/pipedream-export-audit` | Workflow Refugee Audit API `POST /v1/audit` → JSON response + Slack/email on high risk |

**Pro Pack ($19) — waitlist:** https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1 — 12 workflow JSON files (2 free + 10 pro), README, manifest, validation & smoke reports, free v1.x fixes. Checkout is opening soon; comment on the waitlist issue to be notified.

**Agency License ($49) — waitlist:** https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1 — all 12 workflows licensed for unlimited client projects.

## Validation

- `validate_workflows.py` — **12/12 workflows passed, 0 errors, 0 warnings**: n8n schema/graph checks, core `n8n-nodes-base.*` node types only, unique UUID node ids, exactly one trigger per workflow, zero broken connections, Code-node JS syntax checked with Node, credential blocks are name-only placeholders, no real secret patterns, endpoint coverage for all 6 data sources.
- `smoke_code_nodes.mjs` — **12/12 workflows ok, 16 Code-node runs, 0 errors**: every Code node executed against real captured Apify actor sample outputs and the live audit API response.

*Not verified:* the workflows were not imported into a running n8n instance during build (schema + JS runtime checks only); live Apify actor runs were not re-executed from inside n8n; Slack/SMTP deliveries were not sent. Import one free workflow first and run **Execute workflow** before activating the rest.

## Pricing & availability

| Tier | Price | Where |
| --- | --- | --- |
| Free Starter Pack — 2 workflows | $0 | This repository ([`workflows/free/`](workflows/free/)) |
| Pro Pack — 12 workflows | $19 | Waitlist (checkout opening soon): https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1 |
| Agency License — unlimited client projects | $49 | Waitlist (checkout opening soon): https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1 |

Catalog: https://tehygh-hue.github.io/b2b-api-mcp-hub/

## License

- The 2 Free Starter workflows in this repository are free to use, modify and deploy for your own business or personal use; no resale or redistribution as a standalone template pack. See [LICENSE.md](LICENSE.md).
- The 10 Pro workflows are sold separately (Single Pack $19 or Agency License $49) once checkout opens — join the waitlist: https://github.com/tehygh-hue/b2b-api-mcp-hub/issues/1.

## Disclaimer

Data belongs to its official sources (FederalRegister.gov, openFDA, CPSC, NHTSA, arXiv, NCBI, Hacker News, Mastodon instances). Recall and regulatory signals are **informational only, not legal or compliance advice** — verify against the official notice before acting. n8n and Apify are trademarks of their respective owners. This pack is an independent product and is not endorsed by them.
