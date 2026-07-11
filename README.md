# steel-energy-consumption-analysis
# Steel Energy Analysis using Machine Learning

## Overview

This project was completed as part of an AI/ML Internship assignment. The objective was to perform Exploratory Data Analysis (EDA), engineer meaningful features, and develop baseline machine learning regression models to predict energy consumption in a steel manufacturing plant.

The project demonstrates a complete machine learning workflow, from data exploration and preprocessing to model training, evaluation, and comparison.

---

## Dataset

**Dataset:** Steel Industry Energy Consumption Dataset

**Source:** UCI Machine Learning Repository

The dataset contains real-world energy consumption records collected from a steel manufacturing plant, including electrical usage, load types, power factors, and timestamp information.

---

## Project Objectives

### Part 1 – Exploratory Data Analysis & Feature Engineering

- Load and inspect the dataset
- Convert the date column to datetime format
- Extract new time-based features:
  - Hour
  - Day of Week
  - Month
  - Weekday/Weekend
- Create a Power Factor Ratio feature
- Create a High Load binary feature
- Detect outliers using the IQR method
- Perform correlation analysis
- Visualize energy consumption patterns
- Summarize key findings

---

### Part 2 – Baseline Regression Modeling

- Prepare the engineered dataset
- Encode categorical variables
- Split the dataset into training and testing sets
- Train multiple regression models
- Evaluate model performance using:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R² Score
- Perform 5-Fold Cross Validation
- Compare model performance
- Select the best-performing model

---

## Machine Learning Models

The following regression models were implemented:

- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Repository Structure

```
steel-energy-analysis-ml/
│
├── data/
│   └── Steel_industry_data.csv
│
├── week2_eda.ipynb
├── week2_baseline_models.ipynb
├── README.md
└── requirements.txt
```

---

## Project Workflow

1. Data Loading
2. Data Exploration
3. Feature Engineering
4. Outlier Detection
5. Correlation Analysis
6. Data Visualization
7. Data Preprocessing
8. Model Training
9. Model Evaluation
10. Cross Validation
11. Model Comparison
12. Best Model Selection

---

## Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- 5-Fold Cross Validation RMSE

---

## Results

The regression models were compared based on their prediction accuracy and generalization performance. The model with the lowest RMSE and strongest cross-validation performance was selected as the final baseline model for future improvements.

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/steel-energy-analysis-ml.git
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the notebooks using Google Colab or Jupyter Notebook.

4. Run all cells sequentially.

---

## Author

**Javeria Zahid**

AI/ML Internship Project

2026
