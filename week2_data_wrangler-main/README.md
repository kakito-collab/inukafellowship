# Week 2 - Data Wrangler Assignment

Author: Ian Ng'oche 

This is my notebook for the week 2 dirty-data wrangling assignment. The goal was to take a messy sensor log CSV file and clean it up, then produce a chart comparing the raw vs cleaned data and a short PDF report with an insight.

## Project structure

- `data/ops_sensor_log_dirty.csv` — the raw dirty dataset we were given
- `week2_data_wrangler.ipynb` — main notebook (all the work is here)
- `outputs/` — chart + PDF get saved here when you run the notebook

## Outputs

Running the notebook produces:

- `outputs/week2_raw_vs_cleaned_trend.png` (comparison chart)
- `outputs/Week2_Insight_Report_ian_ngoche.pdf` (one-page report)

## How to run

1. Install deps: `pip install -r requirements.txt`
2. Open the notebook and run all cells in order

Note: I used Python 3.12 with the `data-science` conda env. Should work on 3.10+ but I haven't tested older versions.
