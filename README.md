# PRODIGY_ML_04
# Task-04: Hand Gesture Recognition Model

## 📌 Project Overview
This project focuses on developing a **Hand Gesture Recognition Model** that can accurately identify and classify different hand gestures from image data. The system leverages **Convolutional Neural Networks (CNNs)** to enable intuitive **human-computer interaction** and **gesture-based control systems**.

---

## 📂 Dataset
- We used the **Sign Language MNIST Dataset** (A-Z hand gestures).  
- The dataset consists of grayscale images of size 28x28.  
- Classes: 25 different hand gestures.  
- Dataset link: [Sign Language MNIST on Kaggle](https://www.kaggle.com/datamunge/sign-language-mnist)

*(Note: It is not compulsory to use the provided dataset, alternative gesture datasets can also be used such as LeapGestRecog.)*

---

## 🛠️ Tech Stack
- Python  
- TensorFlow / Keras  
- NumPy, Pandas  
- Matplotlib / Seaborn  
- Scikit-learn  

---

## 🚀 Steps Implemented
1. **Data Loading & Preprocessing**  
   - Loaded dataset from CSV files.  
   - Reshaped into (28x28x1).  
   - Normalized pixel values (0-255 → 0-1).  
   - One-hot encoded labels.  

2. **Model Development**  
   - Built a CNN architecture:  
     - Conv2D → MaxPooling → Conv2D → MaxPooling → Flatten → Dense → Output Layer  
   - Used ReLU activation and softmax for classification.  

3. **Model Training**  
   - Optimizer: Adam  
   - Loss: Categorical Crossentropy  
   - Epochs: 10  
   - Batch Size: 128  

4. **Evaluation & Results**  
   - Achieved high accuracy on validation data.  
   - Visualized predictions for sample test images.  

---

## 📊 Results
- **Training Accuracy:** ~95%  
- **Validation Accuracy:** ~90%  
- Sample Predictions:  
  - Input image (gesture) → Predicted Label  

---

## 🔮 Future Scope
- Extend to **real-time gesture recognition** using webcam input.  
- Implement in **gesture-controlled applications**.  
- Improve accuracy using **Data Augmentation**.  

---

## 📜 How to Run
```bash
# Clone this repository
git clone https://github.com/yourusername/PRODIGY_ML_04.git

# Navigate to project directory
cd PRODIGY_ML_04

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
