# TakeMeter: Planning Document

## 1. Community

**Chosen Community:** r/nba (NBA subreddit)

**Why this community:** r/nba is one of Reddit's largest sports communities (~4M members) with active, high-volume discourse that varies dramatically in quality and depth. Posts range from breaking news coverage to in-depth statistical analysis to emotional reactions to specific games. The community has implicit norms about what constitutes a "good take" — users regularly distinguish between hot takes, analysis, and reactions, making label definitions grounded in how the community actually talks about discourse. Public API access, large archive, and 200+ posts per day make data collection straightforward.

**Discourse variation:** On any given day, the top posts span news reporting, player comparisons with statistical backing, team strategy critique, playoff predictions, and immediate emotional reactions to games. This variety makes the classification task non-trivial: a fine-tuned classifier has to learn real distinctions, not just separate signal from noise.

---

## 2. Labels

**Label Set (4 labels):**

### Label 1: `analysis`
**Definition:** The post makes a structured argument backed by statistics, film study, historical comparison, or tactical observation. Evidence is specific and verifiable. The author is building a case, not just asserting a conclusion.

**Key signals:** 
- Specific stats (shooting %, win shares, +/- splits)
- Reference to film/specific plays or sequences
- Historical comparisons ("This is worse than X in 2015")
- Cause-and-effect reasoning ("Because of Y, the result was Z")

**Clear examples:**
1. *"LeBron's True Shooting percentage dropped from 62% (2015) to 55% (2024) because his volume from 3P increased while accuracy fell. This mimics his 2011 season — high volume, lower efficiency. The spacing impact on team offense is measurable in the assists data: ball movement slowed from 8.2 to 7.1 AST/game."*
2. *"The Celtics' switching defense in the 2024 Finals failed against the Mavericks for a specific reason: Luka's screen-roll gravity at the free-throw line. Watch game 3, minute 4:15 — this happens 4 times in a row, each time the short-roll guard beats the switch. Film don't lie."*

**Ambiguous example (see edge cases below)**

---

### Label 2: `hot_take`
**Definition:** A bold, confident claim stated without supporting evidence or with minimal, decorative evidence. The post asserts rather than argues. The claim might be true, but the framing prioritizes opinion over reasoning.

**Key signals:**
- Strong declarative statements ("X is overrated," "Y is the GOAT")
- Lack of supporting specifics or cherry-picked stats used decoratively
- Comparison claims without basis for comparison
- Framing designed to provoke ("This isn't even close," "How is this debatable?")

**Clear examples:**
1. *"LeBron is overrated. His playoff record against top-seeded opponents is below .500. He gets carried by his teammates."*
2. *"Jayson Tatum will never be a top-10 all-time player. His defense isn't elite and his scoring is streaky. He's a numbers guy in the regular season."*

**Ambiguous example (see edge cases below)**

---

### Label 3: `reaction`
**Definition:** An immediate emotional response to a specific game, moment, or breaking news. The post expresses feeling in the moment with little analysis or argument structure. These posts are typically short, posted during or immediately after an event.

**Key signals:**
- All-caps exclamations, multiple punctuation marks
- Time-bound responses ("That was INSANE," "What just happened??")
- Team/player celebration or criticism tied to a specific moment
- No analysis of cause or context, just reaction to the outcome

**Clear examples:**
1. *"JALEN GREEN JUST HIT A LOGO 3 WITH 2 SECONDS LEFT. WHAT IS THIS GAME??? ROCKETS ARE ALIVE!!!!!"*
2. *"That defense was EMBARRASSING. I can't watch this. This is the worst defensive performance I've ever seen from this team."*

**Ambiguous example (see edge cases below)**

---

### Label 4: `news`
**Definition:** Reporting or sharing a factual event (trade, injury, stat milestone, roster change, coaching move) with minimal opinion or framing. The post is primarily informational — it communicates "this happened" rather than "this means X."

**Key signals:**
- Factual reporting: "X was traded to Y," "Player scored Z points"
- Links to official sources or breaking news
- Neutral tone; even if opinion is present, it's secondary to the fact
- Often sourced from official announcements or credible reporters

**Clear examples:**
1. *"Donovan Mitchell has been traded to the Cleveland Cavaliers in exchange for a 2025 first-round pick and multiple second-round picks (via ESPN)."*
2. *"LeBron James has now scored 40,000+ career points, the first player in NBA history to reach this milestone."*

**Ambiguous example (see edge cases below)**

---

## 3. Hard Edge Cases

### Anticipated Ambiguities and Decision Rules

**Edge Case 1: Analysis with Opinion Framing**
*Example:* "LeBron's True Shooting fell to 55% because his 3P volume increased while accuracy fell (down from 42% to 38%). This is obviously unsustainable — he needs to pick his spots better. Compare to 2011: same pattern, same problem."

**Could be:** `analysis` (specific stats, cause-effect, historical comparison) OR `hot_take` (opinion framing, "obviously unsustainable")

