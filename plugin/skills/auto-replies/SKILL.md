---
name: auto-replies
description: Set up, check and fix PosteAhora auto-replies on Instagram, Facebook Pages, Threads, Bluesky and Mastodon, such as a DM to everyone who comments a keyword, a reply to incoming DMs, a public reply or hiding spam, optionally only for Instagram followers. Use when the user wants PosteAhora to handle comment-to-DM, keyword auto-replies, a lead magnet sent by DM or "send the link to everyone who comments", or asks why a PosteAhora auto-reply did not fire.
---

# Auto-replies

An auto-reply rule answers real people on the user's behalf, around the clock, as
soon as it is enabled. Nothing is created or switched on before the user approves the
exact texts and triggers.

## 1. Pick the account

Rules belong to one connected account. Name it by `platform` (plus `username` when
several accounts on that network are connected), or by `connectedAccountId` from
`list_accounts`. Never guess an id.

- An account with `is_connected: false` or `requires_reauth: true` must be
  reconnected in PosteAhora (Connections) first.
- Rules need an active PosteAhora plan. Each account can have up to 20 rules.

## 2. Choose what the rule does

| `kind` | What happens | Networks |
|---|---|---|
| `comment_dm` | A matching comment gets a private DM, optionally also a public reply | Instagram, Facebook |
| `dm_reply` | An incoming DM gets a DM back | Instagram, Facebook |
| `comment_reply` | A public reply under the comment, no DM | all five |
| `comment_hide` | The matching comment is hidden (spam) | Instagram, Facebook, Threads |

"Send the link to everyone who comments GUIDE" is `comment_dm`. Threads, Bluesky and
Mastodon are checked about every 10 minutes, so their replies are not instant.

## 3. Set the trigger

- **Keywords.** `keywords` (up to 20, each up to 60 characters) with
  `matchMode: "contains"` (default) or `"exact"` for the whole comment. Use
  `matchMode: "any"` to answer every comment or DM. `comment_hide` always needs
  keywords.
- **Which posts.** By default the rule watches all posts. When the user means one
  post, pass `posts`: `["latest"]` for the newest one, or the link they pasted. The
  reply's `posts` shows which post each entry matched; tell the user. `posts` applies
  to comment rules only.
- **Replies to comments** are skipped by default (`ignoreReplies: true`).
- **DM rules** (`dm_reply`): `dmTrigger` is `message` (default), `story_reply` or
  `story_mention` (Instagram only; a story mention needs `matchMode: "any"`), or `ad`
  (people who came from a Click-to-Message ad in the last 24 hours, optionally limited
  by `adIds`).

## 4. Write the messages

- `dmText`: the DM (up to 1,000 characters, or 640 with buttons). Required for
  `comment_dm` and `dm_reply`.
- `dmButtons`: up to 3 link buttons `{ "title": "Get the guide", "url": "https://..." }`,
  titles up to 20 characters. A button is the reliable way to deliver a link.
- `publicReplyText`: the public reply under the comment (up to 2,200; Threads and
  Mastodon 500, Bluesky 300). Required for `comment_reply`; a short "Sent you a DM"
  on a `comment_dm` rule tells others the keyword works.
- `publicReplyVariants`: up to 4 more versions of `publicReplyText`. Each answered
  comment gets the next one in turn, so replies do not all look the same.
- Personalize with `{first_name}` (Facebook) or `{username}` (Instagram, Threads,
  without the @), with a fallback after a pipe: `{first_name|there}`. A public reply
  can also use `{mention}` to tag the commenter.
- `disclosureText` adds a short line to every DM, such as "Automated reply".
- `likeComment: true` likes the matching comment on Instagram and Facebook
  (`comment_dm` and `comment_reply`).

Plain text only: no Markdown, real line breaks, never the two characters `\n`.

## 5. Optional: only for followers (Instagram)

For `comment_dm` and `dm_reply` on Instagram, `followGate` sends the DM only to people
who follow the account:

```json
{
  "followGate": {
    "text": "Follow @maria.shop, then tap the button and the guide is yours.",
    "button": "I followed",
    "retry_text": "I don't see the follow yet. Follow the account and tap again."
  }
}
```

The person first gets `text` with the `button` (up to 20 characters). Tapping it makes
PosteAhora ask Instagram whether they follow; a follower gets `dmText`, anyone else
gets `retry_text` with the same button. A follower who writes in by DM gets `dmText`
straight away. Send `followGate: null` to remove the check. Offer the gate whenever
the user wants comments to turn into followers.

## 6. Optional: a multi-step DM

Put the first message in `dmText` and the branches in `flow`:

```json
{
  "dmText": "Hi {username|there}! What are you after?",
  "flow": {
    "root_replies": [{ "title": "Prices", "next": "prices" }, { "title": "Free guide", "next": "guide" }],
    "steps": [
      { "id": "prices", "text": "Plans start at $19/month.", "buttons": [{ "title": "See plans", "url": "https://example.com/pricing" }] },
      { "id": "guide", "text": "Here it is.", "buttons": [{ "title": "Get the guide", "url": "https://example.com/guide" }] }
    ]
  }
}
```

Up to 8 steps, up to 4 quick replies per message, titles up to 20 characters. A
reply's `next` is a step `id` or `"root"`. Step ids you choose must not start with `$`.

## 7. Confirm, then create

1. Show the plan: account, kind, keywords and match mode, which posts, every message
   exactly as it will be sent, buttons, the follower check and the flow.
2. Wait for an explicit yes. If the user is unsure, create the rule with
   `isEnabled: false` and say it is paused.
3. Call `create_automation`. A validation error names the field to fix; fix it and
   retry once, or ask the user.
4. Report the rule's name, its trigger and whether it is on.

## 8. Test it and find out why it did not fire

The account's own comments and DMs are always ignored, so the user must test from
another account. Then call `list_automation_events` (filter by `ruleId`) and explain
each `skipped` event:

- `no_rule`: no enabled rule matched; check the keywords, the match mode and the posts.
- `reply`: the comment was a reply to another comment and `ignoreReplies` is on.
- `self`: the account commented on its own post.
- `cooldown`: this person already got this rule's DM in the last 24 hours.
- `expired`: too late to answer (DMs within 24 hours, comment DMs within 7 days).
- `no_scope`: the account is missing a permission; reconnect it in PosteAhora.
- `plan`: the PosteAhora plan is not active.
- `not_eligible`: the network refused to message this person.

## 9. Manage existing rules

- `list_automations` (optionally by account) and `get_automation` read rules.
- `update_automation` changes only the fields sent. Pause or resume with
  `isEnabled`. The account cannot change; delete and recreate instead.
- `delete_automation` removes a rule permanently. Confirm first; pausing is the safer
  default when the user only wants it to stop for now.
