# 🌦️ Global Climate Analysis at Scale with PySpark (GHCN-Daily)

![PySpark](https://img.shields.io/badge/PySpark-3.3-E25A1C?logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8-3776AB?logo=python&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Blob%20Storage-0078D4?logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Spark%20on-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Choropleth-3F4F75?logo=plotly&logoColor=white)

An end-to-end big-data pipeline that ingests, cleans, joins and analyses **3.18 billion daily weather observations (~14 GB compressed)** from the NOAA **Global Historical Climatology Network – Daily (GHCN-D)** dataset, using **Apache Spark on a Kubernetes cluster** reading directly from **Azure Blob Storage**.

> Built for *DATA420 – Scalable Data Science* (2026).
> Author: **Hoang Anh Nguyen**

---

## ✨ Highlights

| | |
|---|---|
| 📦 **Scale** | 3,176,126,412 rows of daily observations across 129,657 stations in 219 countries |
| ⚙️ **Engineering** | Fixed-width text parsing, explicit schemas, multi-table joins, Parquet outputs, distributed aggregation without ever collecting raw data to the driver |
| 🧮 **Geospatial** | Custom Haversine UDF validated against a known distance (Auckland → Sydney: 2,155.5 km vs ~2,156 km) |
| 🔍 **Data quality** | Cross-checked metadata vs observations, found 66 orphan stations and 10.7 M TMAX readings with no matching TMIN |
| 📊 **Visualisation** | 87-year New Zealand temperature trends, global rainfall choropleth, interactive Folium station map |

---

## 🗂️ Repository structure

```
.
├── notebooks/
│   ├── 01_processing.ipynb      # Load, parse and join GHCN metadata → enriched stations table
│   ├── 02_analysis.ipynb        # Station network stats, Haversine distances, observation analysis
│   └── 03_visualization.ipynb   # NZ temperature time series + global rainfall choropleth
├── figures/                     # Static PNG outputs
├── interactive/                 # Interactive HTML maps (Folium & Plotly)
├── report/                      # Written report (PDF)
└── requirements.txt
```

---

## 🔄 Pipeline

```mermaid
flowchart LR
    A[(Azure Blob Storage<br/>GHCN-Daily ~14 GB)] --> B[01 Processing<br/>parse fixed-width metadata<br/>define daily schema]
    B --> C[(enriched_stations<br/>Parquet)]
    C --> D[02 Analysis<br/>network stats · Haversine<br/>element coverage]
    C --> E[03 Visualization<br/>NZ TMIN/TMAX · rainfall]
    D --> F[(nz_station_distances<br/>countries_with_counts)]
    E --> G[PNG figures<br/>interactive HTML maps]
```

### 1️⃣ Processing — [`01_processing.ipynb`](notebooks/01_processing.ipynb)
- Explored the raw data layout in Blob Storage with `hdfs dfs` (daily data split into 265 yearly `csv.gz` files).
- Parsed the **fixed-width** `stations`, `states`, `countries` and `inventory` files with `substring` + typed casts.
- Designed an explicit `StructType` schema for `daily` and evaluated how best to load `DATE` / `OBSERVATION TIME`.
- Built an **enriched stations table** (country, state, first/last active year, element set, core vs. other element counts) and saved it as Parquet for downstream notebooks.
- Validated joins: every 2025 observation maps to a station; 66 metadata stations never appear in `daily`.

### 2️⃣ Analysis — [`02_analysis.ipynb`](notebooks/02_analysis.ipynb)
- Network membership: **991 GSN**, **1,218 HCN**, **234 CRN** stations (15 in both GSN and HCN).
- **25,357** Southern Hemisphere stations; **411** stations in US territories.
- Implemented a **Haversine distance UDF**, computed all pairwise distances between New Zealand's 15 stations (closest pair: Paraparaumu ↔ Wellington, 50.5 km) and plotted them on a Folium map.
- Counted **2.69 B** core-element observations (PRCP 1.09 B, TMAX 465 M, TMIN 463 M, SNOW 365 M, SNWD 304 M).
- Found **10,721,916 TMAX observations (2.31%) with no paired TMIN**, contributed by 28,749 stations.

### 3️⃣ Visualization — [`03_visualization.ipynb`](notebooks/03_visualization.ipynb)
- Filtered 498,774 NZ TMIN/TMAX observations (1940–2026, no gap years) and aggregated monthly/yearly averages **in Spark before collecting**.
- Computed average daily rainfall per country per year, analysed outliers caused by tiny sample sizes, and filtered low-observation countries before mapping 2025.

---

## 📈 Results

### New Zealand national average temperature, 1940–2026
A clear warming signal in yearly average TMAX (≈15.5 °C in the 1950s → ≈17.5 °C in the 2010s–2020s).

![NZ national TMIN and TMAX](figures/nz_national_tmin_tmax.png)

### Average daily rainfall by country, 2025
![Rainfall choropleth 2025](figures/rainfall_choropleth_2025.png)

<details>
<summary><b>Per-station TMIN/TMAX time series for all 15 NZ stations</b> (click to expand)</summary>

![NZ station subplots](figures/nz_stations_tmin_tmax_subplots.png)

</details>

### 🌍 Interactive maps
GitHub doesn't render HTML inline, so open them through a preview:
- [NZ stations map (Folium)](https://htmlpreview.github.io/?https://github.com/Hoangannh/ghcn-daily-climate-analysis-pyspark/blob/main/interactive/nz_stations_map.html)
- [Global rainfall choropleth 2025 (Plotly)](https://htmlpreview.github.io/?https://github.com/Hoangannh/ghcn-daily-climate-analysis-pyspark/blob/main/interactive/rainfall_choropleth_2025.html)

Or download the files in [`interactive/`](interactive/) and open them in a browser.

---

## 📄 Report
The full write-up, including methodology, design decisions and discussion, is in [`report/Assignment1_Report_HoangAnhNguyen.pdf`](report/Assignment1_Report_HoangAnhNguyen.pdf).

---

## 🚀 Running the notebooks

The notebooks were run on a course-provided Spark-on-Kubernetes cluster
(4 executors × 2 cores, 4 GB each) with data in Azure Blob Storage.

1. Install dependencies: `pip install -r requirements.txt`
2. Point `azure_account_name` / container names at your own storage and replace
   `<YOUR_AZURE_SAS_TOKEN>` in the setup cell with your own SAS token
   (credentials have been redacted from this repository).
3. Download GHCN-Daily from [NOAA NCEI](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) if you don't have access to the course storage.
4. Run the notebooks in order: `01_processing` → `02_analysis` → `03_visualization`.

---

## 🛠️ Skills demonstrated
`Apache Spark` · `PySpark SQL & DataFrames` · `Distributed data processing` · `Schema design` · `Data cleaning & validation` · `Geospatial analysis` · `UDFs` · `Parquet` · `Azure Blob Storage` · `Kubernetes` · `Matplotlib` · `Plotly` · `GeoPandas` · `Folium`

## 📚 Data source
Menne, M.J., et al. *Global Historical Climatology Network – Daily (GHCN-Daily)*, NOAA National Centers for Environmental Information.
