# 🚗 Vehicle Re-Identification (Re-ID) System

A deep learning-based system to identify and match vehicles across different camera views using the VeRi dataset. Built as part of the **DATASPRINT ML Coding Round**.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Objective](#-objective)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Model Architecture](#-model-architecture)
- [Training Details](#-training-details)
- [Evaluation Metrics](#-evaluation-metrics)
- [Results](#-results)
- [How to Run](#-how-to-run)
- [Competition Compliance](#-competition-compliance)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📖 Overview
Vehicle Re-Identification (Re-ID) is a computer vision task where the goal is to match the same vehicle across multiple non-overlapping camera views.

This project builds a **deep learning model from scratch** (no pre-trained weights) to extract features and perform similarity-based matching.

---

## 🎯 Objective
- Identify the same vehicle across different cameras
- Train a model using only the provided dataset
- Ensure reproducibility and proper evaluation

---

## 📂 Dataset
- **Name:** VeRi Dataset  
- **Source:** Kaggle Competition Dataset  
- **Contents:**
  - Training images
  - Test (gallery) images
  - Query images
  - XML annotations (vehicle ID, camera ID, etc.)

> ⚠️ Only the official dataset was used (no external data).

---

## 🛠 Tech Stack
- **Language:** Python  
- **Framework:** PyTorch  
- **Libraries:** NumPy, Pandas, Matplotlib, Scikit-learn  

---

## 📁 Project Structure
```
├── notebook.ipynb
├── data/
│   ├── image_train/
│   ├── image_test/
│   ├── image_query/
│   └── annotations/
├── outputs/
│   ├── eda_distributions.png
│   ├── sample_images.png
│   ├── training_curves.png
│   └── best_model.pth
└── README.md
```

---

## 🔄 Methodology

### 1. Data Processing
- Parsed XML annotations into structured DataFrames
- Extracted vehicle IDs, camera IDs, and attributes

### 2. Exploratory Data Analysis (EDA)
- Distribution analysis of vehicles and cameras
- Visualization of sample images

### 3. Image Preprocessing
- Resize to **224×224**
- Random horizontal flip
- Color jitter
- Rotation
- Normalization

### 4. Dataset Handling
- Custom PyTorch Dataset class
- Stratified train-validation split
- DataLoader for batching

---

## 🧠 Model Architecture
- **Backbone:** ResNet50 (trained from scratch)
- **Embedding Layer:** 512-d feature vector
- **Classifier:** Fully connected layer

---

## ⚙️ Training Details
- **Loss Function:** CrossEntropy Loss  
- **Optimizer:** Adam  
- **Scheduler:** StepLR  
- **Epochs:** 15  
- **Batch Size:** 32  
- **Acceleration:** Mixed Precision Training (AMP)

---

## 📏 Evaluation Metrics

### Classification Metrics:
- Accuracy  
- Precision  
- F1 Score  
- Confusion Matrix  

### Re-ID Metrics:
- Rank-1 Accuracy  
- Mean Average Precision (mAP)

---

## 📊 Results

| Metric              | Score   |
|--------------------|--------|
| Validation Accuracy | 81.68% |
| Rank-1 Accuracy     | 64.60% |
| mAP                 | 30.36% |
| Final Score         | 47.48% |

---

## ▶️ How to Run

1. Open the Kaggle Notebook  
2. Enable GPU  
3. Run all cells sequentially:
   - Data loading
   - EDA
   - Preprocessing
   - Model training
   - Evaluation  

---

## ✅ Competition Compliance
- Used only provided dataset  
- No pre-trained models  
- No external APIs  
- Single notebook workflow  
- Fully reproducible  

---

## 🚀 Future Improvements
- Re-ranking techniques  
- More epochs  
- Better augmentation  
- Hyperparameter tuning  

---

## 👨‍💻 Author
**Jeevan George J**  
B.Tech CSE (AI & ML)  
College of Engineering Chengannur  

---

## 📌 Notes
- Model trained fully from scratch as per rules  
- Performance can be improved with advanced Re-ID techniques  
