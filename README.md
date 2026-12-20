# LinkedIn AI Workflow

An agent workflow that runs one LinkedIn profile toward one goal: **booked meetings**.

It researches what works, writes posts, records every result in a Google Sheet, and changes its own
playbook from the evidence. It is built to work like a scientist and a professional marketer: every
post is a test with a prediction written before it goes out.

## The goal

| | |
|---|---|
| Goal | Qualified meetings booked through the booking link |
| Why not likes or followers | They are easy to move and do not pay. They are tracked only as early signals. |
| How a post is judged | Against this account's own median, never on raw numbers |

Full definition, the metric ladder and the baseline: [docs/goal.md](docs/goal.md).

## The loop

```mermaid
flowchart LR
  W[Wake up<br/>scheduled] --> S[Read scoreboard,<br/>lessons, idea inbox]
  S --> D{Act today?}
  D -->|no| W
  D -->|research| R[Find outlier posts<br/>and trends]
  D -->|post| P[Write post as a<br/>registered test]
  R --> P
  P --> C[Checks: truth, plain wording,<br/>limits]
  C --> L[Publish + add row<br/>to tracker]
  L --> M[Measure at 24 h<br/>and 7 days]
  M --> B[Scoreboard:<br/>what beat the median]
  B --> V[Weekly review:<br/>one change to try]
  V --> S
```

1. **Wake up.** A scheduled run starts the agent. It reads the scoreboard, the lessons log and the
   idea inbox before anything else.
2. **Decide.** It may post, research, or do nothing. Doing nothing is a valid result.
3. **Research.** It looks for posts that beat their author's usual numbers, and for trends among the
   target buyers. See [docs/research.md](docs/research.md).
4. **Write.** Each post is tied to one belief being tested. See [docs/writing-posts.md](docs/writing-posts.md).
5. **Check.** Truth, plain human wording, limits. A post that fails a hard rule is not published.
   See [docs/agent-rules.md](docs/agent-rules.md).
6. **Record.** One row per post in the tracker. See [docs/tracker-sheet.md](docs/tracker-sheet.md).
7. **Measure and learn.** Numbers at 24 hours and 7 days, a scoreboard, and a weekly review that
   makes exactly one change. See [docs/improving-posts.md](docs/improving-posts.md).

## The owner's role

The owner does not approve posts. The one exception, for now, is video. The owner can:

- drop ideas, links or styles into the **Idea inbox** tab ("look at this style"),
- keep [templates/brief.md](templates/brief.md) current: the buyer, the offer and the list of real proof,
- answer yes or no when the agent wants to build a video (for now it must ask first),
- read the daily digest and the lessons log,
- stop everything with the kill switch.

## What is in this repo

| Path | What |
|---|---|
| [docs/goal.md](docs/goal.md) | The goal, the metric ladder, the baseline |
| [docs/writing-posts.md](docs/writing-posts.md) | How a post is written |
| [docs/improving-posts.md](docs/improving-posts.md) | How results change the next posts |
| [docs/research.md](docs/research.md) | How examples and trends are found |
| [docs/tracker-sheet.md](docs/tracker-sheet.md) | The Google Sheet: tabs and columns |
| [docs/tools.md](docs/tools.md) | Image and video generation, and the tell-me-first rule for videos |
| [docs/agent-rules.md](docs/agent-rules.md) | What the agent may do alone, hard rules, kill switch |
| [templates/](templates/) | Business brief, experiment card, tracker tab headers |
| [logs/](logs/) | Growth log and lessons log the agent rereads every run |
| [.claude/skills/](.claude/skills/) | Claude Code skills: write a post, run the review |

## Status

| Part | State |
|---|---|
| Goal, writing rules, improvement loop, tracker layout | Written (this repo) |
| Skills to draft a post and run a review in Claude Code | Written, not yet run on real posts |
| Scheduler, publishing, automatic analytics pull | **Not built.** Depends on what LinkedIn's API or a posting service allows; not verified yet. |

Every threshold in these docs is a starting default, not a measured fact. The account's own data
replaces them.

## Credit

Ideas adapted, with thanks, from:

- Nate Herk's tracker sheet and weekly self-improving loop
  ([video](https://www.youtube.com/watch?v=9gZXj1dqp40)).
- [nategoldai/instagram-agent](https://github.com/nategoldai/instagram-agent) and
  [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)
  (MIT): outlier ranking against an account's own median and the no-fabrication rule.
