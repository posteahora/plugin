# PosteAhora — plugin for Claude Code, Grok Build, Cursor, Gemini CLI and Kimi Code

A plugin for [PosteAhora](https://posteahora.com). Install it to connect the
**PosteAhora MCP server** and a set of **posting skills** so your coding agent
can plan, schedule and publish social content across 16 networks: Instagram,
TikTok, YouTube, X, LinkedIn, Threads, Facebook, Bluesky, Pinterest, Google
Business and more — right from your editor.

## Install

### Claude Code

Add this marketplace and install the plugin:

```
/plugin marketplace add posteahora/plugin
/plugin install posteahora@posteahora
```

Then restart Claude Code when prompted.

### Grok Build and Cursor

Grok Build reads Claude Code marketplaces as they are, so the commands above
work there too. The repository also carries a `.cursor-plugin/marketplace.json`
for the Cursor / Grok Build plugin marketplace.

### Gemini CLI

```
gemini extensions install https://github.com/posteahora/plugin
```

The extension (`gemini-extension.json`) adds the same hosted MCP server and a
`GEMINI.md` context file with usage notes. Gemini CLI opens the browser sign-in
on the first tool call.

### Kimi Code

```
/plugins install https://github.com/posteahora/plugin
```

The repository carries a Kimi plugin manifest (`.kimi-plugin/plugin.json`) with
the same hosted MCP server and skills. Sign in once with
`/mcp-config login posteahora`; a browser window opens for the PosteAhora sign-in.

## Sign in

The plugin connects to the hosted PosteAhora MCP server at
`https://mcp.posteahora.com/mcp`. There is nothing to configure. In Claude Code,
the first time Claude uses a PosteAhora tool, run `/mcp`, pick **posteahora** and choose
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

**MCP connector**: accounts, posts (`create_post`, `schedule_post`,
`publish_post_now`), ideas, media upload, analytics, link-in-bio pages,
auto-reply rules and client reports. Its tools can publish posts to your social
accounts, set up rules that send direct messages and public replies for you,
publish your link-in-bio page, and delete posts, ideas and rules in PosteAhora.
They can't pay for anything or change who has access. The full list is in
[plugin/README.md](plugin/README.md#what-the-servers-tools-can-do).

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
