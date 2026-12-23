# PosteAhora — plugin for Claude Code, Grok Build, Cursor, Gemini CLI and Kimi Code

A plugin for [PosteAhora](https://posteahora.com). Install it to connect the
**PosteAhora MCP server** and a set of **posting skills** so your coding agent
can plan, schedule and publish social content across 16 networks: Instagram,
TikTok, YouTube, X, LinkedIn, Threads, Facebook, Bluesky, Pinterest, Google
Business and more — right from your editor.

PosteAhora is a paid service: you need an account on a paid plan. Every plan
starts with a 7-day free trial, and a card is required to start it.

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

### Hermes and other Agent Plugins hosts

`plugin/` is also a portable [Agent Plugins](https://agent-plugins.org) v1 package
(`plugin.json`, `mcp.json` and `skills/`). It contains no code. In Hermes the
server is marked untrusted, so Hermes asks before every tool call.

A paid PosteAhora plan is required; new accounts start with a 7-day trial (card needed).

## Sign in

The plugin connects to the hosted PosteAhora MCP server at
`https://mcp.posteahora.com/mcp`. There is nothing to configure. In Claude Code,
the first time Claude uses a PosteAhora tool, run `/mcp`, pick **posteahora** and choose
**Authenticate**. A browser window opens where you sign in to PosteAhora (email or
Google) and tick the workspaces Claude may work in.

Access tokens are short-lived and refresh automatically. To disconnect, clear the
authentication in `/mcp`.

Prefer a local, key-based setup instead? Use
[`@posteahora/mcp`](https://github.com/posteahora/mcp).

## Workspaces

Every tool call runs inside a workspace you ticked when you signed in, with the
role you have there: a **viewer** can read but not create, schedule or publish.
With several workspaces ticked, each call names the one it is for, and the answer
says where it ran. To change the list, clear the authentication in `/mcp` and sign
in again.

## What's included

**MCP connector**: posts, ideas, media, analytics, reports, the inbox (messages and
comments), auto-reply rules, CSV import, RSS feeds, link-in-bio pages and team
access. Its tools can publish posts to your social accounts, send direct messages and
public replies, set up rules and feeds that keep replying or posting on their own,
publish or take down your link-in-bio pages, and delete posts, ideas, media, pages,
feeds and rules in PosteAhora. For workspace owners and admins they can also invite
people by email, change roles and remove people. They can't pay for anything or
connect social accounts. The full list is in
[plugin/README.md](plugin/README.md#what-the-servers-tools-can-do).

**Skills**

| Skill | What it does |
|-------|--------------|
| `get-started` | Show connected workspaces and accounts, and what to ask for |
| `schedule-content` | Create, schedule and publish posts across connected channels |
| `manage-scheduled-posts` | Review, change, publish or delete planned posts |
| `collect-post-ideas` | Brainstorm ideas straight into your Ideas board (never publishes) |
| `create-post-media` | Get images and videos ready for a post |
| `inbox-replies` | Read and answer messages and comments |
| `auto-replies` | Rules that answer comments and messages on their own |
| `import-and-feeds` | Posts from a CSV or an RSS feed |
| `link-in-bio` | Build, edit and publish a link-in-bio page |
| `team-access` | See, invite and remove workspace members |
| `analytics-report` | Summarize performance and seed follow-up ideas |

Just talk to Claude: *"schedule these 3 posts to Instagram and X for Tuesday
morning"* or *"who commented on my posts today?"*

## Security

Sign-in uses OAuth 2.1 with PKCE; no secret is stored in the plugin or in your
shell. Workspace membership, role and plan are re-checked on every request.

## Related

- MCP server (stdio / key-based): [`@posteahora/mcp`](https://github.com/posteahora/mcp)
- CLI: [`@posteahora/cli`](https://github.com/posteahora/cli)
- Docs: [posteahora.com/docs](https://posteahora.com/docs)

## License

MIT
