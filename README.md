# 🌾 Rice Leaf Disease Classification (PRCP-1001)

**Author:** Sahil Ali  
**Date:** May 2026  
**Version:** 1.0

---

# 📖 Project Overview

This project focuses on the automated classification of three major rice leaf diseases using Computer Vision and Deep Learning.

Because agricultural datasets can be difficult to acquire, this project was developed under severe data scarcity conditions using a micro-dataset of only **119 images**.

The primary objective is to demonstrate how **Transfer Learning** and **Data Augmentation** can be leveraged to achieve strong generalization and reduce overfitting when training data is extremely limited.

---

# 🎯 Target Classes

| Disease Class | Images |
|---|---|
| Bacterial Leaf Blight | 40 |
| Brown Spot | 40 |
| Leaf Smut | 39 |

---

# ⚙️ Methodology

To overcome the small dataset size, the pipeline combines extensive image preprocessing, augmentation, and transfer learning techniques.

## 📌 Data Preprocessing

- All images resized to **224×224**
- Stratified train-validation-test split:
  - Train → 70%
  - Validation → 15%
  - Test → 15%

---

## 📌 Data Augmentation

The following augmentations were applied to artificially increase training diversity:

- Rotation
- Zoom
- Width / Height Shift
- Horizontal Flip
- Brightness Adjustment

---

## 📌 Architectures Evaluated

### Custom CNN
- Built entirely from scratch

### Transfer Learning Models
- VGG16
- ResNet50
- MobileNetV2
- EfficientNetB0

---

## 📌 Training Strategy

Each pretrained architecture was trained in two stages:

### 1. Frozen Feature Extraction
- Pretrained convolutional base frozen
- Only classifier head trained

### 2. Fine-Tuning
- Top layers unfrozen
- Low learning-rate optimization applied

---

# 📊 Key Results

Transfer learning significantly outperformed the Custom CNN, which severely overfit because of the extremely limited dataset size.

| Model | Accuracy | F1-Score |
|---|---|---|
| EfficientNetB0 (Fine-Tuned) | 83.3% | 0.83 |
| ResNet50 (Fine-Tuned) | 83.3% | 0.83 |
| VGG16 (Fine-Tuned) | 77.7% | 0.77 |
| MobileNetV2 (Fine-Tuned) | 66.6% | 0.65 |
| Custom CNN (Scratch) | 27.7% | 0.14 |

---

# 📌 Key Conclusion

EfficientNetB0 and ResNet50 demonstrated the strongest generalization capability under severe data scarcity conditions.

The results show that transfer learning combined with controlled fine-tuning is highly effective for small-scale agricultural image classification problems.

---

# 🚀 How to Run the Project

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/sahilali09/rice-leaf-disease-classification.git

cd rice-leaf-disease-classification
```

---

## 2️⃣ Install Dependencies

```bash
pip install dependencies
```

---

## 3️⃣ Launch the Notebook

```bash
jupyter notebook Rice_Leaf_Disease_Classification.ipynb
```

---

# 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Deep Learning | TensorFlow, Keras |
| Computer Vision | OpenCV, PIL |
| Data Analysis | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
