# Zomato Restaurant Data Analysis

A comprehensive Exploratory Data Analysis (EDA) project on the Zomato Restaurant Dataset using Python. This project focuses on data cleaning, preprocessing, visualization, and extracting meaningful business insights from restaurant data.



## Project Overview

This project analyzes restaurant data from Zomato to understand customer preferences, restaurant distribution, ratings, pricing, online ordering trends, and other factors that influence restaurant performance.

The analysis is divided into two phases:

- Data Cleaning & Exploratory Data Analysis
- Data Visualization & Business Insights



## Dataset

## Dataset

The original Zomato dataset is not included in this repository because of GitHub's file size limitations.

You can download the dataset from Kaggle and place it inside the `data/` folder before running the notebooks.

Dataset:
https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants



## Project Objectives

- Clean and preprocess the raw dataset.
- Handle missing values and inconsistent values.
- Convert columns into appropriate data types.
- Analyze restaurant ratings and customer preferences.
- Study the impact of online ordering and table booking.
- Explore restaurant distribution across locations.
- Identify popular cuisines and restaurant categories.
- Generate meaningful visualizations to support business insights.



## Project Structure

```text
zomato-data-analysis/
│
├── data/
│   ├── data_analysis.ipynb
│   ├── data_visualization.ipynb
│   ├── zomato_rawdata.csv
│   └── zomato_cleaned.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```



## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook



## Data Cleaning

The following preprocessing steps were performed:

- Handled missing values.
- Cleaned and standardized restaurant ratings.
- Converted columns into appropriate data types.
- Cleaned the cost column by removing formatting inconsistencies.
- Standardized categorical values.
- Prepared a cleaned dataset for analysis and visualization.



## Exploratory Data Analysis

The analysis includes:

- Distribution of restaurant ratings.
- Online ordering analysis.
- Table booking analysis.
- Restaurant distribution by location.
- Restaurant type analysis.
- Cuisine analysis.
- Relationship between ratings and votes.
- Cost analysis.
- Restaurant category analysis.



## Data Visualization

The project includes visualizations such as:

- Bar Charts
- Count Plots
- Histograms
- Box Plots
- Scatter Plots
- Pie Charts

These visualizations help identify trends, customer preferences, and business opportunities.



## Key Insights

Some important findings from the analysis include:

- Restaurant density varies significantly across locations.
- Online ordering is supported by a large number of restaurants.
- Most restaurants fall within a moderate rating range.
- Certain cuisines are considerably more popular than others.
- Restaurant pricing differs across categories.
- Restaurants with higher ratings generally receive more customer votes.



## How to Run

Clone the repository:

```bash
git clone https://github.com/shrutibishnoi1/zomato-data-analysis.git
cd zomato-data-analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open either notebook in Jupyter Notebook or VS Code:

- `data/data_analysis.ipynb`
- `data/data_visualization.ipynb`

Run all cells to reproduce the complete analysis.



## Future Improvements

- Develop an interactive Power BI dashboard.
- Build a Tableau dashboard.
- Apply machine learning models for predictive analysis.
- Develop a restaurant recommendation system.
- Deploy the project using Streamlit for interactive exploration.