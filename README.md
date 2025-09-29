# Titanic Dataset - Exploratory Data Analysis

- This repository contains my Exploratory Data Analysis (EDA) project for the Elevate Labs data analyst internship task. The analysis was done using Python, Pandas, Matplotlib, and Seaborn in Jupyter Notebook.

## Files Included

- Analysis.ipynb – My Jupyter Notebook with code, charts, and explanations.

- Analysis.pdf – PDF export of my notebook (for easy sharing).

- train.csv – The Titanic dataset used for this project.

- README.md – This file.

## Project Steps

### Data Loading and Structure:

- I loaded the Titanic data and examined its structure using .info() and .describe() to understand columns, data types, and missing values.

### Missing Value Handling:

- Filled missing 'age' values with the median.

- Filled missing 'embarked' values with the mode.

- Created a new 'cabin_known' column to capture if cabin data was present or not.

### Univariate Analysis:

- Plotted histograms for age and fare to check distributions.

- Used bar plots for sex, embarked, and p_class to show category counts.

### Bivariate and Multivariate Analysis:

- Plotted survival counts by sex and class using countplots.

- Used a boxplot to show age distribution across survival status.

- Used a correlation heatmap and pairplot for finding relationships between features.

### Handling Skewness:

- Applied log transformation to fare to reduce skewness.

### Observations and Insights:

- Wrote short, simple observations after every plot and at the end of the analysis.

### Main Insights:

- Most passengers were young adults and traveled in third class.

- Female and first class passengers had higher survival rates.

- 'Cabin' had many missing values, so I created a feature to indicate if a cabin was known.

- Fare was highly skewed, so I applied a log transformation.

- Most features are not strongly correlated, except a minor link between family size columns.

# How to View

- Open Analysis.ipynb for code and outputs.

- Use Analysis.pdf for a quick look at all graphs and results.

### All findings are written in simple English for easy understanding.

# What I Learned

- This project helped me practice data cleaning, visualization, and explaining insights in clear language. I focused on writing short, dashboard-ready points for every visual.
