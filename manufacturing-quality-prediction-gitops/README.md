# Manufacturing Quality Prediction GitOps

This project predicts manufacturing quality levels from operational, network, quality-control, maintenance, and timestamp features. It includes a Flask inference app, training pipeline, Kubernetes manifests, and setup instructions for deployment-oriented workflows.

## Contents

- `CODE/application.py` - Flask app for quality prediction.
- `CODE/pipeline/training_pipeline.py` - Data processing and model training workflow.
- `CODE/src/` - Data processing, model training, logging, and exception modules.
- `CODE/manifests/` - Kubernetes `Deployment` and `Service` manifests.
- `CODE/templates/` and `CODE/static/` - Web UI files.
- `CODE/notebook/notebook.ipynb` - Notebook experimentation.
- `DATA/` - Source data.
- `SETUP INSTRUCTIONS/` - Deployment/setup notes.
- `PDF and NOTES.pdf` - Project notes.

## Architecture

1. Data processing reads raw manufacturing data and prepares model-ready artifacts.
2. Model training creates saved model and scaler files under `CODE/artifacts/`.
3. `application.py` loads the model/scaler and predicts `High`, `Medium`, or `Low` quality labels.
4. Kubernetes manifests define the application deployment and NodePort service.
5. The folder is organized for GitOps-style publishing where manifests can be applied or synced by a deployment controller.

## Run Locally

```bash
cd manufacturing-quality-prediction-gitops/CODE
pip install -r requirements.txt
python pipeline/training_pipeline.py
python application.py
```

The Flask app runs on port `5000`.
