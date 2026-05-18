# Gun Object Detection API

This project provides a FastAPI image inference service for object detection. It loads a Faster R-CNN ResNet-50 FPN model from TorchVision, accepts uploaded images, draws bounding boxes for high-confidence detections, and returns the annotated image.

## Contents

- `Code/main.py` - FastAPI application and object detection inference logic.
- `Code/src/` - Supporting modules for data ingestion, processing, model architecture, training, logging, and exceptions.
- `Code/config/` - Data ingestion configuration.
- `Code/dvc.yaml` - DVC pipeline definition.
- `Code/notebook/guns-object-detection.ipynb` - Notebook experimentation.
- `Dataset/` - Dataset link and direct downloaded image/label material.
- `PDF and NOTES.pdf` - Project notes.

## Architecture

1. Uploaded images are received through the `/predict/` FastAPI endpoint.
2. Images are converted to tensors and passed through Faster R-CNN.
3. Predictions above the configured confidence threshold are drawn as bounding boxes.
4. The API returns the annotated image as a PNG stream.
5. DVC and source modules provide structure for dataset handling and model training workflows.

## Run Locally

```bash
cd gun-object-detection-api/Code
pip install -r requirements.txt
uvicorn main:app --reload
```

The API is available at `http://127.0.0.1:8000`.
