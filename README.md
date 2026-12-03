# ❤️ Heart Disease Prediction System

## Overview
This project uses Machine Learning to predict the likelihood of heart disease based on patient health parameters. I compared five models and built the final app on KNN.

🔗 **Live Demo:** [heartdisease-predictor-app.streamlit.app](https://heartdisease-predictor-app.streamlit.app/)

![App screenshot](app-screenshot.png)

## Model Comparison

| Model | Accuracy | F1 Score |
|---|---|---|
| Logistic Regression | 0.8696 | 0.8857 |
| KNN (used in app) | 0.8641 | 0.8815 |
| Naive Bayes | 0.8533 | 0.8683 |
| SVM | 0.8478 | 0.8679 |
| Decision Tree | 0.7826 | 0.8020 |

The full training code is in `heart_disease_model_comparison.ipynb`.

## Features
- Interactive Streamlit web interface
- Real-time heart disease prediction
- User-friendly input form
- Features are scaled with the saved scaler, so predictions use the same preprocessing as training

## Technologies Used
- Python
- Streamlit
- Pandas
- Scikit-learn
- Joblib

## Project Structure
- `app.py`: Streamlit app
- `heart_disease_model_comparison.ipynb`: model training and comparison
- `KNN_heart.pkl`: trained KNN model
- `scaler.pkl`: fitted scaler
- `columns.pkl`: feature columns

## How to Run

```
pip install -r requirements.txt
streamlit run app.py
```

## Disclaimer
This is a learning project and not a medical tool. Please don't use it to make health decisions.
