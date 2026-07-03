# Weather-Forecasting-Project-Machine-Learning
#  Weather Forecasting and Weather Analytics

A data analytics project that collects, processes, analyzes, and visualizes historical weather data from major cities in Vietnam. The project combines Python, SQL Server, and Power BI to provide weather insights and build a clean dataset for future forecasting models.

---

##  Project Overview

This project focuses on collecting historical weather data from **2022 to 2025** for four Vietnamese cities:

- Hanoi
- Da Nang
- Ho Chi Minh City
- Ca Mau

The collected data includes various meteorological variables such as:

- Average Temperature
- Maximum Temperature
- Minimum Temperature
- Humidity
- Wind Speed
- Air Pressure
- Rainfall
- Snowfall
- Sunshine Duration

The dataset is cleaned and analyzed using Python and SQL before being visualized through interactive Power BI dashboards.

---

##  Objectives

- Automatically collect weather data using Meteostat
- Clean and preprocess raw weather data
- Store structured data for analysis
- Perform statistical analysis with SQL
- Visualize weather trends using Python
- Build interactive dashboards with Power BI
- Prepare a dataset for future weather forecasting models

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Data Collection & Data Analysis |
| Pandas | Data Cleaning |
| Matplotlib | Visualization |
| Meteostat | Weather Data API |
| SQL Server | Database Analysis |
| Power BI | Interactive Dashboard |
| Jupyter Notebook | Exploratory Data Analysis |

---

##  Project Structure

```text
Weather_Forecasting/
│
├── dulieu_thoitiet_final.csv          # Final cleaned dataset
├── project_ADY.pdf                    # Project report
│
├── src/
│   ├── data_collecting.py             # Collect data using Meteostat
│   ├── python_and_visualitation.ipynb # Python analysis
│   ├── SQL analysis.docx              # SQL queries
│   ├── collecting.docx
│   └── weather analystics Proccess Practice.pbix
│
└── README.md
```

---

## 📊 Workflow

```text
Weather API (Meteostat)
          │
          ▼
Data Collection (Python)
          │
          ▼
Data Cleaning & Preprocessing
          │
          ▼
CSV Dataset
          │
   ┌──────┴────────┐
   ▼               ▼
SQL Analysis   Python EDA
   │               │
   └──────┬────────┘
          ▼
 Power BI Dashboard
          │
          ▼
 Weather Analytics
```

---

##  Analysis Performed

### Python

- Data cleaning
- Missing value handling
- Duplicate detection
- Descriptive statistics
- Correlation analysis
- Line charts
- Bar charts

### SQL

- Average weather statistics
- Ideal weather day detection
- Muggy day analysis
- Typhoon condition detection
- Aggregate statistics

### Power BI

Interactive dashboard including:

- Temperature trends
- Rainfall analysis
- Pressure comparison
- Humidity visualization
- City comparison
- Dynamic filtering

---

##  Dataset

The final dataset contains weather observations collected from four cities.

Example attributes:

- date
- city
- tavg
- tmin
- tmax
- prcp
- snow
- wdir
- wspd
- pres
- tsun

---

##  How to Run

### Clone repository

```bash
git clone https://github.com/your-username/weather-forecasting.git
```

### Install dependencies

```bash
pip install pandas matplotlib meteostat
```

### Run data collection

```bash
python src/data_collecting.py
```

### Open notebook

```bash
jupyter notebook
```

Open

```
python_and_visualitation.ipynb
```

---

##  Dashboard

Power BI dashboard file:

```
weather analystics Proccess Practice.pbix
```

Open using Microsoft Power BI Desktop.

---

##  Sample Dashboard

> Add screenshots of your Power BI dashboard here.

Example:

```
images/dashboard.png
```

---

##  Future Improvements

- Build LSTM forecasting model
- Predict future temperatures
- Predict rainfall
- Deploy web dashboard
- Automate daily weather updates
- Create REST API

---

##  Authors

- Nguyen Ngoc Tan
- Tran Khoi Nguyen
- Tran Nhat Khang
- Nguyen Hoang Khang

FPT University

2025
