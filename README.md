# Task 2: Exploratory Data Analysis (EDA) - Titanic Dataset

An in-depth exploratory analysis of the Titanic passenger dataset to understand distributions, correlations, missing data, and factors affecting survival rates.

## Objective
The objective of this project is to explore and understand the Titanic dataset using descriptive statistics and data visualizations. The analysis focuses on identifying data distributions, feature relationships, survival patterns, trends, anomalies, and meaningful insights that can support future machine learning modeling.

## Key Observations & Insights
- **Data Quality & Missing Values**: The `Cabin` column represents the most significant data-quality issue due to its high proportion of missing values. `Age` has a moderate amount of missing values requiring imputation, while `Embarked` has minimal missingness.
- **Categorical Features**: Features like `Sex` (low cardinality) are critical for survival pattern analysis, whereas columns like `Name`, `Ticket`, and `Cabin` (high cardinality) will require engineering for predictive modeling.

## Tech Stack
- **Languages & Environment**: Python, Jupyter Notebook
- **Libraries**:
  - `pandas` (Data manipulation)
  - `numpy` (Numerical operations)
  - `matplotlib` & `seaborn` (Static data visualization)
  - `plotly` (Interactive charts)

## Project Structure
- `Task2_Exploratory_Data_Analysis.ipynb`: Main Jupyter Notebook containing EDA code, commentary, and visualizations.
- `Titanic-Dataset.csv`: The underlying passenger dataset.
- `README.md`: This summary file.

## Getting Started
1. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly
   ```
2. Run the Jupyter Notebook:
   ```bash
   jupyter notebook Task2_Exploratory_Data_Analysis.ipynb
   ```
