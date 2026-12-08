# House Price Prediction Using Machine Learning

## Project Overview

This project demonstrates how Machine Learning can be used to estimate house values using the California Housing Dataset.

A Linear Regression model is trained using housing-related features, and its performance is evaluated using standard regression metrics.

## Objectives

- Understand and explore a real-world housing dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify relationships between housing features and prices.
- Train a Linear Regression model.
- Evaluate prediction performance.
- Visualize model predictions and residuals.
- Save and reload the trained model.

## Dataset Information

**Dataset:** California Housing Dataset

- Total observations: 20,640
- Input features: 8
- Target variable: `MedHouseVal`

### Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average rooms |
| AveBedrms | Average bedrooms |
| Population | Population |
| AveOccup | Average occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Machine Learning Algorithm

**Linear Regression**

The dataset is divided into training and testing sets using an 80:20 split. The model learns from the training data and predicts house values for the test data.

## Model Performance

Recorded baseline results:

| Evaluation Metric | Result |
|---|---:|
| MAE | 0.533 |
| RMSE | 0.746 |
| R² Score | 0.576 |

The model explains approximately 57.6% of the variance in the test-set target values.

These are the reference results. Verify them by running the notebook in your environment.

## Project Structure

```text
House-Price-Prediction/
│
├── task1_ml_linear_regression.ipynb
├── house_price_report.pdf
├── README.md
│
├── model/
│   └── linear_regression_model.pkl
│
└── plots/
    ├── actual_vs_predicted.png
    └── residual_plot.png
```

## Installation and Execution

### 1. Install Python

Download Python from:

https://www.python.org/downloads/

Enable the Add Python to PATH option during installation.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Install Required Libraries

```bash
.\.venv\Scripts\python.exe -m pip install numpy pandas matplotlib seaborn scikit-learn joblib notebook
```

### 4. Start Jupyter Notebook

```bash
.\.venv\Scripts\python.exe -m notebook
```

### 5. Run the Notebook

Open `task1_ml_linear_regression.ipynb`.

Select:

**Kernel → Restart Kernel and Run All Cells**

Wait until all cells finish executing.

An internet connection is required to download the dataset if it is not already cached.

## Expected Outputs

After successful execution, the project produces:

- Exploratory data analysis results.
- A trained Linear Regression model.
- MAE, RMSE and R² evaluation scores.
- Actual-versus-predicted visualization.
- Residual visualization.
- A saved model file.

## Future Improvements

- Experiment with additional regression algorithms.
- Improve feature engineering.
- Apply cross-validation.
- Compare different model performances.
- Explore more advanced prediction techniques.

## Conclusion

This project provides practical experience with the complete Machine Learning workflow, from data exploration and preprocessing to model training, evaluation and saving.

It serves as a foundation for understanding regression-based prediction problems.

---

**Project Category:** Artificial Intelligence and Machine Learning  
**Algorithm:** Linear Regression  
**Dataset:** California Housing Dataset
