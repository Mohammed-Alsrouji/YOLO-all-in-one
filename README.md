# YOLO all-in-One Notebook

This folder contains `YOLO all in one.ipynb`, a practical Ultralytics YOLO guide for three core tasks:

- **Classification**: predict one class label for an image.
- **Detection**: detect objects with normal axis-aligned bounding boxes.
- **OBB**: detect rotated objects with oriented bounding boxes.

The notebook is intended as a hands-on cheat sheet for preparing datasets, training models, evaluating results, exporting models, and running inference from both Python and the YOLO CLI.

## Contents

- Environment setup and GPU check
- Dataset formats for classification, detection, and OBB
- Dataset validation helper
- Unified training helper for YOLOv8, YOLO11, and YOLO26
- Comprehensive training helper with common hyperparameters
- Model evaluation
- Export examples for ONNX, TFLite, NCNN, TensorRT, and other formats
- Python inference helpers for:
  - classification image inference
  - detection image inference
  - detection video inference
  - OBB image inference
  - OBB video inference
- YOLO CLI examples for classification, detection, video inference, webcam, RTSP, and OBB

## Scope

This notebook covers **classification**, **detection**, and **OBB** only.

It does not currently cover segmentation, pose estimation, tracking, or open-vocabulary YOLO workflows.

