# Retail-data-preparation-analysis-Project

## End-to-End Data Preparation & Exploratory Analysis

## Project Overview

This project demonstrates an end-to-end data preparation and exploratory analysis workflow using the Online Retail dataset.

The objective was to transform raw transactional data into clean, validated and analysis-ready information, followed by business analysis and reporting.

The project follows a practical business workflow, from understanding the original dataset to delivering organised datasets, reports and visualisations.

## Business Objectives

- Understand the structure and quality of raw business data.
- Identify missing values, duplicates and unusual transactions.
- Clean and standardise the dataset.
- Validate the cleaning process and document decisions.
- Analyse sales, products, customers and geographic performance.
- Communicate meaningful business findings and recommendations.
- Deliver organised datasets and business reports.

## Dataset

**Source:** UCI Machine Learning Repository — Online Retail

**Dataset:** Online Retail.xlsx

The dataset contains transactional records from a UK-based online retailer between December 2010 and December 2011.

Original dataset size: 541,909 rows and 8 columns.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Excel
- Git and GitHub

## Project Workflow

1. **Introduction:** Define the business problem and project objectives.
2. **Dataset Understanding:** Explore the dataset, source and data dictionary.
3. **Data Loading:** Import libraries and load the original dataset.
4. **Initial Inspection:** Examine dimensions, data types and column information.
5. **Data Quality Assessment:** Identify missing values, duplicates and unusual records.
6. **Data Cleaning:** Handle data-quality issues and standardise information.
7. **Data Validation:** Verify cleaning decisions and check the resulting dataset.
8. **Feature Engineering:** Create revenue, date and transaction-related features.
9. **Exploratory Data Analysis:** Analyse sales, products, customers and geographic patterns.
10. **Business Findings:** Summarise key findings and practical recommendations.
11. **Export Deliverables:** Save cleaned datasets, reports and visualisations.

## Key Analysis Areas

- Overall sales performance and order analysis
- Monthly, daily and weekday sales trends
- Product performance by quantity, revenue and order frequency
- Geographic sales performance by country
- Customer behaviour and RFM analysis
- Returns, cancellations and transaction analysis

## Deliverables

The project produces:

- Cleaned master dataset
- Analysis-ready sales dataset
- Returns and cancellations dataset
- Excel business analysis report
- Exported charts and visualisations
- Documented data-cleaning and validation process

## Key Findings

- Eligible sales revenue totalled approximately £10.64 million across 19,960 orders.
- November 2011 was the strongest month by revenue.
- The United Kingdom was the dominant sales market.
- Product performance varied depending on quantity sold, revenue and order frequency.
- Customer spending and purchase frequency varied considerably.
- Returns, cancellations and unusual transactions highlighted the importance of transaction-level validation.

## Limitations

- The dataset covers approximately one year of activity.
- Some transactions have missing customer identifiers.
- Customer-level analysis is limited to transactions with identifiable CustomerIDs.
- Revenue figures represent eligible positive sales, not net revenue after returns and cancellations.

## Repository Structure

```text
Retail-data-preparation-analysis-project/
│
├── Data/
│   ├── Raw_Dataset/
│   └── Processed_Dataset/
│
├── Reports/
│   ├── Business_Analysis_Report.xlsx
│   └── Figures/
│
├── Notebook/
│
└── README.md
```

## Project Outcome

This project demonstrates practical skills in data preparation, data cleaning, data validation, exploratory analysis and business reporting.

It highlights how raw business data can be transformed into reliable datasets and meaningful insights that support better business understanding and decision-making.
