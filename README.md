# 🚆 Railway Operations & Predictive Maintenance Analytics

An end-to-end data analytics project that analyzes railway operational, maintenance, sensor, failure, and risk data to identify high-risk trains, maintenance requirements, operational patterns, and factors associated with railway risk.

---

## 📌 Project Overview

Railway operators need to continuously monitor train condition, component wear, sensor health, maintenance schedules, delays, and failure patterns.

This project uses **Python, Pandas, Matplotlib, Seaborn, Excel, and Power BI** to transform raw railway data into actionable operational insights.

The project follows a complete analytics workflow:

```text
Raw Excel Data
      ↓
Data Cleaning
      ↓
Data Transformation
      ↓
Exploratory Data Analysis
      ↓
Risk & Maintenance Analysis
      ↓
Power BI Dashboard
      ↓
Business Insights & Recommendations

🎯 Business Objectives

The main objectives of this project are to:

Analyze railway operational data.
Identify high-risk and critical-risk trains.
Analyze railway failure patterns.
Identify trains requiring maintenance.
Study the relationship between train age and risk.
Analyze component wear and operational risk.
Analyze sensor health and risk.
Study delays and environmental conditions.
Compare operational risk across regions and train types.
Build an interactive Power BI dashboard for decision-making.
---


#🗂️ Dataset

The dataset contains railway train operational, environmental, maintenance, sensor, failure, and risk information.

Main Features
Column	Description
train_id	Unique train identifier
region	Railway operating region
season	Operating season
train_type	Type/category of train
train_age_years	Age of train in years
average_speed_kmph	Average train speed
distance_travelled_km	Distance travelled
ambient_temperature_c	Ambient temperature
humidity_percent	Humidity percentage
rainfall_mm	Rainfall measurement
wheel_wear_percent	Wheel wear percentage
track_vibration_level	Track vibration level
rail_wear_mm	Rail wear measurement
bearing_temperature_c	Bearing temperature
axle_temperature_c	Axle temperature
brake_pad_wear_percent	Brake pad wear percentage
brake_pressure_psi	Brake pressure
battery_voltage	Battery voltage
last_maintenance_days	Days since last maintenance
sensor_health_index	Sensor health score
inspection_score	Inspection score
delay_minutes	Train delay
failure_type	Type of failure
maintenance_required	Whether maintenance is required
failure_severity	Failure severity
risk_score	Operational risk score


#🏗️ Project Structure
Railway-Operations-Analytics/
│
├── data/
│   └── railway_data.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_data_transformation.ipynb
│   ├── 03_eda.ipynb
│   └── 04_risk_maintenance_analysis.ipynb
│
├── outputs/
│   ├── charts/
│   │   ├── failure_distribution.png
│   │   ├── risk_distribution.png
│   │   ├── regional_risk.png
│   │   ├── maintenance_vs_risk.png
│   │   ├── wear_vs_risk.png
│   │   ├── rainfall_vs_delay.png
│   │   └── correlation_heatmap.png
│   │
│   ├── cleaned_railway_data.csv
│   ├── railway_analysis_dataset.csv
│   └── high_risk_trains.csv
│
├── dashboard/
│   └── railway_dashboard.pbix
│
├── README.md
├── requirements.txt

#🔄 Project Workflow
#1️⃣ Data Collection

The raw railway dataset is provided in Excel format:

data/railway_data.xlsx

The dataset contains operational, environmental, maintenance, sensor, failure, and risk information.

#2️⃣ Data Cleaning

Notebook:

notebooks/01_data_cleaning.ipynb
Cleaning steps
Loaded Excel dataset using Pandas.
Standardized column names.
Checked dataset dimensions.
Checked duplicate records.
Checked missing values.
Validated data types.
Converted numerical columns to appropriate numeric types.
Standardized categorical values.
Checked invalid numerical ranges.
Handled missing values.
Exported the cleaned dataset.
Output
outputs/cleaned_railway_data.csv

#3️⃣ Data Transformation

Notebook:

notebooks/02_data_transformation.ipynb

Feature engineering was performed to create additional analytical variables.

Train Age Group
0–5 Years
6–10 Years
11–15 Years
15+ Years
Risk Category
Low
Medium
High
Critical
Maintenance Status
Recently Maintained
Due Soon
Due
Overdue
Delay Category
On Time
Minor Delay
Moderate Delay
Major Delay
Additional Features
average_wear_percent
temperature_difference
Output
outputs/railway_analysis_dataset.csv

#4️⃣ Exploratory Data Analysis

Notebook:

notebooks/03_eda.ipynb

EDA was performed to understand railway operational and maintenance patterns.

Analysis Areas
Overall railway operations
Train type analysis
Regional analysis
Seasonal analysis
Delay analysis
Failure analysis
Maintenance analysis
Risk analysis
Train age analysis
Component wear analysis
Sensor analysis
Correlation analysis

#📊 Key EDA Questions

The analysis attempts to answer questions such as:

Operations
How many trains are in the dataset?
What is the average train speed?
What is the average delay?
Which region has the highest risk?
Which train type has the highest risk?
Maintenance
How many trains require maintenance?
Which trains are overdue for maintenance?
Does maintenance status relate to risk?
Does train age relate to maintenance requirements?
Failure
What are the most common failure types?
Which failure types have higher risk scores?
What is the distribution of failure severity?
Which regions have more failures?
Risk
How many trains are high-risk?
How many trains are critical-risk?
Which factors are associated with risk?
Does component wear relate to risk?
Does sensor health relate to risk?
Environment
Does rainfall relate to train delays?
Does season affect railway risk?
How do environmental conditions vary across regions?

#5️⃣ Risk & Maintenance Analysis

Notebook:

notebooks/04_risk_maintenance_analysis.ipynb

This stage focuses on identifying trains that may require operational attention.

High-Risk Analysis

Trains are categorized into:

Low
Medium
High
Critical

The analysis identifies:

High-risk trains
Critical-risk trains
High-risk regions
High-risk train types
High-risk failure types
Maintenance-related risk patterns
Output
outputs/high_risk_trains.csv

This file contains the highest-risk trains and their operational characteristics.

#📊 Power BI Dashboard

The final analytical dataset:

outputs/railway_analysis_dataset.csv

is imported into Power BI to create an interactive dashboard.

#📈 Dashboard Pages
Page 1 — Executive Overview
KPIs
Total Trains
Average Risk Score
High-Risk Trains
Critical-Risk Trains
Maintenance Required
Average Delay
Total Distance
Average Speed
Visualizations
Risk Distribution
Risk by Region
Risk by Train Type
Filters
Region
Season
Train Type
Risk Category
Maintenance Required
⚠️ Page 2 — Risk & Maintenance Analysis
KPIs
High-Risk Trains
Critical-Risk Trains
Maintenance Required
Average Wear
Average Sensor Health
Average Inspection Score
Visualizations
Maintenance Status
Average Risk by Train Age
Wear vs Risk
Sensor Health vs Risk
High-Risk Train Table
High-Risk Train Table

The table contains:

Train ID
Region
Train Type
Train Age
Risk Score
Risk Category
Failure Type
Failure Severity
Maintenance Required
Last Maintenance
Delay
Sensor Health
🚨 Page 3 — Operations & Failure Analysis
KPIs
Average Delay
Total Distance
Average Speed
Average Risk Score
Visualizations
Failure Type Distribution
Failure Severity
Rainfall vs Delay
Average Delay by Region
Average Delay by Season

#📌 Key Business Insights

The project is designed to identify insights such as:

Regions with higher operational risk.
Train types associated with higher risk.
Trains requiring immediate maintenance attention.
Relationship between train age and risk.
Relationship between component wear and risk.
Relationship between sensor health and operational risk.
Common railway failure types.
Failure severity patterns.
Regions with higher average delays.
Potential relationship between rainfall and delays.

Note: Actual findings should be reported from the analysis results rather than assumed beforehand.

#💡 Business Recommendations

Based on the analytical findings, railway operators can consider:

1. Prioritize High-Risk Trains

High and critical-risk trains can be prioritized for inspection and maintenance.

2. Monitor Component Wear

Regularly monitor:

Wheel Wear
Rail Wear
Brake Pad Wear
Track Vibration
Bearing Temperature
Axle Temperature
3. Improve Preventive Maintenance

Trains approaching or exceeding maintenance intervals can be prioritized for inspection.

4. Monitor Sensor Health

Low sensor health scores can be investigated to improve reliability of condition-monitoring systems.

5. Analyze Delay Drivers

Environmental and operational variables can be monitored to understand factors contributing to delays.

6. Region-Based Monitoring

Regions with consistently higher risk, delays, or failures can receive additional operational attention.

#🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Excel
Power BI
Jupyter Notebook
Git
GitHub

#📦 Python Libraries

The project uses:

pandas
numpy
openpyxl
matplotlib
seaborn
jupyter
scikit-learn

#🚀 How to Run the Project
Step 1 — Clone the repository
git clone <your-github-repository-url>
Step 2 — Navigate to the project
cd Railway-Operations-Analytics
Step 3 — Create a virtual environment
python -m venv venv
Windows
venv\Scripts\activate
macOS/Linux
source venv/bin/activate
Step 4 — Install dependencies
pip install -r requirements.txt
Step 5 — Start Jupyter Notebook
jupyter notebook
Step 6 — Run notebooks in order
01_data_cleaning.ipynb
        ↓
02_data_transformation.ipynb
        ↓
03_eda.ipynb
        ↓
04_risk_maintenance_analysis.ipynb
Step 7 — Open Power BI

Open:

dashboard/railway_dashboard.pbix

If necessary, refresh the data source after generating:

outputs/railway_analysis_dataset.csv
#📂 Outputs

The project generates:

cleaned_railway_data.csv

Cleaned dataset used for further analysis.

railway_analysis_dataset.csv

Final feature-engineered dataset used for Power BI.

high_risk_trains.csv

List of high-risk trains requiring attention.

charts/

Contains exported EDA visualizations.

#🎓 Skills Demonstrated

This project demonstrates practical skills in:

Python
Pandas
NumPy
Data Cleaning
Data Transformation
Feature Engineering
Data Analysis
Exploratory Data Analysis
Descriptive Statistics
Correlation Analysis
Risk Analysis
Failure Analysis
Maintenance Analysis
Data Visualization
Matplotlib
Seaborn
Power BI
Business Intelligence
KPI Development
Interactive Dashboards
Slicers and Filters
DAX Measures
Business Reporting
Data Science
Feature Engineering
Risk Classification
Predictive Maintenance Analytics


#📊 Project Architecture
                ┌─────────────────────┐
                │   Railway csv     │
                │       Dataset       │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │    Data Cleaning    │
                │      Pandas         │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Data Transformation │
                │ Feature Engineering │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │        EDA          │
                │ Matplotlib/Seaborn  │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Risk & Maintenance  │
                │      Analysis       │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │     Power BI        │
                │    Dashboard        │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Business Insights   │
                │ & Recommendations   │
                └─────────────────────┘
#👨‍💻 Author

Rohan Pawar

Areas of Interest
Data Analytics
Data Science
Machine Learning
Business Intelligence
Predictive Analytics


#⭐ Project Highlights
✔ End-to-end Data Analytics Project
✔ Real-world Railway Operations Dataset
✔ Python-based Data Cleaning
✔ Feature Engineering
✔ Exploratory Data Analysis
✔ Risk & Maintenance Analytics
✔ Power BI Dashboard
✔ Business Insights
✔ High-Risk Train Identification


#📌 Future Improvements

Potential future enhancements include:

Machine learning model for risk prediction.
Predictive maintenance classification.
Failure prediction.
Automated Power BI data refresh.
Real-time railway sensor monitoring.
Streamlit-based analytics application.
Anomaly detection for unusual sensor readings.
