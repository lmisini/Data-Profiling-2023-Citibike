# 🚲 Citibike 2023 – Data Analysis & Usage Patterns

This repository presents a comprehensive data analysis of New York City’s Citibike trip data for the year 2023. The goal of this project is to clean, explore, and extract meaningful insights from large-scale mobility data, with a focus on rider behavior, usage trends, and operational patterns.

Using Python and public Citibike data, this project prepares the dataset for analysis, identifies data quality issues, and visualizes trends across time and user types (casual vs. member).

##  Project Objectives

- Perform a structured data cleaning and preparation process
- Generate an automated exploratory data analysis (EDA) report
- Analyze ride frequency over time (hour, day, month)
- Compare behavior between casual and member riders
- Identify top stations and common routes

## Repository Contents

| File / Folder                  | Description                                        |
|-------------------------------|----------------------------------------------------|
| `citibike_analysis.ipynb`     | Main notebook for cleaning, analysis & visualization |
| `citibike_profile_report.html`| Auto-generated EDA report via `ydata-profiling`   |
| `README.md`                   | Project overview and documentation                |

## Technologies Used

- **Python** (Pandas, NumPy)
- **Matplotlib & Seaborn** for data visualization
- **ydata-profiling** for automated EDA
- **Google Colab** for interactive development

## Key Insights

- Members use Citibike consistently during weekdays, often during commute hours (8 AM, 5–6 PM)
- Casual riders are more active on weekends and tend to take longer trips
- Most popular stations are concentrated around Manhattan and downtown Jersey City
- Missing station IDs and geolocations were detected and handled appropriately

## Data Source

This analysis is based on the official [Citibike NYC System Data](https://ride.citibikenyc.com/system-data), focusing on the 2023 JC (Jersey City) monthly datasets.

