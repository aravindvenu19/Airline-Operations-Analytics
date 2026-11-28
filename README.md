Airline Operations Analytics – Power BI

Project Overview
An interactive Power BI dashboard designed to analyse airline operations at King Abdulaziz International Airport (KAIA). The project explores flight activity, airline performance, route patterns, flight durations, pricing and carbon source values.

Dataset
- Source: [King Abdulaziz Airport (KAIA) Flight Operations – Kaggle](https://www.kaggle.com/datasets/saudidata2030/king-abdulaziz-airport-kaia-flight-operations)
- Records: 1,810 flight records
- Airlines: 53
- Airports: 56
- Aircraft models: 19
- Period: April–September 2026

Data Model
The project uses a Star Schema consisting of:
- Fact_Flights
- Dim_Airline
- Dim_Airport
- Dim_Date
- Dim_Aircraft

Dashboard Pages

1. Flight Operations Overview
Provides an overview of flight activity, including total flights, airlines, airports, aircraft, monthly trends, arrival and departure distribution, weekday activity and leading airlines.

2. Airline & Route Analysis
Explores airline performance, route distribution, flight duration, transit duration and eco-price patterns. Includes a Decomposition Tree for interactive analysis.

3. Aircraft & Sustainability
Examines aircraft-related carbon source values, direct and transit flights, and Key Influencers to explore factors associated with carbon values.

Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Star Schema

Key Features
- Interactive date slicers
- Three-page dashboard with page navigation
- KPI cards and data visualizations
- Decomposition Tree
- Key Influencers visual
- DAX measures for operational analysis

Project Files
- Power BI report (`.pbix`)
- Dashboard screenshots

Disclaimer
The carbon figures are presented using the source dataset's carbon value field. Their measurement methodology and interpretation have not been independently verified.
