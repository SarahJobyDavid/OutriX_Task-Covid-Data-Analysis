
# Global COVID-19 Data Exploration & Visualization

## 📌 Project Overview

This repository contains a data analysis pipeline that explores global COVID-19 trends, mortality rates, and regional impacts. The project focuses on data spanning from late 2019 to late 2020, transforming raw health metrics into actionable insights through statistical summaries and time-series visualizations.

## 📊 Key Features & Analysis

* **Data Cleaning:** Automated date normalization using `pd.to_datetime` and handling of missing values.
* **Feature Engineering:** Calculated **Cases per Million** and **Deaths per Million** to provide fair comparisons across countries with varying population sizes.
* **Statistical Summaries:** Automated calculation of average global cases and identification of the top 3 countries by total case count.
* **Visualizations:** * **Time-Series Analysis:** Monthly case trends for the United States and other highly impacted nations.
* **Comparative Analytics:** Bar charts comparing the top 5 countries by mortality rate per capita.



## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:** * **Pandas:** For data manipulation and cleaning.
* **Matplotlib:** For static data visualizations.


* **Environment:** Google Colab / Jupyter Notebook

## 📈 Insights from the Data

Based on the current analysis:

* **Total Volume:** The United States, India, and Brazil emerged as the countries with the highest total case counts during this period.
* **Per Capita Impact:** By calculating deaths per million, we can observe that high case counts do not always correlate linearly with the highest mortality rates per capita, highlighting differences in regional healthcare responses.

## 🚀 Getting Started

1. Clone this repository:
```bash
git clone https://github.com/SarahJobyDavid/Covid-Data-Analysis.git

```


2. Ensure you have the required libraries installed:
```bash
pip install pandas matplotlib

```


3. Open `Covid_Data_Analysis.ipynb` in Jupyter Notebook or Google Colab.
4. Upload the `Covid Data.csv` file when prompted.



---



## Dataset Insights

Analysis reveals common patterns like exponential early growth, regional hotspots, and temporal variations in the data. Outputs can include pivot tables for cross-sectional views and time-series summaries that are useful for reporting or further modeling.

## Requirements

Python 3.6+  
Libraries: pandas, matplotlib  
Environment: Google Colab (uses `google.colab.files` for upload) or local Jupyter with equivalent file handling.

No additional installations are needed in Colab, as it pre-installs pandas and matplotlib.

## Key Visualizations

Multiple matplotlib plots provide visual insights into COVID-19 dynamics.

* Line charts track cumulative cases and deaths over time, identifying inflection points and growth rates.  
* Bar graphs compare regional impacts, such as top-affected countries or states by total cases.  
* Additional plots examine daily new cases, recovery trends, and correlations between variables.

## 📂 Repository Structure

* `Covid_Data_Analysis.ipynb`: Main analysis notebook containing code and visualizations.
* `Covid Data.csv`: Raw dataset used for the analysis.
