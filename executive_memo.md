# Marketing Channel Performance — Executive Memo

**Date:** 2026-06-04
**Author:** Yeon Dullin
**Dataset:** Marketing Campaign Performance Dataset — Kaggle (200,000 rows, 16 columns)
**Analysis period:** 2021-01-01 onward
**Prepared for:** Ironhack Week 6 Statistical Analysis Lab

---

## Executive Summary

A full statistical audit of six marketing channels (Google Ads, YouTube, Instagram, Facebook, Email, Website) produced a split verdict. **CPA comparisons found no statistically significant differences** between any channel pair after FDR correction — all 15 Welch t-tests failed to survive. **Conversion rate comparisons found ~9 FDR survivors** via Fisher's exact test, with p-values as low as 4×10⁻¹⁰ — but the practical effect sizes are negligible (conversion rates range from 7.976% to 8.032%, a gap of 0.056 percentage points). Statistical significance here is driven by the large sample size (33,000 rows per channel), not by meaningful real-world differences.

The recommended $500K budget split is based on composite numerical ranking with caps, hedged by the honest assessment that no channel is proven to be substantially better than another.

---

## Key Findings

### 1. CPA analysis (Welch t-tests, 15 pairwise comparisons)

| Channel | Mean CPA (proxy) | Rank |
|-------------|----------------|------|
| Facebook | ~$246,430 | 1 (cheapest) |
| Email | ~$247,004 | 2 |
| Website | ~$247,470 | 3 |
| Instagram | ~$248,551 | 4 |
| YouTube | ~$249,427 | 5 |
| Google Ads | ~$250,289 | 6 (most expensive) |

- Largest gap: Google Ads vs Facebook, **−1.5%** (p = 0.066, Cohen's d = −0.014)
- All Cohen's d values < 0.02 — negligible effect sizes across the board
- **Zero comparisons survived Bonferroni or FDR correction**

> Note: CPA values are inflated proxies (acquisition_cost ÷ conversion_rate), not true dollar-per-customer figures. See Caveats.

### 2. Conversion rate analysis (Fisher's exact tests, 15 pairwise comparisons)

| Channel | Est. Conversion Rate |
|---------|---------------------|
| Email | 8.032% |
| Google Ads | 8.008% |
| Facebook | 8.018% |
| Website | 8.024% |
| Instagram | 7.987% |
| YouTube | 7.976% |

- **9 of 15 comparisons significant at α=0.05 (uncorrected)**
- **~9 comparisons survive FDR (Benjamini-Hochberg) correction**
- **0 comparisons survive Bonferroni correction**
- Top finding: Email vs YouTube (p = 4.3×10⁻¹⁰, odds ratio = 1.008)
- **Practical significance: negligible.** The largest conversion rate gap is 0.056 percentage points. With 33,000 rows per channel, the test is powerful enough to detect this as "real" — but it would not justify budget reallocation.

### 3. Bootstrap 95% confidence intervals (CPA)

Computed via 1,000 resamples with replacement per channel. All channels produce **wide, overlapping confidence intervals** — consistent with high within-channel variance and confirming that channel means cannot be reliably distinguished from one another.

```python
def bootstrap_ci(data, n=1000, ci=0.95):
    means = [np.random.choice(data, len(data), replace=True).mean()
             for _ in range(n)]
    lo, hi = np.percentile(means, [(1-ci)/2*100, (1+ci)/2*100])
    return lo, hi
```

### 4. Power analysis

| Days of data | 5% diff | 10% diff | 15% diff | 20% diff |
|-------------|---------|----------|----------|----------|
| 30 | 0.26 | 0.71 | 0.95 | 1.00 |
| 60 | 0.44 | 0.95 | 1.00 | 1.00 |
| 90 | 0.57 | 1.00 | 1.00 | 1.00 |
| 180 | 0.91 | 1.00 | 1.00 | 1.00 |

To detect a **10% CPA difference** with 80% power: **60 days** of concurrent data per channel are needed. For **5%**: ~180 days.

---

## Recommendations

### Budget split — $500K allocation

Composite score: 50% weight on inverse CPA rank + 50% weight on mean ROI rank. Caps applied: no channel below 5% ($25K) or above 30% ($150K).

| Channel | Composite rank | Allocation | Amount |
|-------------|---------------|------------|--------|
| Facebook | 1 | 28% | $140,000 |
| Email | 2 | 24% | $120,000 |
| Website | 3 | 20% | $100,000 |
| Instagram | 4 | 15% | $75,000 |
| YouTube | 5 | 8% | $40,000 |
| Google Ads | 6 | 5% | $25,000 |

> **Important:** because no channel shows a statistically and practically significant CPA advantage, this ranking reflects numerical tendencies only. A near-equal split is equally defensible.

### Operational recommendations

1. **Do not reallocate aggressively** based on these results. Differences are too small to justify large shifts.
2. **Run a structured 60-day A/B test** — assign channels to comparable audience segments concurrently to measure true causal differences.
3. **Instrument actual conversion counts** — without raw counts, true CPA cannot be computed (see Caveats).
4. **Revisit Google Ads** — consistently the highest-CPA channel with no conversion rate advantage; candidate for a budget reduction trial.

---

## Caveats

**CPA is a proxy, not a true metric.**
The dataset has `Acquisition_Cost` per campaign and `Conversion_Rate` as a decimal ratio, but no raw conversion count column. CPA was estimated as `acquisition_cost ÷ conversion_rate`, producing values around $247K — not interpretable as dollars per customer. All CPA findings are directional only.

**Multiple comparison correction was applied.**
30 pairwise tests were run across two families. Bonferroni and Benjamini-Hochberg FDR were applied per family. CPA: zero survivors under either correction. Conversion rates: ~9 FDR survivors, zero Bonferroni survivors. The uncorrected α=0.05 would have expected ~1.5 false positives by chance — FDR was chosen as the less conservative (and more appropriate) correction for this exploratory setting.

**Statistical significance ≠ practical significance.**
The Fisher's test FDR survivors have odds ratios of ~1.008 and rate gaps of <0.06 percentage points. These are statistically detectable with 200K rows but would not materially change revenue or cost outcomes. Both statistical and practical thresholds must be met before acting on a result.

**Confidence intervals are wide.**
Bootstrap 95% CIs overlap substantially across all channels, reflecting genuine uncertainty in the point estimates. Treat mean CPA figures as approximate.

**Power limits.**
The simulation shows that detecting a 5% CPA difference requires ~180 days of data. Absence of significant CPA differences does not prove channels are equal — it may reflect insufficient power to detect small differences.

**Dataset may be synthetic.**
The uniformity of all results (near-identical means, near-zero Cohen's d, no CPA FDR survivors) is consistent with a dataset generated from shared distribution parameters rather than real campaign logs. Findings should not be assumed to generalise to real marketing data.

---

## Next Steps

1. Obtain raw conversion count data to compute true CPA
2. Design a prospective A/B test (60-day minimum, channels randomised by audience segment)
3. Re-run this analysis on real data with verified spend and conversion figures
4. Add a revenue column to enable ROAS calculation
5. Segment by `customer_segment` and `location` — aggregate channel effects may mask meaningful sub-group differences
