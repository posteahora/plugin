---
name: create-post-media
description: Get images and videos into PosteAhora so they can be attached to a post or idea, from a public link, a Google Drive or Dropbox share link, or a file the user has. Use when a PosteAhora post or idea needs media, or when the user shares an image or video to post with PosteAhora.
---

# Add media to a post

Every media method returns a `publicUrl` on cdn.posteahora.com. Put that URL in
`mediaUrls` of `create_post`, `schedule_post`, `update_post` or `create_idea`, or in
a thread reply's `mediaUrl`. Never invent a URL or reuse one you did not get back
from these tools.

The file may already be there: `list_media` lists uploaded images and videos, and a
file's `url` works in `mediaUrls` without uploading again. `delete_media` removes a
file for good: name it and get a yes first, and use `force` only after the user
agreed to break the posts or pages that still use it.

## Pick the method

**A public link** (a website image, a CDN file, a Google Drive or Dropbox share link):
call `media_import_url` with `url`. PosteAhora downloads the original, up to 512 MB,
with no quality loss, and the same link imported twice is stored once. Drive and
Dropbox files must be shared with anyone who has the link; a folder link is refused,
so ask for the single file's link.

**A file you can read** (one the user attached, or one you generated):

1. Call `create_upload_url` with `filename`, the exact `sizeBytes` and, if you know
   it, `contentType`.
2. Upload the raw bytes with HTTP PUT to the returned `uploadUrl` right away; it
   expires in about five minutes. Expect HTTP 200.
3. Use the returned `publicUrl`.

This keeps the original quality and is the only way for a video file.

**One small image you cannot PUT** (your environment blocks the upload host):
`upload_media_inline` with the image base64-encoded in `dataBase64`. Images only,
up to 8 MB, one at a time. Never send video this way.

If none of these works for a file, ask the user for a public or shared link to it
and use `media_import_url`.

## What each network accepts

- **Instagram:** up to 10 images or videos as a carousel. A Reel (`postType: "reel"`)
  or a Story (`postType: "story"`) is one item.
- **TikTok:** one video, or up to 35 photos. Photos must be JPEG; PNG is rejected.
  Always pass `mediaType`.
- **X:** up to 4 images, or one video. Each thread reply carries at most one image.
- **Threads:** up to 20 images or videos; each thread reply carries one item.
- **YouTube:** one video, nothing else.
- **Pinterest:** one image, 2 to 5 images as a carousel, or one video.
- **LinkedIn:** up to 20 images, or one video, not both.
- **Facebook:** up to 10 images, or one video; a Reel is one video.
- **Bluesky:** up to 4 images, no video. **Mastodon:** up to 4 images or videos.
- **Telegram, Discord:** up to 10 images or videos.
- **Google Business Profile:** one photo. **WordPress:** one featured image.

In a post to several networks, a network with a lower cap gets only the first items
of `mediaUrls`, so put the most important image first. A network that cannot take
the media type at all (video to Bluesky, an image to YouTube) fails, so tell the
user before scheduling and offer to leave that network out.

## Tell the user

Confirm what was uploaded (file name and type) before you use it in a post. If an
import or upload fails, say which file and why, and do not create the post with
that media missing unless the user agrees.
