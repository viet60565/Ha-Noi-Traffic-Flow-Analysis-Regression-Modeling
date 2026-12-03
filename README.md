# Hanoi Traffic Flow Analysis & Regression Modeling

## 1. Project Overview

This project explores and analyzes simulated traffic data at Nga Tu So Intersection in Hanoi using Python and machine learning techniques.

The project focuses on understanding traffic characteristics, exploring relationships between traffic-related variables, preparing aggregated data, and experimenting with regression models to estimate vehicle volume.

**Project objectives:**
- Explore the structure and characteristics of the traffic dataset.
- Perform exploratory data analysis (EDA) and statistical analysis.
- Visualize traffic patterns and relationships between variables.
- Aggregate traffic observations and prepare features for regression modeling.
- Develop and evaluate regression models.
- Experiment with Gradient Boosting hyperparameters.

## 2. Dataset Description

**Dataset:** [Nga Tu So Intersection Traffic Dataset](https://www.kaggle.com/datasets/egglover05/nga-tu-so-intersection-traffic-dataset)  
**Source:** Kaggle  
**Dataset author:** egglover05  
**Data type:** Simulated traffic data

The dataset contains vehicle-level observations from a simulated mixed-traffic environment at Nga Tu So Intersection in Hanoi. It includes information about simulation time, vehicle identifiers, geographic positions, vehicle speed, streets, lanes, vehicle types, and congestion status.

### Key Features

| Feature | Description |
|---|---|
| `Time_Step` | Simulation time step |
| `Vehicle_ID` | Vehicle identifier |
| `Longitude` | Vehicle longitude |
| `Latitude` | Vehicle latitude |
| `Speed_KmH` | Vehicle speed in km/h |
| `Street_Name` | Street name |
| `Lane_ID` | Lane identifier |
| `Lane_Index` | Lane index |
| `Position_On_Lane` | Vehicle position on the lane |
| `Slope` | Road slope |
| `Angle` | Vehicle direction angle |
| `Vehicle_Type` | Vehicle category |
| `Is_Congested` | Traffic congestion indicator |

The original dataset is not included in this repository because of its large file size. The dataset can be obtained from the original Kaggle page linked above.

## 3. Project Workflow

The project is organized into three main stages:

1. **Exploratory Data Analysis:** Inspect data quality, examine statistical distributions, and explore relationships between traffic variables.
2. **Regression Modeling:** Aggregate traffic observations, prepare features, and train regression models.
3. **Model Evaluation and Experimentation:** Evaluate regression performance using error metrics and experiment with Gradient Boosting hyperparameters.

## 4. Project Notebooks

### 01. Traffic Data Exploration

**Notebook:** `exploration_data.ipynb`

- Inspect dataset structure, data types, and unique values.
- Examine missing values and descriptive statistics.
- Analyze traffic speed distributions using histograms and boxplots.
- Explore relationships among vehicle speed, lane index, vehicle type, and lane position.
- Visualize correlations between numerical variables using a correlation heatmap.

### 02. Linear Regression

**Notebook:** `Linear-Regression.ipynb`

- Aggregate traffic observations by time and street.
- Prepare traffic-related features, including vehicle count, average speed, congestion ratio, and lane information.
- Encode categorical street information.
- Split the data into training and testing sets.
- Train a Linear Regression model to estimate vehicle volume.
- Evaluate model performance using Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE).
- Examine regression coefficients and compare actual values with model predictions.

### 03. Gradient Boosting

**Notebook:** `Gradient-Boosting.ipynb`

- Prepare aggregated traffic data for regression modeling.
- Train a Gradient Boosting Regressor.
- Experiment with different hyperparameter configurations.

| Parameter | Tested values |
|---|---|
| `n_estimators` | 100, 150, 200 |
| `max_depth` | 2, 3, 4 |
| `learning_rate` | 0.05 |

- Evaluate model performance using MAE, MSE, and RMSE.
- Compare results across parameter configurations.
- Visualize RMSE variations across the tested configurations.

## 5. Technologies & Tools

**Programming language**
- Python

**Data processing and analysis**
- Pandas
- NumPy

**Data visualization**
- Matplotlib
- Seaborn

**Machine learning**
- Scikit-learn
- Linear Regression
- Gradient Boosting Regressor

**Development environment**
- Google Colab
- Google Drive

## 6. Repository Structure

```text
Hanoi-Traffic-Flow-Analysis/
├── README.md
└── notebooks/
    ├── exploration_data.ipynb
    ├── Linear-Regression.ipynb
    └── Gradient-Boosting.ipynb
```

## 7. Notes & Limitations

- The project uses simulated traffic data obtained from Kaggle, not real-time traffic observations.
- The original dataset is not included in this repository.
- Saved notebook outputs are retained as references to the original analysis and experiments.
- Reproducing the analysis and model experiments requires access to the original dataset.
- The reported model results represent academic experiments and should be interpreted in the context of the data preparation and evaluation procedures used in each notebook.
- The current regression experiments estimate vehicle volume from aggregated traffic features within the same time interval. They do not establish validated future traffic forecasting performance.

## 8. References

- [Nga Tu So Intersection Traffic Dataset - Kaggle](https://www.kaggle.com/datasets/egglover05/nga-tu-so-intersection-traffic-dataset)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
