# Lithium-ion Battery State of Health Prediction

This project analyzes lithium-ion battery degradation behaviour and estimates State of Health (SOH) using battery cycling data from the NASA Prognostics Data Repository. The goal is to understand battery aging patterns and develop models that can assist Battery Management Systems (BMS) in monitoring battery health and predicting performance degradation.

## Project Overview

Lithium-ion batteries degrade over repeated charge–discharge cycles, leading to capacity fade and reduced performance. The project analyzes battery cycling data to predict degradation patterns and performance metrics using both deep learning (LSTM) and traditional machine learning (XGBoost) approaches. The implementation enables accurate estimation of battery health, which is crucial for battery management systems in various applications.

## Applications
 -> Battery Management Systems (BMS)
 -> Electric Vehicles
 -> Energy storage monitoring
 -> Predictive maintenance of battery systems
 -> Battery health diagnostics

## Dataset

The project uses NASA's battery dataset, which contains cycling data for lithium-ion batteries running to failure under different operational conditions. The dataset includes measurements such as voltage, current, temperature, and capacity for each charge-discharge cycle. These measurements are used to analyze battery degradation behaviour and estimate the State of Health (SOH) of lithium-ion cells.

## Project Structure

```
battery-prediction/
│
├── data/                    # Data directory
│   └── README.md            # Instructions for downloading data
│
├── notebooks/               # Jupyter notebooks
│   ├── battery_data_analysis.ipynb   # Data exploration and feature engineering
│   └── battery_prediction.ipynb      # Model training and evaluation
│
├── models/                  # Saved model files
│
├── utils/                   # Utility functions
│   ├── __init__.py
│   ├── data_loader.py       # Functions to load and preprocess data
│   └── plotting.py          # Visualization functions
│
├── requirements.txt         # Project dependencies
├── README.md                # Project documentation
└── LICENSE                  # License file
```

## Methodology

The project follows these steps:

1) Data preprocessing and cleaning of battery cycling data
2) Exploratory analysis of battery capacity degradation
3) Feature extraction from battery cycle measurements
4) Model development for estimating battery State of Health
5) Evaluation and comparison of model performance

## Dependencies

- Python 3.8+
- TensorFlow/Keras
- XGBoost
- Pandas/NumPy
- Matplotlib/Seaborn
- SciPy/Scikit-learn

## Usage

The project workflow is organized in two Jupyter notebooks:

1. **battery_data_analysis.ipynb**:
   - Loads and preprocesses the NASA battery dataset
   - Performs exploratory data analysis
   - Extracts relevant features
   - Prepares data for model training

2. **battery_prediction.ipynb**:
   - Implements LSTM model for sequence-based prediction
   - Implements XGBoost model for tabular data prediction
   - Evaluates and compares model performance
   - Visualizes prediction results

To run the notebooks:
```
jupyter notebook notebooks/battery_data_analysis.ipynb
jupyter notebook notebooks/battery_prediction.ipynb
```

## Models

The project implements two different approaches for battery performance prediction:

1. **LSTM Network**: 
   - Deep learning approach for time-series analysis
   - Captures temporal patterns in battery degradation
   - Suitable for SOC/SOH prediction with sequential data

2. **XGBoost**:
   - Gradient boosting approach for tabular data
   - Feature-based prediction using statistical battery properties
   - Excellent performance with engineered features

## Results

### Battery Capacity Degradation
The graph below shows the degradation trend of four battery units (B0005, B0006, B0007, B0018) across several cycles. As seen, the capacity decreases progressively as the number of cycles increases, which is typical of lithium-ion battery aging.

![Battery Capacity Degradation](notebooks/capacity_degradation.png)

### Model Performance Comparison
Two models were evaluated for predicting battery state of health:
- **LSTM (Long Short-Term Memory) Network**
- **XGBoost (Extreme Gradient Boosting)**

Performance metrics used:
- **MSE (Mean Squared Error)**
- **MAE (Mean Absolute Error)**
- **R² Score**

The bar plots below summarize the performance. XGBoost outperforms LSTM in all metrics:

![Model Comparison](notebooks/model_comparison.png)

### Model Prediction Analysis
The scatter plots compare predicted vs actual SOH values for the two models:

- **Left:** XGBoost Predictions
- **Right:** LSTM Predictions

XGBoost predictions lie very close to the diagonal, indicating higher accuracy, while LSTM predictions show greater deviation from the ideal line.

![Model Predictions](notebooks/model_predictions.png)

### Conclusion
- Battery capacity degrades steadily over cycling, with unit B0018 showing the steepest decline.
- XGBoost significantly outperforms LSTM for SOH prediction in terms of error and fit.
- Predictive modeling is a strong tool for forecasting battery health and optimizing maintenance cycles.
