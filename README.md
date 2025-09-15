# world-gdp-analytics
A Power BI dashboard analyzing  the world GDP and GDP Per Capita across different years.


# 🌍 World GDP Analytics – Power BI Dashboard

This project, **World GDP Analytics**, is a Power BI dashboard that visualizes key economic indicators such as **GDP**, **GDP per capita**, and **Population** across countries. It leverages a combination of **live data from World Bank APIs** and a **local CSV file** to analyze and compare economic trends globally.

---

## 📊 Dashboard Features

- Interactive country-wise economic comparison
- Time-series analysis of GDP indicators
- KPI cards, slicers, and filters for deep data exploration
- Clean, user-friendly layout with separate Overview and MetaData pages

---

## 📁 Data Sources

### 🔹 1. **World Bank APIs** (Live Connections)

The following endpoints are used to fetch real-time data:

| API Purpose         | URL |
|---------------------|-----|
| Country List        | (https://api.worldbank.org/v2/country/all?format=JSON&per_page=500) |
| Population Metadata | (https://api.worldbank.org/v2/sources/2/series/SP.POP.TOTL/metadata?format=JSON) |
| GDP Metadata        |(https://api.worldbank.org/v2/sources/2/series/NY.GDP.MKTP.KD/metadata?format=JSON) |
| GDP Per Capita      | (https://api.worldbank.org/v2/sources/2/series/NY.GDP.PCAP.KD/metadata?format=JSON) |

> ✅ No API key required – all data is publicly available via the World Bank Open Data portal.

---

### 🔹 2. **Local CSV File**

- `countries-indicators.csv`  
  This file contains historical economic data such as GDP, population, and GDP per capita for multiple countries over time. It complements the API data for offline analysis.

---

## 🧠 Key Insights Delivered

- 🏦 Economic performance by GDP & GDP per capita
- 🌐 Global population trends and regional distribution
- 📊 Correlation of population with GDP growth
- 📅 Long-term trends from 2010 onward

---

## ⚙️ Power BI Techniques Used

- ✅ Web & file data connections
- ✅ DAX Measures for custom aggregations
- ✅ Power Query for transformations
- ✅ Relationships between datasets (country code, years)
- ✅ Responsive design with bookmarks and tabs
- ✅ Metadata page with detailed API documentation

---
