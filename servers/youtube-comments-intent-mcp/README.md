# YouTube Comments, Buyer Intent & Lead Signals MCP

Remote Streamable HTTP MCP server for extracting YouTube comments without a YouTube Data API key and mining multilingual buyer intent and pain points (EN, ES, DE, FR, PT).

**Apify Store:** [apify.com/veniron/youtube-comments-intent-mcp](https://apify.com/veniron/youtube-comments-intent-mcp)

## MCP Tools
- `extract_youtube_comments`: extract comments with exact numeric like/reply counts, `mentionedUrls`, `mentionedHandles`, `isVerifiedAuthor`, `isCreator`, and `isCreatorHearted`.
- `mine_youtube_buyer_intent_and_questions`: filter and group comments tagged with `price_inquiry`, `link_or_buy`, `alternative_seeking`, `tool_or_service_need`, `pain_point`, and `question`.

## Connect

### Option A: 1-Click Apify OAuth (Claude, Cursor, VS Code)
```json
{
  "mcpServers": {
    "youtube-comments-intent": {
      "url": "https://mcp.apify.com/?tools=Veniron/youtube-comments-intent-mcp"
    }
  }
}
```

### Option B: Direct Standby Endpoint (Bearer Token)
```json
{
  "mcpServers": {
    "youtube-comments-intent": {
      "url": "https://veniron--youtube-comments-intent-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

## Example Prompts
- *"Mine buyer intent comments and pricing questions from this product review video."*
- *"Extract all pain points where viewers ask for an alternative tool."*

## Pricing (Pay-Per-Event)
- `apify-actor-start`: `$0.001` (once per batch run)
- `comment-extracted`: `$0.0003` per valid comment (`$0.30 / 1,000` comments)
