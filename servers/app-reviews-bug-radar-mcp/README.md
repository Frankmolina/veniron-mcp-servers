# App Store & Google Play Reviews & QA Bug Radar MCP

Remote Streamable HTTP MCP server that unifies **Apple App Store** and **Google Play** reviews in one schema with deterministic QA bug tagging, developer-reply gap tracking, and release regression detection.

**Apify Store:** [apify.com/veniron/app-reviews-bug-radar-mcp](https://apify.com/veniron/app-reviews-bug-radar-mcp)

## MCP Tools
- `fetch_mobile_app_reviews`: fetch iOS or Android reviews tagged for `crash_freeze`, `login_auth`, `payment_billing`, `ui_ux_regression`, `performance_battery`, `ads_monetization`, `feature_request`, and `churn_threat`.
- `detect_release_bug_regressions`: aggregate ratings by `appVersion` and flag `versionRegressionAlert: true` when a release drops >= 0.7 stars.
- `lookup_ios_app_metadata`: fetch App Store metadata by app ID or URL.

## Connect

### Option A: 1-Click Apify OAuth (Claude, Cursor, VS Code)
```json
{
  "mcpServers": {
    "app-reviews-bug-radar": {
      "url": "https://mcp.apify.com/?tools=Veniron/app-reviews-bug-radar-mcp"
    }
  }
}
```

### Option B: Direct Standby Endpoint (Bearer Token)
```json
{
  "mcpServers": {
    "app-reviews-bug-radar": {
      "url": "https://veniron--app-reviews-bug-radar-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

## Example Prompts
- *"Fetch the latest 100 reviews for `com.spotify.music` and list any payment or login bugs."*
- *"Check if the newest iOS release of app ID 284882215 triggered a rating regression."*

## Pricing (Pay-Per-Event)
- `apify-actor-start`: `$0.002` (once per batch run)
- `review-analyzed`: `$0.00015` per valid review (`$0.15 / 1,000` reviews)
- `app-metadata`: `$0.0008` per iOS App Store metadata lookup
