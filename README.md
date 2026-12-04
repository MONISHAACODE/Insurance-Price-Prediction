# Insurance Price Prediction using KNN Regression

## Project Overview

This project predicts individual medical insurance charges using the **K-Nearest Neighbors (KNN) Regression** algorithm.

The model uses personal information such as age, sex, BMI, number of children, smoking status, and residential region to predict insurance costs.

An interactive web application is developed using **Gradio**, allowing users to enter their details and get predicted insurance charges.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KNN Regression
- Gradio
- Pickle

## Dataset Information

**Dataset:** Medical Cost Personal Dataset

**Target Variable:** `charges`

**Input Features:**
- Age
- Sex
- BMI
- Children
- Smoker
- Region

## Machine Learning Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Data Visualization
6. Label Encoding
7. Train-Test Split
8. MinMax Scaling
9. KNN Regression Model Training
10. Model Evaluation
11. Model Saving using Pickle
12. Gradio UI Development

## Algorithm Used

### K-Nearest Neighbors (KNN) Regression

KNN Regression predicts insurance charges by identifying the nearest data points based on their feature similarity.

The model uses the selected number of neighbors to estimate the predicted insurance cost.

## Gradio User Interface

A Gradio interface is developed to make the trained KNN model easy to use.

**User Inputs:**
- Age
- Sex
- BMI
- Children
- Smoker
- Region

**Output:** Predicted Medical Insurance Charges.

### Live Demo

[Open Insurance Price Prediction App](https://c18f8071e90a033985.gradio.live)

*Note: The public Gradio link is temporary and works only while the session is active.*

## Model Deployment

The trained KNN model and scaler are saved using Pickle files:

- `insurance_model.pkl`
- `scaler.pkl`

These files are loaded into the Gradio application to generate predictions.

## Project Structure

```text
Insurance-Price-Prediction/
│
├── insurance.ipynb
├── insurance_model.pkl
├── scaler.pkl
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install pandas, numpy ,matplotlib, seaborn ,scikit-learn, gradio
```

## Conclusion

This project demonstrates the application of KNN Regression for predicting medical insurance charges and Gradio for building an interactive Machine Learning web application.

---

**Developed by Monisha R**
