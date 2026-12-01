# Pakistan Real Estate Analysis

End-to-end analysis of Pakistani property listings (Zameen.com):
data cleaning, SQL analysis, EDA, price prediction and a dashboard.

## Business Question
Which factors drive property prices in major Pakistani cities, and can we
predict a fair sale price from basic listing details?

## Data Source
- **Dataset:** [Zameen.com Property Data Pakistan](https://www.kaggle.com/datasets/huzzefakhan/zameencom-property-data-pakistan) (Version 4) by huzefakhan
- **License:** CC0 1.0 (Public Domain)
- **File used:** `Property_with_Feature_Engineering.csv` (191,393 listings, 5 cities)
- **Period:** Listings are from 2018-2019, so this is a historical snapshot, not the current market.
- **Note:** Raw data is not included in this repo. Download it from the link above and place it in `data/raw/`.

## Data Cleaning
Starting from 191,393 listings, the cleaned data has 188,905 listings (1.3% removed).
Sale and rent are cleaned separately because their price scales differ.

| Step | Sale removed | Rent removed |
|---|---|---|
| Zero price or zero area | 19 (combined) | |
| More than 10 bedrooms | 308 | 224 |
| More than 10 bathrooms | 15 | 7 |
| Area under 100 sq ft | 6 | 6 |
| Price per sq ft in the extreme 1% (0.5% each side) | 1,266 | 637 |
| **Final listings** | **125,410** | **63,495** |

Decisions worth noting:
- Listings with 0 bedrooms were **kept**, since farm houses and rooms legitimately have none. A `bedrooms_missing` flag was added instead.
- Listings with identical price, area, size, location, agent and date were **flagged** as `possible_duplicate`, not removed. Standard plot sizes and round prices make distinct properties look identical (for example, 213 identical-looking 20-marla houses in DHA Lahore all have unique IDs and URLs).
- Dates were converted to datetime format.

Step-by-step log: `data/clean/cleaning_log.csv`. Code: `notebooks/02_cleaning.ipynb`.

## Project Status
- [x] Project setup
- [x] Data cleaning
- [ ] SQL analysis
- [ ] EDA and insights
- [ ] Price prediction model
- [ ] Dashboard

## Tools
Python (Pandas, Scikit-learn), SQL, Jupyter
