# Veniron Remote MCP Servers (Streamable HTTP)

Five production remote **Model Context Protocol (MCP)** servers for B2B intelligence, arbitrage, QA regression monitoring, buyer-intent mining, and recruiting data. No local runtime, no installs, no headless browsers on your machine. Connect over Streamable HTTP with 1-click Apify OAuth or your own Apify Bearer token.

**Store profile:** [apify.com/veniron](https://apify.com/veniron) | **Interactive Website:** [molinaqa.es/veniron-mcp-servers](https://molinaqa.es/veniron-mcp-servers/)

[![AutoScout24 MCP connector](https://glama.ai/mcp/connectors/io.github.Frankmolina/autoscout24-eu-arbitrage-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Frankmolina/autoscout24-eu-arbitrage-mcp)
[![Social Video Transcript MCP connector](https://glama.ai/mcp/connectors/io.github.Frankmolina/social-video-transcript-gpu-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Frankmolina/social-video-transcript-gpu-mcp)
[![App Reviews Bug Radar MCP connector](https://glama.ai/mcp/connectors/io.github.Frankmolina/app-reviews-bug-radar-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Frankmolina/app-reviews-bug-radar-mcp)
[![YouTube Comments Intent MCP connector](https://glama.ai/mcp/connectors/io.github.Frankmolina/youtube-comments-intent-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Frankmolina/youtube-comments-intent-mcp)
[![Enterprise ATS Jobs MCP connector](https://glama.ai/mcp/connectors/io.github.Frankmolina/enterprise-ats-jobs-salary-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Frankmolina/enterprise-ats-jobs-salary-mcp)

> **Note:** This repository contains configuration manifests (`server.json`), client setup snippets, and documentation for the hosted remote MCP endpoints. Scraper runtime infrastructure runs on Apify Cloud (`MULTI_TENANT` Standby).

## Servers Overview (13 MCP Tools)

| Server | Primary Use Case | MCP Tools | Primary Cost (Pay-Per-Event) | Store Link |
|---|---|---|---|---|
| `autoscout24-eu-arbitrage-mcp` | Cross-border EU car arbitrage & dealer leads (DE, ES, IT, FR, NL, BE, AT, LU) | `search_european_cars`, `get_car_dealer_and_valuation`, `find_underpriced_superdeals` | `$0.00039` / listing (`$0.39 / 1,000`) | [Apify Store](https://apify.com/veniron/autoscout24-eu-arbitrage-mcp) |
| `social-video-transcript-gpu-mcp` | TikTok, YouTube, Shorts & Reels transcripts, 3s hooks & viral metrics | `transcribe_social_video`, `analyze_video_hook_and_metrics` | `$0.0015` / native transcript (`$0.006` GPU fallback) | [Apify Store](https://apify.com/veniron/social-video-transcript-gpu-mcp) |
| `app-reviews-bug-radar-mcp` | iOS App Store & Google Play reviews with QA bug tagging & regression alerts | `fetch_mobile_app_reviews`, `detect_release_bug_regressions`, `lookup_ios_app_metadata` | `$0.00015` / review (`$0.15 / 1,000`) | [Apify Store](https://apify.com/veniron/app-reviews-bug-radar-mcp) |
| `youtube-comments-intent-mcp` | API-key-free YouTube comments & multilingual buyer intent mining | `extract_youtube_comments`, `mine_youtube_buyer_intent_and_questions` | `$0.0003` / comment (`$0.30 / 1,000`) | [Apify Store](https://apify.com/veniron/youtube-comments-intent-mcp) |
| `enterprise-ats-jobs-salary-mcp` | Workday, Greenhouse, Ashby, SmartRecruiters & Lever jobs with salary & tech stack | `fetch_company_ats_jobs`, `scan_hiring_tech_stack_signals`, `benchmark_ats_role_salaries` | `$0.0009` / job (`$0.90 / 1,000`) | [Apify Store](https://apify.com/veniron/enterprise-ats-jobs-salary-mcp) |

All servers use honest **Pay-Per-Event** billing on your Apify account. Failed requests, empty responses, and disabled threads are never billed.

## Quick Connect (All 5 Servers via 1-Click Apify OAuth)

Use the unified Apify MCP Gateway URL:

```text
https://mcp.apify.com/?tools=Veniron/autoscout24-eu-arbitrage-mcp,Veniron/social-video-transcript-gpu-mcp,Veniron/app-reviews-bug-radar-mcp,Veniron/youtube-comments-intent-mcp,Veniron/enterprise-ats-jobs-salary-mcp
```

### Claude Code

```bash
claude mcp add --transport http veniron-mcp \
  "https://mcp.apify.com/?tools=Veniron/autoscout24-eu-arbitrage-mcp,Veniron/social-video-transcript-gpu-mcp,Veniron/app-reviews-bug-radar-mcp,Veniron/youtube-comments-intent-mcp,Veniron/enterprise-ats-jobs-salary-mcp"
```

### Cursor / VS Code / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "veniron-suite": {
      "url": "https://mcp.apify.com/?tools=Veniron/autoscout24-eu-arbitrage-mcp,Veniron/social-video-transcript-gpu-mcp,Veniron/app-reviews-bug-radar-mcp,Veniron/youtube-comments-intent-mcp,Veniron/enterprise-ats-jobs-salary-mcp"
    }
  }
}
```

### Claude.ai / Claude Desktop (Connectors)

Open **Settings -> Connectors -> Add custom connector**, paste the unified URL above, and complete Apify OAuth in your browser on first connect.

### Direct Standby Endpoints (Bearer Token)

If you prefer calling an individual server directly from n8n, Make, LangGraph, or custom agents, pass your Apify API token (`console.apify.com/settings/integrations`) as `Authorization: Bearer <APIFY_TOKEN>`:

- `https://veniron--autoscout24-eu-arbitrage-mcp.apify.actor/mcp`
- `https://veniron--social-video-transcript-gpu-mcp.apify.actor/mcp`
- `https://veniron--app-reviews-bug-radar-mcp.apify.actor/mcp`
- `https://veniron--youtube-comments-intent-mcp.apify.actor/mcp`
- `https://veniron--enterprise-ats-jobs-salary-mcp.apify.actor/mcp`

Example `mcp.json` using Bearer authentication:

```json
{
  "mcpServers": {
    "autoscout24-eu-arbitrage": {
      "url": "https://veniron--autoscout24-eu-arbitrage-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

## Individual Server Docs & Registry Manifests

- [autoscout24-eu-arbitrage-mcp](./servers/autoscout24-eu-arbitrage-mcp/README.md)
- [social-video-transcript-gpu-mcp](./servers/social-video-transcript-gpu-mcp/README.md)
- [app-reviews-bug-radar-mcp](./servers/app-reviews-bug-radar-mcp/README.md)
- [youtube-comments-intent-mcp](./servers/youtube-comments-intent-mcp/README.md)
- [enterprise-ats-jobs-salary-mcp](./servers/enterprise-ats-jobs-salary-mcp/README.md)

## Pricing Summary

| Server | Startup Event (batch runs) | Item Event(s) |
|---|---|---|
| `autoscout24-eu-arbitrage-mcp` | `apify-actor-start`: `$0.002` | `listing-scraped`: `$0.00039`, `detail-enriched`: `$0.0008` |
| `social-video-transcript-gpu-mcp` | `apify-actor-start`: `$0.001` | `transcript-native`: `$0.0015`, `transcript-gpu-ai`: `$0.006`, `metadata-only`: `$0.0002` |
| `app-reviews-bug-radar-mcp` | `apify-actor-start`: `$0.002` | `review-analyzed`: `$0.00015`, `app-metadata`: `$0.0008` |
| `youtube-comments-intent-mcp` | `apify-actor-start`: `$0.001` | `comment-extracted`: `$0.0003` |
| `enterprise-ats-jobs-salary-mcp` | `apify-actor-start`: `$0.002` | `job-extracted`: `$0.0009` |

## Ready-to-Run Store Templates (20 Pre-Configured Tasks)

One-click public templates on Apify Store, pre-configured for common B2B workflows:

### AutoScout24 Europe Arbitrage & Dealer Leads
- [Porsche SuperDeals Germany Price Arbitrage](https://apify.com/veniron/autoscout24-eu-arbitrage-mcp/tasks/porsche-superdeals-germany-arbitrage)
- [German Car Dealer WhatsApp & Phone Leads](https://apify.com/veniron/autoscout24-eu-arbitrage-mcp/tasks/german-car-dealer-whatsapp-leads)
- [Used Tesla & EV Price Tracker Europe](https://apify.com/veniron/autoscout24-eu-arbitrage-mcp/tasks/tesla-ev-europe-price-tracker)
- [Mercedes, BMW & Audi EU Import SuperDeals](https://apify.com/veniron/autoscout24-eu-arbitrage-mcp/tasks/mercedes-bmw-audi-import-deals-eu)

### TikTok, YouTube & Reels Transcript & Hook API
- [TikTok Viral 3-Second Hook & Script Analyzer](https://apify.com/veniron/social-video-transcript-gpu-mcp/tasks/tiktok-viral-3-second-hook-analyzer)
- [YouTube Shorts Transcript & WPM Pacing API](https://apify.com/veniron/social-video-transcript-gpu-mcp/tasks/youtube-shorts-transcript-pacing-extractor)
- [Instagram Reels Script & Hook Extractor](https://apify.com/veniron/social-video-transcript-gpu-mcp/tasks/instagram-reels-script-caption-scraper)
- [Spanish TikTok & YouTube Transcript & Hook](https://apify.com/veniron/social-video-transcript-gpu-mcp/tasks/spanish-tiktok-youtube-transcript-ai)

### App Store & Google Play Reviews & QA Bug Radar
- [Google Play 1-2 Star Crash & Billing Bug Monitor](https://apify.com/veniron/app-reviews-bug-radar-mcp/tasks/google-play-crash-billing-bug-monitor)
- [iOS App Store Release Regression Radar](https://apify.com/veniron/app-reviews-bug-radar-mcp/tasks/ios-app-store-release-regression-radar)
- [Competitor App Churn & Feature Request Miner](https://apify.com/veniron/app-reviews-bug-radar-mcp/tasks/competitor-app-churn-feature-requests)
- [Fintech & SaaS Mobile App QA Review Audit](https://apify.com/veniron/app-reviews-bug-radar-mcp/tasks/fintech-mobile-app-qa-review-audit)

### YouTube Comments, Buyer Intent & Leads
- [YouTube SaaS Buyer Intent & Pricing Leads](https://apify.com/veniron/youtube-comments-intent-mcp/tasks/youtube-saas-buyer-intent-lead-miner)
- [YouTube Competitor Pain Points & Alternatives](https://apify.com/veniron/youtube-comments-intent-mcp/tasks/youtube-competitor-alternative-finder)
- [YouTube Audience Questions & FAQ Extractor](https://apify.com/veniron/youtube-comments-intent-mcp/tasks/youtube-audience-questions-faq-extractor)
- [Fast YouTube Comments Scraper (No API Key)](https://apify.com/veniron/youtube-comments-intent-mcp/tasks/youtube-comments-scraper-no-api-key)

### Workday, Greenhouse & Ashby Jobs & Salary API
- [Greenhouse & Ashby AI Engineer Salary Tracker](https://apify.com/veniron/enterprise-ats-jobs-salary-mcp/tasks/greenhouse-ashby-ai-engineer-salaries)
- [Remote Tech Jobs & Salary Bands ATS Scraper](https://apify.com/veniron/enterprise-ats-jobs-salary-mcp/tasks/remote-tech-jobs-salary-ats-scraper)
- [Workday Jobs & B2B Tech Stack Hiring Signals](https://apify.com/veniron/enterprise-ats-jobs-salary-mcp/tasks/workday-enterprise-tech-stack-signals)
- [B2B Sales & GTM Hiring Intent ATS Tracker](https://apify.com/veniron/enterprise-ats-jobs-salary-mcp/tasks/b2b-sdr-sales-hiring-intent-scraper)

## Ready-to-Import n8n Workflow Templates

Download and import directly into n8n (**Workflows -> Import from File**) with `APIFY_TOKEN` configured as an environment variable:

- [AutoScout24 EU SuperDeals Daily Arbitrage Alert](./n8n-templates/autoscout24-superdeals-alerts.json)
- [TikTok & YouTube Shorts 3-Second Hook & Transcript Analyzer](./n8n-templates/social-video-viral-hook-tracker.json)
- [iOS & Google Play 1-2 Star Crash & Billing Bug Monitor](./n8n-templates/mobile-app-release-bug-radar.json)
- [YouTube Comments Buyer Intent & Pricing Leads Pipeline](./n8n-templates/youtube-buyer-intent-lead-pipeline.json)
- [Workday, Greenhouse & Ashby Tech-Stack Hiring Signals](./n8n-templates/enterprise-ats-hiring-signals.json)

## License

MIT
