This project ranks 45 of the Premier League's greatest strikers and wingers using a combination of statistical analysis, machine learning, and data visualization.

Dataset: 
The dataset includes key performance metrics such as goals, assists, appearances, shots taken, EPL wins, and Ballon d'Or nominations.
Created manually in Excel with built-in data validation to ensure realistic entries and limited to attackers only.
A points-based system was designed in Excel to rank players by assigning weighted scores to:
Individual statistics (heavily weighted)
Team performance (less weighted)

Awards and achievements 

Exported as `Best in EPL.csv` for further analysis and model training in Python.

Machine Learning
An XGBoost regression model was trained to predict total points based on player stats. The model learned its own scoring system and was compared against the manually created point system. In 5-fold cross-validation it reaches R² 0.67 (average error about 17 points); with 45 players, treat it as a demonstration.

Model Interpretability
SHAP values were used to interpret model predictions and understand the contribution of each feature.
Compared with feature importance (F-score) to evaluate which method better explained player value.
SHAP proved more insightful by emphasizing impactful variables like Top 10 Ballon d'Or placements and Goals per Game, rather than raw goal totals.

A heatmap was created to explore factors most associated with being nominated for the ballon d'or which were goals, assists, and winning the Premier League.

Used Power BI to perform basic EDA, including:
A histogram of goals scored (with intervals defined using DAX)
A Goals vs. Conversion Rate bar chart showing a positive correlation

Tools Used
Excel: Data collection, cleaning, validation, and initial analysis
Python (Pandas, XGBoost, SHAP, Seaborn, Matplotlib): Model training and visualization
Power BI: Exploratory data analysis and interactive dashboards
