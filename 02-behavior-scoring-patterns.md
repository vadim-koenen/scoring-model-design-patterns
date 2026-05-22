# 02 — Behavior Scoring Patterns

Behavior scoring assigns points to actions a person takes — website visits, content downloads, email engagement, form fills, event attendance. The score accumulates over time and decays back toward zero in the absence of new behavior.

This file covers signal selection, weighting, decay rules, and the exemptions that matter most for keeping the model honest.

---

## Signal selection: include, exclude, and the question to ask

The temptation when building behavior scoring is to include every signal the platform can detect. Don't.

Every signal has a noise floor. Including too many signals adds noise faster than it adds information. The result is a model where high scores cluster around people who happen to have generated a lot of low-quality signals (a long email open history, dozens of nurture replies, repeated low-intent page visits) and ignores people whose few signals are high-quality.

The question to ask before including a signal:

> If we knew nothing else about a person except that they did *this one thing*, would we want a sales rep to engage them within 24 hours?

If the answer is yes, the signal earns a meaningful weight. If the answer is "it depends," the signal is a contributor at best, not a primary signal. If the answer is no, the signal does not belong in the model at all.

### Primary signals (high weight, often gate-level)

These are behaviors that, in isolation, are strong intent signals:

- Demo request submission
- Pricing page visit (especially repeated within a short window)
- Contact-sales form fill
- Trial signup (for product-led motions)
- Free-tier conversion to paid-tier evaluation
- High-value content download (security whitepaper, ROI calculator, architecture diagram — content that out-of-market people rarely engage with)

A single occurrence of any of these should be enough to gate to MQL in most B2B motions. The model treats them as triggers, not as accumulators.

### Secondary signals (medium weight, contributors)

These are behaviors that indicate engagement but are not alone-sufficient:

- Webinar registration *and* attendance (registration alone is weaker — the unsubscribe rate post-event is high if the person did not show up)
- Multi-page website visits over multiple sessions (the multi-session criterion is what filters bots and casual researchers)
- Email reply to a marketing send
- Blog post engagement on technical content (depth of content matters; the deeper the technical content, the stronger the signal)
- Webinar Q&A submission (a person who typed a question is several times more engaged than one who attended silently)

### Weak signals (low weight, often best omitted)

These accumulate but their information content is low. Include cautiously:

- Email open (in the post-MPP era, open data is mostly noise — Apple Mail Privacy Protection pre-fetches images, inflating open counts artificially)
- Single page visit (without depth or duration metadata)
- Click on a footer link
- Unsubscribe link click (an active negative signal, not a positive one)

### Anti-signals (negative weight or exclusion)

Some behaviors should *reduce* the score or remove the person from the model:

- Unsubscribe from marketing emails
- Marked as competitor (a profile-level flag, not a behavior)
- Hard bounce or spam complaint
- Job change to a non-ICP role (where detected)

Anti-signals are how the model handles the case where a previously-engaged person becomes uninteresting. Without them, the model retains stale high scores from people who used to be a fit and no longer are.

---

## Weighting

There is no universal correct weight. Weights are a function of your data, your sales cycle, and your team's tolerance for false positives.

That said, two rules apply across instances:

### Rule 1: Primary signals are gate-level, not additive

A primary signal (demo request, pricing page visit) should not require accumulation of other signals to cross the MQL threshold. If a person does the primary action, they should be MQL'd on that action alone — gated, not summed.

In Marketo, this means primary signals often trigger a *direct* lifecycle stage change rather than just adding points. The scoring model is still useful for the cases where multiple secondary signals accumulate, but the gate-level signals do not need to pass through scoring at all.

### Rule 2: The ratio between primary and secondary should be large

A single primary signal should be worth more than any plausible accumulation of secondary signals over a 30-day window.

Example weighting (for illustration only — calibrate to your data):

