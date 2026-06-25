# 📊 Exploratory Data Analysis (EDA)



# 📌 Project Overview

Exploratory Data Analysis (EDA) is the process of examining, summarizing, and visualizing data to discover patterns, trends, relationships, and anomalies.

In this project, EDA was performed on a cleaned e-commerce sales dataset to understand customer behavior, product performance, revenue distribution, and business trends.

---

# 🎯 Project Objectives

* Perform descriptive statistical analysis
* Understand dataset structure and distributions
* Identify trends and patterns
* Detect outliers
* Analyze customer purchasing behavior
* Generate actionable business insights

---

# 📂 Dataset Information

| Attribute    | Value                      |
| ------------ | -------------------------- |
| Records      | 1200                       |
| Features     | 14                         |
| Dataset Type | E-commerce Sales Data      |
| Source       | DecodeLabs Project Dataset |

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

---

# 🔍 Exploratory Data Analysis Performed

## 1. Dataset Inspection

* Checked dataset shape
* Reviewed column names
* Verified data types
* Examined missing values

### Code

```python
df.shape
df.info()
df.describe()
```

---

## 2. Descriptive Statistics

The following statistical measures were calculated:

* Mean
* Median
* Count
* Minimum
* Maximum
* Standard Deviation

### Example

```python
df[['Quantity','UnitPrice','TotalPrice']].describe()
```

---

## 3. Product Analysis

Analyzed product performance by:

* Total Quantity Sold
* Revenue Generated
* Most Popular Products

### Insights

* Identified top-selling products
* Determined products contributing most to revenue

---

## 4. Category Analysis

Grouped data by category to evaluate:

* Revenue contribution
* Product demand
* Category performance

### Code

```python
df.groupby('Category')['TotalPrice'].sum()
```

---

## 5. Customer Analysis

Customer behavior was analyzed using:

* Total customer spending
* Purchase frequency
* High-value customers

### Code

```python
df.groupby('CustomerID')['TotalPrice'].sum()
```

---

## 6. Monthly Sales Trend

Sales trends were analyzed across different months.

### Objectives

* Identify peak sales periods
* Understand seasonal demand patterns

### Code

```python
df['Month'] = df['Date'].dt.month_name()

monthly_sales = df.groupby('Month')['TotalPrice'].sum()
```

---

## 7. Outlier Detection

Outliers were identified using the Interquartile Range (IQR) method.

### Formula

```text
IQR = Q3 - Q1

Lower Bound = Q1 - 1.5 × IQR

Upper Bound = Q3 + 1.5 × IQR
```

### Purpose

* Detect unusual transactions
* Identify exceptionally large orders
* Improve data understanding

---

## 8. Correlation Analysis

Correlation between numerical variables was examined.

### Variables

* Quantity
* UnitPrice
* TotalPrice

### Code

```python
df[['Quantity','UnitPrice','TotalPrice']].corr()
```

---

# 📈 Visualizations Created

### 1. Top Selling Products

Bar chart showing products with highest sales volume.

### 2. Revenue Distribution

Histogram showing TotalPrice distribution.

### 3. Outlier Detection

Boxplot used to identify abnormal order values.

### 4. Monthly Sales Trend

Line chart showing revenue changes over time.

---

# 📊 Key Findings

### Product Insights

* A small number of products contribute significantly to overall sales.
* Certain products consistently outperform others.

### Customer Insights

* Some customers generate substantially higher revenue.
* Customer spending varies considerably across the dataset.

### Revenue Insights

* Revenue is unevenly distributed across categories.
* High-value transactions contribute significantly to total revenue.

### Trend Analysis

* Sales fluctuate across different time periods.
* Certain months show stronger performance than others.

### Outlier Analysis

* Several high-value transactions were detected.
* Outliers may represent premium purchases or bulk orders.

---



# 📚 Skills Demonstrated

* Data Exploration
* Descriptive Statistics
* Trend Analysis
* Outlier Detection
* Correlation Analysis
* Data Visualization
* Business Insight Generation

---

# ✅ Conclusion

The Exploratory Data Analysis successfully transformed raw transactional data into meaningful business insights. Through statistical analysis, trend identification, customer behavior analysis, and outlier detection, valuable patterns were discovered that can support data-driven decision-making.

This project strengthened practical skills in data exploration and analytical thinking, forming a strong foundation for advanced analytics, dashboard development, and machine learning projects.

---

# 👩‍💻 Author

**Anshika Khandelwal**
