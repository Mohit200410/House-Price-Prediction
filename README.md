# House Price Prediction using Regression Models

## Project Overview

This project predicts house prices using regression-based machine learning models. It includes a complete machine learning pipeline and an interactive Streamlit dashboard.

The project is designed for students who want to build a strong proof-of-work project for GitHub, internships, placements, and data science portfolios.

## Problem Statement

Real estate prices depend on several factors such as area, location, number of bedrooms, bathrooms, property age, furnishing status, parking, and distance from the city center.

The goal of this project is to build a machine learning model that predicts house prices based on these features.

## Industry Relevance

House price prediction is used by:

- Real estate companies
- Property listing portals
- Banks and loan companies
- Real estate investors
- Buyers and sellers
- Brokers and agents

It helps in:

- Fair price estimation
- Property comparison
- Loan approval support
- Market trend analysis
- Investment decision-making

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Streamlit

## Machine Learning Models Used

- Linear Regression
- Random Forest Regressor

## Dataset

This project uses synthetic housing data generated using Python.

Features:

- Area in square feet
- Bedrooms
- Bathrooms
- Location
- Property age
- Parking
- Furnishing status
- Distance from city center

Target:

- House price

## Project Architecture

```text
Housing Data
     ↓
Data Cleaning
     ↓
Feature Engineering
     ↓
Encoding and Scaling
     ↓
Regression Models
     ↓
Model Evaluation
     ↓
Dashboard Prediction
```

## Folder Structure

```text
House-Price-Prediction-Dashboard/
│
├── data/
├── src/
│   ├── data_generator.py
│   ├── train_model.py
│   └── predict.py
├── models/
├── outputs/
├── images/
├── dashboard/
│   └── app.py
├── notebooks/
├── docs/
├── README.md
├── requirements.txt
└── main.py
```

## How to Run the Project

### 1. Create virtual environment

```bash
python -m venv venv
```

### 2. Activate virtual environment

For Windows CMD:

```bash
venv\Scripts\activate
```

For Git Bash:

```bash
source venv/Scripts/activate
```

For Mac/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the ML pipeline

```bash
python main.py
```

### 5. Run the dashboard

```bash
streamlit run dashboard/app.py
```
