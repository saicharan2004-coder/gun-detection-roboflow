# gun-detection-roboflow
A computer vision project for detecting guns in CCTV footage using Roboflow’s Object Detection model. The dataset includes 922 manually annotated images, with training, evaluation, and inference scripts provided. Designed for security and surveillance applications.
# Gun Detection – Computer Vision Model

This project focuses on developing a gun detection system for CCTV surveillance using **Roboflow** and a custom object detection model. It aims to enhance safety and early threat detection by identifying firearms in real-time video streams.

---

## 📌 Project Overview
The model was built as a college project for improving security systems by detecting guns in CCTV footage. The workflow includes dataset creation, preprocessing, training, evaluation, and inference testing.

---

## 📂 Dataset
- **922 images** collected from the internet
- Manually annotated using **Roboflow Annotation Tool**
- Bounding boxes labeled for the "gun" class
- Preprocessing included:
  - Resizing
  - Image augmentation
  - Normalization

---

## 🧠 Model Details
- **Model Type:** Roboflow 3.0 Object Detection (Fast)
- **Checkpoint:** COCO-pretrained
- **Training Platform:** Roboflow
- **Evaluation Metrics:**
  - mAP@50: **81.7%**
  - Precision: **82.5%**
  - Recall: **75.9%**

---

## 🚀 Inference & Testing
The model was tested in two ways:

### 1️⃣ Roboflow Hosted Inference
- Real-time webcam-based detection
- Testing on uploaded images and sample data

### 2️⃣ Python Script (Local Testing)
Inference using the Roboflow API:

```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace().project("gun_detection")
model = project.version(3).model

print(model.predict("test.jpg").json())
