# ECO346-A3-FA24-BED-073
# ECO346 Assignment 3 — Data Visualization

**Student Registration:** FA24-BED-073  
**University:** COMSATS University Islamabad, Lahore Campus  
**Course:** ECO346  
**Programming Language:** Python  
**Focus Country:** Guinea (GIN)

## Assignment Overview

This assignment analyzes solar electricity generation data using Python and GeoPandas. It explores country-level solar electricity shares, compares map projections, and examines changes in solar electricity shares between 2013 and 2023.

## Data Sources

All datasets are downloaded directly from the instructor's GitHub repository:

https://github.com/rafi-amiruddin/DVTE

Datasets used:
- OWID Solar Electricity Data
- World Natural Earth GeoPackage
- Countries Dataset
- World Development Indicators (Bonus)

## Assignment Tasks

### Question 1: Solar Electricity Share (2023)
- Filtered solar electricity data for 2023.
- Compared three geographic joining keys.
- Joined the data with the world map.
- Created an Equal Earth choropleth map.

### Question 2: Map Projection Comparison
- Calculated continental area shares using Web Mercator (EPSG:3857).
- Calculated continental area shares using Equal Earth (EPSG:8857).
- Created a side-by-side projection comparison.

### Question 3: Change in Solar Electricity Share
- Calculated the change in solar electricity share between 2013 and 2023.
- Identified increases and decreases.
- Created a diverging choropleth map.

### Bonus: Dorling Cartogram
- Visualized 2023 solar electricity share.
- Used population to determine circle sizes.

## Repository Structure

```text
ECO346-A3-FA24-BED-073/
│
├── code/
│   └── ECO346_Assignment_3.ipynb
│
├── figures/
│   ├── Q1_Equal_Earth.svg
│   ├── Q2_Projection_Comparison.svg
│   ├── Q3_Solar_Change_Equal_Earth.svg
│   └── Bonus_Dorling_Cartogram.svg
│
├── results/
│   ├── solar_change.csv
│   └── area_comparison.csv
│
└── README.md
```

## Tools and Libraries

- Python
- Pandas
- GeoPandas
- Matplotlib
- NumPy
- Google Colab

