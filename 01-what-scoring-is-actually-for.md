# 01 — What Scoring Is Actually For

The misconception that breaks most scoring models: they are designed as if scoring were the way to *find* high-quality leads. It is not. Scoring is the way to *route* leads the team has already decided it wants to engage.

Sounds like a small distinction. It is the entire difference between a model that survives and a model that gets rewritten every year.

---

## The discovery problem vs. the routing problem

When a marketing team builds a scoring model from scratch, the default framing is: "we have a lot of leads in the database, most of them are bad, we need a way to identify the good ones."

That framing leads to a model that tries to *discover* quality. It assigns points for any behavior that correlates with eventual closed-won deals. It accretes signals over time as new patterns are observed. It optimizes for recall — catch every high-quality lead, even at the cost of some false positives.

The problem: the recall-optimized model fires alerts on dozens of leads per day. Sales cannot work dozens of leads per day. They start ignoring alerts. The team's response is to tighten the model — raise the threshold, add more conditions — but the underlying assumption (scoring as discovery) does not change. The model becomes more brittle with each tightening.

The opposite framing: scoring is not discovery. The team has already decided, in its ICP and TAM definitions, which accounts and people it wants to engage. Scoring's job is to *route* those people to sales at the right moment — when behavior indicates real intent, not when the model thinks they might be interesting.

That framing leads to a different model:

- It only scores people who are *in the ICP*. Out-of-ICP people do not enter the model.
- It optimizes for precision, not recall. A high score should be a high-confidence trigger.
- It produces a manageable daily volume of alerts that sales is willing to work.
- It is calibrated against the question: "if sales gets this alert, will they take action within 24 hours?"

Most scoring conversations are stuck in the first framing. The first job of a scoring redesign is to get the team to commit to the second.

---

## What scoring is genuinely useful for

Scoring works well at three specific jobs:

1. **Timing**: telling sales *when* to engage a known ICP-fit person. Not whether to engage — that is decided by ICP. Just when.
2. **Prioritization within a queue**: when sales has a queue of ICP-fit people, scoring tells them which to call first.
3. **Suppression**: telling marketing when *not* to send another email. A high-score lead who just got an email should not get another nurture step for 48 hours.

That's it. Three jobs. A scoring model that does these three things well is more valuable than a sophisticated model that tries to do more.

---

## What scoring is asked to do but cannot

These are the requests scoring models routinely get loaded with, and the reasons they will fail at them:

### 1. "Predict whether this person will convert"

Behavior scoring does not predict. It correlates. A person who exhibits behaviors that have historically correlated with conversion is *similar to* people who have converted — not predicted to convert. The distinction matters because models that treat correlation as prediction overfit to the past, and the past changes.

### 2. "Identify a brand-new ICP segment we haven't engaged before"

Scoring is constructed from observed behaviors of people in the database. People in a brand-new segment, by definition, are not in the database doing observable things yet. They will get low scores not because they are low-quality but because they have not had the chance to behave. Scoring is the wrong lens for ICP expansion.

### 3. "Replace lifecycle stage definitions"

Scoring and lifecycle are not the same thing. Lifecycle is a state machine — discrete, agreed by both teams, governed by entry and exit criteria. Scoring is a continuous number. A team that uses score-threshold-only to drive lifecycle transitions (no other gates) ends up with people bouncing across stages as their score crosses thresholds in both directions. Use scoring as a *gate*, not as the definition.

### 4. "Tell us if our content is working"

Scoring models accumulate points from content engagement, but they do not isolate content effect from list bias, channel mix, send timing, or any other variable. Content effectiveness should be measured through controlled tests on content variants, not by reading the average score of leads who engaged with a piece.

### 5. "Be the single number on the executive dashboard"

A single number cannot represent the funnel. Score distributions can — show the percentage of in-ICP leads above and below the routing threshold over time. That is the executive metric. The score itself is operational; the *distribution* is strategic.

---

## Two scores, not one

The combined-score model — one number that adds behavior points to fit points — is the most common pattern. It is also the source of more confusion than every other design choice combined.

The problem is interpretation. A score of 85 could mean: high behavior + medium fit, medium behavior + high fit, or high fit + zero behavior (sometimes called "the bot problem" — a person whose company happens to match ICP perfectly but who has never visited the site).

Sales reading the alert cannot tell which case they are in. The follow-up changes dramatically depending on which it is, but the alert does not.

A two-dimensional model — separate `BehaviorScore` and `FitScore`, both visible — solves this. Sales sees `Behavior: 95, Fit: 30` and immediately understands "high intent, wrong company size." They see `Behavior: 20, Fit: 95` and understand "perfect fit, no signal yet — put them in a paid-media remarketing list."

Yes, the routing rule still has to combine them into a single decision ("MQL if Behavior > 70 *and* Fit > 50"). But the team interprets the inputs, not just the output. Debuggability goes up. Trust goes up. Maintenance burden goes down.

Use the two-score model. If you inherit a combined-score instance, refactoring to two scores is one of the highest-ROI changes you can make in a quarter.

---

## What "trust" looks like for a scoring model

A scoring model is working when:

- Sales reps act on alerts within their stated SLA (typically 24 hours).
- The number of alerts per rep per week is at a level they will sustain — usually 5–15.
- When sales rejects an alert, the rejection reason is captured and reviewed quarterly.
- Marketing and sales agree on the threshold value, and the threshold is reviewed (and signed off on) quarterly.
- The model has *not been changed* in the last 90 days without explicit cross-team sign-off.

The last item is the one most teams violate. A scoring model that gets a small tweak every two weeks because someone noticed a pattern is a model nobody can interpret, because the historical behavior of the model is non-stationary. Pin the model. Change it deliberately, infrequently, and with sign-off.

---

## What to read next

Continue to [`02-behavior-scoring-patterns.md`](./02-behavior-scoring-patterns.md) for the mechanics of behavior signal selection, weighting, and decay. Then [`03-fit-scoring-patterns.md`](./03-fit-scoring-patterns.md) for the firmographic side. Then [`04-anti-patterns.md`](./04-anti-patterns.md) before you change anything in production.
