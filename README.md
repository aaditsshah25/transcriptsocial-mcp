# TranscriptSocial MCP server

Transcripts of TikTok videos, Instagram Reels and YouTube videos for AI agents, with timestamps. Works in Claude, Cursor and any client that supports remote MCP servers.

- Endpoint: `https://transcriptsocial.io/mcp` (Streamable HTTP, nothing to install)
- Auth: your API key in the `Authorization` header
- Free: 100 credits on sign-up, no card. [Get a key](https://transcriptsocial.io/dashboard)

## Setup

Claude Code:

```sh
claude mcp add --transport http transcriptsocial https://transcriptsocial.io/mcp \
  --header "Authorization: Bearer sk_live_..."
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "transcriptsocial": {
      "url": "https://transcriptsocial.io/mcp",
      "headers": { "Authorization": "Bearer sk_live_..." }
    }
  }
}
```

Claude Desktop and other clients: [setup guide](https://transcriptsocial.io/mcp).

## Tools

| Tool | What it does |
| --- | --- |
| `get_transcript` | Transcript of a TikTok video, Instagram Reel or YouTube video |
| `summarize_video` | Summary, key points, topics and the opening hook |
| `extract_from_video` | Answers your question about a video as JSON |
| `get_video` | Caption, author, duration, publish date and counts |
| `get_batch` | Up to 20 links in one call |
| `get_profile` | Followers, post count and newest posts of an account |
| `get_comments` | Comments and replies on a TikTok or YouTube video |
| `search_videos` | Search YouTube |
| `list_videos` | Videos of a YouTube channel or playlist |
| `google_trends` | Interest over time and related queries |
| `google_trending` | What is trending on Google in a country |
| `google_autocomplete` | Suggestions from Google, YouTube or TikTok |
| `get_usage` | Your credit balance |

## Try asking

- Get the transcript of this TikTok and summarize it in three bullets: `<link>`
- Transcribe this Reel and list every claim it makes: `<link>`

## Links

[Website](https://transcriptsocial.io) · [API reference](https://transcriptsocial.io/docs) · [Pricing](https://transcriptsocial.io/pricing) · support@transcriptsocial.io

This repository holds the setup guide and the registry file. The server itself is hosted. Not affiliated with TikTok, Instagram, YouTube or Google.
