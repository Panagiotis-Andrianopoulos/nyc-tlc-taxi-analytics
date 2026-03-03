# NYC TLC Yellow Taxi Analytics (2017)

A data analytics project exploring NYC Yellow Taxi trip data from 2017. The project covers the full analytics pipeline — from data ingestion and validation through exploratory analysis, statistical testing, regression modelling, and machine learning.

---

## Project Structure

```
nyc-tlc-taxi-analytics/
├── data/
│   ├── raw/                        # Original CSV dataset
│   │   └── Yellow_Taxi_Trip_Data_2017.csv
│   └── processed/                  # Cleaned Parquet output
│       └── yellow_taxi_trip_data_2017_clean.parquet
├── notebooks/
│   ├── data_intake_and_validation.ipynb
│   ├── eda_overview.ipynb
│   ├── ab_test_payment_type.ipynb
│   ├── multiple_linear_regression.ipynb
│   └── random_forest_generous_tipper.ipynb
├── src/                            # (Reserved for future modules)
├── main.py
├── pyproject.toml
├── uv.lock
└── README.md
```

---

## Notebooks

### 1. `data_intake_and_validation.ipynb`
- Loads the raw CSV dataset
- Converts datetime columns to the correct dtype
- Removes trips with `trip_distance == 0`
- Exports a cleaned baseline dataset to Parquet

### 2. `eda_overview.ipynb`
- Explores distributions of key variables: `trip_distance`, `fare_amount`, `total_amount`
- Visualises the relationship between trip distance and total fare
- Identifies short-distance, high-cost trips (e.g. JFK flat-rate fares)

### 3. `ab_test_payment_type.ipynb`
- Conducts a two-sample t-test comparing fare amounts by payment type
- **Null hypothesis:** Mean fare for credit card = mean fare for cash
- **Result:** The null hypothesis is rejected (p < 0.05); credit card fares are significantly higher

### 4. `multiple_linear_regression.ipynb`
- Builds an OLS regression model to predict `fare_amount`
- **Predictors:** `trip_distance`, `passenger_count`
- **Result:** `trip_distance` is a strong, statistically significant predictor

### 5. `random_forest_generous_tipper.ipynb`
- Defines a *generous tipper* as a rider tipping ≥ 20% of the fare
- Trains a Random Forest classifier on trip features
- **Result:** ~77% accuracy, ~73% precision
- **Caveat:** Cash tips are not recorded, so cash trips systematically appear as non-generous — results should be interpreted with caution

---

## Dataset

| Field | Description |
|---|---|
| `VendorID` | Taxi vendor identifier |
| `tpep_pickup_datetime` | Trip pickup timestamp |
| `tpep_dropoff_datetime` | Trip dropoff timestamp |
| `passenger_count` | Number of passengers |
| `trip_distance` | Trip distance in miles |
| `RatecodeID` | Rate code (e.g. standard, JFK flat rate) |
| `payment_type` | 1 = Credit card, 2 = Cash, 3 = No charge, 4 = Dispute |
| `fare_amount` | Metered fare |
| `tip_amount` | Tip amount (card payments only) |
| `total_amount` | Total charged |

---

## Setup

### Prerequisites
- Python ≥ 3.12
- [uv](https://docs.astral.sh/uv/) package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/nyc-tlc-taxi-analytics.git
cd nyc-tlc-taxi-analytics

# Sync the environment from uv.lock
uv sync
```

### Running the Notebooks

```bash
uv run jupyter notebook
```

Open the notebooks in order, starting with `data_intake_and_validation.ipynb`.

### Adding Dependencies

```bash
# Add a new package
uv add <package-name>

# Sync the environment after changes
uv sync
```

---

## Dependencies

| Package | Purpose |
|---|---|
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `matplotlib` / `seaborn` | Visualisation |
| `scipy` | Statistical testing |
| `statsmodels` | OLS regression |
| `scikit-learn` | Random Forest classifier |
| `pyarrow` / `fastparquet` | Parquet I/O |
| `jupyter` | Notebook environment |

All dependencies are declared in `pyproject.toml` and pinned in `uv.lock`.

---

## Data

The dataset is not included in this repository due to size constraints.

## Key Findings

- **Trip distance** is the strongest predictor of fare amount
- **Credit card users** tend to have statistically significantly higher fare amounts than cash users
- **Payment type** is the most influential feature in predicting generous tipping behaviour, though this is partly an artefact of cash tips not being recorded in the dataset