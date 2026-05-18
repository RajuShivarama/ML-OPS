# ML-Ops Project Collection

This repository contains a collection of independent machine learning and MLOps projects. Each top-level folder is a standalone project with its own code, data or dataset references, deployment material, and project-specific README.

## Projects

| Folder | Project |
| --- | --- |
| `hotel-reservation-cancellation-prediction` | Hotel reservation cancellation prediction with Flask, Jenkins, Docker, and CI/CD material. |
| `anime-recommendation-system` | Hybrid anime recommendation system with a Flask interface and deployment files. |
| `titanic-survival-mlops-monitoring` | Titanic survival prediction with Airflow-style DAGs, Redis feature store integration, drift detection, Prometheus, and Grafana. |
| `gun-object-detection-api` | FastAPI object detection service using Faster R-CNN and image upload inference. |
| `cancer-treatment-outcome-prediction` | Cancer treatment outcome prediction with data processing, model training, Flask inference, MLflow setup notes, and Kubeflow placeholder structure. |
| `manufacturing-quality-prediction-gitops` | Manufacturing quality prediction service with Flask inference and Kubernetes manifests for GitOps-style deployment. |

## Repository Notes

- Every project folder has its own `README.md` explaining its contents and architecture.
- Projects are intentionally kept separate so they can be reviewed, run, or published independently.
- Datasets and notebook files are included where available; some folders include dataset links or setup notes instead of raw data.
- Before running any project, install dependencies from that project's `requirements.txt` and check the project README for the correct entrypoint.
