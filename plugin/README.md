# PosteAhora plugin for Claude

PosteAhora is a social media scheduler. This plugin connects Claude to your
PosteAhora workspace so it can draft, schedule and publish posts to 16 networks
(Instagram, TikTok, YouTube, X, LinkedIn, Threads, Facebook, Bluesky, Pinterest,
Mastodon, Telegram, Discord, WordPress, Dev.to, Tumblr and Google Business
Profile), keep a backlog of post ideas, and report on how published posts
performed.

You need a PosteAhora account with at least one connected social account.

## What's inside
- `.mcp.json` declares one remote MCP server, `https://mcp.posteahora.com/mcp`.
  You sign in with OAuth; there is nothing to edit or export.
- `skills/` holds three skills:

| Skill | What it does |
|-------|--------------|
| `collect-post-ideas` | Brainstorms post ideas and saves them to your Ideas board. Never publishes. |
| `schedule-content` | Drafts, schedules or publishes posts. Shows the full plan and waits for your yes before anything goes out. |
| `analytics-report` | Reads views, likes, comments and shares for published posts and summarizes what worked. Read-only. |

The plugin contains no hooks, scripts or local commands.

## Setup
1. Install the plugin.
2. In Claude Code, run `/mcp`, pick **posteahora** and choose **Authenticate**.
   On claude.ai and the desktop app, connect PosteAhora when Claude asks.
3. Sign in to PosteAhora in the browser (email or Google) and pick the
   workspace Claude should work in.

Every tool call runs in that workspace with your role there: a viewer can read
but not create or publish. To switch workspaces, disconnect and sign in again.

## Example prompts
- "Brainstorm 8 post ideas about our spring launch and add them to my ideas board."
- "Schedule this caption to Instagram and LinkedIn for Tuesday at 9:00: …"
- "Post this to X and Threads now: …" (Claude shows the plan and asks first)
- "How did my posts do in the last 30 days? Which network worked best?"
- "Which of my scheduled posts failed this week, and why?"

## Data and privacy
- The plugin sends requests only to PosteAhora: tool calls go to
  `mcp.posteahora.com`, and media you choose to upload goes to
  `api.posteahora.com`. PosteAhora then publishes to the networks you connected.
- Claude sends only what a tool needs: the caption, target accounts, schedule
  time and media links you approve. Conversation history is not sent or stored.
- Sign-in uses OAuth 2.1 with PKCE. Tokens are short-lived, refresh
  automatically, and never appear in plugin files or your environment.
- Privacy policy: https://posteahora.com/privacy
- Terms of service: https://posteahora.com/terms

## Troubleshooting
- **Tools ask you to sign in again:** run `/mcp` and choose **Authenticate**.
- **"No connected account" for a network:** connect it in PosteAhora under
  Connections, then ask again.
- **A post failed:** ask Claude for the post status; the error from the network
  is included.

## Support
Docs: https://posteahora.com/docs/mcp/claude. Email: hello@posteahora.com.
