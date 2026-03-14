# Bitcoin Trader Behavior vs Market Sentiment Analysis

## Project Overview

This project analyzes how Bitcoin market sentiment affects trader performance and behavior. By combining a Bitcoin market sentiment dataset with historical trading activity from the Hyperliquid platform, the analysis explores whether trading profitability, win rates, leverage usage, and trading behavior change across different market sentiment conditions.

The objective is to uncover behavioral patterns and provide actionable insights that could improve trading strategies under varying market conditions.

---

## Datasets

### 1. Bitcoin Market Sentiment Dataset

This dataset contains daily market sentiment classifications.

**Columns**

* Date
* Classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)

### 2. Historical Trader Data (Hyperliquid)

This dataset contains historical trading activity.

**Important Fields**

* account
* symbol
* execution price
* size
* side (long/short)
* time
* leverage
* closedPnL

---

## Data Preparation

The following preprocessing steps were performed:

* Loaded both datasets using Python and Pandas
* Checked number of rows and columns
* Identified missing values and duplicate records
* Converted timestamps to datetime format
* Extracted daily dates from timestamps
* Merged the trading dataset with the sentiment dataset using the date field

---

## Key Metrics Created

To analyze trader behavior, the following metrics were computed:

* Daily PnL per trader
* Win rate per trader
* Average trade size
* Leverage distribution
* Number of trades per day
* Long vs Short trade ratio

These metrics help evaluate trader performance and risk-taking behavior.

---

## Analysis

The analysis focuses on comparing trading behavior and outcomes across different sentiment conditions:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

Additional behavioral analysis was performed on:

* Trade frequency
* Leverage usage
* Position size distribution
* Trader clustering based on trading behavior

---

## Key Insights

**Insight 1 — Profitability and Market Sentiment**

Trades made during **Extreme Greed** show the highest average profitability (approximately 70 average PnL), indicating traders benefit most during strong bullish momentum.

Average PnL during **Extreme Fear and Neutral conditions remains similar**, suggesting baseline trading performance even during market uncertainty.

---

**Insight 2 — Win Rate Patterns**

The highest win rate (~48%) occurs during **Extreme Greed**, suggesting traders perform better in strong momentum-driven markets.

The lowest win rate occurs during **Extreme Fear**, indicating increased trading difficulty during market panic.

---

**Insight 3 — Trading Activity**

Trading activity is highest during **Extreme Fear**, with a wider distribution of daily trade counts.
This suggests traders may become more active during market downturns.

---

**Insight 4 — Leverage Behavior**

Extremely large leverage values appear across multiple sentiment categories.
These outliers likely indicate **data anomalies or calculation inconsistencies**, which compress the overall leverage distribution and hide typical trader behavior.

---

**Insight 5 — Trade Size Patterns**

Fear sentiment shows the most aggressive trade sizes, with some trades exceeding **$3M**, indicating high-conviction or emotional trading during market downturns.

---

## Trader Clustering

Trader clustering was performed using K-Means to identify behavioral groups based on features such as:

* Average leverage
* Average trade size
* Win rate
* Average PnL

The clustering results indicate that:

* Most traders operate at **low leverage**
* Win rates vary significantly across traders
* Extremely high leverage does **not guarantee higher trading success**

---

## Strategy Recommendations

### Strategy 1 — Risk Control During Extreme Fear

During Extreme Fear conditions, traders should reduce leverage and trade sizes to avoid losses caused by panic-driven volatility.

### Strategy 2 — Momentum Trading During Extreme Greed

Extreme Greed conditions show the highest profitability and win rates. Traders may benefit from momentum strategies while maintaining controlled risk exposure.

---

## Visualizations

The project includes several visualizations:

* Average PnL by sentiment
* Win rate by sentiment
* Trade frequency distribution
* Leverage distribution
* Trade size distribution
* Trader cluster visualization

All charts are stored in the **outputs/** folder.

---

## Project Structure

bitcoin-trader-sentiment-analysis

data/ – raw datasets
notebooks/ – Jupyter notebook containing analysis
outputs/ – generated charts and visualizations
requirements.txt – project dependencies
README.md – project documentation

---

## Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## How to Run the Project

1. Clone the repository

2. Install required libraries

pip install -r requirements.txt

3. Open the notebook

jupyter notebook notebooks/analysis.ipynb

---

## Future Improvements

Possible improvements include:

* Building predictive models to forecast trader profitability
* Improving leverage feature scaling for better clustering
* Creating an interactive dashboard using Streamlit

---

## Author

Aishwarya S
Aspiring Data Analyst / Data Science Enthusiast
