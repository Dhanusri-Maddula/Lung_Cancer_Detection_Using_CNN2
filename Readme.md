# Lung Cancer Detection Using CNN

##  Project Overview

This project focuses on detecting different types of lung cancer using a Convolutional Neural Network (CNN) model. The model is trained on histopathological lung image datasets to classify lung tissues into different categories such as:

* Lung Adenocarcinoma
* Lung Squamous Cell Carcinoma
* Normal Lung Tissue

The project uses Deep Learning techniques with TensorFlow and Keras to automate lung cancer image classification.

---

##  Features

* Image preprocessing and resizing
* Deep Learning model using CNN/VGG16
* Histopathological image classification
* Training and testing visualization
* Performance evaluation using confusion matrix and classification report
* Cancer type prediction from medical images

---

##  Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn
* Google Colab / Jupyter Notebook

---

##  Dataset

Dataset used:

**Lung and Colon Cancer Histopathological Images Dataset**

Source: Kaggle

The dataset contains histopathological images categorized into:

* `lung_adenocarcinomas`
* `lung_normal`
* `lung_squamous_cell_carcinomas`

---

##  Project Structure

```bash
Lung-Cancer-Detection-Using-CNN/
│
├── Lung_Cancer_Detection_Using_CNN2.ipynb
├── README.md
├── kaggle.json
└── dataset/
```

---

##  Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Lung-Cancer-Detection-Using-CNN.git
cd Lung-Cancer-Detection-Using-CNN
```

### 2️⃣ Install Required Libraries

```bash
pip install tensorflow keras opencv-python matplotlib numpy scikit-learn
```

### 3️⃣ Download Dataset

Download the dataset from Kaggle and place it inside the project directory.

---

## ▶️ How to Run

1. Open the notebook in Jupyter Notebook or Google Colab.
2. Upload the Kaggle API key (`kaggle.json`) if required.
3. Run all cells step by step.
4. Train the CNN model.
5. View predictions and evaluation metrics.

---

##  Model Information

The project uses a CNN architecture with transfer learning using **VGG16** for feature extraction and classification.

### Image Size

* 224 × 224 pixels

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

##  Output

The model predicts whether the lung tissue image belongs to:

* Adenocarcinoma
* Squamous Cell Carcinoma
* Normal Lung Tissue

Training graphs and prediction outputs are visualized using Matplotlib.

---

##  Sample Workflow

1. Load Dataset
2. Preprocess Images
3. Split Training & Testing Data
4. Train CNN/VGG16 Model
5. Evaluate Model Performance
6. Predict Cancer Type

---

##  Future Improvements

* Improve model accuracy using advanced architectures
* Deploy the model using Flask or Streamlit
* Add real-time image prediction
* Create a user-friendly medical diagnosis interface

---

##  Author

**Dhanusri Maddula**

---

##  License

This project is created for educational and research purposes.
