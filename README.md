# Sales Data Analytics Pipeline: From Raw Data to Business Intelligence

## Project Overview
This repository demonstrates a complete end-to-end data workflow, focusing on transforming disorganized sales datasets into structured, actionable insights. The project highlights the integration of **Python** for automated data engineering and **Power BI** for advanced business intelligence and interactive visualization.

## Technical Architecture
The pipeline is structured into three distinct phases to ensure data integrity and high-quality analytical outputs:

### 1. Data Ingestion & Engineering (Python)
* **Automated Cleaning:** Utilizing `Pandas` to resolve missing values, eliminate duplicates, and handle data type inconsistencies.
* **Data Normalization:** Standardizing categorical variables and geographical naming conventions to maintain a "Single Source of Truth."
* **Feature Engineering:** Developing calculated fields such as **Net Revenue** (Gross Sales - Discounts) to provide precise financial metrics for business evaluation.

### 2. Data Modeling & Business Intelligence (Power BI)
* **Relational Modeling:** Establishing an optimized data schema within Power BI to support complex analysis.
* **DAX Development:** Implementing specialized DAX measures for core Key Performance Indicators (KPIs), including Total Sales and Net Revenue.
* **Interactive Interface:** Designing a dynamic dashboard with multi-dimensional filtering capabilities by Geography, Time, and Product Category.

## Tech Stack
* **Language:** Python 3.x (Pandas, NumPy)
* **Environment:** Jupyter Notebook / Anaconda
* **BI Tool:** Microsoft Power BI Desktop

## Repository Content
* `Raw Data.xlsx`: Original dataset containing unprocessed sales records.
* `Code for clean.ipynb`: Python notebook documenting the transformation and engineering logic.
* `Cleaned_Data_Final.xlsx`: Processed output optimized for analytical consumption.
* `Sales_Analysis_Project.pbix`: Final Power BI source file including the data model and dashboard.

## Key Performance Indicators (KPIs)
* **Revenue Analysis:** Comparative analysis of Gross Sales versus Net Revenue.
* **Regional Performance:** Distribution of sales and profitability categorized by city and region.
* **Fulfillment Metrics:** Monitoring operational health through order status tracking (Completed, Pending, Canceled).

## Project Walkthrough
A comprehensive technical demonstration of the workflow and dashboard functionality is available on LinkedIn:
> [**Watch the Technical Walkthrough**](https://www.linkedin.com/posts/aya-eltahan-data_dataengineering-powerbi-python-ugcPost-7460597442133041152-aKXS)

---
**Developed by:** [Aya Eltahan](https://github.com/AyaEltahan)  
*Data Engineering Student | Business Intelligence Specialist*
