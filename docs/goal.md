# The goal

**Book qualified meetings from LinkedIn.** Everything the agent does is judged by whether it moves
people toward the booking link.

## The metric ladder

Meetings are rare, especially at the start. Weeks can pass with none, so they cannot rank posts
early. The agent therefore learns on earlier steps first and treats meetings as the final judge.

| Rung | Question | Metric | Where it comes from |
|---|---|---|---|
| R1 Attention | Did the right people stop? | Impressions per follower, vs account median | LinkedIn analytics |
| R2 Interest | Did they care? | Comments and reposts per impression | LinkedIn analytics |
| R3 Intent | Did they check who wrote it? | Profile views in the 24 h after the post | LinkedIn analytics |
| R4 Action | Did they go to book? | Clicks on the post's tracked booking link | Tracked link |
| R5 Result | Did they book? | Meetings booked from that link | Booking tool |

Rules:

- A post "wins" a rung only against **this account's own median** for that rung.
- A pattern (format, hook, topic) is promoted only after it wins on more than one post.
  One viral post is an anecdote.
- Followers and likes are recorded but never used to call a winner.
- If R1 and R2 are strong and R3 to R5 are flat, the problem is the profile or the offer, not the
  posts. Fix that before writing more.

## Baseline

Before the first test, record the starting point in the tracker's `Baseline` rows: followers,
median impressions of the last 10 posts (or "no posts yet"), profile views per week, booking-link
clicks per week, meetings per month. Without a baseline nothing can be called an improvement.

## Who the posts are for

Defined in [templates/voice.md](../templates/voice.md): the business, the offer, the buyer and the
pains the buyer already feels. One pain per post.
