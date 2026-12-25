# Malaria Outbreak Prediction from Weather Data

A small classification project that predicts whether a malaria outbreak occurs, based on weather conditions.

## Dataset

The notebook loads `outbreak_detect.csv`, with weather features — maximum temperature, minimum temperature, average humidity, and rainfall — and a binary `Outbreak` target. The dataset is small (the notebook's 90/10 split leaves only 3 rows in the test set).

> **TODO (Mohd):** The CSV is not in this repository (the notebook reads it from a Google Colab path), and the source, location, and time period of the data are not stated. Add the data file or link its source, and note where/when the observations come from.

## Approach

- Visualised and handled missing values
- Standardised the weather features with scikit-learn's `StandardScaler`
- Split the data into training and test sets (90/10)
- Trained a logistic regression classifier and predicted outbreak / no outbreak for the test rows

## Results

The notebook does not compute an evaluation metric. On the 3 test rows it predicts `[0, 0, 1]` against actual values `[1, 0, 1]`. With so little data, no reliable performance claim can be made yet.

> **TODO (Mohd):** Before showcasing this project, add an explicit evaluation (for example, accuracy plus a confusion matrix) and, if possible, use a larger dataset or cross-validation so the result means something.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook (Google Colab)

## How to run

1. Add `outbreak_detect.csv` to the project (see TODO above) and update the file path in the notebook.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open `outbreak.ipynb` in Jupyter or Google Colab and run the cells in order.

## What this project demonstrates

- Preparing weather data for classification, including feature scaling
- Training and applying a logistic regression model
