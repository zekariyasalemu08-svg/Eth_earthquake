# Ethiopian Earhquake Analysis(2015-2025)
## Project Overview
This project analyses 10 years(2015-2025) of earthquake data from the USGS API. The dataset was extracted programmatically using python. It is then cleaned & transformed for analysis and used to identify reginal frequency patterns, yearly trends and magnitude depth distributions within Ethiopia.
## 💻Technologies used
- Python
- Pandas
- Matplotlib / Seaborn
- Requests
- Jupyter Notebook
## 📋Data processing steps
### API Extraction & Parameter Configuration

![API](/Images/parameters%202.PNG)

To retrieve relevant earthquake data, geographic and temporal boundaries were first defined:

- Minimum & maximum latitude and longitude (Ethiopia region)
- Start year and end year (10-year range)

These parameters were structured into a dictionary and used to send HTTP GET requests to the USGS Earthquake API. The API response was returned in JSON format.

To ensure complete coverage of the time range, data was fetched year-by-year and consolidated into a single dataset.
### 🏗️JSON Parsing & Data Structuring
The nested JSON response was transformed into a structured tabular format suitable for analysis. Relevant fields were extracted and converted into a Pandas DataFrame for further processing.

### 🛠️Data Cleaning & Transformation
Several preprocessing steps were performed to ensure data quality and analytical usability:
- Converted Unix timestamps to standard datetime format
Engineered additional time-based features (Year, Month, Day, Hour, Minute)
- Removed duplicate records
- Filtered out earthquakes occurring outside Ethiopian geographic boundaries
- Dropped non-analytical columns (net, status, tsunami, rms, dmin, gap, nst)

![Cleaning](/Images/cleaning%202.PNG)

These steps ensured that only relevant, clean, and geographically accurate seismic records were retained.


Finally the cleaned and processed dataset was exported as a CSV file for further analysis.
## 📂Data Standardization & Analytical Preparation
### ⚙️Magnitude Type Standardization
During exploratory analysis, two different magnitude types were identified in the dataset.
- Primary magnitude type: 347 records
- Secondary magnitude type: 23 records

Since consistent magnitude measurement is essential for valid comparative analysis, the minority magnitude type (23 records) was excluded to maintain uniformity across the dataset.
This ensured statistical integrity when calculating aggregated metrics such as mean and median magnitude.
### 📋Place Name Standardization
Inconsistencies were identified in location naming conventions (e.g., “Ādigrat” vs “Adigrat”), which could fragment grouping and aggregation results.

To resolve this:
- Text normalization was performed
- Special characters were standardized
- Duplicate semantic locations were unified under consistent naming
This prevented artificial duplication of geographic entities during aggregation.
### 🗺️Area Feature Engineering
The original dataset included location descriptions such as:
- “61km NE of Adigrat”
- “31km ENE of Adigrat”

To enable meaningful geographic grouping, a new categorical feature named Area was created.
This transformation:
- Extracted the core city/location name
- Standardized variations into a unified regional label (e.g., “Adigrat Area”)

This step converted descriptive location strings into analytically useful categorical variables.

![Area Feature](/Images/area.PNG)

### 🖥️Aggregation & Regional Analysis
Using the groupby() function in Pandas, earthquake data was aggregated by Area to compute:
- Count of earthquakes
- Minimum magnitude
- Maximum magnitude
- Mean magnitude
- Median magnitude

This enabled comparative regional seismic activity analysis across Ethiopia.

The refined dataset with Standardized magnitude type, Cleaned and unified place names, Engineered Area column,
Aggregated regional metrics was exported as a CSV file for visualization and further analysis.
## 🗺️Regional (Area) Analysis
To understand geographic distribution patterns, earthquake data was aggregated by the engineered Area variable. The following analyses were performed:
### Earthquake Frequency by Area
- A bar chart was created to visualize the number of earthquake occurrences per area, highlighting regions with the highest seismic concentration.

This analysis revealed a geographically skewed distribution, with a small number of areas accounting for the majority of recorded events.

![freq by area](/Images/Frequency%20per%20Area.png)

### Magnitude Distribution
A histogram was plotted using the standardized magnitude type after cleaning inconsistencies in magnitude measurements.

![Hist](/Images/Mag%20dist%20histogram.png)

📌 Key Insights

- Most earthquakes fall within the moderate magnitude range (around 4.0–5.0).
- Higher magnitude events (above 5.0) are none.

💡 Interpretation
- This suggests that seismic activity in the study region is dominated by moderate but frequent earthquakes, with fewer extreme events. 
- This pattern is typical of tectonically active regions with consistent crustal stress release.

### 📆Yearly Trend by Area
A pivot table was generated with:
- Index: Area
- Columns: Year
- Values: Count of earthquake events

Then turned it into a Heat map visualisation.

![Heat map](/Images/output.png)

📌 Key Insights

- Certain areas consistently show higher earthquake frequency.
- Some years (notably recent ones) display increased seismic activity.

### 📊Depth Distribution

A histogram (with KDE overlay) was used to visualize the distribution of earthquake depths.

📌 Key Insights

- The majority of earthquakes occur within a relatively narrow depth range.
- Extreme deep earthquakes are uncommon.
- Depth variation across regions was minimal, indicating relatively consistent crustal seismic characteristics.

![depth dist](/Images/Depth%20distribution.png)

💡 Interpretation

- The results suggest that earthquakes in the study region are predominantly shallow to mid-crustal events, which is typical for tectonically active rift environments.
- Unlike frequency and magnitude, depth did not show strong regional variation, indicating that spatial differences in seismicity are driven more by occurrence frequency than depth differences


## Temporal (Time-Based) Analysis
To understand seismic activity trends over time, earthquake frequency was analyzed at both yearly and monthly levels.
### 📆Yearly Earthquake Frequency
A time-series aggregation was performed to compute the total number of earthquakes per year.

![Yearly frequency](/Images/Yearly%20line%20chart.png)

This revealed a noticeable spike in recorded events during 2024 and 2025, significantly higher compared to previous years in the dataset.
- This observation prompted deeper temporal investigation.
### 📊Monthly Breakdown of High-Activity Years
To better understand the surge in 2024 and 2025, a more granular monthly analysis was conducted.

![monthly 2024](/Images/Monthly%20for%202024.png)
![monthly 2025](/Images/Monthly%20for%202025.png)

👉The monthly breakdown revealed:
- Concentrated activity during specific periods
- Uneven distribution across months
- Clear clustering rather than uniform increase











