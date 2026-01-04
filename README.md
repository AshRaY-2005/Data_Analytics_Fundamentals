#  Walmart Sales Data Analysis  
**Data Analytics Fundamentals Project**

---

##  Project Overview
This project focuses on **Exploratory Data Analysis (EDA)** using the **Walmart Sales Dataset** to understand sales patterns, seasonal trends, and the impact of economic factors such as **CPI, fuel price, unemployment, and temperature**.

The main objective of this project is to **learn and practice fundamental data analytics concepts**, including data cleaning, feature engineering, aggregation, and visualization using Python.

---

##  Tools Used
- **Pandas** – data manipulation and analysis  
- **NumPy** – numerical operations  
- **Matplotlib** – data visualization  
- **Seaborn** – advanced and aesthetic visualizations  

---

## 📂 Dataset Description
The dataset contains weekly sales data for multiple Walmart stores along with economic and environmental indicators.

### Key Columns:
- `Store` – Store number  
- `Date` – Week date  
- `Weekly_Sales` – Sales for the given week  
- `Holiday_Flag` – Whether the week includes a holiday  
- `Temperature` – Average temperature  
- `Fuel_Price` – Fuel price  
- `CPI` – Consumer Price Index  
- `Unemployment` – Unemployment rate  

---

##  Analysis Performed

- Data Understanding & Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Correlation Analysis

---


## 📁 Folder Structure
```
Walmart-Sales-Data-Analysis/
│
├── Walmart_Sales.csv  
│   
├── walmart_sales_analysis.ipynb
│   
├── PLOTS/
│   ├── top_10_stores_total_sales.png
│   ├── holiday_vs_non_holiday_sales.png
│   ├── year_wise_sales_trend.png
│   ├── average_monthly_sales.png
│   ├── fuel_price_vs_weekly_sales.png
│   ├── cpi_vs_sales_heatmap.png
│   ├── correlation_heatmap_sales_economic_factors.png
│   └── unemployment_vs_weekly_sales_hexbin.png
|   └── temperature_range_sales_contribution.png
|
├── README.md
│
├── INSIGHTS.md
│
└── .gitignore

```
---

## How to Run the Project
-Clone the repository

Install required libraries:

-pip install pandas numpy matplotlib seaborn

-Run the notebook walmart_sales_analysis.ipynb

-or open the .ipynb file in Jupyter Notebook.

## Learning Objectives
- Learn data cleaning and preprocessing using Pandas
- Create meaningful visualizations using Matplotlib and Seaborn
- Interpret data-driven insights

## ⚠️Important Notes⚠️ ##
- This is a data analytics learning project based on static data.
- No backend, API, or database is used.
- Analysis is performed using Python libraries only.
