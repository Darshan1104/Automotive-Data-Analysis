# Automotive Repair & Warranty Data Analysis

## Overview
This project focuses on cleaning, integrating, and analyzing automotive service and repair data to understand cost drivers, failure patterns, and maintenance trends. Two separate Excel datasets (work orders and repair details) were transformed into a single, analysis-ready dataset and explored using Python.

---

## What Was Done

### Data Cleaning
- Fixed inconsistent column formats and data types  
- Handled missing values and duplicate records  
- Converted Excel dates and currency strings  
- Translated non-English text for consistency  

### Data Integration
- Identified a reliable **Primary Key** shared across datasets  
- Merged work order and repair data using a **left join** to retain all service records  
- Created a unified dataset with service, failure, labor, and cost information  

---

## Exploratory Data Analysis (EDA)

- Analyzed monthly repair cost trends  
- Identified components contributing most to total cost  
- Examined correlation between labor hours and repair cost  
- Investigated recurring failure–fix patterns to identify root causes  

---

## Key Insights
- Repair costs show seasonal variation  
- A small number of components drive most expenses  
- Labor hours strongly impact total repair cost  
- Repeated failure–fix combinations suggest systemic issues  

---

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter / Google Colab

---

## Repository Structure
