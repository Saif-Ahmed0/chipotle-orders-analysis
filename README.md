# 🌯 Chipotle Orders Analysis

## 📓 View Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Saif-Ahmed0/chipotle-orders-analysis/blob/main/chipotle-orders-analysis.ipynb)
[![nbviewer](https://raw.githubusercontent.com/jupyter/design/master/logos/Badges/nbviewer_badge.svg)](https://nbviewer.org/github/Saif-Ahmed0/chipotle-orders-analysis/blob/main/chipotle-orders-analysis.ipynb)

---

## 🔍 Project Overview

Exploratory Data Analysis (EDA) on real order data from **Chipotle** restaurant chain, uncovering insights about customer behavior, revenue distribution, and best-selling items.

---

## 📁 Dataset

> ⚠️ The dataset is not included in this repo.
> It is loaded automatically from an external source inside the notebook:

```python
file = 'https://raw.githubusercontent.com/justmarkham/pandas-videos/master/data/chipotle.tsv'
df = pd.read_csv(file, sep='\t')
```

### Dataset Features:

| Column | Description |
|--------|-------------|
| `order_id` | Unique order identifier |
| `quantity` | Number of items ordered |
| `item_name` | Name of the ordered item |
| `choice_description` | Customization details for the item |
| `item_price` | Price of the item |

---

## 🔬 Project Steps

### 1. Data Loading & Cleaning
- Loaded data directly from external URL
- Removed `$` sign from `item_price` and converted it to float
- Removed square brackets from `choice_description`
- Replaced null values in `choice_description` with `'No Choice'`

### 2. Exploratory Data Analysis (EDA)
- Calculated the number of unique orders: **1,834 orders**
- Calculated average order total, average quantity per order, and average item price
- Identified all unique menu items
- Found that the restaurant's revenue is driven mainly by **Chicken and Chips** items
- Compared average prices: Chicken items vs Chips items vs combined

### 3. Key Findings
- **Chicken items** generate significantly more revenue than Chips items
- Orders **under $50** account for **93% of total revenue**
- Orders **over $50** are rare in frequency but contribute a notable share of revenue
- Strong positive correlation between total order price and quantity

### 4. Visualizations
- Regression plot showing correlation between total bill and quantity
- Boxplot showing the distribution of order totals
- Histogram showing the frequency of order totals
- Bar chart showing the top 10 most frequent orders

---

## 🛠️ Tools & Libraries

| Library | Usage |
|---------|-------|
| `Pandas` | Data loading and manipulation |
| `NumPy` | Numerical operations |
| `Seaborn` | Statistical visualizations |
| `Matplotlib` | Plotting charts |

---

## 🚀 How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/Saif-Ahmed0/chipotle-orders-analysis.git
   ```

2. Install requirements:
   ```bash
   pip install pandas numpy seaborn matplotlib
   ```

3. Open the notebook:
   ```bash
   jupyter notebook chipotle-orders-analysis.ipynb
   ```

> ✅ No need to download the dataset — it loads automatically from the internet.
