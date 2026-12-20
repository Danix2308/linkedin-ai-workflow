---
name: linkedin-post
description: Write one LinkedIn post as a registered test toward booked meetings. Use when asked for a LinkedIn post, a hook, a draft, or "post about X" in this repo.
---

# linkedin-post

Follow [docs/writing-posts.md](../../../docs/writing-posts.md) and
[docs/agent-rules.md](../../../docs/agent-rules.md). In short:

1. Read `brief.md` (ask for the missing facts; never invent them), the scoreboard and
   `logs/LESSONS.md`.
2. Fill an experiment card from `templates/experiment-card.md`. No card, no post.
3. Get one specific true thing. If the idea is thin, ask once: what happened, to whom, what it cost
   or returned.
4. Write three hooks from three different patterns. Drop the weak ones and say why.
5. Write the post on the strongest hook, in the tone the test calls for: one idea, one pain,
   numbers over adjectives.
6. Humanize it, then run every hard rule. Any `{{...}}` left means status `Blocked`.
7. Output the post in a fenced block, then a receipt: experiment ID, rung, hook pattern, tone, length,
   checks passed or failed.
8. Add the row to the Posts tab (or print the CSV row if the sheet is not connected).

Images may be generated with GPT images at any time. A video is made through the Claude chat
"To generate videos", and only after telling the owner and getting a yes
([docs/tools.md](../../../docs/tools.md)).

Publishing follows the mode in the `How it works` tab. If no permitted publishing method is
connected, hand the copy-ready block to the owner.
