
---
name: "Beyond the Price: Understanding Bitcoin's Volatility"
tools: [Python, Pandas, Altair, Vega-Lite, Data Visualization]
description: An interactive exploration of Bitcoin price movements, trading activity, and financial market uncertainty.
permalink: /projects/bitcoin-analysis
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Beyond the Price: Understanding Bitcoin's Volatility

### Exploring the relationship between Bitcoin prices, trading activity, and financial uncertainty

**Author: Saumitra Gupta**

**University of Illinois Urbana-Champaign | IS 445: Data Visualization**

---

## Why Does Bitcoin Move So Much?

Bitcoin has become one of the most widely discussed financial assets in the world. Unlike traditional stocks, Bitcoin trades throughout the day, including weekends and holidays. Its price can experience significant changes over relatively short periods, making it interesting to investors, researchers, and people who are simply curious about cryptocurrency. However, looking at its price alone does not necessarily tell the entire story. Understanding how much Bitcoin is being traded and how frequently large price movements occur can provide additional insight into its behavior.

This project explores 3,350 daily Bitcoin trading records from Binance, covering August 17, 2017, through November 14, 2026. The dataset includes opening and closing prices, daily highs and lows, trading volume, and the number of trades. Throughout this article, we will explore Bitcoin from three perspectives: its historical price movements, the distribution of daily price changes, and its relationship with uncertainty in the traditional financial market.

## 1. Exploring Bitcoin's Price and Trading Activity

The interactive visualization below allows readers to investigate Bitcoin's historical price movements alongside its trading volume. Trading volume represents the amount of Bitcoin exchanged during a particular day. Higher trading volume indicates greater trading activity, although it does not necessarily mean that prices will increase.

**How to interact with the visualization:**

- Click and drag across the upper chart to select a period.
- The lower chart automatically updates to display observations from the selected period.
- Hover over individual points to view their exact values.
- Double-click the upper chart to reset the selection.

<div style="overflow-x: auto;">
<vegachart schema-url="{{ site.baseurl }}/assets/json/bitcoin_dashboard.json" style="width: 100%"></vegachart>
</div>

The upper visualization shows Bitcoin's closing price over time. The lower visualization compares daily percentage price changes with trading volume. Blue points represent days when prices increased, orange points represent days when prices decreased, and gray points represent days when prices remained unchanged. The trading volume axis uses a logarithmic scale, meaning that equal distances represent equal ratios rather than equal numerical differences.

By selecting different periods, readers can investigate whether larger price movements coincide with increased trading activity. This relationship may vary over time, and trading volume alone should not be interpreted as a reliable predictor of future prices.

*Figure 1. Original interactive visualization created by Saumitra Gupta using Binance BTC/USDT daily trading data distributed by CryptoDataDownload.*

## 2. How Common Are Large Price Changes?

Although historical price charts help us understand Bitcoin's long-term behavior, they do not necessarily reveal how frequently its price changes by a particular percentage. A histogram provides another perspective by grouping daily price changes into ranges and showing how many observations fall within each range.

<div style="overflow-x: auto;">
<vegachart schema-url="{{ site.baseurl }}/assets/json/bitcoin_histogram.json" style="width: 100%"></vegachart>
</div>

Use the year selection control to explore how the distribution of Bitcoin's daily price changes varies across different periods. Values to the left of zero represent days when Bitcoin closed below its opening price, while values to the right represent days when it closed above its opening price. Observations farther from zero represent larger daily movements.

This visualization helps distinguish between ordinary trading days and unusually volatile ones. A distribution concentrated near zero indicates that many recorded days experienced relatively small price changes, while observations farther from the center highlight more extreme movements. Comparing different years can help readers investigate whether Bitcoin's daily behavior has remained consistent over time.

*Figure 2. Original contextual visualization created by Saumitra Gupta using the Binance BTC/USDT dataset. The Python notebook used to generate this visualization is linked below.*

## 3. Is Bitcoin Connected to Traditional Market Uncertainty?

