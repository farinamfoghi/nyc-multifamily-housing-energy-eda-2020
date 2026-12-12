# NYC Multifamily Housing Energy Analysis (2020)

**Which buildings should be checked first if an audit team can only review 20?**

Three properties accounted for **50.6% of the combined annual site energy** of the 20 properties shortlisted by weather-normalized energy use intensity (EUI). The percentage is for this shortlist only, not for all multifamily buildings in NYC. The three were selected by total site energy *within* the shortlist.

[View the executed notebook and all 12 interactive charts on Kaggle](https://www.kaggle.com/code/farinamfoghi/nyc-multifamily-housing-energy-eda-2020).

![NYC 2020 project summary: three properties represent 50.6% of the EUI shortlist’s annual site energy](assets/GitHub-NYC-Energy.png)

## Approach

- The source extract has 28,067 records and 11 columns. After removing exact duplicates, setting repeated property IDs aside, and requiring valid ENERGY STAR scores and positive EUI, 15,649 multifamily records remained.
- The analysis ranked the 20 highest by weather-normalized EUI, then compared total site energy within those 20 to help prioritize source checks.
- Eight records without an ENERGY STAR score exceeded the EUI cutoff and were reviewed separately. This is a shortlist for investigation, not a citywide ranking or a diagnosis of inefficiency.

## Reproduce

From the repository root, install the notebook dependencies with `python -m pip install -r requirements.txt`. Open `energy_eda_2020.ipynb` in Jupyter and run all cells. For rendered results without re-running, use the Kaggle link above.

## Data

`data/energy_2020.csv` is the 11-column analytical extract of the publicly disclosed NYC Local Law 84 calendar-year 2020 benchmarking records. See the [CUNY Building Performance Lab source archive](https://cunybpl.org/data-for-codes/), the [NYC Department of Buildings disclosure page](https://www.nyc.gov/site/buildings/codes/energy-and-water-data.page), and the [matching Kaggle input](https://www.kaggle.com/datasets/farinamfoghi/energy-2020), which may be private to Kaggle visitors. Some property records cover multiple buildings. The IDs are identifiers in this extract; they are not verified as City or EPA Portfolio Manager IDs and should not be used to identify buildings or addresses. The [City’s calendar-year 2020 disclosure](https://data.cityofnewyork.us/d/usc3-8zwd) is a separate reference, not a drop-in replacement for this extract.
