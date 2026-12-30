Kolkata Air Quality: A Statistical Investigation (2024–2025)
Project Overview
Air pollution is a significant environmental concern in rapidly urbanising cities. This project investigates particulate matter pollution in Kolkata, West Bengal, using statistical methods and Python.
The study analyses PM2.5 and PM10 concentrations recorded at seven air quality monitoring stations over the period 2024–2025. It explores differences in pollution levels across monitoring locations, temporal variations, and the relationship between the two particulate pollutants.
The objective is to apply statistical techniques to real-world environmental data and understand how data analysis can contribute to environmental research.
Research Objectives
Examine PM2.5 and PM10 concentration patterns across seven monitoring stations in Kolkata.
Compare average particulate matter concentrations between monitoring locations.
Measure the variability of pollutant concentrations using standard deviation and coefficient of variation.
Investigate the relationship between PM2.5 and PM10 using Pearson's and Spearman's correlation coefficients.
Examine monthly and annual variations in particulate matter concentrations during 2024 and 2025.
Present the findings through statistical tables and visualisations.
Dataset Description
The dataset consists of air quality observations collected from seven monitoring stations in Kolkata.
Parameter
Description
Study area
Kolkata, West Bengal, India
Study period
January 2024 – December 2025
Monitoring stations
7
Total observations
491,232
Observations per station
70,176
Recording frequency
15 minutes
Primary variables
PM2.5 and PM10
Data format
CSV

Monitoring Stations
Ballygunge
Bidhannagar
Fort William
Jadavpur
Rabindra Bharati University
Rabindra Sarobar
Victoria
The dataset was combined from seven station-wise CSV files. Duplicate records were checked, timestamps were standardised to Indian Standard Time (IST), and observations outside the selected study period were excluded.
Missing values were retained as missing rather than replaced with arbitrary values.
Tools and Technologies
Python – Data analysis and computation
Pandas – Data manipulation and cleaning
NumPy – Numerical operations
Matplotlib – Data visualisation
Seaborn – Statistical visualisation
SciPy – Statistical calculations
Jupyter Notebook / VS Code – Development environment
Statistical Methods
The following techniques were used:
Method
Purpose
Arithmetic Mean
Calculate average pollutant concentrations
Median
Examine the central tendency of the data
Standard Deviation
Measure dispersion
Coefficient of Variation
Compare relative variability across stations
Pearson Correlation
Examine linear association between PM2.5 and PM10
Spearman Correlation
Examine monotonic association between pollutants
Monthly and Annual Aggregation
Investigate temporal variations

Visualisations
The project includes the following graphs:
Station-wise average PM2.5 concentration.
Monthly variation in PM2.5 concentration.
Monthly variation in PM10 concentration.
Distribution of PM2.5 concentrations across monitoring stations using boxplots.
Station-wise correlation heatmap between PM2.5 and PM10.
These visualisations help identify differences between monitoring stations, temporal patterns, variability and relationships between pollutants.
Key Findings
Jadavpur recorded the highest average PM2.5 concentration among the seven monitoring stations in the initial station-wise analysis.
Rabindra Sarobar recorded the lowest average PM2.5 concentration in the initial station-wise analysis.
The coefficient of variation indicated differences in the relative variability of particulate matter concentrations across stations.
Pearson and Spearman correlation analyses indicated a strong positive association between PM2.5 and PM10.
Monthly analysis was used to examine changes in particulate matter concentrations throughout the study period.
.
Project Structure
kolkata-air-quality-analysis/
│
├── analysis.ipynb
│
├── graphs/
│   ├── monthly_pm25_trend.png
│   ├── monthly_pm10_trend.png
│   ├── pm25_station_boxplot.png
│   └── pm25_pm10_correlation_heatmap.png
│
├── report/
│   └── Kolkata_Air_Quality_Report.pdf
│
├── requirements.txt
│
└── README.md
Limitations
The analysis is restricted to seven monitoring stations and may not represent every location in Kolkata.
Some pollutant measurements contain missing observations.
The study focuses primarily on PM2.5 and PM10.
Correlation indicates association and does not establish causation.
The observational nature of the dataset does not allow definitive conclusions about the causes of pollution variations.
Conclusion
This project demonstrates the application of statistical techniques and Python programming to environmental data analysis. By examining particulate matter concentrations across seven monitoring stations, the study provides an overview of spatial differences, temporal variations and associations between PM2.5 and PM10 in Kolkata.
The project also highlights how statistical computing and data visualisation can be used to investigate real-world environmental problems.
Author
Kulsum Shahid
Undergraduate Statistics Student
Acknowledgements and Data Source
Air quality monitoring data from the West Bengal Pollution Control Board (WBPCB) monitoring stations.
The dataset is used for academic and educational analysis. Please refer to the original data provider for data access and usage conditions.
