# Checkout Conversion A/B Test Analysis

> **Status:** In progress — updated as I build it out.

A rigorous end-to-end analysis of an e-commerce checkout A/B test, emphasizing experimental design, statistical reasoning, and business decision-making rather than simply reporting a p-value.

- **Pre-registered design** - hypothesis, primary metric, and required sample size fixed before looking at any outcome
- **Power analysis** - sample size derived from a business-chosen minimum detectable effect, not from the observed result
- **Data integrity validation** - assignment-integrity audit, duplicate handling, and a formal sample-ratio-mismatch test before any analysis
- **Effect size first** — confidence interval reported as the primary result, rather than relying on a single p-value
- **Statistical vs practical significance** - a pre-set decision rule that separates "detectable" from "worth shipping"
- **Time-dynamics check** - conversion plotted for each day of the experiment, to confirm the result holds steady over time and is not an early bump that fades (a novelty effect the single overall average would hide)

## The problem

An e-commerce company is considering replacing its current checkout flow with a streamlined redesign. The question is not just whether the new flow improves conversion, but whether any difference is large enough to justify the cost and risk of shipping it.

Using a public A/B testing dataset (~294k users assigned to either a control or treatment group), the goal is to design the experiment, validate the data, estimate the treatment effect, and translate the findings into a ship / do-not-ship recommendation based on both statistical and practical significance.

## Data

This project uses a public A/B testing dataset, widely available on Kaggle
(search "ab_data" or "AB testing"). The file `ab_data.csv` has 294,478 rows and
5 columns: `user_id`, `timestamp`, `group`, `landing_page`, `converted`.

One commonly available copy:
https://www.kaggle.com/datasets/zhangluyuan/ab-testing

Download `ab_data.csv` and place it in `data/`. The file is gitignored, so it is
not included in this repo.

## Planned approach

1. **Design** - pre-registered experiment design: hypothesis, primary metric, guardrails, power analysis, and a decision rule fixed in advance
2. **Data quality** - assignment-integrity audit, duplicate and null handling, sample-ratio-mismatch test, all documented with drop counts
3. **Analysis** - two-proportion z-test with a confidence interval on the difference, statistical-vs-practical significance against the pre-set rule
4. **Robustness** - time-dynamics (novelty) check across the experiment window, plus threats-to-validity documentation

## Tech stack

Python, uv, pandas, numpy, statsmodels, scipy, matplotlib, seaborn, Jupyter Notebooks

## Project structure

```
ab-test-checkout-conversion/
├── data/         # raw data (gitignored)
├── notebooks/    # data quality, analysis
├── src/          # abtest helper toolkit
└── reports/      # experiment design and pre-registration
```