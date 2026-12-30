# MP-09.2 – On-Device Plant Disease Diagnosis for Low-End Phones

**Formal Title:** Field-Condition Generalisation and Out-of-Distribution Rejection for On-Device Plant Disease Classification

**Project Type:** Individual Project

**Domain:** Computer Vision, Deep Learning and Edge AI

### Problem Statement
Plant disease detection models trained on clean laboratory images may perform poorly on real-world field photographs due to variations in lighting, backgrounds and image quality. This project aims to develop an offline plant disease classification system for low-end Android smartphones that can identify diseases and reject unfamiliar or unclear images.

### Objectives
- Classify plant diseases using leaf images.
- Improve model performance on real-world field photographs.
- Implement Out-of-Distribution (OOD) rejection.
- Optimise the model for offline mobile deployment.

### Datasets
- **PlantVillage:** Primary training dataset.
- **PlantDoc:** Real-world plant disease images for evaluation.
- **Local Field Images:** Target of 200–400 photographs.

### Technology Stack
Python, PyTorch, MobileNetV3, EfficientNet-Lite, TensorFlow Lite, ExecuTorch and Android Studio.

### Expected Outcome
An offline Android application that identifies plant diseases from leaf photographs, handles unfamiliar inputs and runs efficiently on low-end smartphones.

### Research Focus
Field-condition generalisation, OOD rejection, model quantisation and on-device performance evaluation.
