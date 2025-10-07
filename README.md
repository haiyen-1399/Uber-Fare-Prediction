# 🚕 Uber Fare Prediction

This project focuses on building and comparing machine learning models to accurately predict **Uber ride fares** in New York City based on various spatial and temporal features.

---

## 📝 Project Overview

The objective was to solve a **regression problem** by predicting the `fare_amount` using historical trip data. The approach involved extensive feature engineering to transform raw trip data (pickup/dropoff coordinates and timestamps) into meaningful predictors.

### Key Highlights & Insights
* **Data Preparation:** The initial dataset of approximately 200,000 trips underwent cleaning.
* **Feature Engineering is Crucial:** New features were engineered from the raw data to capture critical information:
    * **Trip Distance:** Calculated using the **Haversine formula**.
    * **Time-Based Features:** Extracted **hour**, **weekday**, **month**, and **year** from the timestamp.
    * **Holiday Flag:** A binary flag (`is_holiday`) was created to account for U.S. national holidays.
* **Geospatial Analysis and Mapping:** Geographic data was visualized using tools like **geopandas** to analyze trip concentration and fare distribution.
    * **Geographic Insights:** Most trips are heavily concentrated in the **Manhattan** area. The two zones outside Manhattan with a high number of trips correspond to **JFK and LGA airports**. The feature engineering strategy isolates Manhattan and the two airports into individual zones, while grouping all other zones by borough. Within Manhattan, **outer zones tend to have a higher median fare** amount than inner zones.
    * **Temporal Insights:** The median fare varies by day of the week, with **lower fares observed on Mondays and Tuesdays**. Fares also tend to be **higher during late-night or early-morning hours**.
* **Model Selection Insight:** Performance analysis demonstrated that non-linear ensemble methods significantly outperform linear models, confirming that fare pricing is a complex function of multiple, interacting features.

---

## 📈 Results: Best Models & Performance

Multiple regression models were tested, including Linear Regression, Decision Tree, Random Forest, Gradient Boosting, and XGBoost. The ensemble methods, particularly tree-based boosters, yielded the most accurate predictions.

| Model | MSE | RMSE | MAE | R² |
| :--- | :--- | :--- | :--- | :--- |
| **XGBoost Regressor (Best)** | **14.333819** | **3.786003** | **1.935738** | **0.8366543** |
| Gradient Boosting | 14.485337 | 3.805961 | 1.975233 | 0.8349272 |
| RandomForest | 15.293546 | 3.910696 | 2.029393 | 0.8257170 |
| LinearRegression | 17.298215 | 4.159112 | 2.203268 | 0.8028721 |
| DecisionTree (Worst) | 27.692322 | 5.262349 | 2.699649 | 0.684423 |

* **Best Model:** The **XGBoost Regressor** achieved the best results with an R² of **0.837** and the lowest error metrics across the board. The **MAE of 1.94** signifies that, on average, the predicted fare was off by approximately **$1.94**.
* **Worst Model:** The **Decision Tree** model performed the worst, with a poor R² of 0.684, suggesting it overfit the training data and generalized poorly to the test set.

---

## 🚀 Next Steps

To further enhance the model's accuracy, robustness, and utility, the following steps are planned:

* **Validate & check residuals:** Use cross-validation and analyze prediction errors.
* **Enhance features:** Refine distance, time, holiday, and zone features; consider interactions between the features.
* **Hyperparameter tuning:** Optimize `max_depth`, `learning_rate`, `n_estimators`, etc.
* **Try alternative models:** Explore LightGBM or CatBoost; optionally ensemble models.
* **Interpret & explain:** Use SHAP or partial dependence plots to understand feature impact.
* **Business insights:** Use model results for fare strategy, peak hours, and zone planning.