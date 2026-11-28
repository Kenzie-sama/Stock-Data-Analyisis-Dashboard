# Stock Data Analysis and Revenue Dashboard

A Python data analysis project that compares historical stock prices and quarterly revenue for **Tesla (TSLA)** and **GameStop (GME)**.

The notebook demonstrates data collection, web scraping, data cleaning, and time-series visualization.

## Project objectives

- Retrieve historical stock-price data for Tesla and GameStop using `yfinance`.
- Scrape quarterly revenue tables from web pages using `requests` and `BeautifulSoup`.
- Clean revenue values by removing currency symbols, commas, nulls, and empty entries.
- Visualize stock prices and quarterly revenue in paired Matplotlib charts.

## Tools and libraries

- Python
- pandas
- yfinance
- requests
- BeautifulSoup (`beautifulsoup4`)
- Matplotlib
- Jupyter Notebook

## Repository structure

```text
stock-data-analysis-dashboard/
├── README.md
├── requirements.txt
├── .gitignore
├── images/
│   └── (add dashboard screenshots here)
└── notebooks/
    └── stock-data-analysis-dashboard.ipynb
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Kenzie-sama/Stock-Data-Analyisis-Dashboard.git
cd Stock-Data-Analyisis-Dashboard
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

Launch Jupyter:

```bash
jupyter notebook
```

Open `notebooks/stock-data-analysis-dashboard.ipynb` and run the cells from top to bottom.

An internet connection is required because the notebook fetches stock information and revenue tables from external sources.

## Data sources

- **Stock prices:** Yahoo Finance, accessed through the `yfinance` Python library.
- **Quarterly revenue:** HTML tables provided by the IBM Skills Network course project:
  - Tesla: https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm
  - GameStop: https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/stock.html

The notebook retrieves data when it is run; the raw datasets are not bundled in this repository.

## Visualizations

The notebook produces two stock-price and revenue comparison charts:

- Tesla historical share price and quarterly revenue
- GameStop historical share price and quarterly revenue

**Important date limitation:** The supplied `make_graph()` function filters stock prices through June 14, 2021, and revenue through April 30, 2021. Therefore, the comparison charts are historical snapshots rather than live dashboards. The stock-history dataframes themselves may include more recent data when rerun.

## Notes and limitations

- External websites and APIs can change, which may require updates to the scraping code.
- Historical stock prices and revenue are presented for educational analysis, not as investment recommendations.
- The notebook is based on the supplied course exercise; its original analysis workflow and tasks have been retained.

## Author

**Oshin Gopal Thapa**  
GitHub: https://github.com/Kenzie-sama

## License

This repository contains an educational notebook adapted from an IBM Skills Network course exercise. Refer to the original course materials and IBM terms for applicable usage and attribution requirements. The project documentation in this repository is provided for learning and portfolio presentation.
