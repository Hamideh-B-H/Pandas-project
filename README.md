# Pandas-project

This project analyzes 120 years of Olympic history (1896–2016) using pandas. The dataset contains around 271,000 rows of athlete data.
Tasks covered:

Loading and exploring the dataset (shape, dtypes, unique values)
Filtering and selecting data with .loc and boolean indexing
Handling missing values and filling them with group medians
Adding new columns like BMI and age groups with pd.cut
Merging the athlete dataset with a country lookup table
Working with MultiIndex to organize data by Sport and Event
Aggregating medal counts per country and creating pivot tables
String operations on athlete names (splitting, counting, searching)
Analyzing trends over time like participation and average age per year
Using .query() and .eval() for cleaner and faster filtering

## To run the notebook:
Just open 09_eindopdracht.ipynb and run all cells from top to bottom. The data/ folder with the datasets is already included so no downloading is needed.

## Requirements:

Python 3,
pandas,
numpy