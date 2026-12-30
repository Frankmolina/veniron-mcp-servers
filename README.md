# Veniron Remote MCP Servers (Streamable HTTP)

Five production remote **Model Context Protocol (MCP)** servers for B2B intelligence, arbitrage, QA regression monitoring, buyer-intent mining, and recruiting data. No local runtime, no installs, no headless browsers on your machine. Connect over Streamable HTTP with 1-click Apify OAuth or your own Apify Bearer token.

**Store profile:** [apify.com/veniron](https://apify.com/veniron)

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

## License

MIT