**Decision rule:** If the post provides specific, verifiable evidence that supports the claim even if you removed the opinion framing, label it `analysis`. The evidence stands alone. If the evidence is vague, cherry-picked, or decorative — just enough to sound credible but not actually reasoning through the problem — label it `hot_take`. In this example, the specific TS%, 3P volume/accuracy, and 2011 comparison are real and verifiable. → `analysis`.

---

**Edge Case 2: Hot Take with a Single Stat**
*Example:* "Jayson Tatum is overrated — his playoff win share per 48 min is actually below league average for All-NBA players."

**Could be:** `hot_take` (framing is accusatory, "overrated") OR `analysis` (cites a specific, verifiable stat)

**Decision rule:** If the post presents a single piece of evidence but uses it as the sole basis for a broad claim, and the framing is provocative rather than exploratory, label it `hot_take`. A single stat is not analysis — analysis connects multiple pieces of evidence or contextualizes one stat within a larger pattern. In this example, one cherry-picked stat does not constitute a case. → `hot_take`.

---

**Edge Case 3: Reaction vs. Breaking News**
*Example:* "JOEL EMBIID JUST TORE HIS ACL!!! The Sixers are done this season, no way they make the Finals now."

**Could be:** `reaction` (all-caps, emotional) OR `news` (reporting a breaking event)

**Decision rule:** If the post's primary purpose is to announce the event and the emotional response is secondary, label it `news`. If the post is primarily emotional response to the event (focusing on implications, reactions, predictions) rather than communicating the fact itself, label it `reaction`. In this example, the all-caps and prediction ("Sixers are done") suggest the emotional response is primary. → `reaction`.

---

**Edge Case 4: News with Strong Opinion**
*Example:* "The Lakers just hired JJ Redick as head coach (via Shams Charania). This is a TERRIBLE decision. He has no coaching experience and the front office is panicking."

**Could be:** `news` (reporting a factual event) OR `hot_take` (strong opinion about the decision)

**Decision rule:** If the post's primary structure is reporting the fact (headline + source), and opinion is present but secondary (tagged onto the end), label it `news`. The core of the post — what it leads with — is the factual event. The opinion is a reaction to that fact, not the post's main argument. → `news`.

---

**Edge Case 5: Detailed Stats as Decoration**
*Example:* "Luka is clearly the best player in the league. His 33.9 PPG, 9.2 APG, 9.0 RPG in the playoffs proves it. No one else even comes close."

**Could be:** `analysis` (specific stats) OR `hot_take` (claim without reasoning)

**Decision rule:** If stats are presented to build a case (connecting them to a larger argument about *why* they matter), label it `analysis`. If stats are presented as decoration — proof that a conclusion is already correct rather than evidence building toward that conclusion — label it `hot_take`. In this example, the stats are listed but not explained: why do these stats mean "best in the league"? What about defense, efficiency, strength of schedule? The stats exist to make the hot take sound credible, not to reason through the question. → `hot_take`.

---

### Labeling Process Rules

- **Read the full post.** Do not skim or label in bulk.
- **When in doubt, re-read your decision rules** above. The rule is the tiebreaker, not your gut.
- **Document every hard case:** Keep a running list as you annotate. If a post took you >30 seconds to label or if you reconsidered your label, note it down. These go in your README's evaluation section.
- **No post gets labeled "other."** If a post doesn't fit any label after re-reading your definitions and decision rules, consider whether you've misapplied a rule. If you still can't label it after a second read, it's likely an edge case that reveals a gap in your taxonomy — document it and decide then whether to revise labels or assign it to the closest fit.

---

## 4. Data Collection Plan

### Collection Strategy

**Source:** r/nba subreddit (Reddit API via PRAW or manual collection)

**Collection method:** 
- Manual copy-paste into spreadsheet, or
- PRAW API if comfortable with scripting (not required, manual is fine)

**Volume targets:**
- Minimum 200 labeled examples
- Target distribution: ~30% per label (balanced, 50-60 per label)
- Timeline: ~2–3 hours manual collection + 1–2 hours annotation

**Collection process:**
1. Identify 3–4 active threads or sort by "Top" and "Recent" to get a diverse cross-section
2. Copy post text + timestamp/context
3. Save raw text in spreadsheet with `text` and `source` columns first
4. Annotation happens in a second pass with fresh eyes (label + notes columns)

**Handling underrepresentation:**
If after 200 examples one label is <20% of the dataset:
- Deliberately search for posts matching that label (e.g., search r/nba/search for "analysis," "stats," "watch," etc.)
- Collect 30–50 more examples specifically for the underrepresented class
- Re-balance and finalize at 220–250 total examples

**Data location:** CSV file in repo root: `takemeter_data.csv` with columns:
- `text` (the post content)
- `label` (one of: `analysis`, `hot_take`, `reaction`, `news`)
- `source` (thread title or date collected)
- `notes` (any ambiguity or labeling decision noted during annotation)

---

## 5. Evaluation Metrics

