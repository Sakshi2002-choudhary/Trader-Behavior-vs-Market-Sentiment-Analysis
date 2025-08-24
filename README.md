
# 🧠 Trader Behavior vs Market Sentiment Analysis

## 📌 Objective
Analyze how trading behavior (profitability, risk, volume, leverage) aligns or diverges from overall market sentiment (Fear vs Greed). Identify hidden trends or signals that could influence smarter trading strategies.

---

## 📂 Datasets Used
1. **Bitcoin Market Sentiment Dataset**
   - Columns: `date`, `classification` (Fear / Greed)

2. **Historical Trader Data from Hyperliquid**
   - Columns: `account`, `symbol`, `execution price`, `size`, `side`, `start position`, `event`, `closedPnL`, `leverage`, etc.

---

## 🧼 Data Preprocessing
- Converted UNIX timestamps to datetime
- Merged sentiment and trader data on `date`
- Dropped duplicates and handled missing values
- Created new features:
  - `is_profitable` → binary indicator of profit/loss
  - `is_buy` → binary indicator of buy/sell
  - Cleaned and converted `size`, `leverage`, `closedPnL` to numeric

---

## 📊 Exploratory Data Analysis (EDA)
- **Univariate Analysis**
  - Histogram & Boxplot for `leverage`, `size`, and `closedPnL`
- **Bivariate Analysis**
  - Boxplots of `leverage`, `PnL`, and `volume` by `classification`
  - Countplot of `side` (Buy/Sell) by sentiment
- **Multivariate Analysis**
  - Correlation Matrix (heatmap)

---

## 📈 Visual Insights
- Do traders take on more **leverage** during fear?
- Is **volume** higher in greed periods?
- Are traders more **profitable** in fear or greed?
- Is there a **buy/sell bias** based on sentiment?

---

## 💾 Output
- Final cleaned dataset saved as: `merged_trading_sentiment.csv`

---

## 🛠️ Tech Stack
- Python
- Pandas
- Seaborn / Matplotlib
- Jupyter Notebook

---

## 📁 File Structure
```
📦 ds_sakshi
├── 📄 notebook_1.ipynb
├── 📁 needed
     ├── 📁csv_files
          ├──📄merged_cleaned.csv
          ├──📄sentiment_trader_behavior_summary.csv
     ├── 📁ds_report
          ├──📄ds_report.pdf
     ├── 📁outputs
          ├── .png files-Image result
     ├── 📄README.md



```
## Google Colab Links
- [notebook_1.ipynb](https://colab.research.google.com/drive/1e0ODGCSgcLwLO5AqK58dfLJnAu0g2B0d?usp=sharing )
---

## 🙋‍♀️ Author
Sakshi Choudhary  
*Data Science Project — Trader Sentiment Analysis (2025)*
