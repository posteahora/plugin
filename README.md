# PosteAhora — Claude Code plugin

A [Claude Code](https://claude.com/claude-code) plugin marketplace for
[PosteAhora](https://posteahora.com). Install it to connect the **PosteAhora MCP
server** and a set of **posting skills** so Claude can plan, schedule and publish
social content across 16 networks: Instagram, TikTok, YouTube, X, LinkedIn,
Threads, Facebook, Bluesky, Pinterest, Google Business and more — right from your editor.

## Install

In Claude Code, add this marketplace and install the plugin:

```
/plugin marketplace add posteahora/plugin
/plugin install posteahora@posteahora
```

Then restart Claude Code when prompted.

## Sign in

The plugin connects to the hosted PosteAhora MCP server at
`https://mcp.posteahora.com/mcp`. There is nothing to configure: the first time
Claude uses a PosteAhora tool, run `/mcp`, pick **posteahora** and choose
**Authenticate**. A browser window opens where you sign in to PosteAhora (email or
Google) and pick the workspace Claude should work in.

Access tokens are short-lived and refresh automatically. To disconnect, clear the
authentication in `/mcp`.

Prefer a local, key-based setup instead? Use
[`@posteahora/mcp`](https://github.com/posteahora/mcp).

## Workspaces

Every tool call runs inside the workspace you picked when you signed in, with the
role you have there: `list_accounts`, `list_posts` and analytics cover that
workspace only, and a **viewer** can read but not create, schedule or publish. To
switch workspaces, clear the authentication in `/mcp` and sign in again.

## What's included

**MCP connector** — 32 tools: accounts, posts (`create_post`, `schedule_post`,
`publish_post_now`), ideas, media upload, analytics, link-in-bio pages,
engagement automations and client reports. Publishing tools are marked
destructive, so Claude asks before anything goes out.

**Skills**

| Skill | What it does |
|-------|--------------|
| `collect-post-ideas` | Brainstorm ideas straight into your Ideas board (never publishes) |
| `schedule-content` | Create, schedule and publish posts across connected channels |
| `analytics-report` | Summarize performance and seed follow-up ideas |

Just talk to Claude: *"schedule these 3 posts to Instagram and X for Tuesday
morning"* or *"how did my posts do last month?"*

## Security

Sign-in uses OAuth 2.1 with PKCE; no secret is stored in the plugin or in your
shell. Workspace membership, role and plan are re-checked on every request.

## Related

- MCP server (stdio / key-based): [`@posteahora/mcp`](https://github.com/posteahora/mcp)
- CLI: [`@posteahora/cli`](https://github.com/posteahora/cli)
- Docs: [posteahora.com/docs](https://posteahora.com/docs)

## License

MIT
