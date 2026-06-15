# Stolen Vehicle Analysis – New Zealand

## 📌 Project Overview

This project performs an exploratory data analysis (EDA) on stolen vehicle records from New Zealand. The goal is to uncover patterns and trends related to vehicle thefts, including:

- Which vehicle types and makes are most frequently stolen
- Geographic patterns (regions and cities with highest theft rates)
- Temporal patterns (months, days of the week, time of year)
- Vehicle age and model year at time of theft
- Correlations between population density and theft frequency

The analysis uses **Python**, **pandas**, **matplotlib**, and **seaborn**.

> 📓 **Notebook:** `stolen_vehicle.ipynb`

---

## 📂 Dataset

The dataset consists of three CSV files (provided by a public source or mock data):

| File | Description |
|------|-------------|
| `stolen_vehicles.csv` | Main table with information about each stolen vehicle (vehicle type, make, model year, colour, date stolen, location ID) |
| `locations_dim.csv` | Location dimensions: region, country, population, density |
| `sto.csv` | Vehicle make details: make_id, make_name, make_type |

**Data size:** 500 stolen vehicle records (sample). Real-world data would be larger.

> **Note:** The original CSV files are not included in this repository due to size/licensing. You can obtain similar data from open data portals or use your own dataset.

---

## 🔧 Tools & Libraries

- **pandas** – data manipulation, merging, aggregation
- **NumPy** – numerical operations
- **matplotlib** – static visualizations
- **seaborn** – advanced plots (heatmap, KDE, boxplot)

---

## 📊 Analysis Steps

1. **Data Loading & Inspection**  
   - Load three CSV files into DataFrames.
   - Check data types, missing values, and basic statistics.

2. **Data Merging**  
   - Merge `stolen_vehicles` with `make_details` (on `make_id`).
   - Merge the result with `locations` (on `location_id`).

3. **Data Cleaning**  
   - Convert `date_stolen` to datetime.
   - Extract `month`, `year`, `week`, `day_name`, `Vehicle_age` (stolen year minus model year).

4. **Exploratory Analysis & Visualizations**  
   - **Bar charts:** Most stolen vehicle types, top cities, top regions, monthly trends.
   - **Pareto charts (80/20 rule):** Identify the few vehicle makes that account for most thefts.
   - **Correlation scatter plot:** Population vs stolen vehicles by region.
   - **Time series:** Monthly theft counts, best/worst weekdays.
   - **Geographic heatmap:** Vehicle type vs region (pivot table + seaborn heatmap).
   - **KDE & boxplot:** Distribution of vehicle age at theft.
   - **Week‑day analysis:** Determine which day of the week has the highest thefts.

5. **Insights Extraction**  
   - Summarize key findings and actionable recommendations.

---

## 🔍 Key Insights (Executive Summary)

### Vehicle Types & Makes
- **Trailers** are the most stolen vehicle type (290 out of 500 records).
- **Top 5 stolen makes:** Trailer, Briford, Homebuilt, Suzuki, Kea.
- **Pareto principle:** ~80% of thefts come from the top 6 makes (Trailer, Briford, Homebuilt, Suzuki, Kea, Titan).

### Geographic Patterns
- **Auckland** has the highest number of stolen vehicles (160), followed by Canterbury (93).
- Strong positive correlation between population and theft count (larger cities have more thefts).

### Temporal Patterns
- **March** is the peak month for thefts (109 incidents), followed by **January** (92) and **February** (76).
- **Saturdays** and **Fridays** are the most common days for theft (based on weekly analysis).
- **Vehicle age:** Most stolen vehicles are between 0 and 20 years old, with a peak at age 2–7 years.

### Model Year
- **2020 model vehicles** are the most stolen (top of the list). Thieves target relatively new vehicles (2015 and later).

### Low‑Risk Makes
- Many makes (Ford, Audi, Toyota, etc.) appear only once in the dataset – these are rarely stolen.

---

## 📈 Sample Visualizations

## Barh Chart to show that what types of vehicles are most stolen
<img width="639" height="435" alt="image" src="https://github.com/user-attachments/assets/68e03e95-f908-4ba1-9179-e2bd0b3f2169" />

## What day are the most stolen day a week?
<img width="824" height="659" alt="image" src="https://github.com/user-attachments/assets/6b2de0d6-3662-4d84-9a0b-7baafd9110a5" />

## What models are the most stolen vehicles?
<img width="560" height="435" alt="image" src="https://github.com/user-attachments/assets/9f5a1088-b818-4965-b51e-35c4c4cd342c" />

## Pareto chart which explain that what types of vehicle cause 80 % of impact.

<img width="1052" height="606" alt="image" src="https://github.com/user-attachments/assets/dae239bb-fa8c-42bb-9a37-bc13b0f0df94" />

## Heatmap for what types of vehicle are most stolen in each region.

<img width="1034" height="614" alt="image" src="https://github.com/user-attachments/assets/913cbc2e-eb75-4cdf-bf1d-fcc8ac00e57d" />



*All plots are generated within the notebook.*

---

## 🖥️ How to Run

1. **Clone this repository**
   ```bash
   git clone https://github.com/yourusername/stolen-vehicle-analysis.git
   cd stolen-vehicle-analysis


## 📌 Recommendations (Based on Analysis)
  **Increase surveillance on trailers – they are the most targeted.**

  **Focus police patrols in Auckland and Canterbury during peak months (March, January).**

  **Consider public awareness campaigns for owners of trailers, Suzuki, and Briford vehicles.**

  **Monitor newer models (2020+) – they are disproportionately stolen.**

  **Low‑risk makes (Ford, Audi, Toyota) may still need basic precautions but are less urgent.**

## Author
  Htet Aung Myint- www.linkedin.com/in/htet-aung-myint-46a4a6313

**This project was created as a portfolio piece to demonstrate data cleaning, merging, exploratory analysis, and visualization skills using Python.**
