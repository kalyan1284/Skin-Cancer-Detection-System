# Skin Cancer Detection and Patient Management System Using Deep Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange.svg)](https://www.tensorflow.org/)
[![Streamlit](https://img.shields.io/badge/Web%20App-Streamlit-red.svg)](https://streamlit.io/)

## 📌 Overview
This repository contains the implementation, experimental results, and documentation of our B.Sc. Final Year Design Project (Thesis) completed at the **Department of Computer Science and Engineering, Daffodil International University** (December 2026).
The project investigates five deep learning architectures and two soft-voting ensemble strategies on the **HAM10000** dermatoscopic image dataset (10,015 images across 7 diagnostic categories) and integrates the champion model into an end-to-end **Streamlit** web application for preliminary skin lesion screening, patient record management, and automated clinical PDF report generation.

> **Disclaimer:** *This system is an academic research prototype designed strictly for preliminary decision-support and educational purposes. It is not a substitute for professional dermatological diagnosis.*

---

## 👨‍💻 Authors & Supervision
* **Authors:**
  * **KalyanMoy Baidya** (ID: `0242310005101284`)
  * **Md. Nayem Hossain** (ID: `0242310005101541`)
* **Supervised by:** Dr. Md Alamgir Kabir, Associate Professor & Director (MSc in CSE), Daffodil International University
* **Co-Supervised by:** Md. Mizanur Rahman, Senior Lecturer, Dept. of CSE, Daffodil International University

---

## 📊 Dataset
We utilized the publicly available **Skin Cancer MNIST: HAM10000** dataset comprising 10,015 dermatoscopic images across 7 classes:
1. `akiec` — Actinic keratoses and intraepithelial carcinoma
2. `bcc` — Basal cell carcinoma
3. `bkl` — Benign keratosis-like lesions
4. `df` — Dermatofibroma
5. `mel` — Melanoma
6. `nv` — Melanocytic nevi
7. `vasc` — Vascular lesions

*Note: Due to repository size limits, the raw dataset is not hosted here. Download it directly from [Kaggle HAM10000 Dataset](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000).*

---

## 🧠 Model Architectures & Experimental Results
All models were trained and evaluated using a **70% Train / 15% Validation / 15% Test** split with 224x224 image resolution, data augmentation, and class weighting.

### Comparative Performance on Original Test Set
| Model Architecture | Test Accuracy (%) | Macro Precision (%) | Macro Recall (%) | Macro F1-Score (%) | Macro AUC (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **MobileNetV3-Large** | 75.85 | 62.01 | 65.80 | 63.21 | 95.15 |
| **EfficientNetV2-S** | 77.04 | 57.33 | 60.79 | 57.91 | 93.64 |
| **EfficientNetB0** | 79.69 | 65.93 | 63.42 | 63.82 | 95.27 |
| **VGG16** | 70.94 | 54.93 | 65.87 | 58.76 | 93.30 |
| **Hybrid MobileNetV3-EfficientNetB0** | 78.83 | **73.67** | 60.01 | 62.89 | 95.42 |
| **Ensemble (Tuned Weights)** | 78.83 | 64.54 | **69.67** | 66.55 | 96.05 |
| **🏆 Ensemble (Equal Weights)** | **81.09** | 72.07 | 67.38 | **68.29** | **96.15** |

* **Champion Model:** The **Equal-Weight Soft-Voting Ensemble** achieved the highest validation accuracy (**83.99%**) and test accuracy (**81.09%**) with a macro AUC of **96.15%**, and was selected for deployment in the web application.

---

## 🖥️ Web Application Features
* **AI Lesion Screening:** Upload dermatoscopic images or capture via camera to get 7-class probability distributions and confidence scores.
* **Patient Management System:** Store patient metadata (Name, Age, Sex, Lesion Location, Estimated Area) in structured CSV records.
* **Automated PDF Prescription/Report:** Generate and download clinical screening summary reports in PDF format.

---


---

## 🏗️ System Architecture & Workflows

### 1. Proposed System Methodology
![1. Proposed System Methodology](diagrams/01_Methodology_Diagram.png)

### 2. Hybrid MobileNetV3-EfficientNetB0 Workflow
![2. Hybrid MobileNetV3-EfficientNetB0 Workflow](diagrams/02_Hybrid_MobileNetV3_EfficientNetB0.png)

### 3. Soft-Voting Ensemble Model Workflow
![3. Soft-Voting Ensemble Model Workflow](diagrams/03_Ensemble_Model_Workflow.jpg)

---

## 🚀 How to Run Locally
    git clone https://github.com/kalyan1284/Skin-Cancer-Detection-System.git
    cd Skin-Cancer-Detection-System
    pip install -r requirements.txt
    streamlit run app.py
