---
name: get-started
description: Show a PosteAhora user what the plugin can do and which workspace and social accounts it is connected to, and point them to a first task. Use right after the plugin is installed, or when the user asks what PosteAhora can do here or which accounts are connected.
---

# Getting started with PosteAhora

PosteAhora publishes to the social accounts connected in the user's PosteAhora
workspaces. Every tool acts inside a workspace the user ticked at sign-in, with
their own role there.

## 1. Show where they are connected

1. Call `list_workspaces` and name the workspaces marked `active: true`: the ones
   this connection can use. With more than one, pass `workspace` on every call and
   ask which one when the user has not said. To add another workspace, the user
   signs in again and ticks it.
2. Call `list_accounts` (once per workspace) and list the accounts by network with their handle.
   - Flag any account with `is_connected: false` or `requires_reauth: true`: it
     needs reconnecting in PosteAhora under Connections before it can post.
   - No accounts at all: tell the user to connect one at
     https://posteahora.com/connections, then come back.

Read-only so far: nothing is created or changed.

## 2. Say what they can do

Keep it to a short list with one example prompt each:

- **Post and schedule** to Instagram, TikTok, YouTube, X, LinkedIn, Threads,
  Facebook, Bluesky, Pinterest, Mastodon, Telegram, Discord, WordPress, Dev.to,
  Tumblr and Google Business Profile, including X and Threads threads and
  Instagram and Facebook first comments. "Schedule this to LinkedIn and X for
  tomorrow at 10:00."
- **Add images and video** from a link or a file. "Use this Google Drive video for
  a Reel."
- **See and change what is planned.** "What do I have scheduled next week?"
- **Keep a backlog of ideas.** "Give me 8 post ideas for my coffee shop."
- **Answer messages and comments.** "Who wrote to me today?"
- **Load a content plan** from a CSV, or post new blog articles from an RSS feed.
  "Import this table as scheduled posts."
- **Build a link-in-bio page.** "Add my new video to my bio page."
- **Check results.** "How did my posts do this month?"
- **Auto-reply to comments and DMs**, optionally only for Instagram followers.
  "DM the guide link to everyone who comments GUIDE on my latest post."

Then ask what they want to do first.

## Rules for every task

- Target each network by `platform`; add `username` (or an `accountId` from
  `list_accounts`) when the user has several accounts there. If the call lists
  several matches, ask the user which one.
- Publishing is public and cannot be recalled: show the exact caption, accounts,
  media and time, and publish or schedule only after the user says yes. When in
  doubt, save a draft.
- For the details, follow the matching skill: `schedule-content`,
  `create-post-media`, `manage-scheduled-posts`, `collect-post-ideas`,
  `analytics-report`, `auto-replies`, `inbox-replies`, `link-in-bio`,
  `import-and-feeds`, `team-access`.
