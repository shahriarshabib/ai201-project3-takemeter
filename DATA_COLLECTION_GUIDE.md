# Data Collection Guide for TakeMeter

## Quick Start

You need **200+ posts** from r/nba, labeled with one of 4 labels: `analysis`, `hot_take`, `reaction`, `news`.

**Time estimate:** 1.5–2 hours collection + 1.5–2 hours annotation

---

## Where to Collect

### Best sources for variety:
1. **r/nba/hot** — Top posts from the last day (mix of all types)
2. **r/nba/top** with time filter "Past Week" or "Past Month" (high-quality mix)
3. **Game threads** — Sort by "Best" or "Top Comments" (reactions and analysis)
4. **Post-game threads** — Rich mix of reactions and analysis
5. **Trade/news threads** — Lots of news and reactions

### Pro tips:
- **Avoid stickied mega-threads** on controversial topics (people just drop one-liners; hard to label)
- **Prioritize comment threads** — Top-level comments are often more substantive than posts
- **Collect across 1–2 weeks** to get different types of posts (game-heavy vs. trade news vs. debate)
- **Copy the full text** — Context matters for labeling. If it's a comment, include enough thread context so you remember what post it's responding to

---

## How to Collect

### Option A: Manual (Recommended for first 200)
1. Open r/nba in a browser
2. Find a good post/thread
3. Copy the text (full post or comment)
4. Paste into `takemeter_data.csv` in the `text` column
5. Add a brief source note (e.g., "Game thread: Celtics vs Lakers, June 23" or "Post: LeBron GOAT debate")
6. Leave `label` and `notes` blank for now — you'll fill those during annotation

### Option B: Reddit API (PRAW)
If you're comfortable with Python scripting, you can automate this. Example (pseudocode):

```python
import praw

reddit = praw.Reddit(client_id='...', client_secret='...', user_agent='...')
subreddit = reddit.subreddit('nba')

posts = []
for post in subreddit.top(time_filter='week', limit=200):
    posts.append({'text': post.title + ' ' + post.selftext, 'source': post.permalink})
```

But **don't get bogged down in scripting** — manual collection is faster for 200 examples.

---

## CSV Format

| text | label | source | notes |
|------|-------|--------|-------|
| "LeBron's TS% dropped from..." | [leave blank] | Game thread: Lakers vs Heat | Took 30sec to label |
| "WHAT A SHOT!!" | [leave blank] | Post-game: Warriors | — |
| "Trade: LaMelo to Knicks" | [leave blank] | r/nba post | — |

---

## Annotation: After You Have 200 Posts

1. **Read the full post** — don't skim.
2. **Compare to label definitions** in `planning.md` (Section 2).
3. **Apply decision rules** from `planning.md` (Section 3) if the post is ambiguous.
4. **Pick one label** — exactly one. No "multiple labels" or "other."
5. **If you took >30 seconds or reconsidered,** add a note in the `notes` column (e.g., "Borderline analysis/hot_take, decided analysis because cites specific stats")

---

## Expected Distribution

Aim for balance:
- `analysis`: 20–30%
- `hot_take`: 20–30%
- `reaction`: 20–35%
- `news`: 15–25%

If one label is >70% after 200 examples, collect 30–50 more examples specifically for underrepresented labels. **Don't force balance artificially** — if you naturally end up with 35% news and 20% analysis, that's fine. Just avoid extreme imbalance (80%+ one label).

---

## Quality Checks Before You're Done

- [ ] At least 200 labeled examples
- [ ] Every post has a `text`, `label`, and `source`
- [ ] All labels are one of: `analysis`, `hot_take`, `reaction`, `news` (no typos)
- [ ] Label distribution: no single label >70%
- [ ] You've documented at least 3 genuinely hard cases in the `notes` column
- [ ] You can describe one edge case where you applied a decision rule and why

---

## Next Steps

1. Save your completed CSV as `takemeter_data.csv` in the repo root
2. Document hard cases in `planning.md` (already started in the "Hard Edge Cases" section)
3. Move to Milestone 4: Establish baseline (run Colab notebook, Section 1–2)
