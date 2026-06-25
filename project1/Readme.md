# 🧹 Data Cleaning & Preparation


## 📌 Project Overview

This project focuses on **Data Cleaning and Preparation**, which is the first and one of the most important stages in the Data Analytics pipeline.

The objective is to transform raw and inconsistent data into a clean, reliable, and analysis-ready dataset by handling missing values, removing duplicates, and correcting data formats.

---

## 🎯 Objectives

* Identify missing or null values
* Handle missing values appropriately
* Detect and remove duplicate records
* Correct data formats
* Standardize text values
* Validate data quality
* Export the cleaned dataset

---

## 📂 Dataset Information

| Attribute     | Value                      |
| ------------- | -------------------------- |
| Total Records | 1200                       |
| Total Columns | 14                         |
| Dataset Type  | E-commerce / Order Dataset |
| File Format   | Excel (.xlsx)              |

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook
* Microsoft Excel

---

## 🔍 Data Cleaning Steps

### 1. Missing Value Treatment

The dataset contained missing values in:

| Column     | Missing Values |
| ---------- | -------------- |
| CouponCode | 309            |

**Action Taken:**

* Missing CouponCode values were replaced with **"No Coupon"**.

---

### 2. Duplicate Check

The dataset was checked for:

* Duplicate Rows
* Duplicate Order IDs

**Result:**

* Duplicate Rows = 0
* Duplicate Order IDs = 0

---

### 3. Data Formatting

The following corrections were performed:

* Converted Date column to datetime format
* Removed unnecessary spaces from text columns
* Preserved appropriate numeric formats
* Standardized categorical values

---

## 📊 Final Dataset Status

| Metric                     | Result |
| -------------------------- | -----: |
| Missing Values             |      0 |
| Duplicate Rows             |      0 |
| Duplicate IDs              |      0 |
| Invalid Date Formats       |      0 |
| Dataset Ready for Analysis |      ✅ |

---


## 💻 Sample Python Code

```python
import pandas as pd

df = pd.read_excel("Copy of Dataset for Data Analytics.xlsx")

df['CouponCode'] = df['CouponCode'].fillna("No Coupon")

df.drop_duplicates(inplace=True)

df['Date'] = pd.to_datetime(df['Date'])

df.to_excel("Cleaned_Data_Analytics.xlsx", index=False)
```

---

## 📈 Key Learnings

* Importance of data quality in analytics
* Techniques for handling missing values
* Duplicate detection and removal
* Data type conversion
* Data validation and consistency checks

---

## ✅ Conclusion

The raw dataset was successfully cleaned and transformed into an analysis-ready dataset. Missing values were handled, duplicates were verified, and data formats were standardized. This project demonstrates the essential data preparation skills required in real-world Data Analytics workflows.

---

## 👩‍💻 Author

**Anshika Khandelwal**

