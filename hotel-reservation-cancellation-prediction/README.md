# Hotel Reservation Cancellation Prediction

This project trains and serves a machine learning model that predicts whether a hotel reservation is likely to be cancelled. It includes the model pipeline, Flask web app, dataset material, Docker/Jenkins deployment files, and CI/CD notes.

## Contents

- `PROJECT CODE/` - Main application source code.
- `PROJECT CODE/application.py` - Flask inference app.
- `PROJECT CODE/src/` - Core ML modules for ingestion, preprocessing, model training, logging, and custom exceptions.
- `PROJECT CODE/pipeline/training_pipeline.py` - End-to-end training pipeline.
- `PROJECT CODE/config/` - YAML and Python configuration for paths and model parameters.
- `PROJECT CODE/templates/` and `PROJECT CODE/static/` - Web UI files for prediction input and output.
- `PROJECT CODE/Dockerfile` and `PROJECT CODE/Jenkinsfile` - Container and CI/CD automation.
- `PROJECT CODE/custom_jenkins/` - Custom Jenkins Docker setup.
- `DATASET/` - Hotel reservation dataset and Kaggle link.
- `CI-CD Deployment Materials/` - Jenkins deployment steps.
- `NOTES & WORKFLOW.pdf` - Project notes and workflow reference.

## Architecture

1. `DataIngestion` reads the configured dataset and creates train/test files.
2. `DataProcessor` cleans and transforms reservation features.
3. `ModelTraining` trains the cancellation prediction model and stores it under `artifacts/`.
4. `application.py` loads the saved model and exposes a Flask form for predictions.
5. Docker and Jenkins files support containerized CI/CD deployment.

## Run Locally

```bash
cd "hotel-reservation-cancellation-prediction/PROJECT CODE"
pip install -r requirements.txt
python pipeline/training_pipeline.py
python application.py
```

The Flask app runs on port `8080`.
