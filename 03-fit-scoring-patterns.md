# 03 — Fit Scoring Patterns

Fit scoring measures *who* the person is, independent of *what* they have done. Industry, company size, role, region, technographic match — all the static or slow-moving facts that determine whether a person matches the ICP.

Fit scoring is easier to design than behavior scoring, and harder to maintain. It is easier because the inputs are mostly known facts, not noisy signals. It is harder because the ICP changes — sometimes deliberately, sometimes silently — and the fit model has to keep up without becoming a constant maintenance burden.

---

## Why fit and behavior have to be separate

The most common scoring failure is combining fit and behavior into a single number (see [`01-what-scoring-is-actually-for.md`](./01-what-scoring-is-actually-for.md), "Two scores, not one").

Fit and behavior measure different things, decay differently, and trigger different actions:

- **Fit** is mostly static. A company's industry, size, and technographic stack do not change weekly. The signal is durable.
- **Behavior** is dynamic. A person's website visits, content engagement, and event attendance change constantly. The signal is volatile.
- **Fit alone is not actionable.** A perfect-fit account with no behavior is not a hot lead — it is a target for outbound or paid media, not an inbound MQL.
- **Behavior alone is dangerous.** A high-behavior, low-fit person is usually a competitor, a student, a researcher, or someone outside the company's purchasing authority.

Keep them separate. Combine them at the *gate*, not at the score.

---

## Fit dimensions: what to score

The dimensions in a fit model should map directly to your ICP definition. If the ICP says "mid-market manufacturing companies in North America with a Salesforce deployment," the fit model scores those four dimensions and only those four.

Adding dimensions that are not in the ICP creates a model the team cannot defend. Sales asks "why is this person scored 80?" and the operator has to explain a dimension nobody agreed mattered. Trust erodes immediately.

### Common dimensions and how to weight them

| Dimension | Source | Weight pattern |
|---|---|---|
| Industry | Enrichment / form / CRM | Gate (in-ICP = pass; out-ICP = exclude entirely) |
| Company size (employees or revenue) | Enrichment | Gate or banded weight |
| Geography | Enrichment / form | Gate (in-territory) |
| Role / function | Enrichment / form / title parsing | Banded weight |
| Seniority | Title parsing | Banded weight |
| Technographic (in-stack tech) | Enrichment | Banded weight, often optional |
| Buying group involvement (multi-person at same account) | CRM | Bonus weight at account level |

### Gate vs. weight

Two patterns for treating a dimension:

1. **Gate**: the dimension is binary. In-ICP = include in the model. Out-of-ICP = excluded entirely (fit score zero, not in the routing pipeline at all). Industry, geography, and company size are usually gates.
2. **Weight**: the dimension contributes proportional points. A perfect match adds the full weight; a partial match adds a fraction. Role, seniority, and technographic are usually weights.

Gates are stronger constraints. They keep out-of-ICP people out of the model entirely, which prevents the "high-behavior, low-fit competitor" problem. Most ICP dimensions should be gates, not weights, unless the dimension genuinely allows partial credit.

---

## A worked example

ICP: mid-market and enterprise manufacturing companies in North America, where the buyer is a director-or-above in operations or supply chain.

Fit model:

| Dimension | Type | Pass criteria |
|---|---|---|
| Industry | Gate | Manufacturing (NAICS 31–33) |
| Company size | Gate | 500+ employees |
| Geography | Gate | US or Canada |
| Role function | Weight (50 pts) | Operations or supply chain function |
| Seniority | Weight (50 pts) | Director or above (full weight); manager (half weight); IC (zero) |

A perfect-fit person gets 100 fit points (50 + 50). An in-ICP person with the wrong role gets 0 fit points despite passing all three gates. An out-of-ICP person (wrong industry, wrong size, or wrong geography) does not have a fit score at all — they are excluded from the model.

