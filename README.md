# Checkout Conversion A/B Test Analysis

A rigorous end-to-end analysis of an e-commerce checkout A/B test, emphasizing experimental design, statistical reasoning, and business decision-making over a bare p-value. The redesigned checkout showed no meaningful improvement, and this analysis makes the case for that "do not ship" call as rigorously as a positive result would deserve.

- **Pre-registered design** - hypothesis, primary metric, and required sample size fixed before looking at any outcome
- **Power analysis** - sample size derived from a business-chosen minimum detectable effect, not from the observed result
- **Data integrity validation** - assignment-integrity audit, duplicate handling, and a formal sample-ratio-mismatch test before any analysis
- **Effect size first** - confidence interval reported as the primary result, rather than relying on a single p-value
- **Statistical vs practical significance** - a pre-set decision rule that separates "detectable" from "worth shipping"
- **Time-dynamics check** - conversion plotted for each day of the experiment, to confirm the result holds steady over time and is not an early bump that fades (a novelty effect the single overall average would hide)


## Results

**The redesigned checkout did not improve conversion, and the recommendation is not to ship it.**

| Metric | Value |
|---|---|
| Control conversion | 12.02% |
| Treatment conversion | 11.87% |
| Observed lift (treatment − control) | −0.14 pp |
| 95% CI on the difference | [−0.38 pp, +0.09 pp] |
| p-value | 0.23 |


The confidence interval, not the p-value, is the headline. It spans [−0.38 pp, +0.09 pp] and contains zero, so both small negative and small positive effects are compatible with the data: the flows cannot be said to differ. And the interval is decisive in a second way. Even its most favorable end, +0.09 pp, falls far short of the +1 pp improvement pre-registered as the threshold worth shipping for, so no outcome compatible with the data would justify the redesign. This is not a case of too little data: with ~143k users per group, roughly 8.3x the sample the power analysis required, a real effect of any meaningful size would have been detected. Its absence is an informative result, not an inconclusive one.

A null result is still a decision. The experiment did its job: it produced a clear, trustworthy answer and prevented shipping a redesign that would have added cost and risk for no measurable gain. The value here is not a lift to celebrate, it is a well-founded "no" that saves the effort of building something that does not work.

![Checkout conversion by group with 95% confidence intervals](reports/figures/conversion_rates.png)

The two groups sit almost on top of each other. Note the y-axis is zoomed (it starts at 0.11), which makes the small gap look larger than it is. The overlapping error bars are consistent with the null, though the formal conclusion comes from the CI on the difference, not from whether these per-group bars overlap.


## The problem

An e-commerce company is considering replacing its current checkout flow with a streamlined redesign. The question is not just whether the new flow improves conversion, but whether any difference is large enough to justify the cost and risk of shipping it.

Using a public A/B testing dataset (~294k users, trimmed to ~287k after cleaning, assigned to either a control or treatment group), the goal is to design the experiment, validate the data, estimate the treatment effect, and translate the findings into a ship / do-not-ship recommendation based on both statistical and practical significance.

## Data

This project uses a public A/B testing dataset, widely available on Kaggle
(search "ab_data" or "AB testing"). The file `ab_data.csv` has 294,478 rows and
5 columns: `user_id`, `timestamp`, `group`, `landing_page`, `converted`.

One commonly available copy:
https://www.kaggle.com/datasets/zhangluyuan/ab-testing

Download `ab_data.csv` and place it in `data/`. The file is gitignored, so it is
not included in this repo.

## Approach

1. **Design** - pre-registered the experiment: hypothesis, primary metric, guardrails, power analysis, and a decision rule fixed before seeing any outcome.
2. **Data quality** - audited assignment integrity, removed contaminated (duplicated) users and inconsistent rows, and confirmed the 50/50 split with a sample-ratio-mismatch test, documenting every drop with counts.
3. **Analysis** - ran a two-proportion z-test with a confidence interval on the difference, then applied the pre-set rule to separate statistical from practical significance.
4. **Robustness** - checked conversion day by day across the window to rule out a novelty effect, and documented threats to validity.

![Daily conversion by group over the experiment window](reports/figures/daily_conversion.png)

Daily conversion for the two groups weaves back and forth with no sustained gap and no early treatment bump that fades, so the null result is stable across the whole window rather than an artifact of pooling all days into one number.

## Tech stack

Python, uv, pandas, numpy, statsmodels, scipy, matplotlib, seaborn, Jupyter Notebooks

## Project structure

```
ab-test-checkout-conversion/
├── data/         # raw data (gitignored)
├── notebooks/    # data quality, analysis
└── reports/      # experiment design and pre-registration
```