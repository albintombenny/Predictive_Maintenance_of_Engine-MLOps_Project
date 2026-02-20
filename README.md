# 🔧 Engine Predictive Maintenance – End-to-End MLOps Pipeline

A production-ready predictive maintenance system that classifies engine health using real-time sensor data and a fully automated MLOps pipeline.

---

## 📌 Overview

This project builds an end-to-end **Engine Failure Classification System** using sensor inputs such as:

- Engine RPM  
- Lubrication Oil Pressure  
- Fuel Pressure  
- Coolant Pressure  
- Lubrication Oil Temperature  
- Coolant Temperature  

The system predicts whether an engine is:

- **0 → Healthy**
- **1 → Requires Maintenance**

It includes model training, experiment tracking, dataset & model versioning, containerized deployment, and CI/CD automation.

---

## 🏗 System Architecture

The complete workflow:

1. Data Registration → Upload raw dataset to Hugging Face  
2. Data Preparation → Cleaning & Train/Test split  
3. Model Training → Random Forest + Hyperparameter tuning  
4. Experiment Tracking → MLflow logging  
5. Model Versioning → Push best model to Hugging Face  
6. Deployment → Dockerized Streamlit App  
7. CI/CD → Automated via GitHub Actions  

Fully reproducible pipeline from data to deployment.

---

## 📊 Model Details

- Algorithm: Random Forest Classifier  
- Hyperparameter tuning implemented  
- Experiment tracking using MLflow  
- Performance evaluation on test dataset  
- Binary classification output with probability score  

The app displays:
- Fault Probability %
- Normal vs Fault percentage
- Radar chart visualization of sensor readings
- Recommended maintenance actions

---

## 🧠 Key Features

- Real-time prediction interface (Streamlit)
- Interactive sensor visualization
- Fault risk gauge chart
- Recommended actions for maintenance
- Automated retraining pipeline
- Reproducible ML workflow
- Containerized deployment using Docker

---

## 🔄 CI/CD Automation

GitHub Actions workflow automates:

- Dataset registration
- Data preprocessing
- Model training
- Model deployment to Hugging Face Spaces

---

## 🛠 Tech Stack

- Python 3.10
- scikit-learn
- MLflow
- Streamlit
- Docker
- Hugging Face Hub
- GitHub Actions
- Plotly

---

## 🔗 LinkedIn Post

📢 I’ve shared this project on LinkedIn with full details and demo visuals:

👉 https://www.linkedin.com/posts/albin-tom-benny_machinelearning-mlops-predictivemaintenance-activity-7430652552003682304-lTvE

If you found this project interesting, feel free to connect or engage!