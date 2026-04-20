# 🔍 Object Detection — YOLOv8

Real-time object detection web app using YOLOv8 and Streamlit.

## Features
- Upload any real photo
- Detects 80 object classes (COCO dataset)
- Shows confidence scores for each object
- Smart filtering — no duplicate or background labels

## Setup

### 1. Install dependencies
pip install -r requirements.txt

### 2. Download YOLOv8 model
Download yolov8m.pt from:
https://github.com/ultralytics/assets/releases/download/v8.3.0/yolov8m.pt

Place it in the project folder.

### 3. Run the app
streamlit run app.py

## Project Structure
object_detection_project/
├── app.py
├── yolo_detector.py
├── requirements.txt
└── README.md

## Tech Stack
- Python 3.11
- YOLOv8 (Ultralytics)
- Streamlit
- PyTorch
- Pillow

## Note
yolov8m.pt is NOT included (too large for GitHub).
Download it manually using the link above.
