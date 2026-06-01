# Hyperliquid Trader Behavior vs Bitcoin Market Sentiment

## Overview

This project analyzes how Bitcoin market sentiment affects trader behavior and performance on Hyperliquid.

The study combines:

* Fear & Greed Index data
* Hyperliquid historical trading data

The goal is to identify behavioral patterns and derive actionable trading insights.


## Dataset Information

### Fear & Greed Index

* Rows: 2,644
* Columns: 4

### Hyperliquid Trading Data

* Rows: 211,224
* Columns: 16



## Data Preparation

Steps performed:

1. Data quality checks
2. Missing value analysis
3. Duplicate detection
4. Timestamp conversion
5. Daily-level dataset alignment
6. Dataset merging



## Metrics Created

* Daily PnL
* Win Rate
* Average Trade Size
* Trade Frequency
* Long/Short Ratio



## Analysis Questions

### Performance Analysis

Investigated whether profitability differs across:

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

### Behavioral Analysis

Examined:

* Position sizes
* Trading frequency
* Long/Short bias

### Trader Segmentation

* Frequent vs Infrequent Traders
* Winners vs Losers
* Consistent vs Inconsistent Traders


## Key Findings

### Insight 1

Extreme Greed generated the highest average profitability.

### Insight 2

Fear periods produced the largest average trade sizes.

### Insight 3

Most traders were profitable overall.



## Strategy Recommendations

### Strategy 1

Reduce position size during Extreme Fear conditions.

### Strategy 2

Follow momentum during Extreme Greed conditions while maintaining moderate position sizes.


## Repository Structure

```text
Hyperliquid_Analysis.ipynb
outputs/
requirements.txt
report.md
README.md
```


## How To Run

```bash
pip install -r requirements.txt
```

Open:

```bash
Hyperliquid_Analysis.ipynb
```

Run all cells sequentially.

## Author

Kartika Kushwaha
