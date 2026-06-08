# Lab: In God We Trust, Everyone Else Bring the Data

Statistical analysis of marketing channel performance to recommend a $500K monthly budget allocation.

## File map

| File | Purpose |
|------|---------|
| `data_exploration.ipynb` | Steps 1–3: dataset selection, loading/cleaning, key metrics calculation, visualizations |
| `statistical_analysis.ipynb` | Steps 4–6: pairwise t-tests (CPA), Fisher's exact tests (conversion rates), multiple comparisons correction (Bonferroni + FDR) |
| `power_analysis.ipynb` | Step 7: empirical power simulation, power curves, minimum sample size table |
| `executive_memo.md` | Step 8: business recommendations, budget split, statistical caveats |
| `reflection.md` | Optional reflection on findings and methodology |
| `marketing_campaign_dataset.csv` | Raw dataset from Kaggle (200,000 rows) |
| `marketing_data.csv` | Cleaned dataset saved after data_exploration.ipynb |

## Generated visualizations

| File | Description |
|------|-------------|
| `group_metrics_overview.png` | Bar charts of cost, conversion rate, CTR, and ROI by channel |
| `group_distributions.png` | Histogram + boxplot of CPA proxy distributions by channel |
| `metric_comparison_heatmap.png` | Heatmap of pairwise CPA p-values (Welch t-test) |
| `rate_comparison.png` | Horizontal bar chart of conversion rates by channel |
| `correction_comparison.png` | Bar chart showing significant results before/after correction |
| `power_analysis_cpa.png` | Power curves for detecting CPA differences by sample size |

## How to run

```bash
# 1. Install dependencies
pip install pandas numpy scipy matplotlib seaborn jupyter

# 2. Run notebooks in order
jupyter notebook data_exploration.ipynb
jupyter notebook statistical_analysis.ipynb
jupyter notebook power_analysis.ipynb
```

Run cells top to bottom in each notebook. Each notebook is self-contained (re-loads the dataset independently).

## Dataset

**Marketing Campaign Performance Dataset** — Kaggle  
200,000 rows × 16 columns. Channels: Email, Google Ads, YouTube, Instagram, Facebook, Website.  
Key metrics used: `Acquisition_Cost`, `Conversion_Rate`, `Clicks`, `Impressions`, `ROI`.
