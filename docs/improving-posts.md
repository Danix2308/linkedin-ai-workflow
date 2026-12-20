# How posts get better

The account's own results are the only reliable evidence. Every rule in
[writing-posts.md](writing-posts.md) is a starting guess that this loop is meant to replace.

## 1. Every post is a registered test

Before publishing, the [experiment card](../templates/experiment-card.md) states:

- the belief ("a cost story about manual paperwork beats an AI tip for operations managers"),
- the one thing that differs from the control,
- the metric and rung it is judged on,
- the predicted value and the value that would refute it,
- when it will be read (24 h and 7 days).

Thresholds are never changed after the results are in.

## 2. Measure twice

| When | What is recorded |
|---|---|
| 24 hours | Impressions, reactions, comments, reposts, profile views, link clicks, new followers |
| 7 days | The same, plus meetings booked from the tracked link |

## 3. Scoreboard

Recomputed after every measurement:

- **Outlier multiple** = the post's value divided by the account's median for that metric over the
  last 20 posts. Above 3 is a signal. Below 1.5 is a normal day and teaches nothing.
- Top five and bottom five side by side, by rung.
- What separates top from bottom, checked in this order: hook pattern, pain or topic, tone, format,
  length, whether early comments got replies. Day and time are checked last.
- Competitor and peer outliers from [research](research.md).

## 4. Diagnose before changing anything

| What the numbers show | What it means | What to change |
|---|---|---|
| Low impressions | The hook or topic did not stop people | The first line |
| Impressions but no comments or reposts | It was seen and not cared about | The idea, the pain, the specificity |
| Engagement but no profile views | Interesting, but not tied to the owner | The link between the post and what the owner does |
| Profile views but no link clicks | The profile or offer does not convert | The profile and the offer, not the posts |
| Clicks but no meetings | The booking page or the audience is wrong | The booking page, or who the posts attract |

## 5. Weekly review: one change

Once a week, on the same day, the agent writes in `logs/GROWTH-LOG.md`:

1. What was predicted and what happened (supported, weakened, refuted, inconclusive).
2. What worked and what did not, each with its evidence and sample size.
3. **One change to try next week**, as a new experiment card.
4. Any update to the playbook, appended to `logs/LESSONS.md` with the evidence behind it.

One change at a time, so a result can be traced to its cause.

## 6. Honesty about sample size

- State n with every claim. Thirty posts can show a pattern; six cannot.
- "Inconclusive" is an allowed result and is better than a story.
- A lesson is promoted to a rule only after it holds on a second, separate set of posts.
- A lesson that later fails is struck through in `LESSONS.md` with the date, not deleted.

## 7. Stop rules

- A pattern that loses to the median on three posts in a row is retired.
- A winning pattern gets variations until it stops beating the median.
- New ideas always get a share of the posts, so the agent keeps exploring and does not repeat one
  winner forever.
