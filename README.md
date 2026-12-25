# LinkedIn MCP server by Podawaa

Publish, schedule and boost LinkedIn posts from Claude (claude.ai, Claude Desktop, Claude Code) or any MCP client that supports remote servers with OAuth.

- **Hosted**: nothing to install, no API key, no LinkedIn password to paste.
- **Transport**: Streamable HTTP
- **Auth**: OAuth 2.1. You sign in to Podawaa and choose whether the client may publish and boost (reading is always included).
- **Endpoint**: `https://api-podawaa.com/api/mcp`

[Create your free Podawaa account](https://app.podawaa.com/claude?utm_source=github&utm_medium=readme&utm_campaign=linkedin-mcp) or [read the full guide](https://www.podawaa.com/linkedin-mcp?utm_source=github&utm_medium=readme&utm_campaign=linkedin-mcp).

## Connect

### Claude (claude.ai and Claude Desktop)

1. Open Customize › Connectors, click **+ Add**, then **Add custom connector**.
2. Name it `Podawaa` and paste `https://api-podawaa.com/api/mcp`.
3. Click Connect, sign in or create a free account, and connect your LinkedIn account.

On a Team or Enterprise plan, an Owner adds it first. The free Claude plan allows one custom connector. [Step by step](https://www.podawaa.com/claude-linkedin-connector?utm_source=github&utm_medium=readme&utm_campaign=linkedin-mcp).

### Claude Code

```bash
claude mcp add --transport http podawaa https://api-podawaa.com/api/mcp
```

Then run `/mcp` in Claude Code and choose `podawaa` to sign in.

Or install the plugin, which adds the connector and a skill that writes, schedules and reviews posts with you:

```
/plugin marketplace add Podawaa/linkedin-claude-skills
/plugin install podawaa@podawaa
```

Use one or the other, not both.

## Try it

- "Draft a LinkedIn post from these notes. When I approve it, schedule it for Tuesday at 9am Paris time."
- "Boost my last LinkedIn post with 20 reactions."
- "Which of my recent posts worked best without a boost?"

## Tools

| Tool | What it does |
|---|---|
| `get_account` | Your plan, your connected LinkedIn accounts, and what this connection is allowed to do |
| `list_channels` | Your connected LinkedIn profile and company pages, each with its `channelId` |
| `publish_post` | Publishes or schedules a text post (max 3,000 characters). Optional `firstComment`, optional boost once the post is live |
| `boost_post` | Adds reactions from Podawaa members, using their own LinkedIn accounts, to one of your live posts (`targetReactions`, capped by your plan) |
| `get_post` | Status of a post: scheduled, published (with its URL) or failed |
| `list_recent_posts` | Your latest posts written, scheduled or published through Podawaa, drafts included |
| `get_post_stats` | Results of your recent LinkedIn posts (reactions, comments, reposts, impressions when LinkedIn shares them) and whether Podawaa boosted each one |
| `get_best_time` | The next best slots to publish, from your own posts over the last 90 days. Accelerate and Dominate plans |

The server tells the model to show you the exact post and get your OK before it publishes or boosts.

## Plans

The connector works on every plan, Free included.

| Plan | Likes per boosted post |
|---|---|
| Free | up to 20, 20 boosts a month |
| Scale | up to 50 |
| Accelerate | up to 100, plus first comment and best time to post |
| Dominate | up to 250, plus first comment and best time to post |

[See the prices](https://www.podawaa.com/plans?utm_source=github&utm_medium=readme&utm_campaign=linkedin-mcp)

## Limits

- Text posts only. Images, videos and carousels are not supported through MCP.
- You can boost only posts from your own connected accounts.
- Nobody can promise reach or sales, or that LinkedIn carries no risk.
- Posts already scheduled still go out after you disconnect: cancel them in Podawaa.
- You can disconnect at any time from https://app.podawaa.com/claude/connect, or by removing the connector in your client.

## Disclaimer

Podawaa is an independent service. It is not affiliated with, endorsed by or sponsored by LinkedIn Corporation or Anthropic.

## License

The files in this repository are under the MIT License.
