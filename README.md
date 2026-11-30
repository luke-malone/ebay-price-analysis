# eBay iPhone Price Analysis

Works out what second-hand iPhones are *actually* selling for on eBay UK. It takes the listings
collected by my [eBay scraper](https://github.com/luke-malone/ebay-price-scraper), cleans them,
removes silly outliers (like a £1 "iPhone" that's really just a box) and estimates a fair price for
each model, storage size and colour. There's also an interactive Streamlit dashboard to explore the data.

**Tech:** Python · pandas · Streamlit · Plotly · Google Cloud Storage · Docker · Cloud Run

## How it works

```
Cloud Storage (scraper runs) ──▶ load_data.py ──▶ cleaning.py ──▶ mad.py / analysis.py ──▶ report + dashboard
```

1. **Load** – reads every scraper run saved in the Cloud Storage bucket.
2. **Clean** – drops duplicates, non-phones and listings that can't be used, and records *why* each one was dropped.
3. **Remove outliers** – uses the **MAD (median absolute deviation)** method. It's similar to using
   standard deviation, but the median isn't dragged around by extreme prices, so one £5,000 listing
   doesn't wreck the average.
4. **Estimate prices** – at three levels: by model, by model + storage, and by model + storage + colour
   (only when there are enough listings in a group to be meaningful).

The result is saved to `output/mad_analysis.json`, including the method, the groups, which listings
were flagged as outliers and the final estimates.

## Dashboard

```powershell
streamlit run app.py
```

Filter by model, storage, colour, condition and price, search listings, see price distributions and
trends over time, and export the filtered data to CSV. The `Dockerfile` packages the dashboard for
Google Cloud Run.

## Running it

Needs Python 3.12+ and Google Cloud credentials with read access to the bucket.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
gcloud auth application-default login

python main.py                                   # analyse all data, save report locally
python main.py --min-sample-size 5 --z-threshold 3.5
python main.py --upload                          # also upload the report to Cloud Storage
```

Tests:

```powershell
python -m unittest discover tests
```

## Project structure

```
src/load_data.py   reading scraper runs from Cloud Storage
src/cleaning.py    filtering and de-duplicating listings
src/mad.py         median absolute deviation + modified z-score
src/analysis.py    grouping and price estimates
main.py            command-line tool
app.py             Streamlit dashboard
tests/             unit tests for the statistics
```

## What I learned

- Why the median and MAD are better than mean and standard deviation for messy real-world prices
- Building a data pipeline on top of cloud storage instead of local files
- Turning analysis into something people can actually use with a dashboard

## Next steps

- Use the same outlier function in the dashboard and the command-line tool (they currently differ slightly)
- Store the data in a proper database (e.g. BigQuery or DuckDB) instead of JSON files
- Train a simple model to predict a listing's price from its details
