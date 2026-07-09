# Experiment Design — Checkout Conversion A/B Test

> Written before analyzing any outcomes (a lightweight pre-registration). It fixes the hypothesis, the primary metric, and the required sample size up front, so the analysis that follows cannot be reverse-engineered toward a convenient conclusion.

## 1. Context & objective

A large e-commerce is considering replacing its current checkout flow with a streamlined redesign. Checkout conversion drives a meaningful share of revenue, so even a small but reliable lift is worth acting on, yet shipping a redesign also carries cost and risk. The experiment answers one concrete question:

Does the new checkout flow actually cause more purchases, enough to ship it?

Framing note. The public dataset is technically a landing-page conversion test (`old_page` vs `new_page`). Its structure (assigned group, variant shown, converted yes/no) is identical to a checkout test, so it is framed here as "current vs streamlined checkout" for narrative clarity. The analysis is unchanged by the framing.

## 2. Hypotheses

- H₀ (null): the new flow does not change conversion, `p_treatment = p_control`.
- H₁ (alternative): the new flow changes conversion, `p_treatment ≠ p_control`.

The significance level is fixed at α = 0.05. The test is two-sided by deliberate choice. Although the redesign is expected to improve conversion, it could just as easily hurt it. A two-sided test can detect a regression, not only an improvement. A one-sided test (`>`) would be blind to a negative result and would read as arranging the test to favor the desired outcome.

## 3. Primary metric & unit

- Primary metric: conversion rate = conversions / users who entered the flow.
- Unit of randomization and analysis: the user, one user, one assignment, one outcome.
- Exactly one primary metric. Secondary signals are never promoted to primary after the fact.

Guardrail metrics. Beyond what this dataset contains, a checkout redesign should not win conversion at the expense of the business. In production the guardrails to monitor would be revenue per user, checkout error / drop-off rate, and page load time. A conversion lift paired with a guardrail regression is not a real win.

## 4. Power analysis

The test is sized before results are seen, using a pre-specified effect.

| Parameter | Value | Rationale |
|---|---|---|
| Significance (α) | 0.05 | Standard false-positive tolerance |
| Power (1 − β) | 0.80 | Standard probability of detecting a true effect |
| Baseline conversion | 12.02% | Observed control conversion rate (clean data) |
| Minimum Detectable Effect (MDE) | +1.0 pp (12.02% → 13.02%, ≈ +8.3% relative) | Business threshold: a +1 pp lift is a clearly meaningful improvement, worth the cost of shipping |

Required sample size: ≈ 17,210 users per group (Cohen's h ≈ 0.030).

Realized sample: ~143,300 users per group (286,690 total after cleaning), roughly 8.3× the required size. The experiment is over-powered.

Implication. With this much data, even a tiny effect (for example +0.2 pp) would register as statistically significant. The risk is therefore not a lack of power; it is mistaking a statistically significant but economically trivial result for a real win. This is exactly why the decision rule below is anchored on practical significance, not the p-value alone.

Honesty note. The MDE is pre-specified on business grounds, never derived from the observed effect. Computing "observed power" from the measured lift is a known fallacy and is deliberately avoided.

Post-cleaning note. This design was written before data cleaning. The baseline was later confirmed at 12.02% on clean data and the realized sample at 286,690 (≈143,300 per group). Neither change is material: the experiment remains heavily over-powered and the required sample size is unaffected.

## 5. Decision rule (fixed in advance)

Ship the new checkout only if both conditions hold:

1. The result is statistically significant, the 95% confidence interval on the difference excludes 0, and
2. The observed lift is ≥ +1 pp (the pre-specified practical threshold / MDE).

A stricter version of condition 2 tests the confidence interval against the threshold rather than the point estimate, that is, it asks whether even the favorable end of the interval clears (or fails to clear) the +1 pp bar. The analysis applies this sharper reading where it is informative.

Otherwise:

- Significant but below +1 pp → do not ship (real, but too small to justify the change).
- Not significant → do not ship; iterate on the design and re-test only if warranted.

The final recommendation leads with the decision, then the justification.

## 6. Threats to validity

No experiment is perfect, and this one carried a real integrity issue worth stating plainly.

Assignment integrity. In the raw data, all assignment inconsistencies belonged to duplicated users; dropping the ~3,894 duplicated users (7,788 rows, 2.6%) removed all contamination at once, leaving 286,690 unique, consistent records, under the assumption that the broken assignments are random noise rather than a systematic bias. If that assumption failed (for example, if mis-assignment correlated with a user characteristic), a residual bias could remain. Nothing in the data suggested such a pattern, but it cannot be fully ruled out.

Single metric, single window. The test measures one binary outcome over a 23-day window, Jan 2–24. It cannot speak to longer-term effects, downstream revenue, or the guardrails named in Section 3, which were unavailable in this dataset.

Framing. As noted, the underlying data is a landing-page test framed as a checkout test. The statistical conclusions are identical, but the business narrative is illustrative.