Bitcoin is often discussed as an alternative to traditional financial assets. However, it is also worth investigating whether its behavior is associated with uncertainty in the broader financial market. To provide additional context, this project incorporates the CBOE Volatility Index, commonly known as the VIX.

The VIX measures expected near-term volatility in the United States stock market. Higher VIX values generally indicate greater expected market uncertainty. It is sometimes referred to as the market's fear index, although it measures expected volatility rather than fear directly.

<div style="overflow-x: auto;">
<vegachart schema-url="{{ site.baseurl }}/assets/json/bitcoin_vix.json" style="width: 100%"></vegachart>
</div>

This visualization allows readers to explore Bitcoin's behavior alongside traditional market uncertainty. Because Bitcoin trades on weekends while the stock market generally does not, the comparison uses dates for which observations are available in both datasets.

The purpose of this comparison is to investigate whether greater uncertainty in traditional financial markets is associated with changes in Bitcoin's behavior. Even if a relationship appears in certain periods, it does not establish that stock market uncertainty directly causes Bitcoin price movements. Other economic events, cryptocurrency-specific developments, and changes in investor behavior may also influence the relationship.

*Figure 3. Original contextual visualization created by Saumitra Gupta using Binance BTC/USDT trading data and the CBOE Volatility Index distributed through FRED.*

## 4. What Does This Mean for the Future?

Understanding Bitcoin requires more than simply observing whether its price increases or decreases. Historical prices provide a long-term perspective, trading volume provides information about market activity, and the distribution of daily price changes helps explain the frequency and magnitude of volatility. Incorporating the VIX also provides an opportunity to investigate how cryptocurrency behavior relates to the broader financial environment.

This exploratory analysis provides background for my separate machine learning project comparing classical Support Vector Machines (SVM) with Quantum Support Vector Machines (QSVM). These models attempt to identify patterns within financial data. Before developing predictive models, however, it is important to understand the characteristics and limitations of the underlying dataset.

The visualizations presented here are intended to support exploration rather than provide financial advice or predict future Bitcoin prices. Together, they demonstrate how interactive data visualization can make complex financial information more accessible to the general public.

---

## Data and Methodology

The primary dataset contains daily BTC/USDT trading records obtained from Binance and distributed by CryptoDataDownload.

Daily percentage price change was calculated by subtracting the opening price from the closing price, dividing the result by the opening price, and multiplying by 100.

The dataset contains 27 missing calendar dates. The analysis uses the available observations rather than inventing values for those dates. Calculating percentage changes from each day's opening and closing prices also avoids directly comparing closing prices across missing dates.

The visualizations were created using Python, Pandas, and Altair and exported as Vega-Lite JSON specifications for integration into this Jekyll webpage.

## Sources and References

1. CryptoDataDownload. *Binance BTC/USDT Historical Trading Data*. [CryptoDataDownload](https://www.cryptodatadownload.com/data/binance/).

2. Binance. *Cryptocurrency Trading Platform*. [Binance](https://www.binance.com/).

3. Chicago Board Options Exchange. *CBOE Volatility Index: VIX (VIXCLS)*. FRED, Federal Reserve Bank of St. Louis. [VIX Dataset and Documentation](https://fred.stlouisfed.org/series/VIXCLS).

4. Gupta, Saumitra. *Bitcoin Analysis*. Original Python analysis notebook and visualizations created for IS 445: Data Visualization, University of Illinois Urbana-Champaign. [View Analysis Notebook](https://github.com/saumitragupta1901-svg/saumitragupta1901-svg.github.io/blob/main/python_notebooks/Bitcoin_Analysis.ipynb).

---

<div class="left">
{% include elements/button.html link="https://github.com/saumitragupta1901-svg/saumitragupta1901-svg.github.io/blob/main/python_notebooks/Binance_BTCUSDT_d.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/saumitragupta1901-svg/saumitragupta1901-svg.github.io/blob/main/python_notebooks/Bitcoin_Analysis.ipynb" text="The Analysis" %}
</div>
