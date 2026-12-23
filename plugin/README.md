# PosteAhora plugin for Claude

PosteAhora is a social media scheduler. This plugin connects Claude to your
PosteAhora workspace so it can draft, schedule and publish posts to 16 networks
(Instagram, TikTok, YouTube, X, LinkedIn, Threads, Facebook, Bluesky, Pinterest,
Mastodon, Telegram, Discord, WordPress, Dev.to, Tumblr and Google Business
Profile), keep a backlog of post ideas, and report on how published posts
performed.

You need a PosteAhora account on a paid plan, with at least one connected social
account. Every plan starts with a 7-day free trial; a card is required to start it.

## What's inside
- `.mcp.json` declares one remote MCP server, `https://mcp.posteahora.com/mcp`.
  You sign in with OAuth; there is nothing to edit or export.
- `skills/` holds eleven skills:

| Skill | What it does |
|-------|--------------|
| `get-started` | Shows the connected workspaces and accounts and what you can ask for. Read-only. |
| `schedule-content` | Drafts, schedules or publishes posts. Tells Claude to show the full plan and wait for your yes first. |
| `manage-scheduled-posts` | Reviews planned and failed posts; changes, publishes or deletes them after your yes. |
| `collect-post-ideas` | Brainstorms post ideas and saves them to your Ideas board. Never publishes. |
| `create-post-media` | Puts images and videos into PosteAhora so a post can use them. |
| `inbox-replies` | Shows new messages and comments and sends the replies you approve. |
| `auto-replies` | Sets up rules that answer comments and messages on their own, after your yes. |
| `import-and-feeds` | Creates posts from a CSV or from an RSS feed, after a preview. |
| `link-in-bio` | Builds, edits and publishes your link-in-bio page. |
| `team-access` | Shows who has access; invites, changes roles or removes people after your yes. |
| `analytics-report` | Reads views, likes, comments and shares and summarizes what worked. Read-only. |

The plugin contains no hooks, scripts or local commands.

## What the server's tools can do

The plugin brings one remote server, `https://mcp.posteahora.com/mcp`. Some of
its tools act on your real accounts. In plain words:

**Publish posts and pages in public**
- `create_post` (with status `published`), `publish_post_now` and `approve_post`
  publish posts to the social accounts you name. `schedule_post`, `update_post`
  and `import_posts` (up to 500 posts from a CSV) can set posts to publish later
  without another question.
- `create_feed` and `update_feed` turn new items of an RSS feed into posts. By
  default they become drafts; with `autoPublish` they go public with no review.
- `publish_link_page` makes the draft of your link-in-bio page public.
  `create_link_page`, `update_link_page` and the block tools can do the same when
  told to publish. `update_link_page` can also change the page's address or take
  it offline.

**Send messages to people**
- `send_message` sends a direct message from your account, and `reply_to_comment`
  posts a public reply. Both reach people at once and can't be unsent here.
- `create_automation` and `update_automation` set up auto-reply rules. While a
  rule is on, PosteAhora itself sends direct messages, posts public replies,
  likes or hides comments for people who write to your account, day and night,
  until you pause or delete the rule.

**Change who has access (workspace owners and admins only)**
- `invite_member` emails an invitation to join your workspace.
  `cancel_invitation` cancels it.
- `change_member_role` changes a person's role, and `remove_member` takes their
  access away. No tool gives the Admin role or changes owners and admins.

**Delete**
- `delete_post` removes a post from PosteAhora and cancels it if it was
  scheduled. It does not remove a post that is already live on a network.
- `undo_import` deletes the drafts and scheduled posts of one CSV import.
- `delete_media` deletes an uploaded file for good. A file in use is refused
  unless the tool is told to force it.
- `delete_link_page` deletes a page with its address and statistics for good;
  `delete_link_block` removes one block from the draft.
- `delete_idea`, `delete_feed` and `delete_automation` delete an idea, a feed or
  a rule for good.

**Create or change things inside your workspace**
- `create_post` (drafts), `update_post`, `request_post_changes`, `create_idea`,
  `update_idea`, `create_link_page`, `add_link_to_page`, `update_link_block`,
  `create_report`, `mark_conversation`.
- `media_import_url`, `create_upload_url` and `upload_media_inline` put a media
  file you choose into PosteAhora storage, at a public link.

**Only read**
- `list_workspaces`, `list_accounts`, `list_boards`, `list_presets`,
  `list_posts`, `get_post_status`, `list_ideas`, `list_account_media`,
  `list_media`, `get_analytics`, `get_best_times`, `list_inbox`,
  `get_conversation`, `list_feeds`, `list_link_pages`, `get_link_page`,
  `get_link_page_stats`, `list_reports`, `get_report`, `list_automations`,
  `get_automation`, `list_automation_events`, `list_team`, `get_profile`.

**What no tool can do**
- Pay, buy or change your plan.
- Read or set passwords, or connect and disconnect social accounts.

Whether Claude Code asks before a tool runs depends on your permission settings:
a tool you have allowed runs without asking. Tools that publish at once, overwrite
or delete are marked as destructive; `schedule_post`, `import_posts` and
`create_feed` are not, although they can lead to public posts later. The
`schedule-content` skill tells Claude to show the plan and wait for your yes. That is an
instruction to Claude, not a lock on the server.

## Setup
1. Install the plugin.
2. In Claude Code, run `/mcp`, pick **posteahora** and choose **Authenticate**.
   On claude.ai and the desktop app, connect PosteAhora when Claude asks.
3. Sign in to PosteAhora in the browser (email or Google) and tick the
   workspaces Claude may work in.

Every tool call runs in one of those workspaces with your role there: a viewer can
read but not create or publish. With several workspaces ticked, each call names the
one it is for. To change the list, disconnect and sign in again.

## Example prompts
- "Brainstorm 8 post ideas about our spring launch and add them to my ideas board."
- "Schedule this caption to Instagram and LinkedIn for Tuesday at 9:00: …"
- "Post this to X and Threads now: …" (the skill tells Claude to show the plan first)
- "Who wrote to me today? Draft replies." (the skill tells Claude to send only what you approve)
- "DM the guide link to everyone who comments GUIDE on my latest post."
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
