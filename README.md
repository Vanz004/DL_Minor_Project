# Deep Learning Minor Project

## Comparative Study on Kvasir Dataset (Unbalanced) vs Kvasir-V2 (Balanced)

---

## Overview

This project focuses on applying Deep Learning techniques to perform image classification on gastrointestinal (GI) tract images using two datasets: the original Kvasir dataset (unbalanced) and Kvasir-V2 (balanced).

The objective is to analyze how class imbalance impacts model performance, generalization, and prediction accuracy in medical image classification tasks.

---

## Objectives

* Train deep learning models on two datasets with different class distributions
* Perform preprocessing and normalization of medical images
* Evaluate model performance using standard classification metrics
* Compare results to understand the impact of dataset imbalance

---

## Datasets

### Dataset 1: Kvasir (Unbalanced Dataset)

* Description: A medical image dataset containing GI tract images with class imbalance across categories such as polyps, esophagitis, ulcerative colitis, etc.
* Number of samples: ~8000 images
* Classes:

  * Polyps
  * Dyed lifted polyps
  * Dyed resection margins
  * Esophagitis
  * Ulcerative colitis
  * Normal cecum
  * Normal pylorus
  * Normal z-line
* Source: Kvasir Dataset (Simula Research Laboratory)

---

### Dataset 2: Kvasir-V2 (Balanced Dataset)

* Description: An improved and balanced version of the Kvasir dataset where each class has approximately equal representation, making it suitable for fair model training and evaluation.
* Number of samples: ~8000 images
* Classes: Same as Dataset 1 (balanced distribution across all classes)
* Source: Kvasir-V2 Dataset

---

## Methodology

### 1. Data Preprocessing

* Image resizing to uniform dimensions (e.g., 224x224)
* Normalization of pixel values
* Label encoding for classification
* Handling class imbalance (in Dataset 1)

---

### 2. Model Used

* Convolutional Neural Network (CNN)
* Architecture includes:

  * Convolutional layers
  * Max pooling layers
  * Fully connected dense layers
  * Softmax output layer

*(Optional: mention if you used Transfer Learning like ResNet/EfficientNet)*

---

### 3. Training

* Loss Function: Categorical Crossentropy
* Optimizer: Adam
* Epochs: (fill your actual number, e.g., 10–20)
* Batch Size: (e.g., 32)

---

## Results and Comparison

| Metric    | Kvasir (Unbalanced) | Kvasir-V2 (Balanced) |
| --------- | ------------------- | -------------------- |
| Accuracy  | 0.78                | 0.85                 |
| Precision | 0.82                | 0.85                 |
| Recall    | 0.78                | 0.85                 |
| F1 Score  | 0.79                | 0.85                 |

---

## Key Insights

* The model trained on the balanced dataset (Kvasir-V2) achieved higher overall performance with an accuracy of 85% compared to 78% on the unbalanced dataset.

* Precision, recall, and F1-score are consistently higher for Kvasir-V2, indicating better generalization across all classes.

* The unbalanced dataset shows uneven performance across classes. For example:

  * Classes like *pylorus* and *normal_clean_mucosa* have significantly lower precision and recall
  * Minority classes are harder for the model to learn due to data imbalance

* The balanced dataset reduces bias toward dominant classes and improves classification stability.

* These results highlight the importance of balanced data in medical image classification, where misclassification can have critical consequences.

---

## Tech Stack

* Python
* NumPy
* Pandas
* TensorFlow / Keras
* Matplotlib / Seaborn

---

## How to Run

```bash
git clone https://github.com/your-username/DL_Minor_Project.git
cd DL_Minor_Project
pip install -r requirements.txt
```

Open the notebook in Jupyter Notebook or Google Colab and run all cells sequentially.

---

## Future Improvements

* Apply data augmentation techniques to improve generalization
* Use transfer learning models like ResNet50 or EfficientNet
* Perform hyperparameter tuning for better performance
* Deploy the model for real-time medical image classification

---



## Acknowledgment

This project uses the Kvasir and Kvasir-V2 datasets for research and educational purposes in medical image classification.
