# **README.md**

# Trader Behaviour Analysis Under Market Sentiment

**Author:** Pranav Yelikar
**Date:** 22-11-2025

---

## **1. Project Overview**

This project analyzes how trader behaviour changes under different market sentiment conditions such as Fear, Neutral, and Greed.
Using intraday trading data combined with the Crypto Fear & Greed Index, the goal is to identify patterns in exposure, risk-taking, volatility, and activity.

The focus is **behavioural**, not predictive — we study how traders react emotionally to market sentiment.

---

## **2. Repository Structure**

The folder is organized exactly as required by the assignment:

```
ds_Pranav/
│
├── Primetrade_ai.ipynb           # Main analysis notebook (Google Colab)
│
├── csv_files/
│   └── df_final.csv           # Final daily dataset used for EDA
│
├── outputs/
│   ├── exposure_vs_sentiment.png
│   ├── exposure_vs_classification.png
│   ├── pnl_volatility_vs_sentiment.png
│   ├── trade_count_vs_sentiment.png
│   ├── fee_sum_vs_sentiment.png
│   ├── correlation_heatmap.png
│   ├── pnl_std_lowess.png
│   └── kmeans_clusters.png     # All charts saved as PNG
│
└── ds_report.pdf              # PDF report summarizing analysis
```

---

## **3. Data Sources**

### **Trade History Dataset**

* Intraday executed trades
* Size, fees, realized PnL, timestamps, direction
* Used to compute daily exposure, volatility, and activity

### **Crypto Fear & Greed Index**

* Daily sentiment values (0–100)
* Labels: Extreme Fear, Fear, Neutral, Greed, Extreme Greed
* Used to compare behaviour across sentiment regimes

---

## **4. How to Run the Notebook**

The main notebook was developed in **Google Colab**.

1. Open the notebook from the link below.
2. Upload the raw trade dataset and sentiment dataset if needed.
3. Run all cells in order.
4. The notebook generates:

   * Aggregated daily dataframe
   * All visualizations stored in `/outputs`
   * K-means clustering results

### **Colab Link:**

https://colab.research.google.com/drive/1MjGKgqvxjLRfo1FjAImZLcGfT12xnhLu?usp=sharing

---

## **5. Key Insights Summary**

* **Fear increases chaos** — traders take larger positions, trade more often, and experience higher PnL volatility.
* **Greed is calmer** — lower exposure, fewer trades, and more stable PnL outcomes.
* **Sentiment doesn’t directly change average PnL**, but it heavily affects stability and emotional behaviour.
* **K-means clustering independently reproduces fear/greed patterns**, proving behaviour shifts occur naturally in the data.

For full details, refer to **ds_report.pdf**.

---

## **6. Requirements**

The notebook uses the following Python libraries:

```
pandas
numpy
matplotlib
seaborn
sklearn
statsmodels
```

All are available by default in Google Colab.

---

## **7. Author Notes**

This analysis focuses on behavioural understanding rather than prediction.
It can be extended with sentiment-aware models, intraday behavioural profiling, or deeper analysis of risk-taking patterns.

---

