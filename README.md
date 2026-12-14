# 🩺 Kidney Stone Classification
### Deep Learning • Transfer Learning • ResNet50 • PyTorch

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" />
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c?logo=pytorch" />
  <img src="https://img.shields.io/badge/Architecture-ResNet50-green" />
  <img src="https://img.shields.io/badge/Accuracy-99.76%25-brightgreen" />
</p>

---

## 🎯 About the Project

A Deep Learning project that uses **Transfer Learning with ResNet50** to classify kidney ultrasound images into two categories:

- 🟢 **Normal** – No kidney stones detected in the image.
- 🔴 **Stone** – Kidney stone images.

The model is built using PyTorch and pretrained ImageNet weights.

## 🖼️ Project Preview

| Normal | Stone |
|:---:|:---:|
| ![Normal](docs/examples/prediction_normal.png) | ![Stone](docs/examples/prediction_stone.png) |
| Normal Prediction | Stone Prediction |

## 📊 Dataset

**Source:** [Kidney Stone Classification and Object Detection – Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/kidney-stone-classification-and-object-detection)

| Category | Original | After Cleaning |
|:---|---:|---:|
| Normal | 4,414 | 4,330 |
| Stone | 5,002 | 4,046 |
| **Total** | **9,416** | **8,376** |

### Dataset Split

| Split | Images | Percentage |
|:---|---:|---:|
| Training | 5,863 | 70% |
| Validation | 1,256 | 15% |
| Testing | 1,257 | 15% |

### Data Preprocessing

- Image quality inspection
- Corrupted image detection
- Exact duplicate removal
- Stratified dataset splitting
- Image resizing to 224 × 224
- ImageNet normalization

## 🧠 Model Architecture

**ResNet50 – Transfer Learning**

The pretrained ResNet50 model was adapted for binary image classification.

```text
Ultrasound Image
       │
       ▼
Image Preprocessing
       │
       ▼
Pretrained ResNet50
       │
       ▼
Feature Extraction
       │
       ▼
Fully Connected Layer
       │
       ▼
   2 Classes
   /       \
Normal     Stone
```

### Training Configuration

| Parameter | Value |
|:---|:---|
| Model | ResNet50 |
| Framework | PyTorch |
| Pretrained Weights | ImageNet |
| Epochs | 10 |
| Batch Size | 32 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | CrossEntropyLoss |
| Input Size | 224 × 224 |
| Device | Apple Silicon MPS |

## 📈 Training Performance

| Epoch | Train Accuracy | Validation Accuracy |
|---:|---:|---:|
| 1 | 97.20% | 98.73% |
| 2 | 98.36% | 99.60% |
| 3 | 98.69% | 99.76% |
| 4 | 99.03% | 99.84% |
| 5 | 99.28% | 99.92% |
| 6 | 99.30% | 99.84% |
| 7 | 99.68% | 99.92% |
| 8 | 99.73% | 99.84% |
| 9 | 99.57% | 99.92% |
| 10 | 99.76% | 100.00% |

### Training Curves

![Training Results](docs/examples/tr# Kidney-Stone-Classification-ResNet50
