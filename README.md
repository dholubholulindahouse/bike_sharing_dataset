City Bike Demand Prediction Report

1. Introduction & Problem Statement
The objective of this project is to analyze and predict bike rental demand using the City Bike dataset from Kaggle. The dataset contains information about bike rentals along with weather conditions, time-based features, and user categories.
The problem is approached in two ways:
•	Regression Task: Predict the total number of bike rentals (count)
•	Classification Task: Predict whether demand is high or low based on a threshold (e.g., median demand)
•	threshold (e.g., median demand)
________________________________________
2. Dataset Overview
The dataset includes the following types of features:
•	Temporal Features: hour, day, month, year
•	Weather Features: temperature, atemp, humidity, windspeed
•	Categorical Features: season, weather condition, holiday, working day
•	Target Variables:
o	count (total rentals)
o	casual and registered (subcategories)
This dataset is suitable for understanding how external factors like time and weather influence bike usage patterns.
3. Approach
Phase 1: Exploratory Data Analysis (EDA) & PCA
•	Performed visualization and statistical analysis to understand trends and relationships.
•	Checked distributions of numerical features and correlations.
•	Applied PCA (Principal Component Analysis) on weather variables to reduce dimensionality and multicollinearity.
Phase 2: Regression Modeling
•	Built models to predict continuous demand (count)
•	Models used:
o	Linear Regression (baseline)
o	Decision Tree Regressor
•	Evaluated using:
o	RMSE (Root Mean Squared Error)
o	R² Score
Phase 3: Classification Modeling
•	Converted demand into binary labels:
o	High demand (1) if above median
o	Low demand (0) otherwise
•	Applied classification models such as Logistic Regression or tree-based classifiers
•	Evaluated using accuracy and classification metrics
________________________________________

4. EDA Insights
Bike demand is lowest in the early morning (around 3–5 AM), rises sharply during the morning commute (8–9 AM), and peaks again in the evening (4–6 PM) before declining. This creates a clear bimodal pattern driven by daily commuting.
Across seasons, demand is lowest in spring, highest in fall, and remains relatively strong during both summer and winter.
5. PCA Justification
During the analysis of the weather-related features, it became evident that temp and atemp were highly correlated (around 0.98), indicating a significant overlap in the information they provide.
To address this redundancy, PCA was applied after standardizing the variables. This approach reduced the dimensionality of the data, mitigated multicollinearity, and transformed the weather features into a set of more informative components. Overall, this led to a more stable model with improved predictive performance.
6. Model Comparison
Decision Tree outperformed Linear Regression as it captures nonlinear relationships better, resulting in lower RMSE and improved predictions.
7. Conclusion
Time of day and weather conditions are the most important factors influencing bike demand. Using PCA and tree-based models leads to better performance.
