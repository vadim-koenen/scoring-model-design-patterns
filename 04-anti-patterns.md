# 04 — Anti-Patterns

The eight ways scoring models go bad. What they look like, why they fail, how to fix or retire them.

These are the patterns I have audited across multiple instances. None of them throw an error. All of them quietly degrade the team's trust in the model until someone proposes "let's just rebuild scoring from scratch" — which, predictably, produces a new model with the same anti-patterns inside of two years.

The fix is not "rebuild from scratch." The fix is to identify which of these patterns are active, retire them deliberately, and document the change.

---

## 1. Combined behavior-and-fit score with no breakdown

**What it looks like:** a single field, `LeadScore`, that accumulates points from both behavior signals (page visits, form fills) and fit signals (industry, title). Sales sees one number, has no way to tell what is driving it.

**Why it matters:** see [`01-what-scoring-is-actually-for.md`](./01-what-scoring-is-actually-for.md) — the same score can mean three different leads. Sales cannot tailor outreach. Trust in the score erodes within two quarters.

**Fix:** split into two fields, `BehaviorScore` and `FitScore`. Both visible on the lead record. The routing rule uses both as separate gates. This is the single highest-ROI refactor in most scoring engagements.

---

## 2. Decay rule that expires high-intent behaviors

**What it looks like:** the model decays all behaviors on a fixed 30-day cycle. Including pricing-page visits, demo requests, and high-value content downloads. After 35 days, a person who requested a demo has lost the points for that request.

**Why it matters:** a demo request is sticky. The intent does not expire because 30 days passed. The team thinks the model has "moved on" but actually it has forgotten the most important signal it ever received.

**Fix:** exempt primary signals from decay, or extend their half-life to 90+ days. See [`02-behavior-scoring-patterns.md`](./02-behavior-scoring-patterns.md) for the decay-exemption pattern.

---

## 3. Email opens scored as a primary engagement signal

**What it looks like:** the model assigns 5–10 points per email open. Opens accumulate. Sometimes opens are weighted equally with email clicks.

**Why it matters:** since Apple Mail Privacy Protection (MPP), email open data is mostly noise — Apple pre-fetches images for any iOS Mail user, which inflates open counts artificially. Around 40–50% of recipients in most B2B audiences are affected. Email-open-driven scoring rewards leads who use Apple Mail and penalizes everyone else.

**Fix:** drop email opens from scoring entirely. Clicks are still meaningful (a click requires user action, not pre-fetch). Replace open-driven scoring with click-driven and engagement-time-driven signals.

---

## 4. Threshold tuning without governance

**What it looks like:** the MQL threshold has been adjusted three times this year. Each adjustment was made by the marketing-ops manager in response to a complaint ("alerts are too noisy" or "we're not getting enough MQLs"). No record of the changes, no sign-off, no measurement of the effect.

**Why it matters:** the threshold is the single most important parameter in the routing model. Adjusting it changes the volume and quality of every MQL alert. Sales sees the volume shift but does not know why. Conversion rates by lifecycle stage become non-comparable across quarters because the population at each stage was scored differently.

**Fix:** thresholds change quarterly at most, with sign-off from both marketing and sales. Document each change with: date, old value, new value, rationale, expected effect on volume. Track the actual effect and review it the following quarter.

---

## 5. Adding a signal because "we noticed a pattern"

**What it looks like:** the marketing-ops team noticed that customers tend to engage with a specific content piece before converting. They add a signal for "downloaded [content piece]" with a high weight. Six months later, the content piece has been retired but the signal is still in the model, scoring against a behavior that no longer happens.

**Why it matters:** scoring models drift through accretion — every new signal accumulates and nothing gets retired. After two years, the model has 40 signals, half of them stale, all of them contributing fractional points that no individual operator can trace.

**Fix:** every signal addition has a sunset clause. "Add this signal for 90 days, then review whether to keep it." Schedule quarterly signal audits — pull the list of all active signals and explicitly ask, for each one: "is this still meaningful?"

---

## 6. ICP defined post-hoc by what the fit model rewards

**What it looks like:** the company does not have a clearly-written ICP. The fit model exists, has weights, fires alerts. When someone asks "what is our ICP?" the answer is, effectively, "whatever the fit model rewards." Marketing positioning, content, and sales prospecting all align to the *model's* implied ICP, not to a deliberately-chosen one.

**Why it matters:** the model becomes the ICP, instead of implementing the ICP. There is no anchor outside the model to validate it against. When the model drifts (signals added, weights changed), the implied ICP drifts with it, silently.

**Fix:** write the ICP down outside the model first. Get sign-off. *Then* implement the fit model against it. Treat the written ICP as the source of truth; the model is one of several systems that implement it.

---

## 7. Score changes that fight against lifecycle changes

**What it looks like:** a person reaches MQL, sales rejects them, they're recycled to nurture. But their accumulated behavior score is still above the MQL threshold. The next batch run re-MQLs them on the same accumulated behaviors that sales already rejected.

**Why it matters:** sales sees the same person re-alerted with no new signal. They learn that the system does not respect their rejection decisions. They stop providing rejection reasons. The feedback loop between scoring and sales judgment breaks.

**Fix:** rejected MQLs enter a cooling-off state. For 60 days (or the team's agreed re-evaluation window), the person is excluded from MQL alerts regardless of score. After the cooling-off period, only *new* signals (post-rejection) count toward re-MQL. The accumulated pre-rejection score is reset or banked separately. See the suppression rules in [`02-behavior-scoring-patterns.md`](./02-behavior-scoring-patterns.md).

---

## 8. No documented model

**What it looks like:** the scoring model exists in the platform's UI. There is no documentation explaining what each signal means, why it has the weight it does, who decided that weight, or what the threshold maps to in business terms. New operators learn the model by clicking through the platform and inferring.

**Why it matters:** the model becomes a tribal-knowledge artifact. When the operator who built it leaves, the next operator has to either reverse-engineer it or rebuild it from scratch. Both options destroy continuity. The rebuild option produces a new model with new biases that the team has to relearn.

**Fix:** maintain a `scoring-model.md` document in the team's wiki that lists:
- Every active signal with its current weight, decay rule, and date of last review
- The threshold mapping (what scores correspond to what action)
- The version history of major changes
- Open questions and known limitations

This document is the model's actual definition. The platform configuration is the *implementation* of it, not the definition. If the two diverge, the document is the source of truth and the platform gets reconciled to it.

---

## How to use this catalog

When auditing a scoring model, walk through these eight patterns. Count which are active.

- **0–1 active**: model is healthy. Quarterly review is sufficient.
- **2–3 active**: model has drift. Schedule a targeted refactor over a quarter.
- **4+ active**: model needs structural rework. Plan a phased redesign with explicit sign-off at each phase. Do not "just rebuild it" — work through the patterns in order, retiring each one with documentation.

The temptation when 4+ patterns are active is to declare scoring bankruptcy and start over. Resist this. A from-scratch rebuild without addressing the *organizational* failures that produced the anti-patterns (no governance, no documentation, no agreed ICP) will reproduce them within two years.

## Contributing

PRs welcome with additional anti-patterns and fixes. Format: what it looks like, why it matters, how to fix.
