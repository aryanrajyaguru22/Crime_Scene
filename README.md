# Crime Scene Object Detection & Report Generation

Django web app: upload a crime-scene image, run a custom-trained YOLOv5 detector
(weapons / windows), and download a PDF report containing the case details and
the annotated image.

> Team project (4 contributors). See Contributors.

## Pipeline
```
Image upload (Django form) -> YOLOv8 detector (merged_model.pt) -> annotated image
        -> ReportLab PDF (case metadata + annotated image)
```

## Models
| Weights | Purpose |
|---|---|
| `models/weapon.pt` | weapon detection (used by the web app) |
| `models/window.pt` | window detection |
| `models/merged_model.pt` | combined detector |

Trained with the YOLOv8 framework (checkpoints use the `models.yolo` layout).
_Add: dataset source and size, class list, train/val split, image size, epochs,
and mAP@0.5 / precision / recall on a held-out set._

## Setup
```bash
git clone https://github.com/aryanrajyaguru22/Crime_Scene.git && cd Crime_Scene
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
git clone https://github.com/ultralytics/yolov8.git yolov8   # runtime the weights depend on
python manage.py migrate
python manage.py runserver
```
Open http://127.0.0.1:8000, upload one image, and download the PDF.

## Screenshots
![dashboard](assets/dashboard.png)
![report](assets/report.png)

## Current limitations
- The PDF contains detections drawn on the image; it does not yet produce
  narrative text from the detections (class, confidence, location).
- No evaluation metrics published yet.
- `observations/model_inference.py` is an unused ResNet18 stub.

## Roadmap
- [ ] Template-based report text from detections (counts, classes, confidence)
- [ ] Publish mAP / precision / recall and a confusion matrix
- [ ] Unit tests for the upload and report views
- [ ] Dockerfile

## Contributors
Aryan Rajyaguru, Princy Patel, Mahek Patel, Umang Jadeja

## License
MIT
