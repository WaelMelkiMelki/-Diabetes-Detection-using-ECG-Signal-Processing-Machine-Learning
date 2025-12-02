🫀 Diabetes Detection using ECG Signal Processing & Machine Learning
![alt text](https://img.shields.io/badge/Python-3.8%2B-blue)

![alt text](https://img.shields.io/badge/Library-Scikit--Learn-orange)

![alt text](https://img.shields.io/badge/Status-Completed-green)

![alt text](https://img.shields.io/badge/Domain-Medical%20AI-red)
📌 Project Overview
This project implements a non-invasive Machine Learning system to detect Diabetes using raw ECG (Electrocardiogram) signals.
Diabetic patients often suffer from Cardiac Autonomic Neuropathy (CAN), which subtly alters the heart's rhythm variability. By extracting Heart Rate Variability (HRV) features and training a Support Vector Machine (SVM) with an RBF kernel, this system can distinguish between healthy and diabetic subjects with high sensitivity.
Key Achievement: The final model achieves 100% Sensitivity (Recall) on the unseen test set, ensuring zero false negatives in a screening context.
📂 Dataset
The project uses the D1NAMO (Diabetes Non-Invasive Monitoring) dataset.
Source: Kaggle - D1NAMO ECG Glucose Data
Subjects: Contains ECG recordings from both Healthy individuals and Diabetic patients.
Data Type: Raw ECG sensor data (CSV format).
⚙️ Methodology & Pipeline
1. Signal Preprocessing
Filtering: Applied a Butterworth Bandpass Filter (0.5 - 50 Hz) to remove baseline wander and powerline interference.
R-Peak Detection: Implemented the Pan-Tompkins algorithm logic to detect R-peaks.
Feature Extraction: Calculated Time-Domain HRV metrics:
mean_rr: Average RR interval.
std_rr: Standard Deviation of RR intervals (Overall Variability).
rmssd: Root Mean Square of Successive Differences (Vagal Tone).
mean_hr: Mean Heart Rate.
2. Subject-Aware Splitting (Crucial Step)
To prevent Data Leakage, we used GroupShuffleSplit.
Logic: The split is done by Patient ID, not by signal segments.
Result: The model is tested on completely new patients it has never seen before, ensuring realistic medical performance.
3. Model Training & Optimization
Algorithm: Support Vector Machine (SVM) with Radial Basis Function (RBF) kernel.
Optimization Target: AUC (Area Under ROC Curve) instead of simple Accuracy, to handle class imbalance.
Hyperparameter Tuning: GridSearch with GroupKFold cross-validation.
4. Threshold Tuning (Youden's Index)
Instead of the default 0.5 threshold, we applied Youden's J Statistic (
J
=
S
e
n
s
i
t
i
v
i
t
y
+
S
p
e
c
i
f
i
c
i
t
y
−
1
J=Sensitivity+Specificity−1
) to find the mathematically optimal decision boundary.
📊 Results & Performance
The model was evaluated on a held-out Test Set (20% of subjects).
Metric	Value	Interpretation
Recall (Sensitivity)	100%	Perfect Detection. The model identified 10/10 diabetic patients.
Precision (Healthy)	100%	High Confidence. If predicted healthy, the patient is definitely healthy.
AUC Score	0.84	Strong discriminative ability (using top 3 features).
Optimal Threshold	0.1919	Aggressive threshold tuned for safety (Screening priority).
🔬 Feature Importance (Interpretability)
Using Permutation Importance, we confirmed the biological validity of the model:
Std_RR (HRV): The strongest predictor. Confirms that reduced variability is the hallmark of diabetes.
Mean_HR: Resting heart rate (Tachycardia) is a secondary indicator.
RMSSD: Vagal tone indicator.
🚀 Installation & Usage
Clone the repository:
code
Bash
git clone https://github.com/YOUR_USERNAME/diabetes-ecg-detection.git
cd diabetes-ecg-detection
Install dependencies:
code
Bash
pip install numpy pandas scikit-learn scipy matplotlib seaborn joblib
Run the Notebook:
Open diabetes_ecg_analysis.ipynb in Jupyter or Google Colab/Kaggle.
Inference (Simulation):
The notebook includes a simulation step that loads the saved model (diabetes_ecg_system_final.pkl) and predicts the status of a random unseen patient.
🔮 Future Work
Embedded Deployment: The ablation study showed that 3 features are sufficient for peak performance. This allows deployment on low-power wearable devices (smartwatches).
Deep Learning: Explore 1D-CNNs for raw signal processing without manual feature extraction.
📚 References
Dubosson, F., et al. (2016). "The D1NAMO dataset: A multi-modal dataset for detection of influenza and diabetes in free-living conditions."
Pan, J., & Tompkins, W. J. (1985). "A real-time QRS detection algorithm."