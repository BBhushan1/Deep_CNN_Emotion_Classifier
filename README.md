# 🧠 Deep Learning for Facial Expression Classification

A **high-performance convolutional neural network (CNN)** for Emotion classification, achieving **over 90% validation accuracy** through a **custom architecture** and **comprehensive data augmentation** strategies.

---

## 🚀 Key Features

* **🧩 Custom 15+ Layer CNN Architecture** — designed from scratch with optimized filter scaling and non-linear activations
* **⚙️ Advanced Regularization** — Batch Normalization and Dropout layers to enhance model generalization
* **🖼️ Comprehensive Data Augmentation** — 15% performance improvement using strategic transformations
* **📊 High Accuracy** — achieved **90.37% validation accuracy** on a challenging multiclass dataset

---

## 🏗️ Model Architecture Summary

| Block            | Type              | Layers | Filters | Activation | Regularization            |
| ---------------- | ----------------- | ------ | ------- | ---------- | ------------------------- |
| **Input**        | Preprocessing     | 1      | -       | -          | -                         |
| **Augmentation** | Data Augmentation | 4      | -       | -          | -                         |
| **Block 1**      | Conv + Pool       | 4      | 32      | Swish      | BatchNorm + Dropout(0.25) |
| **Block 2**      | Conv + Pool       | 4      | 64      | Swish      | BatchNorm + Dropout(0.3)  |
| **Block 3**      | Conv + Pool       | 5      | 128     | Swish      | BatchNorm + Dropout(0.35) |
| **Block 4**      | Conv              | 3      | 256     | Swish      | BatchNorm + Dropout(0.4)  |
| **Head**         | Dense             | 3      | -       | Swish      | BatchNorm + Dropout(0.5)  |

---

## 🧩 Network Design

* **Total Layers:** 15+ convolutional and dense layers
* **Filter Progression:** 32 → 64 → 128 → 256
* **Regularization:** Batch Normalization after each convolution
* **Dropout:** Multiple dropout layers (0.25–0.5 rates) for overfitting control
* **Residual Connections:** Applied selectively for feature reuse

---

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/BBhushan1/Deep_CNN_Emotion_Classifier.git
cd Deep_CNN_Emotion_Classifier

```

---

## 📈 Training Strategy

### 🔧 Optimization

* **Optimizer:** Nadam (`learning_rate=1e-3`, `clipnorm=1.0`)

  * Combines Adam’s adaptive learning rate with Nesterov momentum
  * Gradient clipping (`clipnorm=1.0`) prevents exploding gradients
* **Loss Function:** `SparseCategoricalCrossentropy`

  * Ideal for integer-encoded labels in multiclass classification
* **Metrics:** Accuracy

### 🧰 Regularization Techniques

* **Batch Normalization:** after every convolutional layer for stability
* **Dropout:** applied throughout (0.25–0.5) to reduce overfitting
* **L2 Regularization:** used in dense layers for weight decay
* **Early Stopping:** monitors validation accuracy to avoid over-training

### ⚙️ Learning Dynamics

* **Initial Learning Rate:** `1e-3`
* **Gradient Clipping:** `clipnorm=1.0`
* **Optimizer Behavior:** smooth convergence and fast adaptation
* **Training Metrics:** accuracy and loss logged per epoch

---

## 🎯 Results

| Metric                                 | Result                          |
| -------------------------------------- | ------------------------------- |
| **Validation Accuracy**                | **90.37%**                      |
| **Generalization Gain (Augmentation)** | **+15%**                        |
| **Convergence**                        | Stable with Batch Normalization |
| **Performance**                        | Robust across class imbalances  |

---

## 🔍 Model Insights

### 🧠 Feature Extraction

* Progressive filter scaling (32→64→128→256) for **hierarchical feature learning**
* Balanced depth-to-parameter ratio for **efficient computation**


### 🌍 Generalization

* **Data Augmentation:** critical for 15% improvement
* **Regularization:** prevents overfitting effectively
* **Depth:** optimized for dataset complexity and GPU efficiency

---

## 📚 Future Improvements

* Integrate **transfer learning** with EfficientNet or ResNet backbones
* Add **Grad-CAM** visualizations for feature interpretability
* Implement **mixed-precision training** for faster computation

---

---

**⭐ Star this repo** if you find it useful — it motivates future improvements and open research!
