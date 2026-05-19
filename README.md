# Petrol Price Prediction

This project is a machine learning implementation to predict petrol prices based on historical data.

## Project Overview

The objective of this project is to build a machine learning model that can predict the rate of petrol based on features such as the city, state, and the date (year and month). The dataset contains historical petrol prices across various cities and states.

## Files in the Repository

- `code.ipynb`: The Jupyter Notebook containing the entire machine learning pipeline, from data loading to model training and evaluation.
- `petrol.csv`: The dataset containing historical petrol prices.

## Machine Learning Pipeline

The project follows a standard machine learning workflow:

1. **Importing Libraries**: Utilizes pandas, numpy, matplotlib, seaborn, and scikit-learn.
2. **Data Loading**: Loads the petrol price data from the CSV file.
3. **Data Cleaning**: Checks for missing values and formats the date column.
4. **Feature Engineering**: Extracts the `year` and `month` from the `date` column to be used as features, dropping the original date column.
5. **Categorical Encoding**: Uses `LabelEncoder` from scikit-learn to convert categorical text data (`city` and `state`) into numerical format so the model can process them.
6. **Feature Selection**: Separates the features (city, state, year, month) from the target variable (rate).
7. **Data Splitting**: Splits the data into a training set (80%) and a testing set (20%) using `train_test_split`.
8. **Model Training**: Initializes and trains a `LinearRegression` model using the training data.
9. **Evaluation**: Evaluates the model's performance using metrics such as Mean Absolute Error (MAE), Mean Squared Error (MSE), and R-squared (R2) score.

## How to Run

1. Ensure you have Python installed along with the required libraries (pandas, numpy, scikit-learn, matplotlib, seaborn).
2. Open `code.ipynb` using Jupyter Notebook or JupyterLab.
3. Run the cells sequentially to observe the data processing steps, model training, and predictions.

## Group Members

- Arjun A
- Athul T K
- Sruthi E P
- Vishnu K

