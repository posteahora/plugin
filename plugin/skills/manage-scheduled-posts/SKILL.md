---
name: manage-scheduled-posts
description: Review a user's PosteAhora posts (scheduled, drafts, published and failed) and change, reschedule, publish or delete the ones that have not gone out yet. Use when the user asks what is planned or what failed in PosteAhora, or wants to move, edit or cancel a PosteAhora post.
---

# Review and change posts

## See what is there

Call `list_posts`, newest first. Filter with `status` when the question is about one
kind: `scheduled`, `draft`, `queued` (being sent right now), `published`,
`partial_published` (some networks failed) or `failed`. Narrow to one network with
`platform`, or to one account with `accountId`. `limit` goes up to 200.

`list_posts` has no date filter. For "this week" or "the next two weeks", fetch the
scheduled posts and keep the ones whose `scheduled_at` falls in the range, read in
the user's time zone.

Present posts grouped by day, each with its time, networks (`platforms`) and the
first line of the caption. Do not dump raw ids unless the user asks.

For one post's details and per-network results, call `get_post_status`. Each entry in
`platform_results` reports one network; a successful one may carry
`remote_permalink`, the public link.

## Why a post failed

Read the failed network's entry in `platform_results` and explain it in plain words.
Common causes: the account needs reconnecting, the caption is over the network's
limit, the media does not fit the network, or a required option is missing (a
YouTube title, a Pinterest board, a TikTok privacy level). Offer the fix.

PosteAhora retries temporary network errors by itself: such a post goes back to
`scheduled` with a later time and the error in `platform_results`. Leave it alone and
tell the user a retry is planned. A post whose status is `failed` will not be sent
again; once the cause is fixed, create it again with the `schedule-content` skill.

## Change a draft or scheduled post

Only change posts whose status is `draft` or `scheduled`. Never call `update_post`
on a `published`, `partial_published`, `queued` or `failed` post: setting one back to
`scheduled` can send it to the networks a second time. A published post cannot be
edited on the networks from here.

`update_post` with the post `id` changes only the fields you pass:

- **Reschedule:** `status: "scheduled"` and a new future `scheduledAt`, as the user's
  local time without an offset (read in their profile time zone, or `timezone`).
- **Back to draft:** `status: "draft"`.
- **Edit text or media:** `caption`, `title`, `mediaUrls` (replaces the whole list),
  `mediaType`.

**Be careful with `platformOptions`.** By default it replaces the stored object, so
sending only `{ "youtube": { ... } }` would erase an X thread, a Threads thread, a
first comment or a TikTok privacy level stored on the same post. To change one option,
send only its keys with `platformOptionsMode: "merge"`; the rest stays. Read the
current options from `platform_options` in `get_post_status` or `list_posts` first.

Show the change and get a yes before calling `update_post`.

## Publish now

`publish_post_now` sends a draft or scheduled post immediately. This is public and
cannot be undone: confirm the caption, networks and media with the user first.
Check the result with `get_post_status` on the ids it returns.

## Delete

`delete_post` removes a draft or scheduled post so it never goes out. Name the post
(time, networks, first line) and get a yes first. Deleting a published post here
does not remove it from the social network.

## Report back

After any change, list what changed and what the post looks like now: time,
networks, status.
