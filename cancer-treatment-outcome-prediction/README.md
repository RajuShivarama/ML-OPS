# Cancer Treatment Outcome Prediction

This project trains and serves a classification model for cancer treatment outcome prediction. It includes data processing, model training, a Flask inference app, MLflow experiment tracking setup notes, and a placeholder Kubeflow pipeline package.

## Contents

- `CODE/application.py` - Flask prediction app.
- `CODE/src/` - Data processing, model training, logging, and custom exception modules.
- `CODE/notebook/notebook.ipynb` - Notebook experimentation.
- `CODE/kubeflow_pipeline/` - Package reserved for Kubeflow pipeline work.
- `CODE/templates/` and `CODE/static/` - Web UI files.
- `CODE/requirements.txt` and `CODE/setup.py` - Python dependency and package setup.
- `DATA/data.csv` - Source dataset.
- `MLFLOW SETUP CODE/` - MLflow setup instructions.
- `PDF and NOTES.pdf` - Project notes.

## Architecture

1. `data_processing.py` prepares raw healthcare and tumor-related features.
2. `model_training.py` trains a `GradientBoostingClassifier`, evaluates it, and logs metrics to MLflow.
3. Trained model and scaler artifacts are saved under `CODE/artifacts/`.
4. `application.py` loads the model and scaler, accepts form inputs, scales features, and renders predictions.
5. MLflow setup notes support experiment tracking and model evaluation workflows.

## Run Locally

```bash
cd cancer-treatment-outcome-prediction/CODE
pip install -r requirements.txt
python src/model_training.py
python application.py
```

The Flask app runs on port `5000`.
