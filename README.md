# Netflix Content Data Analysis

## Overview
Exploratory data analysis of **8,800+ Netflix titles** (movies and TV shows) to
understand how the catalogue is split, how it grew over time, and which
countries and genres dominate. The same questions are answered with both
**Pandas** and **SQL**.

## Tools & Skills
Python (Pandas, Matplotlib), SQL (SQLite), Jupyter Notebook — data cleaning,
handling missing values, multi-value column splitting, aggregation, visualization.

## Dataset
`netflix_titles.csv` — Netflix Movies and TV Shows dataset (Kaggle), 8,807 rows
and 12 columns (type, title, director, cast, country, date added, release year,
rating, duration, genre, description). Titles were added between 2008 and
September 2021.

## Steps
1. **Data overview** — shape, column types, missing values.
2. **Cleaning** — filled missing `director`, `cast`, `country` with "Unknown";
   dropped the few rows missing `date_added`, `rating` or `duration`; removed
   duplicates; converted `date_added` to a date and extracted the year.
3. **Analysis** — Movies vs TV Shows, titles added per year, top countries and
   top genres (splitting multi-value cells like "United States, India").
4. **SQL** — loaded the cleaned data into SQLite and used `GROUP BY`, `CASE WHEN`
   and `HAVING` queries to cross-check the results.

## Key Findings
- **Movies make up 69.7%** of the catalogue; TV shows 30.3%.
- Netflix added the most titles in **2019**; additions grew sharply from 2016.
- **United States** produces the most content (3,680 titles), followed by
  **India** (1,046) and the **United Kingdom** (803).
- The most common genres are **International Movies, Dramas and Comedies**.
- **TV-MA** (mature audiences) is the most common rating.

## How to Run
```bash
pip install pandas matplotlib jupyter
jupyter notebook netflix-data-analysis.ipynb
```

## Author
**Sarthak Chakurkar** — [LinkedIn](https://www.linkedin.com/in/sarthak-chakurkar-04b89639b/) — sarthak07072121@gmail.com
