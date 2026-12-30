# TikTok, YouTube & Reels Transcript & Viral Hook MCP

Remote Streamable HTTP MCP server for extracting timestamped transcripts, opening 3.5-second spoken hooks, words-per-minute pacing, and engagement metrics across **TikTok, YouTube, Shorts, and Instagram Reels**.

**Apify Store:** [apify.com/veniron/social-video-transcript-gpu-mcp](https://apify.com/veniron/social-video-transcript-gpu-mcp)

## MCP Tools
- `transcribe_social_video`: return full timestamped transcript, `first3SecondsHook`, `wordsPerMinute`, `engagementRate`, and a `markdownSummary`.
- `analyze_video_hook_and_metrics`: return a compact viral hook and engagement summary.

## Connect

### Option A: 1-Click Apify OAuth (Claude, Cursor, VS Code)
```json
{
  "mcpServers": {
    "social-video-transcript": {
      "url": "https://mcp.apify.com/?tools=Veniron/social-video-transcript-gpu-mcp"
    }
  }
}
```

### Option B: Direct Standby Endpoint (Bearer Token)
```json
{
  "mcpServers": {
    "social-video-transcript": {
      "url": "https://veniron--social-video-transcript-gpu-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

## Example Prompts
- *"Transcribe this TikTok URL and extract the exact hook spoken in the first 3 seconds."*
- *"Compare pacing (words per minute) and engagement rate across these 5 YouTube Shorts."*

## Pricing (Pay-Per-Event)
- `apify-actor-start`: `$0.001` (once per batch run)
- `transcript-native`: `$0.0015` per video with native/auto captions
- `transcript-gpu-ai`: `$0.006` per video transcribed via optional GPU Whisper fallback
- `metadata-only`: `$0.0002` when valid metadata is returned without speech captions
