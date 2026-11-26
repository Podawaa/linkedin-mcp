# LinkedIn MCP server by Podawaa

Publish, schedule and boost LinkedIn posts from Claude (claude.ai, Claude Desktop, Claude Code) or any MCP client that supports remote servers with OAuth.

- **Hosted**: nothing to install, no API key, no LinkedIn password to paste.
- **Transport**: Streamable HTTP
- **Auth**: OAuth 2.1. You sign in to Podawaa and choose whether the client may publish and boost (reading is always included).
- **Endpoint**: `https://api-podawaa.com/api/mcp`

Full guide: https://www.podawaa.com/linkedin-mcp

## Connect

### Claude (claude.ai and Claude Desktop)

1. Go to Settings › Connectors › Add custom connector.
2. Name it `Podawaa` and paste `https://api-podawaa.com/api/mcp`.
3. Click Connect, sign in or create a free account, and connect your LinkedIn account.

Step by step: https://www.podawaa.com/claude-linkedin-connector

### Claude Code

```bash
claude mcp add --transport http podawaa https://api-podawaa.com/api/mcp
```

Then run `/mcp` in Claude Code and choose `podawaa` to sign in.

## Tools

| Tool | What it does |
|---|---|
| `get_account` | Your plan, your connected LinkedIn accounts, and what this connection is allowed to do |
| `list_channels` | Your connected LinkedIn profile and company pages, each with its `channelId` |
| `publish_post` | Publishes or schedules a text post (max 3,000 characters). Optional `firstComment`, optional boost once the post is live |
| `boost_post` | Adds reactions from real LinkedIn members to one of your live posts (`targetReactions`, capped by your plan) |
| `get_post` | Status of a post: scheduled, published (with its URL) or failed |
| `list_recent_posts` | Your latest posts written, scheduled or published through Podawaa |

The server tells the model to show you the exact post and get your OK before it publishes or boosts.

## Plans

The connector works on every plan, Free included.

| Plan | Likes per boosted post |
|---|---|
| Free | up to 20, 20 boosts a month |
| Scale | up to 50 |
| Accelerate | up to 100, plus first comment |
| Dominate | up to 250, plus first comment |

Prices: https://www.podawaa.com/plans

## Limits

- Text posts only. Images, videos and carousels are not supported through MCP.
- You can boost only posts from your own connected accounts.
- You can disconnect at any time from https://app.podawaa.com/claude/connect, or by removing the connector in your client.

## Disclaimer

Podawaa is an independent service. It is not affiliated with, endorsed by or sponsored by LinkedIn Corporation or Anthropic.
