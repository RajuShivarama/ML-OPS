# Anime Recommendation System

This project builds a hybrid anime recommendation system and serves recommendations through a Flask web application. It includes preprocessing, model training, prediction pipeline code, notebook exploration, Docker, Jenkins, and Kubernetes deployment material.

## Contents

- `Code/application.py` - Flask app that accepts a user ID and returns anime recommendations.
- `Code/pipeline/` - Training and prediction pipelines.
- `Code/src/` - Data ingestion, data processing, base model, model training, logging, and exception handling.
- `Code/utils/` - Shared helper functions.
- `Code/config/` - Path and project configuration.
- `Code/templates/` and `Code/static/` - Web UI files.
- `Code/Dockerfile`, `Code/Jenkinsfile`, and `Code/deployment.yaml` - Deployment assets.
- `Code/custom_jenkins/` - Jenkins container setup.
- `Code/notebook/anime.ipynb` - Notebook experimentation.
- `DATASET/` - Dataset link reference.
- `CI-CD Deploymment steps/` - CI/CD setup notes.
- `PDF and NOTES.pdf` - Project notes.

## Architecture

1. The training pipeline processes anime interaction data and prepares recommendation artifacts.
2. The model training layer builds recommendation data structures under `artifacts/`.
3. The prediction pipeline exposes `hybrid_recommendation(user_id)` for application use.
4. The Flask app calls the prediction pipeline and renders recommendations in the browser.
5. Docker, Jenkins, and Kubernetes files support deployment workflows.

## Run Locally

```bash
cd anime-recommendation-system/Code
pip install -r requirements.txt
python pipeline/training_pipeline.py
python application.py
```

The Flask app runs on port `5000`.
