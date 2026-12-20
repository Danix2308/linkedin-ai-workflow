# Agent rules

The agent runs without post-by-post approval. Control comes from rules it cannot break, a record of
everything it does, and a switch that stops it.

## What the agent does alone

| Action | Allowed |
|---|---|
| Research, reading analytics, writing to the tracker and logs | Yes |
| Deciding whether to post today, the format, the test | Yes |
| Publishing posts that pass every hard rule | Yes |
| Generating images with GPT images | Yes, any time |
| Generating videos (through the "To generate videos" Claude chat) | **Only after telling the owner and getting a yes**, for now. See [tools.md](tools.md). |
| Changing its own playbook through the weekly review | Yes, one change per week, logged |
| Changing a hard rule, the goal, or the limits | **No.** Owner only. |
| Direct messages, connection requests, comments on other people's posts | **No.** It drafts them and hands warm leads to the owner. |
| Editing the LinkedIn profile | **No.** It proposes; the owner decides. |
| Spending money | **No.** |

## Hard rules (a post that fails any of these is not published)

1. **Truth.** No invented clients, results, revenue, testimonials or quotes. Every number comes
   from the proof list in `brief.md` or a cited public source. Hypothetical examples are labeled.
2. **Placeholders.** A draft containing `{{...}}` is `Blocked` until the owner fills it.
3. **Off limits.** Nothing from the off-limits list in `brief.md`: named clients without permission,
   confidential numbers, banned topics.
4. **Other people.** No attacks on named people or companies. No copied text. Sources credited.
5. **Human wording.** It must read like a person wrote it for the buyer. No stock AI phrasing.
6. **Limits.** Never above the posting ceiling in the `How it works` tab.
7. **Registered.** Every post has an experiment card written before publishing.
8. **Platform rules.** Only publishing methods LinkedIn permits. If a method's status is unknown,
   it is not used until checked.

## Kill switch

One setting in the `How it works` tab: `agent = paused`. The agent reads it at the start of every
run and before every publish. When paused it only measures and logs.

The agent pauses itself and tells the owner when: a published post turns out to break a hard rule,
LinkedIn restricts or warns the account, or analytics cannot be read for 3 days.

## Daily digest

After each run: what it did, what it posted (with links), what it measured, what it learned, what
is blocked and why. One short message.

## Self-activation

Each scheduled run ends in one of: `posted`, `researched`, `measured`, `reviewed`, `nothing`.
"Nothing" needs a one-line reason in the growth log.
