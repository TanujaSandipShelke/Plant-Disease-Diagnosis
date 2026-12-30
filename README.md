# MP-09.2 – On-Device Plant Disease Diagnosis for Low-End Phones
Name: Tanuja Sandip Shelke
PRN: 2124UDSF1091
Programme: B.Tech – Artificial Intelligence and Data Science
Year: Third Year
University: Sanjivani University

**Title:** Field-Condition Generalisation and Out-of-Distribution Rejection for On-Device Plant Disease Classification

**Project Type:** Individual Project

**Domain:** Computer Vision, Deep Learning and Edge AI

## 1. Problem Statement

Plant disease classification models trained on clean laboratory images may perform poorly on real-world field photographs due to variations in lighting, backgrounds, shadows and image quality.

This project aims to develop a lightweight AI-based plant disease classification system that works offline on low-end Android smartphones, improves field-condition performance and rejects unfamiliar or unclear images.

## 2. Introduction

Plant diseases are a major challenge in agriculture and can affect crop quality and productivity. Early identification can help farmers take appropriate action.

This project uses Artificial Intelligence, Deep Learning and Computer Vision to identify plant diseases from leaf images. The proposed system will be designed for offline operation and efficient performance on low-end smartphones.

## 3. Objectives

1. Develop a deep learning model for plant disease classification.
2. Train the model using the PlantVillage dataset.
3. Evaluate the model using PlantDoc and locally collected field images.
4. Improve field-condition performance through data augmentation and field data.
5. Implement Out-of-Distribution (OOD) rejection.
6. Optimise the model using quantization.
7. Deploy the model on an offline Android application.
8. Evaluate accuracy, model size and actual on-device inference time.

## 4. Requirements

### Hardware Requirements
- Low-end Android smartphone.
- Real Android device for performance measurement.

### Software and Technology Requirements
- Python
- PyTorch
- MobileNetV3
- EfficientNet-Lite
- Quantization-aware training
- TensorFlow Lite
- ExecuTorch
- Android Studio

### Dataset Requirements
- PlantVillage dataset.
- PlantDoc dataset.
- 200–400 locally collected field photographs with crop and condition information and verified labels.

## 5. Proposed Methodology

1. Collect and download plant leaf image datasets.
2. Preprocess images and organise disease categories.
3. Train a lightweight classification model using PyTorch.
4. Evaluate the model on laboratory and field photographs.
5. Improve generalisation using domain augmentation and additional field data.
6. Implement an OOD rejection mechanism.
7. Apply quantization to reduce model size.
8. Convert the model to TensorFlow Lite or ExecuTorch.
9. Integrate the model into an Android application.
10. Evaluate the final application on a real low-end smartphone.

## 6. Existing Research

- Mohanty et al. (2016): Using Deep Learning for Image-Based Plant Disease Detection.
- Singh et al. (2020): PlantDoc – A Dataset for Visual Plant Disease Detection.
- Towards Automatic Field Plant Disease Recognition (2021).
- Lightweight Deep Learning Framework for On-Device Crop Disease Diagnosis (2025 conference research).

## 7. Datasets

- **PlantVillage:** Approximately 54,306 plant leaf images.
- **PlantDoc:** Approximately 2,598 plant disease images.
- **Locally Collected Field Images:** Target of 200–400 photographs.

### Dataset Sources
- [PlantVillage Dataset](https://github.com/spMohanty/PlantVillage-Dataset)
- [PlantDoc Dataset](https://github.com/pratikkayal/PlantDoc-Dataset)

## 8. Expected Outcomes

An offline Android application capable of identifying plant diseases using leaf photographs. The system will be optimised for low-end smartphones, evaluated on real-world field images and equipped with an uncertainty rejection mechanism to avoid unreliable predictions.

## 9. Research Focus

- Field-condition generalisation.
- Out-of-Distribution (OOD) rejection.
- Lightweight model optimisation.
- Offline Android deployment.
- Actual on-device performance evaluation.

10. References and Research Links

Mohanty et al. (2016): https://doi.org/10.3389/fpls.2016.01419

Singh et al. (2020): https://doi.org/10.1145/3371158.3371196

Towards Automatic Field Plant Disease Recognition: https://www.sciencedirect.com/science/article/pii/S0168169921005408

Lightweight Deep Learning Framework for On-Device Crop Disease Diagnosis: https://doi.org/10.1109/ISCS69371.2025.11386303
