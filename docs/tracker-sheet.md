# The tracker (Google Sheet)

One Google Sheet is the agent's memory and the owner's window into it. The header rows for every
tab are in [templates/tracker/](../templates/tracker/) as CSV files; import them to create the sheet.

## Tabs

| Tab | One row per | Written by |
|---|---|---|
| **Posts** | Post | Agent |
| **Experiments** | Test | Agent |
| **Scoreboard** | Outlier example (own and others') | Agent |
| **Lessons** | Thing learned | Agent |
| **Idea inbox** | Idea, link or style from the owner | Owner |
| **How it works** | Current rule or setting | Agent, owner can edit |

## Posts

| Group | Columns |
|---|---|
| Identity | Post ID (`YYYY-MM-DD-slug`), Status, Published at, Post URL |
| What it is | Experiment ID, Rung, Pain, Hook pattern, Hook text, Tone, Format, Length, Type (proof / opinion / teach / story / offer), Source or idea |
| 24 hours | Impressions, Reactions, Comments, Reposts, Profile views, Link clicks, New followers |
| 7 days | Impressions, Reactions, Comments, Reposts, Link clicks, Meetings booked |
| Judgement | Outlier multiple, Result (supported / weakened / refuted / inconclusive), Note |

Status values: `Idea`, `Drafted`, `Blocked` (failed a hard rule or waiting for a number),
`Published`, `Measured 24h`, `Measured 7d`.

## Experiments

Experiment ID, Belief, Variable changed, Control, Metric, Rung, Predicted value, Refuted if,
Posts in test, Registered on, Result, Decision, Decided on.

## Scoreboard

Date, Author, Followers, Author median, Post value, Outlier multiple, Hook, Pattern, Format,
Pain or topic, Link, Own or other.

## Lessons

Date, Lesson, Evidence (post IDs), n, Confidence, Status (trial / rule / retired), Changed what.

## Idea inbox

Date, Idea or link, Note from owner ("look at this style"), Status (new / used / not used), Used in
(Post ID), Agent's note.

## How it works

Setting, Value, Since, Reason. Examples: posts per week ceiling, banned topics, link placement in
use, kill switch state.
