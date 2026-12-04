# PosteAhora

PosteAhora schedules and publishes social media posts to 16 networks:
Instagram, TikTok, YouTube, X, LinkedIn, Threads, Facebook, Bluesky,
Pinterest, Google Business Profile, Mastodon, Telegram, Discord, WordPress,
Dev.to and Tumblr. This extension connects the `posteahora` MCP server at
`https://mcp.posteahora.com/mcp`. The first call opens a browser to sign in
with a PosteAhora account; there is no API key to set.

## How to work with it

- Call `list_workspaces` and `list_accounts` first. Posts can only go to
  accounts that are connected in PosteAhora, and every post needs an account id.
- Write a separate caption per network when the user targets several: X
  counts weighted characters (280), LinkedIn and Facebook allow long text,
  Instagram and TikTok need media.
- Media: import a public URL with `media_import_url`, or get an upload URL
  with `create_upload_url` and PUT the file to it. Pass the returned public
  URL in the post's `mediaUrls`.
- Pinterest posts need a board (`list_boards`). YouTube accepts video only.
- Use `create_post` with status `draft` to save, `schedule_post` with an
  ISO 8601 `scheduledAt` to schedule, and publish immediately (`create_post`
  with status `published`, or `publish_post_now` for an existing draft) only
  when the user asks for it. Confirm the time zone before scheduling.
- Check the result with `get_post_status`; report failures with the error the
  tool returns instead of retrying blindly.
- `create_idea` and `list_ideas` keep unscheduled post ideas.
  `get_analytics` returns per-post and per-account metrics.

Docs: https://posteahora.com/docs/mcp/claude (setup is the same in every MCP
client). Support: hello@posteahora.com.
