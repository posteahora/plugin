---
name: analytics-report
description: Summarize how the user's published posts performed across networks with PosteAhora analytics, show the best posts and suggest what to post next. Use when the user asks how their PosteAhora posts did, for a PosteAhora analytics report, or what works best on the accounts connected to PosteAhora.
---

# Analytics report

This skill only reads data. It never publishes.

## Read

Call `get_analytics`:

- `period`: `7d`, `30d` (default), `90d` or `all`, by published date. Pick it from
  the user's question.
- `platform`: only when the user asks about one network, for example `instagram`.

## Summarize

1. **Totals** from `summary.totals`: views, likes, comments, shares, and reach,
   saves or impressions where present.
2. **By network** from `summary.byPlatform`: which network brings most of the
   engagement, and which lags.
3. **Top posts** from `posts`: rank by engagement (likes + comments + shares) and
   show the best three to five with the first line of the caption, the network and
   the numbers.
4. **Takeaway**: one to three concrete points tied to the numbers, such as which
   format, topic, network or posting time to do more of.

Use a short table for the per-network breakdown when there are several networks.

## Be accurate

- Report only numbers `get_analytics` returned. Never estimate or fill gaps.
- A `null` metric means the network does not report it; say so instead of showing 0.
- Metrics sync from each network about once an hour, so posts from the last few
  hours may show little or nothing yet. Say that rather than calling them weak.
- No published posts in the period: say so and offer a longer period.

## Next step

Offer to turn the takeaways into new ideas with the `collect-post-ideas` skill. Ask
before saving anything.
