---
name: import-and-feeds
description: Create many PosteAhora posts at once from a CSV or a table, undo an import, and turn an RSS or blog feed into posts automatically. Use when the user wants to load a spreadsheet or content plan into PosteAhora, schedule in bulk with PosteAhora, or have PosteAhora post new blog articles to their networks.
---

# Bulk import and RSS feeds

## Import posts from a CSV

`import_posts` takes CSV text, header row first, up to 500 rows. Columns:

- `caption`, `channels` (`platform:@handle`, several separated by `|`)
- `scheduled_at` (`YYYY-MM-DD HH:mm`; empty makes a draft), `timezone`
- `media_urls` (separated by `|`), `post_type`, `title`, `hashtags`
- `caption_<platform>` and `option_<platform>_<key>` for one network

Steps:

1. Call `list_accounts` for the exact handles. Build the CSV from the user's table and
   do not fill gaps with invented text, dates or links.
2. Call `import_posts` without `commit`: it only checks the file. Show how many posts
   are ready, the first and last date, and every problem by row.
3. After a yes, call it again with `commit: true`. If the answer has `nextRow`, call
   again with the same `csv`, `startRow: nextRow` and the `batchId`, until there is no
   `nextRow`.
4. Keep the `batchId`: `undo_import` deletes the drafts and scheduled posts of that
   import. Posts already published stay. Confirm before undoing.

## Post new articles from a feed

1. Ask for the address of the feed itself, not of the website, and which accounts to
   post to. YouTube and Pinterest cannot be feed channels.
2. Call `create_feed` with `preview: true`. It saves nothing and shows sample captions.
   Adjust `captionTemplate` (`{{title}}`, `{{link}}`, `{{description}}`).
3. After a yes, call it without `preview`. Articles already in the feed are not posted.

By default new articles become drafts to review. Set `autoPublish: true` only when the
user asked for posts to go out with no review, and say that they will be public.

`list_feeds` shows each feed and its last check. `update_feed` pauses it
(`isEnabled: false`) or changes it; `channels` replaces the whole list. `delete_feed`
stops it for good; posts it already made stay.
