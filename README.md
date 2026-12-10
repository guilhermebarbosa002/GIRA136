# 🚲 Gira136 — Hourly bicycle availability in Lisbon

**Gira136** contains the processed hourly time series used in *Short-Term Bike-Sharing Availability Forecasting and Economic Evaluation: Insights from Lisbon’s Gira System*. Each row records bicycle availability at one of Lisbon’s 136 Gira stations for one hour.

[Download the dataset (ZIP)](data/Dataset_Gira_136stations.zip?raw=true)

## 🎯 Scope and objectives

The study forecasts how many bicycles will be available at a station one hour ahead and evaluates the implications for rebalancing. The dataset includes station coordinates for comparing local forecasts with forecasts that use neighboring stations.

## 📊 Dataset coverage

| Property | Value |
|---|---|
| City | Lisbon, Portugal |
| Stations | 136 |
| Station-hour records | 2,001,184 |
| Earliest timestamp | 2021-01-25 13:00 |
| Latest timestamp | 2023-03-31 21:00 |
| Records flagged as imputed | 236,602 (11.82%) |

Station series begin on different dates. The study uses the final 240 hours, from 2023-03-21 22:00 through 2023-03-31 21:00, as a common test period.

## 🗂️ Data file

The ZIP contains a single UTF-8 CSV, `Dataset_Gira_136stations.csv`. The authors aggregated sub-hourly reports by station and hour, rounded mean bicycle availability to the nearest integer, and retained the last stable capacity within each hour. The imputation flag identifies hours for which availability was filled during preprocessing.

| Column | Meaning |
|---|---|
| `id` | Numeric station identifier |
| `station` | Station label, including its identifier and location name |
| `datetime` | Hour of the record, stored without a time-zone offset |
| `bike_availability` | Number of bicycles available at the station for that hour |
| `capacity` | Station capacity in docks |
| `longitude` | Station longitude in decimal degrees |
| `latitude` | Station latitude in decimal degrees |
| `is_imputed` | True if the hourly availability value was imputed |

Original data source: [GIRA Bicicletas de Lisboa — Histórico](https://dados.gov.pt/en/datasets/gira-bicicletas-de-lisboa-historico/).

## 🔁 Read the data

Run this example from the repository root with pandas installed. It reads the compressed CSV directly and selects the first five hourly values for station 101.

```python
import pandas as pd

data = pd.read_csv("data/Dataset_Gira_136stations.zip", parse_dates=["datetime"])
station = data.loc[data["id"] == 101].sort_values("datetime")
print(station[["datetime", "bike_availability", "is_imputed"]].head())
```

## 📝 Citation

When using these data, please cite the accompanying study:

Catarina Fontinha, Guilherme Barbosa, Pedro José Pereira, Mónica Gomes, and Paulo Cortez. *Short-Term Bike-Sharing Availability Forecasting and Economic Evaluation: Insights from Lisbon’s Gira System*. Manuscript, 2026.

Dataset citation metadata are available in [CITATION.cff](CITATION.cff).

## 📬 Contact

For questions about the dataset, please open an issue in this repository.

