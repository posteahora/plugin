---
name: schedule-content
description: Create a draft, scheduled or immediate social media post with PosteAhora, including X and Threads threads, Instagram and Facebook first comments, per-network captions and the options YouTube, TikTok and Pinterest require. Use when the user asks to post, publish, schedule or plan content with PosteAhora or on the accounts connected to it.
---

# Schedule and publish posts

This skill can publish to public social networks. A published post cannot be
recalled from PosteAhora, so nothing goes out before the user approves the exact
text, accounts, media and time.

## 1. Find the accounts

Each target in `accountMappings` is `{ platform }`, plus whichever of these you have:

- Nothing more when the user has one account on that network; PosteAhora picks it.
- `username` when the user names the account ("@maria.shop", or a profile link).
- `accountId` from `list_accounts` when you already looked them up. Never guess an id.

When several accounts match, the call fails with the list of them: ask the user which
one and retry with its `username` or `accountId`. Call `list_accounts` when the user
wants to see their accounts or a call reports an account problem.

- Skip an account with `is_connected: false` or `requires_reauth: true` and tell the
  user to reconnect it in PosteAhora (Connections).
- No account for a requested network: say so and leave that network out.
- A `403` on create means the user's role in this workspace is view-only.

## 2. Gather what is missing

Ask only for what the user did not give:

- **Text.** Offer to draft it when the user only gives a topic.
- **Networks.** Map each one to an account from step 1.
- **When.** Now, a specific time, or a draft. Send the time as the user said it,
  without an offset (`2026-12-05T10:00`): PosteAhora reads it in the time zone saved
  in their profile, or in `timezone` (IANA, e.g. `Europe/Madrid`) if you pass one. It
  must be in the future. The response returns `scheduledAt` in UTC and the `timeZone`
  used; confirm the time back to the user in their words.
- **Media.** Use the `create-post-media` skill to turn a file or link into a
  `publicUrl` for `mediaUrls`. Never invent a media URL.

## 3. Write the caption so it publishes correctly

PosteAhora publishes the caption byte for byte.

- Separate blocks (hook, body, call to action, link, hashtags) with exactly one empty
  line. Use real line breaks, never the two characters `\n`.
- No Markdown. `**bold**`, `- bullets` and `[text](url)` show up literally; use emoji
  or numbers for lists. Discord is the only exception.
- Hashtags go inside the caption as the last block. The `hashtags` field is stored
  but never published.
- No URLs in Instagram or TikTok captions; write "link in bio" instead.
- Adapt the cut per network instead of pasting one paragraph everywhere. Limits:
  X 280 (25,000 with X Premium), Threads 500, Bluesky 300, Mastodon 500,
  Pinterest 800, LinkedIn 3,000, Instagram 2,200, TikTok 2,200, Telegram 4,096
  (1,024 with media).

When one caption cannot fit every network, keep `caption` for the longest and pass
overrides in `platformCaptions`, keyed by platform id:

```json
{ "caption": "Longer LinkedIn version", "platformCaptions": { "twitter": "Under 280", "threads": "Under 500" } }
```

A draft stays one post and keeps only the shared `caption`, so for a draft keep the
shared caption within the tightest limit.

## 4. Threads, first comments and network options

All of these go in `platformOptions`, keyed by platform id.

**X thread.** `twitter.chainItems`: up to 24 posts after the caption, each
`{ "text": "...", "mediaUrl": "optional, one image" }`, each within the X limit. X threads
need a monthly or yearly PosteAhora plan, and an X post containing a link needs Pro.

**Threads thread.** `threads.chainItems`: up to 9 replies after the caption, each
`{ "text": "...", "mediaUrl": "optional", "mediaType": "image" | "video" }`,
500 characters each. Replies need the `threads_manage_replies` permission; if a
connection lacks it, the main post still publishes and the user should reconnect
Threads.

**First comment.** `instagram.firstComment` or `facebook.firstComment`: one comment
(up to 2,200 characters) posted under the post right after it publishes. It is the
usual place for a link on Instagram. It needs a paid plan with automations, is not
posted on Stories, and a failed comment never blocks the post.

```json
{
  "twitter": { "chainItems": [{ "text": "2/ The why" }, { "text": "3/ Try it: https://example.com" }] },
  "threads": { "chainItems": [{ "text": "The why" }] },
  "instagram": { "firstComment": "Link: https://example.com" }
}
```

**Required options. A post without them is rejected or publishes wrong:**

- **YouTube** (video only): `title` (top level or `youtube.title`, max 100),
  `youtube.categoryId` (a name such as "Education" or "Gaming" works, or the number,
  "22" = People & Blogs) and `youtube.madeForKids`.
  Privacy defaults to private; set `youtube.privacyStatus` to "public" when the user
  wants it public.
- **TikTok**: always send `tiktok.privacyLevel` (`PUBLIC_TO_EVERYONE`,
  `MUTUAL_FOLLOW_FRIENDS` or `SELF_ONLY`) and pass `mediaType`. Photos must be JPEG
  and hosted by PosteAhora. A photo post's title is `tiktok.photoTitle`.
- **Pinterest**: set `pinterest.boardName` to the board the user names (or
  `pinterest.boardId` from `list_boards`); a Pin needs at least one image. If the
  name matches no board, or several, the error lists the boards to choose from.
- **X poll**: `twitter.poll = { "enabled": true, "options": ["A", "B"], "durationMinutes": 1440 }`;
  2 to 4 options of up to 25 characters, no media.
- **Instagram or Facebook Reels**: pass `postType: "reel"` with a video.

## 5. Confirm, then create

1. Show the plan: each caption exactly as it will publish (real line breaks), the
   accounts, the media, any thread or first comment, and the time.
2. Wait for an explicit yes. If the user hesitates, create a draft instead.
3. Create:
   - Draft: `create_post` with `status: "draft"`.
   - Schedule: `schedule_post` with `scheduledAt`.
   - Publish now: `create_post` with `status: "published"`.
4. Report what happened: one post id per network for scheduled or published posts
   (several ids for several networks is correct, not a duplicate).

## 6. Check the result

For an immediate post, call `get_post_status` on the returned ids. Each network
reports its own result in `platform_results`; a successful entry's
`remote_permalink` is the public link. TikTok and video uploads can stay `queued`
for a few minutes; that is normal, so check again rather than retrying. If one
network fails, report it and leave the others alone.
