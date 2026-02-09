🚗 Automotive Repair & Warranty Data Integration & Analysis
📌 Project Overview

This project transforms raw automotive service and repair records into a clean, unified, and analysis-ready dataset to uncover operational trends, cost drivers, and recurring failure patterns.

Two independent Excel sheets were provided:

Work Order Data → complaints, failure causes, corrections, equipment details

Repair Data → parts usage, quantities, labor hours, revenue, and costs

The goal was to:

Clean and standardize messy real-world data

Integrate both datasets reliably

Perform exploratory analysis to identify trends and root causes

Generate actionable business insights for stakeholders

⚙️ Tech Stack

Python

Pandas

NumPy

Matplotlib

Seaborn

Google Colab / Jupyter Notebook

📂 Repository Structure
├── Task_2.ipynb        # Data cleaning + integration
├── Task_3.ipynb        # EDA + visualizations
├── merged.csv          # Final integrated dataset
├── README.md

🧹 Task 2 — Data Cleaning & Integration
Steps Performed
Data Cleaning

Removed duplicates

Handled missing values

Standardized column names

Converted Excel serial dates → datetime

Cleaned currency strings → numeric floats

Normalized key fields (trim/uppercase)

Translated multilingual text (German → English)

Primary Key Identification

Evaluated:

Order No

Serial Number

Segment Number

Primary Key

Selected: Primary Key
Because:

present in both sheets

unique per service event

most reliable join field

Integration Strategy

Join Type: Left Join

Work Orders LEFT JOIN Repair Data

Rationale

Keeps all service jobs

Prevents record loss

Adds repair details where available

Join Type	Issue
Inner	drops unmatched jobs
Right	loses job context
Outer	too many nulls
Left	safest and complete ✓
Output

A single merged dataset combining:

service info

failure descriptions

parts usage

labor hours

costs & revenue

📊 Task 3 — Exploratory Data Analysis (EDA)
Trend Analysis (Visualizations)
1. Monthly Cost Trend (Line Chart)

Identified seasonal cost spikes

Supports budgeting & resource planning

2. Failure Component vs Cost (Bar Chart)

Few components drive most repair costs (Pareto effect)

Highlights preventive maintenance targets

3. Correlation Heatmap

Strong correlation between labor hours and total cost

Labor is primary expense driver

Root Cause Identification
Failure Frequency

Repeated “Not Mentioned” failures indicate poor logging or common issues

Failure → Fix Mapping

Same failures repeatedly receive same fixes

Suggests systemic or design-related problems

Cost Impact per Failure

Some failures are rare but extremely expensive

Should be prioritized for risk mitigation

💡 Key Insights

Repair costs fluctuate seasonally

Small set of components drive majority of expenses

Labor hours strongly influence total cost

Recurring failure–fix patterns suggest systemic issues

Data standardization significantly improves analysis quality

✅ Business Impact

This project enables:

Data-driven maintenance planning

Cost reduction strategies

Faster root cause detection

Better operational visibility

Improved reliability

▶️ How to Run
Install dependencies
pip install pandas numpy matplotlib seaborn

Run notebooks
jupyter notebook Task_2.ipynb
jupyter notebook Task_3.ipynb


or open directly in Google Colab.

📈 Example Use Cases

Preventive maintenance optimization

Cost forecasting

Warranty analytics

Failure prediction models

Reliability engineering

👤 Author

Automotive service analytics project demonstrating data cleaning, integration, and EDA using Python.
