## COVID-19 Data Analysis

This project performs comprehensive exploratory data analysis (EDA) on COVID-19 datasets to uncover patterns in case distribution, mortality rates, and temporal trends across regions. The Jupyter notebook processes uploaded CSV files, revealing insights through data cleaning, statistical summaries, and visualizations that highlight pandemic progression.

## Project Overview

Built for Google Colab, the notebook handles real-world COVID-19 data with pandas for manipulation and matplotlib for plotting key metrics like confirmed cases and deaths. It supports interactive file uploads, making it ideal for quick analysis sessions.

## Core Analysis Workflow

The project follows a structured EDA pipeline tailored for epidemiological data.

- File ingestion prompts users to upload CSVs with columns for dates, locations, cases, and deaths, then loads them into DataFrames for inspection.  
- Data exploration includes shape checks, column summaries, missing value detection, and basic statistics to understand dataset structure and quality.  
- Preprocessing steps convert date formats, handle nulls, and aggregate by time periods or regions for trend analysis.  

## Key Visualizations

Multiple matplotlib plots provide visual insights into COVID-19 dynamics.

- Line charts track cumulative cases and deaths over time, identifying inflection points and growth rates.  
- Bar graphs compare regional impacts, such as top-affected countries or states by total cases.  
- Additional plots examine daily new cases, recovery trends, and correlations between variables.  

## Dataset Insights

Analysis reveals common patterns like exponential early growth, regional hotspots, and temporal variations in the data. Outputs can include pivot tables for cross-sectional views and time-series summaries that are useful for reporting or further modeling.

## Requirements

Python 3.6+  
Libraries: pandas, matplotlib  
Environment: Google Colab (uses `google.colab.files` for upload) or local Jupyter with equivalent file handling.

No additional installations are needed in Colab, as it pre-installs pandas and matplotlib.

## Usage

**Open in Google Colab:**  
- Go to Google Colab.  
- Upload the notebook: `File > Upload notebook > Select "Covid_Data_Analysis.ipynb"`.

**Prepare Data:**  
Ensure you have a CSV file with COVID-19 data. Expected columns include:  
- `date`: Date of record.  
- `location`: Country name.  
- `total_cases`: Cumulative cases.  
- `total_deaths`: Cumulative deaths.  
- `population`: Country population.  
- `iso_code`: 3-letter ISO country code.  

Example data source: Our World in Data (OWID) COVID-19 dataset.

**Run the Notebook:**  
- Execute cells sequentially (Shift+Enter).  
- In the upload cell, provide your CSV when prompted.  
- The notebook will process the data, print summaries, and display plots.

**Expected Outputs:**  
- Console prints: Data shape, date range, averages, and top countries by key metrics.  
- Plots:  
  - US monthly cases.  
  - Top 3 countries’ monthly cases (as of the latest date in the dataset, for example up to October 2020).