The routing gate: `MQL if BehaviorScore >= 75 AND FitScore >= 75`. A person needs to clear both the gates *and* hit a meaningful fit weight to be eligible. Even if they generate high behavior, low fit excludes them from the MQL alert (though they may still see lighter follow-up like paid retargeting).

This kind of model is interpretable. Sales gets an alert, looks at `Fit: 100, Behavior: 80`, and immediately understands the lead is high-quality on both dimensions. Or gets `Fit: 50, Behavior: 100`, sees the title is "Operations Manager" (half-weight), and asks marketing whether the engagement was driven by the manager's research on behalf of a director above them — a real conversation, not a guess.

---

## Maintaining the fit model when the ICP changes

ICPs change. The company expands to a new region, enters a new vertical, or tightens to a more specific buyer profile.

The fit model has to change with the ICP — but those changes need governance, because they affect every metric downstream.

### Rules I have used

1. **The ICP definition is the source of truth.** The fit model implements the ICP, not the other way around. When the ICP is updated, the fit model updates. Never the reverse.
2. **ICP changes require sign-off from marketing and sales.** Not just marketing. A unilateral ICP change by marketing produces a unilateral fit-model change, which produces a unilateral change in the volume and shape of MQLs flowing to sales. Sales discovers the change by feeling the volume shift, not by being told. That destroys trust.
3. **Changes are versioned.** ICP v1 = `manufacturing, 500+, NA`. ICP v2 = `manufacturing OR financial services, 500+, NA`. Each version has a date and a sign-off log. Historical reports can reference the model version active at the time.
4. **Pilot the change before full rollout.** When the ICP expands, the fit model can be cloned with the new criteria and run in shadow for a quarter. Operators see what the model *would* produce without changing live alerts. After a quarter, the new model goes live and the old one is deprecated.

### Common ICP-change pitfalls

- **Expanding ICP without changing thresholds.** If the ICP doubles in size but the fit-score threshold stays the same, alert volume doubles. Sales is not prepared for this. Calibrate the threshold against expected volume.
- **Tightening ICP without communicating to demand-gen.** Demand-gen is still running programs aimed at the old, broader ICP. The fit model now excludes their leads. The pipeline contribution from demand-gen drops without explanation.
- **Adding a dimension that is not in the ICP.** Operators sometimes add a fit dimension because they "noticed a pattern" in the data. If that dimension is not in the ICP definition, do not add it to the model. Add it to the ICP first, get sign-off, then update the model.

---

## What about technographic and intent overlays?

Vendors like 6sense, Demandbase, and ZoomInfo provide signals that overlap with both fit (technographic data) and behavior (intent data). These should be incorporated thoughtfully:

- **Technographic data** is a fit dimension. Treat it like industry or company size — a gate or weight, depending on the strength of the signal in your motion.
- **Intent data** (third-party intent topics, account surge signals) is *behavior-adjacent*, but at the account level rather than the person level. It does not belong in the per-person fit or behavior score. It belongs in account-level scoring (see the [6sense-marketo-routing-rules](https://github.com/vadim-koenen/6sense-marketo-routing-rules) repo).
- Keep the per-person fit/behavior model interpretable on its own. Layer account-level intent and account-level fit on top, but do not collapse everything into one number.

---

## Calibration

Fit models are easier to calibrate than behavior models because the inputs are more stable.

Once per quarter:

1. **Pull the distribution of fit scores in the database.** What percentage of people pass the gates? What percentage hit the threshold? Is that percentage drifting?
2. **Pull the MQL → closed-won conversion rate by fit-score band.** Does the high-fit band convert at the rate the team expects? If the bands are not differentiating, the weights are wrong.
3. **Pull the rejected-MQL reasons.** If "wrong title / not decision-maker" appears frequently, your role/seniority weight needs tightening.
4. **Document any change.** Version, sign-off, effective date.

Pair this with [`02-behavior-scoring-patterns.md`](./02-behavior-scoring-patterns.md) for the dynamic side of the model and [`04-anti-patterns.md`](./04-anti-patterns.md) for the failure modes to watch for.
