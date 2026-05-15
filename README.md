# Impact of Extreme Weather on NFL Offensive Performance

## Overview

This project explores how extreme weather conditions impact offensive performance in NFL games from the 2016–2025 seasons. The analysis combines National Weather Service (NWS) weather data with NFL play-by-play statistics to investigate whether offensive productivity, efficiency, playcalling tendencies, and discipline are affected by adverse weather.

The project also evaluates whether weather metrics provide meaningful predictive power when incorporated into machine learning models for offensive performance.

---

## Research Questions

* How does extreme weather impact NFL offensive performance?
* Is offensive productivity or efficiency hurt or helped by certain weather conditions?
* Does offensive playcalling change significantly due to weather?
* Do NFL offenses become less disciplined in adverse conditions?

---

## Motivations

* Opportunity to confirm or dispel common assumptions about weather and football.
* Provide insight into potential game trends that coaches may utilize in game planning.
* Explore whether weather has predictive value in NFL offensive analytics.

---

## Data Sources

### Weather Data

Weather data was collected using National Weather Service (NWS) observations from 7 NFL stadium locations between 2016–2025.

#### Stadiums Included

* Chicago (CHI)
* Green Bay (GB)
* Washington (WSH)
* Cleveland (CLE)
* Miami (MIA)
* Jacksonville (JAX)
* Buffalo (BUF)

#### Collection Details

* Weather observations collected in 1-hour intervals.
* Stadium weather merged with NFL schedules and game data.

#### Relevant Weather Features

* Ambient Temperature
* Wind Speed
* Wind Gusts
* Humidity
* Precipitation
* Wet Bulb Globe Temperature (WBGT)

### NFL Performance Data

NFL data was collected using the `nflreadpy` API in Python.

#### Process

* Pulled play-by-play data from 2016–2025 seasons.
* Aggregated play-by-play data into game-level team statistics.
* Merged team performance data with weather data using `game_id`.

#### Final Dataset

* Total Games: 558
* Total Rows: 1116

---

## Methodology

### Data Pipeline

1. Merge stadium weather data into a single dataset.
2. Pull NFL schedules from 2016–2025.
3. Filter weather observations to game dates.
4. Aggregate play-by-play data into game-level team metrics.
5. Merge weather and NFL datasets on `game_id`.
6. Perform extensive cleaning and preprocessing.
7. Conduct exploratory data analysis (EDA).
8. Define weather categories and statistical testing groups.
9. Evaluate predictive modeling approaches.

---

## Weather Categories

### Ideal Conditions

Games must satisfy ALL of the following:

* 50°F ≤ Average Temperature ≤ 75°F
* Average Wind ≤ 10 mph
* Average Wind Gust ≤ 18 mph
* Average WBGT ≤ 80°F

### Extreme Conditions

Games satisfy ONE of the following:

* Average Temperature ≤ 32°F
* Average Wind ≥ 15 mph AND Average Wind Gust ≥ 25 mph
* Average WBGT ≥ 85°F

---

## Relevant NFL Metrics

The following offensive performance metrics were analyzed:

* Points Scored
* Total Yards
* Yards Per Attempt (YPA)
* Pass Rate
* Passing TDs
* Rush Yards
* Completion Percentage
* Turnovers
* Penalties

---

## Statistical Testing

### Test Used

* Independent Two-Sample T-Test

### Primary Comparison

* Ideal Weather vs. Extreme Weather

### Additional Comparisons

* Cold vs. Mild Conditions
* Windy vs. Calm Conditions
* Hot vs. Comfortable Conditions
* Team-specific analyses

---

# Key Findings

## Ideal vs. Extreme Weather

### Significant Results

* Completion percentage significantly decreases in extreme weather.
* Yards per attempt significantly decreases in extreme weather.

### Non-Significant Trends

* Points scored trends lower in extreme weather.
* Rush attempts slightly increase in extreme weather.
* Turnovers slightly increase in extreme weather.

### Main Takeaway

Extreme weather impacts offensive efficiency more than overall offensive volume.

---

## Cold Weather Effects

### Significant Results

* Completion percentage decreases in cold conditions.
* Penalties decrease significantly in cold games.

### Trends

* Yards per attempt trends lower in cold weather.
* Rush attempts trend slightly higher.

### Main Takeaway

Cold weather appears to reduce passing efficiency while encouraging slightly more conservative football.

---

## Heat Stress Effects

### Significant Results

* Completion percentage improves in high heat conditions.
* Rush attempts decrease in hot games.
* Penalties increase in hot conditions.

### Main Takeaway

Heat appears to influence offensive style differently than cold or wind, with offenses leaning slightly more toward passing efficiency.

---

## Wind Effects

### Significant Results

* Completion percentage decreases in windy games.
* Yards per attempt decreases significantly in windy games.

### Main Takeaway

Wind showed some of the clearest negative impacts on passing efficiency.

---

## Team-Level Results

Team-specific analyses were conducted for:

* Chicago Bears (CHI)
* Green Bay Packers (GB)
* Buffalo Bills (BUF)

### Notable Findings

#### Buffalo Bills

Buffalo showed the strongest weather-related effects:

* Significant drop in points scored.
* Significant decline in completion percentage.
* Significant decline in yards per attempt.

### Main Takeaway

Certain teams may be more sensitive to extreme weather than league-wide averages suggest.

---

# Predictive Modeling

## Goal

Evaluate whether weather variables improve machine learning models designed to predict offensive performance.

---

## Models Used

* Simple Linear Regression
* Ridge Regression
* Random Forest Regressor
* XGBoost Regressor

### Hyperparameter Tuning

* Randomized 5-Fold Cross-Validation

---

## Feature Selection

Recursive Feature Elimination (RFE) was used with a Random Forest estimator.

### Selected NFL Features

* Total Yards
* Yards Per Attempt (YPA)
* Pass Rate
* Passing TDs
* Rushing Yards

### Weather Features

* Average Temperature
* Average Wind
* Average Wind Gust
* Average Rainfall
* Average Humidity

### Interaction Terms

* Temperature × Wind
* Temperature × Rain
* Wind × Rain

---

## Modeling Results

### General Findings

* Random Forest and XGBoost performed best overall.
* Adding weather features slightly improved predictive performance.
* Weather metrics provided measurable but limited predictive power.

### Best Performing Model

XGBoost with weather features achieved the best overall test performance.

---

# Technologies Used

## Languages

* Python

## Libraries

* pandas
* numpy
* scipy
* scikit-learn
* xgboost
* matplotlib
* nflreadpy

---

# Limitations

* Data collected from only 7 of 32 NFL stadiums.
* Certain teams were overrepresented in the dataset.
* Difficult to quantify the effect of teams traveling into adverse climates.
* Roster turnover across seasons introduces variability.

---

# Future Work

* Expand data collection to additional NFL stadiums.
* Include dome vs. outdoor stadium analysis.
* Explore player-level and position-level effects.
* Investigate additional interaction terms.
* Evaluate more advanced predictive modeling approaches.

---

# Conclusions

## Main Takeaways

* Weather impacts several important offensive efficiency metrics.
* Passing efficiency is especially sensitive to extreme weather conditions.
* Wind appears to have one of the strongest negative impacts on offenses.
* NFL offenses are generally resilient despite adverse weather.
* Weather features provide only modest improvements in predictive modeling.

---

# Author

Matthew Kilmer

Southern Connecticut State University
B.S. Data Science | Mathematics Minor

---

# Acknowledgements

* National Weather Service (NWS)
* nflreadpy
* Southern Connecticut State University
