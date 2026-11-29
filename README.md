# Netflix-analysis-python

# Netflix Content Data Analysis

A beginner data science project that explores a Netflix-style catalogue using Python. The notebook inspects and cleans the data, creates analysis fields, summarizes patterns, and presents the results with charts.

## Project Overview

This project looks at the mix of movies and TV shows, title counts by country, genre ratings, dates, regions, and available financial fields. It is designed to practice a complete introductory data analysis workflow, from loading a spreadsheet to communicating findings with visualizations.

## Dataset

- **File used by the notebook:** `netflix_data.xlsx`
- **Rows before cleaning:** 20,120
- **Columns:** 21
- **Fields include:** `show_id`, `title`, `type`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `genre`, `language`, `region`, `seasons`, `imdb_score`, `imdb_votes`, `tmdb_score`, `tmdb_popularity`, `budget_usd`, `revenue_usd`, and `description`.
- **Original source:** The notebook loads a local Excel file. It does not record a Kaggle dataset title or URL. If the workbook came from Kaggle, add the correct dataset name and link here before publishing.

> The filename and column names suggest a Netflix catalogue dataset, but the original download source cannot be confirmed from the notebook alone.

## Tools and Libraries

- Python
- Jupyter Notebook
- pandas for loading, cleaning, grouping, and calculations
- NumPy (imported in the notebook)
- Matplotlib for charts
- Excel workbook as the input data file

## Analysis Workflow

1. Load the Excel workbook into pandas.
2. Inspect the dataset shape, columns, data types, sample rows, summary statistics, missing values, and duplicates.
3. Remove duplicate records. The notebook reports 120 duplicates removed, leaving 20,000 rows.
4. Fill missing text values such as director, cast, country, language, and rating with `unknown`.
5. Fill missing `seasons`, `budget_usd`, and `revenue_usd` values with the median of each column.
6. Clean selected text values and convert `date_added` to a date.
7. Create new fields for date grouping, duration, age bands, financial calculations, and rating comparison.
8. Group the data and create charts to compare catalogue patterns.

## New Fields

| Field | How it is calculated | Why it is used |
|---|---|---|
| `year`, `month`, `month_name` | Extracted from `date_added` | Compare records by the date they were added |
| `duration_value` | Extracts the number from `duration` | Makes duration values numeric |
| `content_age` | `2026 - release_year` | Estimates years since release using 2026 as the reference year |
| `age_category` | Categories based on `content_age` | Groups content into Kids, Teen, Adult, and General bands |
| `ROI` | `revenue_usd / budget_usd` | Compares revenue with budget |
| `profit` | `revenue_usd - budget_usd` | Calculates the difference between revenue and budget |
| `imdbvstmdb_gap` | `imdb_score - tmdb_score` | Compares the IMDb and TMDb scores for each record |

## Visualizations

1. **Movie vs TV Show pie chart** - Compares record counts and shares by content type.
2. **Top 10 countries bar chart** - Intended to compare countries by profit; the current code actually counts records by country.
3. **Budget vs revenue doughnut chart** - Compares summed budget and revenue fields. The current code includes all catalogue records, not only movies.
4. **Year-wise profit line chart** - Shows calculated profit grouped by the year content was added.
5. **Top 10 genres by average IMDb score** - Ranks genres by mean IMDb score.
6. **Content added by year line chart** - Intended to count titles by year added; the current notebook refers to an `added_year` field that is not present in the supplied workbook.
7. **Revenue by region bar chart** - Compares revenue totals across the dataset's regions.

## Key Findings

- After removing duplicates, the notebook reports **20,000 records**.
- The cleaned catalogue contains **14,033 movies (about 70.2%)** and **5,967 TV shows (about 29.8%)**.
- The source workbook's average scores are approximately **6.81 for IMDb** and **6.68 for TMDb**.
- The highest country counts in the notebook are the **United States (1,226)**, **Nigeria (1,213)**, and **Australia (1,211)**. These are title counts, not profit values.
- The notebook's custom age groups are **General (7,352)**, **Adult (5,298)**, **Kids (4,834)**, and **Teen (2,516)**. They are calculated from release year using 2026 as a reference year; they are not official audience ratings.
- Financial chart values are exploratory only. Budget and revenue are missing for many rows and were filled with medians, which can strongly affect totals, ROI, and profit.

## Data Quality Notes

A few notebook steps should be corrected before using the affected charts as final results:

- **Financial values:** The initial missing-value check finds 5,989 missing budget values and 5,989 missing revenue values. Median-filling does not recover the actual values, so financial totals and profit trends may be misleading.
- **Description column:** The current cleaning line assigns country values to `description`, overwriting the original descriptions. Missing descriptions should be filled in the `description` column itself.
- **Movie filter:** The notebook filters for `Movies`, but the cleaned type label is `Movie`. This makes the movie subset empty and prevents a valid movie-duration analysis.
- **Country chart:** Its code counts rows, although the chart title says profit. Rename it to title count or change the calculation to measure profit.
- **Budget/revenue chart:** It is titled as a movie comparison but currently includes all rows. Filter to the intended content type if those financial fields are meant to describe movies only.
- **Added-year chart:** Create `added_year` from `date_added` before using it.
- **Age reference year:** `content_age` uses a fixed 2026 reference year. Update it if the project is refreshed in a later year, or use a clearly stated fixed analysis date.


## Learning Outcomes

This project practices data inspection, duplicate removal, missing-value handling, text and date cleaning, feature creation, grouping, basic financial calculations, and chart-based communication. It also shows why chart titles, code, and data quality need to be checked before drawing conclusions.
