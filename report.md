# Hyperliquid Trader Behavior vs Market Sentiment

## Objective

The objective of this project is to analyze the relationship between Bitcoin market sentiment and trader behavior on Hyperliquid. The study combines the Fear & Greed Index with historical trading activity to identify how sentiment influences profitability, position sizing, trade frequency, and directional bias.

## Methodology

Two datasets were used:

1. Bitcoin Fear & Greed Index (2,644 records)
2. Hyperliquid Historical Trader Data (211,224 records)

The datasets were aligned using daily timestamps. Trading records were merged with the corresponding daily sentiment classification.

The following metrics were created:

* Daily PnL per account
* Win rate
* Average trade size
* Trade frequency
* Long/Short ratio

Leverage analysis was not performed because leverage information was not available in the dataset.

## Key Findings

1. Extreme Greed produced the highest average profitability (67.89 average PnL), indicating strong trader performance during highly optimistic market conditions.

2. Fear periods showed the largest average trade sizes (approximately $7,816), suggesting traders increase exposure during market uncertainty.

3. Most traders were profitable overall, with 20 winning accounts and only 3 losing accounts.

## Strategy Recommendations

### Strategy 1

During Extreme Fear periods, reduce position sizes and prioritize risk management because profitability is relatively low while trade sizes remain large.

### Strategy 2

During Extreme Greed periods, follow market momentum while maintaining moderate position sizes. These periods generated the highest profitability despite smaller average trade sizes.

## Conclusion

Market sentiment significantly influences trader behavior and performance. Incorporating sentiment indicators into trading decisions may improve risk management and profitability.