**Primary metrics:**
- **Overall Accuracy:** Fraction of test examples the model predicts correctly. Baseline for random guessing on 4 classes: 25%. For this task, "good" means >60% accuracy.
- **Per-class F1 score:** Harmonic mean of precision and recall for each label. F1 better balances the trade-off between catching real examples (recall) and being confident in predictions (precision). Track separately: we expect F1 to vary by label (reaction might be easiest to detect, news might be hardest).
- **Confusion matrix:** Shows which label pairs the model confuses most, revealing where the decision boundaries are actually unclear.

**Why these metrics:**
- Accuracy alone is misleading if labels are imbalanced (a model that always predicts the majority class can look deceptively good).
- Per-class F1 reveals which distinctions the model actually learned vs. which ones it guesses on.
- The confusion matrix tells us exactly which boundaries are hard — `analysis` vs. `hot_take` confusion is different from `news` vs. `reaction` confusion, and each pattern suggests a different fix.

**Baseline comparison:**
- Zero-shot Groq baseline (llama-3.3-70b-versatile) on the same test set.
- Success looks like: fine-tuned model accuracy >65%, with improvement over baseline of at least 15 percentage points.
- If fine-tuned barely beats baseline (<5pt improvement), that signals the task is either too easy (labels overlap too much) or labels are too noisy to learn.

---

## 6. Definition of Success

**Minimum viable:**
- Overall accuracy on test set: ≥60%
- Improvement over zero-shot baseline: ≥10 percentage points
- Per-class F1 ≥0.50 for all labels
- Successfully identify at least 2 systematic error patterns in wrong predictions

**Truly successful:**
- Overall accuracy: ≥70%
- Improvement over baseline: ≥20 percentage points
- Per-class F1 ≥0.65 for at least 3 of 4 labels
- Clear, actionable analysis of why the model failed on hard cases (not just "it got confused between X and Y" but "the model confuses X and Y when the post is short and uses sarcasm")

**Useful for deployment:**
- All of the above, PLUS
- A clear decision rule for when not to use the classifier (e.g., "don't use this on tweets; it was trained on Reddit comments which are longer and more structured")
- Confidence calibration analysis: know that 80% confidence predictions actually succeed ~80% of the time

**Red flags (need to investigate):**
- Accuracy >90% on a subjective task with 4 classes (suggests labels overlap, data leakage, or the task is too easy)
- One label with F1 <0.40 (model can't learn that boundary — check your examples and definition)
- Improvement over baseline <5 points (fine-tuning added almost nothing; task may be too easy or labels too inconsistent)

---

## 7. AI Tool Plan

### Where AI Adds Value in This Project

**Label Stress-Testing (Before Annotation)**
- **What:** Provide Claude with the 4 label definitions and the 5 edge case decision rules above. Ask it to generate 10 posts that sit at the boundary between two labels. The goal: find cases where the definitions break down *before* you've labeled 200 examples.
- **Tool:** Claude API or web interface
- **Output:** 10 boundary posts. For each, I will re-read my definitions and assign it a label using my decision rules. If I find 3+ posts I genuinely cannot label, that signals my definitions need revision.
- **Disclosure:** Will note in README that boundaries were stress-tested with Claude.

**Annotation Assistance (Optional Acceleration)**
- **What:** If pace is slow after first 50 manual examples, batch the next 50–80 examples and run them through Claude with full context (label definitions + my 5 edge case rules). Then review and correct Claude's labels rather than labeling from scratch.
- **How to track:** Add a column to CSV: `pre_labeled_by` (Human, Claude) so I can verify accuracy and disclose in AI usage section.
- **Condition:** Only use this if my manual accuracy on a spot-check is ≥90%. If I'm uncertain, hand-labeling is better than pre-labeling that I second-guess.
- **Disclosure:** Will report how many examples were pre-labeled, Claude's accuracy on my spot-check, and how many I had to correct.

**Failure Analysis (After Evaluation)**
- **What:** After fine-tuning, collect all test examples the model got wrong. Feed them to Claude and ask: "Identify common patterns in these misclassifications. Look for: post length, language patterns, ambiguous topics, sarcasm, or specific label pairs that are confused." Then manually verify the patterns by re-reading the posts.
- **Tool:** Claude or open-source LLM
- **Output:** Preliminary pattern list. I will verify each pattern and discard/refine based on my re-reading.
- **Use in report:** Include the patterns Claude found, note which I verified and which I discarded, and discuss whether the patterns reveal a labeling problem, a data problem, or a model limitation.
- **Disclosure:** Will report which patterns came from AI analysis vs. my own observation, and how many I verified vs. rejected.

---

## Checkpoint: Ready for Milestone 1 ✓

- [x] Community chosen: r/nba
- [x] 4 labels defined with concrete examples
- [x] 5 hard edge cases identified with explicit decision rules
- [x] Data collection plan specified (200+ examples, balanced, 70/15/15 split)
- [x] Evaluation metrics justified (accuracy, per-class F1, confusion matrix, baseline comparison)
- [x] Success criteria defined quantitatively (≥60% accuracy, >15pt improvement over baseline, per-class F1 ≥0.50)
- [x] AI tool plan documented (stress-testing, optional pre-labeling, failure analysis)

Ready to proceed to Milestone 2: Collect and annotate dataset.
