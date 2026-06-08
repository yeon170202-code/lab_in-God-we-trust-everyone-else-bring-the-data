# Reflection

## What surprised you about the results?

The most surprising finding was the split outcome between the two test families. The CPA t-tests found **zero significant differences** between any pair of channels after FDR correction — all Cohen's d values were below 0.02 (negligible), which means channels cost essentially the same per acquisition. But the Fisher's exact tests on conversion rates found **multiple FDR survivors**, with p-values as small as 4.3×10⁻¹⁰ for Email vs YouTube.

This apparent contradiction is actually explained by sample size. With ~33,000 rows per channel, Fisher's test has enormous power — it can detect a difference of 0.056 percentage points in conversion rate (8.032% vs 7.976%) and call it "statistically significant." That's a real but practically meaningless difference. The t-tests on CPA showed the same pattern: even with all that data, the 1.5% CPA spread across channels wasn't significant, because the within-channel variance is huge.

## How did multiple comparisons correction change your conclusions?

For CPA: no change — nothing was significant before correction either. For conversion rates: Bonferroni wiped out everything, while FDR kept about 9 comparisons. The difference between Bonferroni and FDR was dramatic here, which reinforced that Bonferroni can be overly conservative when testing many related hypotheses. FDR was the more appropriate choice for this exploratory context.

The key lesson: "significant after FDR" and "worth acting on" are not the same thing. The FDR survivors in conversion rates have odds ratios barely above 1.0 (e.g., 1.008), meaning the channels are almost identical in practice.

## What are the limitations of this analysis?

1. **No true CPA.** The dataset has `Acquisition_Cost` per campaign and `Conversion_Rate` as a decimal, but no raw conversion count. Dividing cost by rate gives an inflated proxy (~$247K) that can't be interpreted as dollars per customer. A real analysis needs actual conversion counts.

2. **No revenue column.** ROAS (revenue / cost) couldn't be computed. The `ROI` column is a ratio already, not raw revenue, so a proper ROAS calculation wasn't possible.

3. **Dataset appears synthetic.** The uniformity of results — near-identical means, uniform distributions, zero CPA difference — is consistent with a dataset generated from a single set of parameters rather than real campaign logs. Real marketing data is messier and would likely show larger, more actionable channel differences.

4. **Cross-sectional, not experimental.** This is observational data. Even if one channel had significantly lower CPA, that might reflect audience self-selection (e.g., email targets existing customers who convert cheaply regardless of channel) rather than channel effectiveness.

## How would you communicate these findings to non-technical stakeholders?

I would lead with the business conclusion, not the statistics: *"We tested all 15 combinations of our 6 channels and found no reliable cost differences — every channel charges roughly the same to acquire a customer. Before reallocating the $500K budget, we recommend a 60-day controlled experiment where each channel gets a comparable audience slice, so we can measure true differences rather than coincidental ones."*

Then I'd show the power analysis table as a single talking point: *"With 60 days of clean data per channel, we'd have a 95% chance of catching any real 10% cost difference — that's the minimum test we'd need before shifting budget."*

I would avoid showing p-values, Cohen's d, or FDR terminology in the executive slide. Those belong in the appendix for anyone who wants to verify the methodology.
