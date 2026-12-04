Indian E-Commerce Transaction Analysis (EDA)

 Project Overview
This project focuses on Exploratory Data Analysis (EDA) of an Indian e-commerce transaction dataset. The objective is to understand sales performance, customer behaviour, product trends, returns, delivery performance, payment preferences, and regional business patterns.

The analysis covers transaction data from January 2022 to December 2024.

Project Objectives
- Understand and clean the raw e-commerce transaction data.
- Analyse sales and revenue across product categories.
- Study order status and product return patterns.
- Examine delivery performance.
- Analyse customer payment preferences.
- Compare business performance across Indian states.
- Understand customer segments and historical customer value.
- Identify trends and patterns over time.
- Present meaningful business insights and recommendations.

## Dataset Information
- **Dataset:** Indian E-Commerce Transactions
- **Time Period:** January 2022 – December 2024
- **Actual Records:** 202,422
- **Columns:** 30
- **Format:** CSV

The dataset includes transaction details, customer information, product categories, prices, discounts, payment modes, order status, delivery details, ratings, returns, and location information.

*Note: The actual uploaded dataset contains 202,422 records, which differs from the 2 million records mentioned in the assignment description.*

## Project Structure

```text
ecommerce-eda-project/
│
├── data/
│   ├── ecommerce-transactions-raw.csv
│   └── ecommerce_transactions_cleaned.csv
│
├── notebook/
│   └── capstone_eda.ipynb
│
├── reports/
│   ├── Data_Cleaning_Report.pdf
│   ├── EDA_Report.pdf
│   └── Executive_Summary.pdf
│
├── visualizations/
│
├── data_cleaning.py
├── .gitignore
└── README.md
```

## Technologies Used
- **Python** – Programming language
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab** – Notebook development
- **Git and GitHub** – Version control and project hosting

## Project Workflow

### Phase 1: Data Understanding and Initial Inspection
- Load the dataset.
- Examine rows and columns.
- Check data types.
- Inspect missing values.
- Understand numerical and categorical variables.

### Phase 2: Data Cleaning and Preprocessing
- Remove extra whitespace.
- Standardize categorical values.
- Correct payment mode labels.
- Standardize state abbreviations.
- Convert date columns into datetime format.
- Save the cleaned dataset.

### Phase 3: Exploratory Data Analysis
Analyse the following business areas:

1. Return Analysis
2. Delivery Performance
3. Payment Mode Analysis
4. Regional Performance
5. Product Category Performance
6. Customer Segmentation and Lifetime Value
7. Time Series and Seasonality
8. Outlier and Anomaly Analysis

### Phase 4: Data Visualization
Create charts and graphs to communicate important findings and business patterns.

### Phase 5: Insights and Recommendations
Summarize the findings and provide recommendations to improve sales, customer experience, delivery performance, and business operations.

## Key Findings

- Total calculated revenue is approximately **₹106.45 crore**.
- Overall returned-order status rate is approximately **25.14%**.
- Groceries generated the highest category revenue.
- Maharashtra recorded the highest revenue among buyer states.
- Average recorded delivery time is approximately **9 days**.
- October 2022 recorded the highest monthly revenue in the analysis.

*These are preliminary findings from the available dataset. Calculated revenue uses final price multiplied by quantity and includes negative final-price values.*

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the project notebook in Jupyter Notebook or Google Colab.
4. Load the dataset from the `data/` folder.
5. Run the notebook cells in sequence.

## Project Deliverables
- Data cleaning Python script
- Cleaned dataset
- EDA notebook
- Data Cleaning Report
- EDA Report
- Executive Summary
- Data visualizations

## Conclusion
This project demonstrates the use of Python-based data cleaning, exploratory data analysis, and visualization techniques to extract meaningful insights from e-commerce transaction data. The findings can help identify business patterns and support data-driven decision-making.

---
**Project Type:** Data Analytics Capstone Project  
**Domain:** E-Commerce  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab
