# Insurance Cost Prediction

## Project Overview

Insurance Cost Prediction is a Machine Learning regression project that predicts individual medical insurance charges based on customer information such as age, gender, BMI, number of children, smoking status, and residential region.

The project explores multiple regression algorithms, evaluates their performance, and identifies the best-performing model for predicting insurance costs.

## Problem Statement

Insurance companies need to estimate medical expenses accurately to determine appropriate insurance premiums. This project uses historical insurance data to build a predictive model that estimates individual insurance charges based on customer characteristics.

## Dataset Information

- **Dataset:** Insurance.csv
- **Total Records:** 1,338
- **Total Features:** 7
- **Target Variable:** charges

### Dataset Features

| Feature | Description |
|---|---|
| age | Age of the primary beneficiary |
| sex | Gender of the beneficiary |
| bmi | Body Mass Index |
| children | Number of dependents covered |
| smoker | Smoking status |
| region | Residential region |
| charges | Individual medical insurance charges |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Dataset inspection and descriptive statistics
- Missing value and duplicate detection
- Univariate analysis
- Bivariate analysis
- Outlier detection using the IQR method
- Skewness analysis
- Correlation analysis and heatmap visualization

### 2. Data Preprocessing
- Separation of input and target variables
- Train-test splitting
- Numerical feature scaling using StandardScaler
- Categorical feature encoding using OneHotEncoder

### 3. Machine Learning Models

The following regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regression (SVR)
6. K-Nearest Neighbors (KNN) Regressor

### 4. Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Model Performance Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 4177.05 | 5956.34 | 0.8069 |
| Decision Tree | 2794.84 | 6181.54 | 0.7921 |
| Random Forest | 2580.40 | 4647.74 | 0.8824 |
| **Gradient Boosting** | **2535.06** | **4271.89** | **0.9007** |
| SVR | 9260.28 | 14425.34 | -0.1324 |
| KNN | 3806.58 | 6335.15 | 0.7816 |

## Best Model

**Gradient Boosting Regressor** achieved the best overall performance among the evaluated models.

- MAE: 2535.06
- RMSE: 4271.89
- R² Score: 0.9007

The model explains approximately 90.07% of the variation in insurance charges on the test dataset.

## Sample Prediction

A sample customer record was provided to the trained Gradient Boosting model.

| Feature | Value |
|---|---|
| Age | 30 |
| Sex | Male |
| BMI | 28.5 |
| Children | 1 |
| Smoker | No |
| Region | Southwest |

**Predicted Insurance Charges: 4636.33**

## Key Findings

- Smoking status showed a substantial difference in insurance charges.
- Age showed a positive relationship with insurance charges.
- BMI showed a weak positive association with insurance charges.
- Number of children showed no clear relationship with insurance charges.
- Gradient Boosting achieved the best overall predictive performance among the evaluated models.

## Challenges Faced

- Handling duplicate records.
- Encoding categorical variables.
- Standardizing numerical features.
- Identifying skewness and outliers.
- Comparing multiple regression algorithms.
- Evaluating model performance using regression metrics.

## Project Structure

```text
Insurance-Cost-Prediction/
│
├── Insurance_Cost_Prediction.ipynb
├── insurance.csv
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/Insurance-Cost-Prediction.git
```

2. Navigate to the project directory:

```bash
cd Insurance-Cost-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Insurance_Cost_Prediction.ipynb` and run the cells.

## Conclusion

This project demonstrates the application of machine learning regression techniques to predict individual medical insurance charges. After evaluating six regression algorithms, Gradient Boosting Regressor achieved the best overall performance, making it the selected model for this insurance cost prediction task.
