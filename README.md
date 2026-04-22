# Primetrade.ai - Trader Performance vs Market Sentiment

![Python Version](https://img.shields.io/badge/Python-3.9%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas-green)

## Setup & How to Run

1. **Clone the Repository:**
   ```bash
   ```git clone [YOUR_GITHUB_REPO_LINK]
   cd primetrade-assignment```
2. **Add the Data (Crucial Step):**
 Create a folder named data/ in the root directory. Place the provided sentiment.csv and trader_data.csv inside this folder. (Note: This folder is excluded from version control to protect raw datasets).

3. **Install Dependencies:**
Ensure you have Python installed, then run:
   ```pip install -r requirements.txt```
4. **Execute Analysis:**
Open the Jupyter Notebook and run all cells sequentially from top to bottom.
```jupyter notebook notebooks/trader_analysis.ipynb ```
## Output Charts & Tables
Running the notebook will generate the following outputs sequentially:

Table 1: Overall Sentiment Comparison: Aggregated performance metrics (PnL, win rate, volume, bias) mapped against Fear/Greed classifications.

Chart 1: Daily PnL Distribution (Boxplot): Highlights PnL variance and median returns across different sentiment states.

Chart 2: Trade Size Behavior (Density Plot): Illustrates how capital deployment sizes shift dynamically based on market mood.

Table 2: Behavioral Archetypes: Profiles of 3 distinct trader segments identified via unsupervised clustering.

## Executive Summary
## Methodology
Data Cleaning & Alignment: Addressed a critical UNIX epoch millisecond discrepancy in the trader dataset. Converted granular execution timestamps into standardized daily objects to perform an exact inner join with daily market sentiment classifications.

## Feature Engineering: 
Calculated Account-Day metrics to create proxies for risk and behavior, engineering features such as Daily PnL, Win Rate, Average Trade Size (USD), and Long/Short Ratio.

## Machine Learning: * Unsupervised: 
Applied K-Means Clustering on standardized lifetime trader metrics to segment the user base into distinct behavioral archetypes.

**Supervised**: Developed a Random Forest Regressor to evaluate feature importance and predict Daily PnL.

## Key Insights
The "Fear" Volatility Premium: Counter to traditional intuition, platform performance peaks during market distress. "Fear" classifications yielded the highest average Daily PnL (~$209k) and highest win rate (41.5%), significantly outperforming "Extreme Greed" days (33.6% win rate).

## Sentiment-Driven Engagement: 
Trader behavior dynamically adapts to downturns. During "Fear", platform trading volume spikes to nearly 4x the volume of "Greed" days. Simultaneously, the Long/Short ratio drops to 45.9%, indicating traders actively and successfully pivot to shorting the market.

## Distinct Trader Archetypes: 
K-Means clustering revealed three unique segments:

## High-Frequency Grinders: 
Massive volume (approx. 17.9k trades), small sizes (approx. $2.2k), highest win rate (47%).

## Institutional Whales: 
Low frequency, massive capital deployment (~$20.7k avg size).

## Standard Retail: 
Baseline volume with standard ~40% win rates.

## Strategy Recommendations
Dynamic Scaling for Down-Markets: Because trading volume (4,183 trades/day) peaks violently during "Fear" states, Primetrade/Hyperliquid must dynamically scale server capacity and API rate limits during market crashes. "Fear" cycles are peak engagement windows, making them the optimal time for targeted user acquisition and volume-based marketing campaigns.

## Segment-Specific Incentive Protocols: 
Implement tailored fee structures based on the discovered behavioral clusters. Offer API rate-limit increases and maker-fee rebates to the High-Frequency Grinders to ensure continuous liquidity provision during high-volatility events. Conversely, provide dedicated OTC routing for Whales to protect their large positions from slippage during FOMO (Greed) spikes.
