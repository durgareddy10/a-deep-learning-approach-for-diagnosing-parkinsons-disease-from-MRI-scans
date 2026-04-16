This project presents a multimodal deep learning framework for the early diagnosis of Parkinson’s Disease (PD) by integrating multiple data sources such as:

Brain MRI images
ECG signals
Handwriting samples

The model combines these modalities using decision-level late fusion to improve diagnostic accuracy and reliability.

🎯 Objective

The main objective of this project is to:

Improve early detection of Parkinson’s Disease
Overcome limitations of single-modality systems
Provide a more accurate and robust diagnosis using multimodal data
🧪 Methodology
🔹 1. Data Acquisition
MRI images → neurological features
ECG signals → autonomic nervous system
Handwriting → motor symptoms
🔹 2. Data Preprocessing
Image resizing & normalization
ECG signal filtering and noise removal
🔹 3. Feature Extraction
EfficientNet-B0 → MRI images
1D-CNN → ECG signals
ResNet-50 → Handwriting images
🔹 4. Feature Fusion
Decision-level Late Fusion Technique
🔹 5. Classification
Binary classification (PD vs Healthy)
Fully connected layers with activation functions
🏗️ System Architecture

The model consists of three parallel branches:

Brain MRI branch
ECG signal branch
Handwriting branch

These outputs are combined using late fusion for final prediction.

⚙️ Technologies Used
Python (3.9)
TensorFlow & Keras
NumPy, Pandas
OpenCV, Matplotlib
GPU (Kaggle environment)
📊 Results
✅ Accuracy: 88.62%
✅ Improved performance over single-modality models
✅ Balanced Precision, Recall, and F1-score

The multimodal approach shows better reliability and robustness.

📈 Evaluation Metrics
Accuracy
Precision
Recall
F1-score
Confusion Matrix
🚀 Advantages
Combines multiple symptoms (neurological, motor, autonomic)
Reduces misclassification
Improves diagnostic accuracy
🔮 Future Work
Add more datasets for better generalization
Include additional modalities (speech, gait analysis)
Multi-class classification for disease severity
Real-time deployment (web/mobile apps)
Integration of Explainable AI
