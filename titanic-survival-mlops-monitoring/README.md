# Titanic Survival MLOps Monitoring

This project predicts Titanic passenger survival and adds MLOps monitoring components around the model. It includes a Flask prediction service, Redis feature store integration, drift detection with Alibi Detect, Prometheus metrics, Grafana setup, and Airflow-style DAG files.

## Contents

- `Code/application.py` - Flask app with `/predict` and `/metrics` endpoints.
- `Code/src/` - Data ingestion, processing, feature store, training, logging, and exception modules.
- `Code/pipeline/training_pipeline.py` - Model training workflow.
- `Code/dags/` - DAG scripts for orchestration and data extraction.
- `Code/config/` - Database and path configuration.
- `Code/docker-compose.yml` - Prometheus and Grafana monitoring stack.
- `Code/prometheus.yml` - Prometheus scrape configuration.
- `Code/Dockerfile` - Application container definition.
- `Code/templates/` and `Code/static/` - Flask UI files.
- `Dataset/TITANIC/` - Titanic dataset.
- `STEPS NOTEPAD FILE/` and `PDF and NOTES.pdf` - Setup notes and workflow material.

## Architecture

1. Data processing prepares Titanic features used for training and inference.
2. The model training pipeline saves a Random Forest model under `artifacts/models/`.
3. `RedisFeatureStore` provides historical reference features for drift detection.
4. `application.py` scales incoming prediction features and checks drift with `KSDrift`.
5. Prometheus counters track prediction volume and drift events through the `/metrics` endpoint.
6. Grafana can visualize Prometheus metrics through the included Docker Compose stack.

## Run Locally

```bash
cd titanic-survival-mlops-monitoring/Code
pip install -r requirements.txt
python pipeline/training_pipeline.py
python application.py
```

To start the monitoring stack:

```bash
docker compose up
```

The Flask app runs on port `5000`, Prometheus on `9090`, and Grafana on `3000`.
