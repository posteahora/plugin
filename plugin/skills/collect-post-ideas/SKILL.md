---
name: collect-post-ideas
description: Brainstorm social media post ideas for the user's niche and save them to the PosteAhora Ideas board without publishing anything, or turn a saved idea into a post. Use when the user wants post ideas saved to PosteAhora, or asks to fill, review or use their PosteAhora Ideas board.
---

# Collect post ideas

The Ideas board is the backlog. This skill only saves ideas; nothing is published.

## Gather (ask only what is missing)

- **Niche or topic**, for example "a journaling app" or "my founder brand".
- **How many** ideas; default 8.
- **Language and tone**; default to the language the user writes in.
- Optional **tags** for filtering the board.

If the user has posted before and wants ideas based on what worked, read
`get_analytics` first and build on the best performers.

## Write the ideas

For each idea:

- a short **title** (up to 60 characters);
- a **caption**, hook first, already ready to publish;
- 2 to 4 **tags**.

Vary the angle across the batch: how-to, story, contrarian take, behind the scenes,
social proof, question or poll, list, before and after.

An idea becomes a real post later and its caption ships byte for byte, so:

- one empty line between blocks, real line breaks, never the two characters `\n`;
- no Markdown (`**bold**`, `- bullets` and `[text](url)` show up literally);
- hashtags inside the caption as the last block. `tags` only label the board and
  never reach a network.

## Save

Show the list and ask before saving when the user may want to edit it; save
directly when they asked you to just fill the board.

Call `create_idea` once per idea with `{ title, caption, tags, status: "unassigned" }`.
Leave `mediaUrls` empty unless the user gave media (see `create-post-media`).

If one call fails, say which idea and keep going with the rest.

Then report a numbered list of the saved titles and where they are: the Ideas board,
column "Unassigned".

## Work with existing ideas

- `list_ideas` reads the board. Columns are `unassigned`, `todo`, `in_progress`,
  `done`.
- `update_idea` edits an idea or moves it with `status`; `tags` and `mediaUrls`
  replace the whole list.
- `delete_idea` removes one permanently. Confirm first.
- To turn an idea into a post, take its caption and media into the
  `schedule-content` skill, then move the idea to `done`.
