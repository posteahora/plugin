# PosteAhora plugin for Claude

Bundles the PosteAhora **MCP connector** + **Skills** so Claude can plan content,
collect post ideas into your kanban, and publish to your connected social
accounts on 16 networks.

## What's inside
- `.mcp.json` — the hosted PosteAhora MCP server, `https://mcp.posteahora.com/mcp`
  (OAuth sign-in, nothing to edit).
- `skills/` — `collect-post-ideas`, `schedule-content`, `analytics-report`.

## Setup
1. Install the plugin and reload Claude Code.
2. Run `/mcp`, pick **posteahora**, choose **Authenticate**, then sign in to
   PosteAhora in the browser and pick a workspace.

Every tool call runs in that workspace with your role there: a viewer can read
but not create or publish. To switch workspaces, clear the authentication in
`/mcp` and sign in again.

## Using it
- "Brainstorm 8 post ideas about our launch, tag them eng" → the
  `collect-post-ideas` skill drops them into your Ideas board (Unassigned).
- "Show my connected accounts" / "create a draft post …" → MCP tools
  (`list_accounts`, `create_post`, `schedule_post`, …).

## Tools exposed by the MCP server
32 tools covering accounts, posts, ideas, media upload, analytics, link-in-bio
pages, engagement automations and client reports. Publishing tools are marked
destructive, so Claude asks before anything goes out.

## Security
OAuth 2.1 with PKCE; tokens are short-lived and refresh automatically. No secret
lives in the plugin files or your environment.