| Signal | Weight |
|---|---|
| Demo request | 100 (gate to MQL) |
| Pricing page visit (2+ in 7 days) | 80 |
| Contact-sales form | 100 (gate to MQL) |
| Webinar attended | 30 |
| Multi-session site visit | 20 |
| Content download (high-value) | 25 |
| Content download (general) | 10 |
| Email click | 5 |
| Email open | 0 (don't score, post-MPP) |

In this scheme, MQL threshold might be 75 — so a primary signal hits MQL on its own, but secondary signals also can in combination (e.g., webinar attended + content download + multi-session visit = 75).

The exact numbers do not matter. The *shape* of the distribution matters. Plot your current model: are MQLs predominantly hitting threshold via a primary signal, or via secondary accumulation? If the latter dominates, your secondary weights are too high.

---

## Decay

Decay is the rule that reduces a score back toward zero in the absence of new behavior. Without decay, the score becomes a lifetime accumulator and stops meaning anything about *current* intent.

### Decay rules I have used and seen survive

1. **Time-based decay on the total score.** After 30 days of no scoring-eligible behavior, the score reduces by 50%. After 60 days, another 50%. This is aggressive enough to keep the model current.
2. **Event-based decay on individual signals.** Each scored behavior contributes its points for 30 days and then those specific points expire. The score is recomputed as the sum of behaviors-not-yet-expired. This is more precise than a flat decay percentage and is what most modern platforms can implement.
3. **Lookback windows for repeat behaviors.** A page visit within 7 days of the previous page visit counts once, not twice. This prevents bots and refreshes from inflating scores.

### Decay anti-pattern: applying the same decay to all signals

The most common decay anti-pattern: decaying high-intent signals (demo requests, pricing visits) on the same 30-day cycle as low-intent signals (email opens).

A demo request from 35 days ago should not have decayed. It is still actionable — sales should still know that person requested a demo. But a flat decay rule removes it.

The fix: exempt primary signals from decay, or extend their half-life to 90+ days. Decay applies more aggressively to secondary signals.

```
Decay exemptions:
- Demo request: never decays (gate-level event, sticky)
- Pricing page visit (repeated): half-life 90 days
- Webinar attended: half-life 60 days
- Multi-session site visit: half-life 30 days
- Single content download: half-life 30 days
- Email click: half-life 14 days
```

See `04-anti-patterns.md` for more on the "decay expiring the wrong behaviors" pattern.

---

## Score windows and stages

A behavior score that ranges from 0 to "as high as it can go" is hard to interpret. Bound the score and define windows that map to action:

| Window | Definition | Implied action |
|---|---|---|
| 0–24 | Cold | Nurture only |
| 25–49 | Warming | Continued nurture; do not alert |
| 50–74 | Engaged | Eligible for prioritized nurture; not yet sales-ready |
| 75–99 | Hot | Alert if `FitScore` also meets threshold (MQL gate) |
| 100+ | Burning | Alert immediately regardless of `FitScore` |

These windows are illustrative. The point is that the model has discrete interpretable windows, not just a continuous number nobody can read.

---

## Suppression: where scoring crosses lifecycle

A working scoring model has explicit suppression rules — situations where the model should *not* contribute to alerts even if the score is high.

- **Active opportunity**: any person attached to an open opportunity is suppressed from marketing scoring alerts. Sales already owns the relationship.
- **Recently-rejected MQL**: a person who was alerted, rejected by sales, and recycled to nurture should not be re-alerted on the same accumulated behaviors for at least 60 days.
- **Customer**: customers should not be scored for new-business motions. Score them separately for expansion if needed.
- **Suppressed for unengagement**: a person who has not opened or clicked in 90+ days should not have website-visit signals trigger a new MQL alert until they re-engage with email or a high-intent direct action.

These rules belong in the *gating logic* between the score and the alert, not in the score itself. Keep the score clean; gate the alert based on context.

---

## Calibration cadence

Behavior models drift. Your audience changes, your content mix changes, your channels change, the platform changes (MPP is one example; more will come).

Schedule a calibration review quarterly:

1. **Pull the score distribution.** What does it look like? Are MQLs clustering at threshold or scattered above? Is the median score moving over quarters?
2. **Pull the source of MQL transitions.** What percentage are from primary signals vs. accumulated secondary signals?
3. **Pull the false-positive rate.** What percentage of MQLs were rejected by sales as "not ready / not qualified"? Is that rate rising?
4. **Decide what to change.** Most quarters, change nothing. Some quarters, retire a low-value signal or adjust a half-life. Document the change and the reason.

Pair this with [`03-fit-scoring-patterns.md`](./03-fit-scoring-patterns.md) for the firmographic side of the model, and [`04-anti-patterns.md`](./04-anti-patterns.md) before changing any weights in production.
