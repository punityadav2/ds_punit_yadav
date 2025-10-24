
## Project Overview

This project investigates the relationship between trader behavior and Bitcoin market sentiment within Web3 trading environments. Using historical trader transaction data and daily market sentiment (Fear vs. Greed), the analysis identifies profitability patterns, leverage usage, risk exposure, and behavioral trends across market conditions.

The final deliverable consists of two structured, fully executable Google Colab notebooks supported by visual outputs, processed CSVs, and a professional analytical report.

---

## Folder Structure

```
ds_Punit_Yadav/
├── notebook_1.ipynb         # Exploratory Data Analysis (EDA) and data preprocessing
├── notebook_2.ipynb         # Aggregated analysis, visualizations, and statistical testing
├── csv_files/
│   ├── raw_trades.csv       # Original trader dataset
│   ├── sentiment.csv        # Bitcoin sentiment dataset
│   ├── trades_processed.csv # Cleaned and merged dataset
│   ├── trades_per_day.csv   # Daily trading activity summary
│   ├── agg_by_sentiment.csv # Aggregated metrics by sentiment category
│   └── agg_summary.csv      # Consolidated summary statistics
├── outputs/
│   ├── timeseries_trades_per_day.png
│   ├── closedPnL_by_sentiment.png
│   ├── winrate_by_sentiment.png
│   ├── leverage_distribution.png
│   ├── heatmap_corr.png
│   └── rolling_closedpnl_by_sentiment.png
├── ds_report.pdf            # Final analytical report
└── README.md                # Project documentation (this file)
```

---

## Objectives

* Explore relationships between trader behavior and overall market sentiment.
* Quantify and visualize profitability, leverage, and risk exposure.
* Compare trading metrics between Fear and Greed sentiment periods.
* Identify correlations, trends, and signals that can inform smarter trading decisions.

---

## Data Sources

1. **Historical Trader Data:**
   Contains trader account activity, symbols, execution prices, trade sizes, leverage, closedPnL, and timestamps.

   * [Trader Data (Google Drive)](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)

2. **Bitcoin Market Sentiment Data:**
   Provides daily market mood labels as *Fear* or *Greed*.

   * [Market Sentiment Data (Google Drive)](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing)

---

## Tools & Environment

* **Python** (Google Colab environment)
* Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `gdown`

---

## Instructions to Run

### Option 1: Google Colab (recommended)

1. Open **Google Colab** and upload both notebooks (`notebook_1.ipynb` and `notebook_2.ipynb`).
2. Execute **Notebook 1** first to:

   * Download the datasets.
   * Clean, preprocess, and merge the trader and sentiment data.
   * Save intermediate results and initial visualizations.
3. Execute **Notebook 2** to:

   * Perform aggregate analysis by sentiment (Fear vs. Greed).
   * Generate visual insights and statistical comparisons.
   * Save all results and figures into `/csv_files/` and `/outputs/`.
4. Review the outputs and incorporate key charts into the final report (`ds_report.pdf`).

 

## Key Outputs

* **Processed CSVs:** cleaned, merged, and aggregated data ready for analysis.
* **Visualizations:** insightful charts representing trading behavior across sentiment phases.
* **Statistical Results:** t-tests and non-parametric tests validating behavioral differences.
* **Report:** A structured summary of insights, findings, and recommendations.

---

## Analytical Highlights

* Comparative profitability trends under *Fear* vs. *Greed* conditions.
* Leverage and trade size behavior correlation with profit/loss outcomes.
* Time-series patterns showing sentiment-driven trading volumes.
* Statistical evidence of significant behavioral differences across market sentiments.
