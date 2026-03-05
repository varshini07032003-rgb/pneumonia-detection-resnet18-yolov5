Pneumonia Detection and Localization from Chest X-Ray Images
Overview

This project presents a deep learning system for automated pneumonia detection and localization from chest X-ray images. The framework integrates a classification model and an object detection model to identify pneumonia cases and highlight infected lung regions.

Models Used

ResNet-18 – Used for binary classification (Normal vs Pneumonia).

YOLOv5m – Used for object detection to localize pneumonia regions using bounding boxes.

Dataset

The models were trained using the RSNA Pneumonia Detection Challenge Dataset, which contains chest X-ray images with radiologist-annotated pneumonia regions.

Project Pipeline

Chest X-ray image input

Image preprocessing

Pneumonia classification using ResNet-18

Pneumonia region localization using YOLOv5m

Visualization of predicted bounding boxes

Results

High classification accuracy using ResNet-18

Effective pneumonia localization with YOLOv5m bounding boxes

Technologies Used

Python

PyTorch

Ultralytics YOLOv5

OpenCV

NumPy / Pandas

Flask (for web application)

Applications

AI-assisted radiology screening

Automated pneumonia detection

Clinical decision support systems
