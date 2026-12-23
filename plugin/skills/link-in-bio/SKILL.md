---
name: link-in-bio
description: Create, edit, publish and measure a PosteAhora link-in-bio page (posteahora.com/@handle) with links, social icons, text, gallery, video, app and email sign-up blocks. Use when the user wants a PosteAhora bio link page, to add or change a link on it, restyle it, or see how many clicks it gets.
---

# Link-in-bio pages

A page has a draft and a live version. Edits go to the draft; visitors see them only
after `publish_link_page`, or when a call has `publish: true`.

## Find or create the page

1. Call `list_link_pages`. Before changing a page, call `get_link_page` to read its
   design and every block, so you change only what the user asked for.
2. No page yet: ask for the handle (3 to 30 characters: a-z, 0-9, dot, underscore) and
   call `create_link_page` with `handle`, `profile`, `design` and `blocks`. It stays a
   draft unless `publish: true`. The plan limits the number of pages.

## Edit it

- **Add a block:** `add_link_to_page` with `type`: `link`, `app`, `header`, `text`,
  `socials`, `youtube`, `gallery`, `email` or `divider`, and only the fields of that
  type. `position` is `top`, `bottom` or a 0-based place.
- **Change, move, hide or time a block:** `update_link_block` with `blockId`. Use
  `visible: false` to hide it, `startsAt` / `endsAt` to show it for a period. `items`
  and `images` replace the whole list.
- **Remove a block:** `delete_link_block`.
- **Name, bio, avatar, look, SEO:** `update_link_page`. A new `theme` resets accent,
  button, radius, font and background unless you send them too.

Never invent a URL: use the ones the user gave.

## Ask first

Get a clear yes before you publish, change the handle (the old address stops working
at once), take the page offline (`isPublished: false`) or call `delete_link_page`,
which also deletes the statistics and has no undo.

## Results

`get_link_page_stats` returns views, visitors, clicks and click-through rate, clicks
per block and where visitors came from, for up to 365 days. Name the best and the
weakest block and suggest one change.

After publishing, give the user the public URL to put in their social bios.
