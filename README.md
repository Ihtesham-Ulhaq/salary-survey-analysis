# Salary Survey — Data Cleaning & Analysis

Cleaned and analyzed a real-world salary survey dataset (28,223 rows) with
genuinely messy free-text fields — inconsistent country spelling, 14,000+
unique job titles, and multiple currencies.

**[Full Report (Word)](Salary_Survey_Report.docx)**

## Data Quality Issues Found

- Country names had hundreds of spelling variants for the same country (e.g. "USA", "U.S.", "united states of america")
- Job Title was free text with 14,000+ unique values — typos, abbreviations, and one-off entries
- Salaries reported across dozens of currencies, including an "Other" option with no reliable way to identify the actual currency

## Cleaning Approach

- Standardized `Country` by grouping obvious spelling/typo variants for major countries
- Converted `Annual_Salary` to numeric, stripping commas and currency symbols
- For `Job_Title`, kept the 100 most common titles as distinct categories (covering ~26% of rows) and grouped the long tail into "other" — manually cleaning 14,000+ unique values wasn't realistic, and most of the long tail was one-off entries with no statistical reliability anyway
- To compare salaries fairly, filtered to US-based respondents reporting in USD only, rather than attempting currency conversion across dozens of currencies (including unreliable "Other" entries)
- Caught and fixed two bugs during cleaning: an accidental duplicate column from a copy-paste typo, and a notebook re-run that silently reset a previously-cleaned column back to its original string format

## Key Findings

- Partner roles had the highest median salary ($260,000), consistent with typical law/consulting firm structures
- Clear seniority gradient held throughout: Director > Senior Manager > Manager-level titles, and Senior Software Engineer ($155,000) > Software Engineer ($130,000)
- Median annual salary (US, USD) was $78,000, with the middle 50% earning between $56,000 and $112,000

## Note on Scope

Country-level comparisons in the full (non-US-filtered) dataset are not
currency-adjusted and should not be used to compare salaries across countries.

## Files

- `Ask A Manager Salary Survey 2021 (Responses) - Form Responses 1.csv` — original raw data
- `Ask a manager salery servey.ipynb` — full cleaning and analysis notebook
- `all_countries_ask_a_manager_survey_cleaned.xlsx` — full cleaned dataset, all countries
- `US_BASED_ask_a_manager_survey_cleaned.xlsx` — US/USD-filtered dataset used for salary analysis
- `Salary_Survey_Report.docx` — client-facing summary report

## Tools

Python, Pandas, NumPy, Matplotlib
