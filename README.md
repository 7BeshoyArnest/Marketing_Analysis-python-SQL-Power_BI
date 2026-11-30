# Marketing Analysis with SQL, Python and Power BI

An end-to-end marketing analytics project: data cleaning in SQL Server, review sentiment scoring in Python, and a four-page Power BI dashboard on conversion, social media engagement and customer reviews.

## Overview

The data lives in a SQL Server database with five tables: customers (with geography), products, customer journey, customer reviews and engagement data. SQL queries clean and standardize each table, a Python script scores the customer reviews with NLTK VADER, and the results feed a Power BI report.

## What was done

- SQL: cleaned and prepared each table.
  
  - `products.sql`: adds a price category (Low under 50, Medium 50-200, High above 200).
    
  - `Customers.sql`: joins customers to geography (country, city).
    
  - `fact_customer_journey.sql`: finds duplicate rows with a `ROW_NUMBER()` CTE and fills missing durations with the average for that date.
    
  - `fact_customer_reviews.sql`: removes double spaces from review text.
    
  - `fact_engagement_data.sql`: splits the combined views-clicks column into Views and Clicks, standardizes the content type and date format, and drops newsletter rows.
    
- Python: `Sentiment_Analysis/sentiment_analysis.py` pulls the reviews from SQL Server, scores each review with NLTK VADER (compound score), then combines the score with the star rating into a sentiment category (Positive, Mixed Positive, Neutral, Mixed Negative, Negative) and a score bucket.
  
- Power BI: dashboards built on the cleaned tables, with DAX measures and Power Query transformations.

## Dashboard pages (`Dashboards.pdf`, `BI_Dashboard.pbix`)

1. Overview: conversion rate, views, clicks, likes and average rating, by month and by product.
   
2. Conversion Details: customer journey funnel (view, click, drop-off, purchase) and conversion rate by product and month.
   
3. Social Media Details: views, clicks and likes by month and content type (blog, social media, video), per product.
   
4. Customer Review Details: reviews by rating, by sentiment category and over time, with review text.

Headline numbers shown on the Overview page: 9.6% conversion rate, 9,079,276 views, 1,785,010 clicks, 414,122 likes, 3.69 average rating. A year and month slicer filters all pages (2023-2025).

## Tools

- SQL Server (T-SQL: CTEs, window functions, joins, string functions)
  
- Python (Pandas, NLTK VADER, pyodbc)
  
- Power BI (DAX, Power Query)

## Project files

- `BI_Dashboard.pbix`: Power BI report
  
- `Dashboards.pdf`: PDF export of the four dashboard pages
  
- `MarketingAnalytics_Project.bak`: SQL Server database backup (restore it in SQL Server to get the data)
  
- `PortofolioProject_MarketingAnalysis_sqlQueries/`: the SQL cleaning queries
  
- `Sentiment_Analysis/sentiment_analysis.py`: sentiment scoring script
  
- `Sentiment_Analysis/fact_customers_review.csv`: review data with sentiment results

## How to run

1. Restore `MarketingAnalytics_Project.bak` in SQL Server.
   
2. Run the queries in `PortofolioProject_MarketingAnalysis_sqlQueries/`. They return the cleaned tables that Power BI loads.ط
   
3. Install the Python packages: `pip install pandas nltk pyodbc sqlalchemy`.
   
4. In `sentiment_analysis.py`, change the `SERVER` and `DATABASE` values in the connection string and the output path of `to_csv` (both are set to the author's machine), then run it.
8. Open `BI_Dashboard.pbix` in Power BI Desktop.
