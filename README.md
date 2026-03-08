# 📊 Trader Behavior vs Market Sentiment Analysis (Fear & Greed)

## 📌 Project Overview

This project analyzes how **market sentiment (Fear vs Greed)** affects **trader behavior, risk-taking, and trading performance**.
Using historical trading data and sentiment indicators, the objective is to identify patterns that can help traders make better decisions and manage risk effectively.

Market sentiment often drives financial markets. By studying the **Fear & Greed Index alongside trading activity**, we aim to discover whether traders behave differently under different market emotions.

---

# 🎯 Project Objectives

* Analyze the relationship between **market sentiment and trading performance**
* Identify how **trader behavior changes during Fear vs Greed periods**
* Segment traders based on **risk and trading frequency**
* Generate **actionable insights for trading strategy improvement**

---

# ❓ Business Questions

1. Does trader performance differ between **Fear vs Greed days**?
2. Do traders change behavior based on **market sentiment**?
3. Which trader segments perform better?
4. Does leverage usage increase during greed markets?
5. Are traders more cautious during fear markets?

---

# 📂 Datasets Used

Two datasets were used in this project:

## 1️⃣ Fear & Greed Dataset (`fear_greed.csv`)

Contains market sentiment values.

Columns include:

* Timestamp
* Fear & Greed Index
* Sentiment Label (Fear / Greed)

This dataset represents the **overall emotional state of the market**.

---

## 2️⃣ Historical Trading Dataset (`historical_data.csv`)

Contains trade-level information such as:

* Trader ID
* Timestamp
* Profit & Loss (PnL)
* Trade Size
* Position Type (Long / Short)
* Leverage
* Transaction details

This dataset helps analyze **actual trader behavior and performance**.

---

# 🧹 Data Cleaning

The following preprocessing steps were performed:

* Converted timestamps to **datetime format**
* Removed **duplicate records**
* Handled **missing values**
* Created **daily aggregated metrics**
* Standardized column formats

---

# ⚙️ Data Alignment

To perform analysis, both datasets were aligned using **daily timestamps**.

Example step used in Python:

```
historical_data['date'] = historical_data['Timestamps IST'].dt.floor('D')
```

This allowed merging trading activity with **daily sentiment values**.

---

# 🧠 Feature Engineering

New analytical metrics were created:

| Metric             | Description                          |
| ------------------ | ------------------------------------ |
| Daily PnL          | Total profit/loss per trader per day |
| Win Rate           | Percentage of profitable trades      |
| Average Trade Size | Average position size                |
| Leverage Usage     | Risk level used by traders           |
| Long/Short Ratio   | Market direction bias                |
| Trade Frequency    | Number of trades per day             |

These features helped measure **risk, profitability, and trading style**.

---

# 📊 Analysis Performed

The following analysis was conducted:

### 1️⃣ Sentiment vs Trader Performance

Comparison of:

* PnL
* Win Rate
* Trade success rate

between **Fear and Greed market conditions**.

---

### 2️⃣ Trader Behavior Analysis

Measured changes in:

* Trade frequency
* Position sizes
* Leverage usage
* Long vs Short bias

under different sentiment conditions.

---

### 3️⃣ Trader Segmentation

Traders were grouped into segments such as:

* **High leverage vs Low leverage traders**
* **Frequent vs Infrequent traders**
* **High risk vs Low risk traders**

This helps understand which types of traders perform better.

---

# 📈 Key Visualizations

To present insights clearly, the following charts were created:

1️⃣ **PnL Comparison: Fear vs Greed**

Shows profitability differences under different market sentiment.

2️⃣ **Leverage Distribution by Sentiment**

Analyzes whether traders increase risk during greed periods.

3️⃣ **Trade Frequency vs Market Sentiment**

Shows how active traders become in different market conditions.

---

# 💡 Key Insights

Important patterns discovered from the analysis:

✔ Traders tend to **use higher leverage during Greed markets**

✔ Fear markets show **slightly higher win rates**, indicating cautious trading

✔ Frequent traders show **more stable performance**

✔ Greed periods increase **risk-taking behavior**

✔ Fear periods lead to **smaller but more calculated trades**

---

# 🚀 Strategy Recommendations

Based on analysis:

### Strategy 1 — Risk Control During Greed

Avoid excessive leverage when the market shows strong greed sentiment.

### Strategy 2 — Opportunity During Fear

Fear periods may provide **better risk-adjusted trading opportunities**.

### Strategy 3 — Balanced Trading Strategy

Traders should maintain **consistent position sizing regardless of sentiment**.

---

# 🛠 Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Jupyter Notebook**

These tools were used for **data processing, analysis, and visualization.

# 📂 Project Structure

```
project/
│
├── data/
│   ├── fear_greed.csv
│   └── historical_data.csv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── charts/
│
└── README.md
```



# 👨‍💻 Author

**Ankit Kumar**
Aspiring Data Science 
Passionate about data-driven decision making
