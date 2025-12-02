<div align="center">

# 🫀 Diabetes Detection using ECG Signal Processing & Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/Status-Completed-00C853?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Domain-Medical%20AI-E91E63?style=for-the-badge" alt="Medical AI">
</p>

<p align="center">
  <strong>Non-invasive ML system for diabetes detection through cardiac signal analysis</strong>
</p>

</div>

---

## 📌 Project Overview

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; color: white; margin: 20px 0;">

This project implements a **non-invasive Machine Learning system** to detect **Diabetes** using raw ECG (Electrocardiogram) signals. Diabetic patients often suffer from **Cardiac Autonomic Neuropathy (CAN)**, which subtly alters the heart's rhythm variability. 

By extracting **Heart Rate Variability (HRV)** features and training a **Support Vector Machine (SVM)** with an RBF kernel, this system can distinguish between healthy and diabetic subjects with high sensitivity.

</div>

### 🎯 Key Achievement

> **100% Sensitivity (Recall)** on the unseen test set, ensuring **zero false negatives** in a screening context.

---

## 📂 Dataset

The project uses the **D1NAMO** (Diabetes Non-Invasive Monitoring) dataset.

| Property | Description |
|----------|-------------|
| 🔗 **Source** | [Kaggle - D1NAMO ECG Glucose Data](https://www.kaggle.com) |
| 👥 **Subjects** | ECG recordings from both Healthy individuals and Diabetic patients |
| 📊 **Data Type** | Raw ECG sensor data (CSV format) |

---

## ⚙️ Methodology & Pipeline

### 1️⃣ Signal Preprocessing

<table>
<tr>
<td width="33%">

**🔧 Filtering**
- Butterworth Bandpass Filter
- Range: 0.5 - 50 Hz
- Removes baseline wander & powerline interference

</td>
<td width="33%">

**📍 R-Peak Detection**
- Pan-Tompkins algorithm
- Identifies cardiac cycles
- Enables HRV calculation

</td>
<td width="33%">

**📈 Feature Extraction**
- `mean_rr`: Average RR interval
- `std_rr`: RR variability
- `rmssd`: Vagal tone
- `mean_hr`: Heart rate

</td>
</tr>
</table>

### 2️⃣ Subject-Aware Splitting (Crucial Step)

```python
# Preventing Data Leakage with GroupShuffleSplit
✓ Split by Patient ID, not signal segments
✓ Model tested on completely new patients
✓ Ensures realistic medical performance
```

### 3️⃣ Model Training & Optimization

- **Algorithm**: Support Vector Machine (SVM) with RBF kernel
- **Optimization Target**: AUC (Area Under ROC Curve) instead of simple Accuracy
- **Hyperparameter Tuning**: GridSearch with GroupKFold cross-validation

### 4️⃣ Threshold Tuning (Youden's Index)

Instead of the default 0.5 threshold, we applied **Youden's J Statistic**:

```
J = Sensitivity + Specificity − 1
```

This finds the mathematically optimal decision boundary for screening applications.

---

## 📊 Results & Performance

<div align="center">

### 🎯 Test Set Performance (20% of subjects)

| Metric | Value | Interpretation |
|:------:|:-----:|:--------------|
| **🎯 Recall (Sensitivity)** | **100%** | Perfect Detection. The model identified 10/10 diabetic patients. |
| **✅ Precision (Healthy)** | **100%** | High Confidence. If predicted healthy, the patient is definitely healthy. |
| **📈 AUC Score** | **0.84** | Strong discriminative ability (using top 3 features). |
| **⚖️ Optimal Threshold** | **0.1919** | Aggressive threshold tuned for safety (Screening priority). |

</div>

---

## 🔬 Feature Importance (Interpretability)

Using **Permutation Importance**, we confirmed the biological validity of the model:

```diff
+ Std_RR (HRV): The strongest predictor
  ↳ Confirms that reduced variability is the hallmark of diabetes

+ Mean_HR: Resting heart rate (Tachycardia)
  ↳ Secondary indicator of autonomic dysfunction

+ RMSSD: Vagal tone indicator
  ↳ Measures parasympathetic nervous system activity
```

---

## 🚀 Installation & Usage

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/diabetes-ecg-detection.git
cd diabetes-ecg-detection
```

### Install dependencies

```bash
pip install numpy pandas scikit-learn scipy matplotlib seaborn joblib
```

### Run the Notebook

1. Open `diabetes_ecg_analysis.ipynb` in Jupyter or Google Colab/Kaggle
2. Execute all cells to reproduce the analysis

### Inference (Simulation)

The notebook includes a simulation step that loads the saved model (`diabetes_ecg_system_final.pkl`) and predicts the status of a random unseen patient.

---

## 🔮 Future Work

<table>
<tr>
<td width="50%">

### 📱 Embedded Deployment
The ablation study showed that **3 features** are sufficient for peak performance. This allows deployment on:
- ⌚ Smartwatches
- 📟 Low-power wearable devices
- 🏥 Point-of-care systems

</td>
<td width="50%">

### 🧠 Deep Learning
Explore advanced architectures:
- 🔄 1D-CNNs for raw signal processing
- 🚫 No manual feature extraction needed
- � End-to-end learning pipeline

</td>
</tr>
</table>

---

## �📚 References

1. **Dubosson, F., et al. (2016)**  
   *"The D1NAMO dataset: A multi-modal dataset for detection of influenza and diabetes in free-living conditions."*

2. **Pan, J., & Tompkins, W. J. (1985)**  
   *"A real-time QRS detection algorithm."*

---

<div align="center">

### 💡 Built with passion for Medical AI

**[⭐ Star this repo](https://github.com/YOUR_USERNAME/diabetes-ecg-detection)** if you found it helpful!

---

### 👨‍💻 Author

**Wael Melki**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wael-melki-097b56202/)

</div>