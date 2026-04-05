🚗 Vehicle Re-Identification (Re-ID) System
📌 Overview

This project is developed as part of the DATASPRINT ML Coding Round. The goal is to build a deep learning model that can identify and match the same vehicle across different camera views in real-world traffic scenarios.

The system uses a custom-trained deep learning model (from scratch) to extract discriminative features from vehicle images and perform re-identification using similarity matching.

🎯 Objective
Identify the same vehicle across multiple camera feeds
Build a model using only the provided dataset
Ensure reproducibility, clarity, and proper evaluation
📂 Dataset
Dataset: VeRi (Vehicle Re-ID Dataset)
Provided within Kaggle competition environment
Contains:
Train images
Test (gallery) images
Query images
XML annotations (vehicle ID, camera ID, etc.)

⚠️ Note: No external datasets or pre-trained models were used (as per competition rules).

⚙️ Tech Stack
Python
PyTorch
NumPy
Pandas
Matplotlib
Scikit-learn
🧠 Model Architecture
Backbone: ResNet50 (trained from scratch)
Embedding Layer: 512-dimensional feature vector
Classification Head: Fully connected layer
Key Features:
No pre-trained weights used
Custom embedding for similarity learning
CrossEntropy Loss for efficient training
Mixed Precision Training (AMP) for speed optimization
🔄 Workflow
1. Data Loading
Parsed XML annotations
Created structured DataFrames
2. Exploratory Data Analysis (EDA)
Distribution of vehicles, cameras, colors, and types
Visualization of sample vehicle images
3. Preprocessing
Image resizing (224×224)
Data augmentation:
Random flip
Color jitter
Rotation
Normalization using ImageNet stats
4. Dataset & DataLoader
Custom PyTorch Dataset class
Stratified train-validation split
5. Model Training
Optimizer: Adam
Learning Rate Scheduler
Mixed Precision Training (AMP)
6. Feature Extraction
Extract embeddings for:
Query set
Gallery set
7. Evaluation
Distance metric: Cosine similarity
Metrics:
Rank-1 Accuracy
Mean Average Precision (mAP)
📊 Results
Metric	Score
Rank-1 Accuracy	64.60%
mAP	30.36%
Final Score	47.48%
📈 Improvements Applied
Mixed Precision Training (faster training)
Efficient DataLoader pipeline
Clean preprocessing & augmentation
Feature normalization for better similarity matching
🚀 How to Run
Open Kaggle Notebook
Run all cells sequentially:
Data loading
EDA
Preprocessing
Model training
Evaluation
Ensure GPU is enabled for faster training
📌 Competition Constraints Followed

✔ Only provided dataset used
✔ No pre-trained models
✔ No external APIs or services
✔ Single notebook submission
✔ Proper documentation and reproducibility

📖 Evaluation Criteria Covered
Model Performance (Accuracy, Precision, F1, Re-ID metrics)
Technical Approach
Code Clarity & Documentation
Reproducibility
👨‍💻 Author

[Your Name]
B.Tech CSE (AI & ML)
College of Engineering Chengannur

📎 Notes
The model is trained entirely from scratch as per rules
Performance can be improved further using:
Re-ranking techniques
More epochs
Better augmentation strategies
