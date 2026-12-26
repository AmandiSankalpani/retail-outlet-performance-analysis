# Retail Outlet Performance Analysis & Revenue Modeling

## Project Overview
This project focuses on analysing retail outlet performance using data preprocessing, exploratory data analysis (EDA), and regression modelling. Python was used to clean and explore the dataset, while R was used to examine the relationship between Marketing Spend and Monthly Revenue through simple linear regression.

## Project Objectives
- Identify and handle data quality issues.
- Clean and prepare the dataset for analysis.
- Explore numerical variables and their relationships.
- Investigate the relationship between Marketing Spend and Monthly Revenue.
- Apply simple linear regression to explore the relationship.

## Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **R:** Regression Analysis
- **Jupyter Notebook:** Data preprocessing and EDA

## Project Workflow

### 1. Data Preprocessing (Python)
- Imported and inspected the original dataset.
- Identified and removed 45 duplicate records.
- Standardized column names and categorical values.
- Handled missing values using appropriate methods.
- Reconstructed missing cost values using the operating cost relationship.
- Performed final data quality checks.

**Final dataset:** 1,200 rows and 10 columns, with no missing values or duplicate records.

### 2. Exploratory Data Analysis (Python)
- Generated descriptive statistics.
- Examined numerical variable distributions using histograms.
- Analysed relationships using correlation analysis.
- Created a correlation heatmap.
- Explored the relationship between Marketing Spend and Monthly Revenue using a scatter plot.

**Key Findings**
- Marketing Spend and Monthly Revenue showed a strong positive correlation of **0.9084**.
- Operating Cost showed strong relationships with its individual cost components.
- Profit Margin included some negative values.
- Correlation indicates association, not necessarily causation.

## Visualizations

### 1. Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)

### 2. Marketing Spend vs Monthly Revenue
![Marketing Spend vs Monthly Revenue](marketing_revenue_scatter.png)

### 3. Monthly Revenue Distribution
![Monthly Revenue Distribution](monthly_revenue_distribution.png)

### 3. Regression Analysis (R)
Simple linear regression was used to explore the relationship between Marketing Spend and Monthly Revenue.

- **Independent Variable:** Marketing Spend
- **Dependent Variable:** Monthly Revenue
- **Method:** Simple Linear Regression

Model results and interpretation can be added after reviewing the regression output.

## Project Files

| File | Description |
|---|---|
| `retail_outlets_clean.csv` | Cleaned dataset |
| `EDA_Preprocessing.html` | Python preprocessing and EDA notebook export |
| `regression_analysis.R` | R script for regression analysis |
| Visualization images | Charts generated during EDA |

## Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, data visualization, and regression modelling using Python and R. It helped develop an understanding of how data analysis techniques can be used to explore retail business performance.
