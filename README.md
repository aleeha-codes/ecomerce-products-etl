# 🛍️ E-Commerce Products ETL Pipeline & Dashboard

A Python-based ETL (Extract, Transform, Load) project that extracts e-commerce product data from an API, cleans and transforms it using Pandas, validates records, and stores processed data in CSV files and a SQLite database. The project also provides an interactive dashboard for data analysis and visualization.

## 🌐 Live Dashboard

**Visit Project:** [E-Commerce Products Dashboard](https://ecomerce-products-etl.vercel.app/)

## 📌 Project Overview

This project demonstrates a complete ETL workflow using e-commerce product data from the DummyJSON API.

It extracts raw product data, transforms and cleans it, validates records, and loads the processed data into structured storage formats. It also performs Exploratory Data Analysis (EDA) to generate meaningful insights through visualizations.

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Flask
- Matplotlib
- Requests
- SQLite
- HTML, CSS, JavaScript

## 🔄 ETL Workflow

### 1. Extract
- Fetches product data from the DummyJSON API.
- Retrieves product information in JSON format.

### 2. Transform
- Converts raw JSON data into a Pandas DataFrame.
- Cleans and processes product information.
- Handles missing values.
- Converts data into appropriate formats.
- Calculates discounted prices.
- Identifies low-stock products.

### 3. Validate
- Removes duplicate product IDs.
- Checks missing and invalid values.
- Validates prices, ratings, stock, and product titles.
- Separates valid and rejected records.

### 4. Load
Stores processed data in:
- Clean Products CSV
- Rejected Products CSV
- SQLite Database

### 5. Exploratory Data Analysis (EDA)

- Product and category statistics.
- Average, minimum, maximum, and median prices.
- Category-wise product analysis.
- Price distribution.
- Rating analysis.
- Low-stock product analysis.
- Outlier detection using the IQR method.
- Correlation analysis.

## 📊 Dashboard Features

- Interactive product dashboard.
- Key Performance Indicators (KPIs).
- Product category analysis.
- Price and rating visualizations.
- Stock availability insights.
- Statistical summaries.
- Valid and rejected product records.

## 📁 Project Structure

```text
ecomerce-products-etl/
│
├── app.py
├── ecommerce_pipeline.py
├── requirements.txt
├── vercel.json
├── .gitignore
│
├── output/
│
└── static/
```

## 📦 Project Outputs

| Output | Description |
|---|---|
| Clean Products CSV | Clean and validated product data |
| Rejected Products CSV | Records that failed validation |
| SQLite Database | Structured product data storage |
| Dashboard | Interactive data insights and visualizations |

## 🎯 Project Objectives

- Understand the complete ETL process.
- Work with external APIs.
- Perform data cleaning and transformation.
- Apply data validation techniques.
- Store data using CSV and SQLite.
- Perform Exploratory Data Analysis.
- Build interactive data visualizations.
- Extract meaningful insights from product data.


GitHub: [aleeha-codes](https://github.com/aleeha-codes)

**Repository:** [E-Commerce Products ETL](https://github.com/aleeha-codes/ecomerce-products-etl)

---

