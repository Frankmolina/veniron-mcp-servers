# AutoScout24 Europe Car Valuation & Dealer Leads MCP

Remote Streamable HTTP MCP server for cross-border car arbitrage and dealer lead enrichment across **Germany (D), Spain (E), Italy (I), France (F), Netherlands (NL), Belgium (B), Austria (A), and Luxembourg (L)**.

**Apify Store:** [apify.com/veniron/autoscout24-eu-arbitrage-mcp](https://apify.com/veniron/autoscout24-eu-arbitrage-mcp)

## MCP Tools
- `search_european_cars`: filter listings across 8 EU countries by make, model, price, mileage, year, and fuel type.
- `get_car_dealer_and_valuation`: enrich an offer detail page with WhatsApp number, dealer website, phone numbers, star ratings, warranty, and equipment list.
- `find_underpriced_superdeals`: isolate SuperDeal underpriced listings flagged by AutoScout24.

## Connect

### Option A: 1-Click Apify OAuth (Claude, Cursor, VS Code)
```json
{
  "mcpServers": {
    "autoscout24-eu-arbitrage": {
      "url": "https://mcp.apify.com/?tools=Veniron/autoscout24-eu-arbitrage-mcp"
    }
  }
}
```

### Option B: Direct Standby Endpoint (Bearer Token)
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

## Example Prompts
- *"Find Porsche Cayenne SuperDeal listings in Germany and Spain under €25,000."*
- *"Enrich the top 3 deals with dealer phone numbers, WhatsApp, and ratings."*

## Pricing (Pay-Per-Event)
- `apify-actor-start`: `$0.002` (once per batch run)
- `listing-scraped`: `$0.00039` per valid listing (`$0.39 / 1,000` cars)
- `detail-enriched`: `$0.0008` per detail page enriched with dealer contacts
