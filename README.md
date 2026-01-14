# Aura
python/sql bi Excel - short project
Project Overview
This project implements a comprehensive ETL and financial analysis pipeline for Aura Investments Ltd. (a leading real estate company). 
It automates the extraction of financial data from raw HTML reports, 
performs rigorous data cleaning, calculates key performance indicators (KPIs), 
stores the data in a relational database, and generates interactive visual insights.
Key Features
•	Automated Extraction: Efficiently scans and identifies Balance Sheets and P&L statements within complex HTML structures.
•	Data Wrangling: Cleans currency strings, handles non-numeric data, and standardizes formats for analysis.
•	Financial Intelligence: Automates the calculation of:
o	Equity Ratio: $Equity / Total Assets$
o	Net Profit Margin: $Net Profit / Revenue$
o	Current Ratio: $Current Assets / Current Liabilities$
•	Advanced SQL Operations: Utilizes SQLite to store time-series data and employs SQL Window Functions (LAG) to analyze quarterly growth rates.
•	Visualization: Features interactive Plotly charts for trend analysis and Matplotlib for accounting equation validation.
•	Automated Reporting: Exports processed data and growth analysis into a professional multi-sheet Excel file.
Tech Stack
•	Data Processing: Python, Pandas, NumPy
•	Storage: SQLite (SQL)
•	Visualization: Plotly Express, Matplotlib
•	Environment: Google Colab / Jupyter Notebooks
How to Use
1.	Mount Drive: Ensure your financial HTML files are uploaded to Google Drive.
2.	Run Pipeline: Execute the notebook cells sequentially.
3.	Database: The script will automatically create aura_financials.db.
4.	Export: Download the generated Aura_Financial_Project.xlsx for final reporting.
________________________________________
Project Insights Preview
Note: The project includes an "Accounting Equation Audit" ensuring that:
Assets = Liabilities + Equity
This guarantees data integrity before performing further financial modeling.
