
# Heart Disease Diagnosis
*A Machine Learning–Based Clinical Decision Support System*

## 1. Overview
This project presents a comprehensive **Machine Learning (ML) pipeline for heart disease diagnosis** using structured clinical data from the **Cleveland Heart Disease dataset**. The system investigates, compares, and deploys multiple classical and ensemble ML models to predict the likelihood of heart disease, with an emphasis on **robust evaluation, interpretability, and practical deployment**.

Beyond offline experimentation, the project includes an **interactive web-based diagnostic application** that allows users to input patient attributes and obtain predictions from individual models as well as an optimized ensemble.

---

## 2. Dataset
- **Source**: Cleveland Heart Disease Dataset (UCI Machine Learning Repository)
- **Samples**: 303 patient records
- **Features**: 13 clinical attributes
- **Target**: Binary classification  
  - `0` → No heart disease  
  - `1` → Presence of heart disease (binarized from original multi-class labels)

### Feature Description
| Feature | Description |
|-------|------------|
| age | Age of the patient (years) |
| sex | Gender (0 = female, 1 = male) |
| cp | Chest pain type (1–4) |
| trestbps | Resting blood pressure (mmHg) |
| chol | Serum cholesterol (mg/dl) |
| fbs | Fasting blood sugar > 120 mg/dl (1 = true, 0 = false) |
| restecg | Resting ECG results (0–2) |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina (1 = yes, 0 = no) |
| oldpeak | ST depression induced by exercise |
| slope | Slope of peak exercise ST segment (1–3) |
| ca | Number of major vessels colored by fluoroscopy (0–3) |
| thal | Thalassemia (3 = normal, 6 = fixed defect, 7 = reversible defect) |

---

## 3. Methodology

### 3.1 Data Preprocessing
- Handling missing values (`?`) via median (numeric) and mode (categorical) imputation
- One-hot encoding for categorical features
- Feature normalization handled implicitly through model pipelines
- Stratified train–validation split (default: **80/20**)

### 3.2 Models Evaluated
The project evaluates a diverse set of classical and ensemble ML algorithms:

**Baseline Models**
- Decision Tree (entropy criterion, depth-optimized)
- k-Nearest Neighbors (distance-weighted, Manhattan metric)
- Naive Bayes (Gaussian)

**Ensemble Models**
- Random Forest
- AdaBoost (SAMME)
- Gradient Boosting
- XGBoost (if available)
- **Soft Voting Ensemble** (weighted by validation performance)

All models are implemented using **scikit-learn Pipelines**, ensuring consistent preprocessing and fair comparison.

---

## 4. Experimental Setup
- **Evaluation Metrics**:
  - ROC-AUC
  - Accuracy
  - Precision
  - Recall
  - F1-score
- **Validation Strategy**:
  - Hold-out validation with stratification
  - Models ranked primarily by ROC-AUC
- **Clinical Consideration**:
  - Recall is emphasized due to the high cost of false negatives in medical diagnosis

---

## 5. Results and Discussion
- Ensemble and boosting-based methods consistently outperform simpler baselines.
- **AdaBoost / Gradient Boosting / XGBoost** achieve the highest ROC-AUC scores.
- The **Soft Voting Ensemble** provides stable and well-calibrated predictions across patients.
- Deep Learning approaches were intentionally not applied due to:
  - Small dataset size (303 samples)
  - High risk of overfitting
  - Superior performance of tree-based ensembles on tabular data

**Final Model Choice for Deployment**:  
➡️ **Ensemble (Soft Voting)**, balancing performance, robustness, and generalization.

---

## 6. Web Application
An interactive diagnostic interface is implemented using **Gradio**:

### Key Features
- Dynamic training/validation split selection
- Real-time model retraining
- Individual model predictions with confidence scores
- Visual comparison of model outputs
- Final ensemble-based diagnosis highlighted for decision support

This application demonstrates how ML models can be integrated into a **clinical decision support prototype**.

---

## 7. Project Structure
```
HEART_DISEASE_PREDICTION/
│
├── data/
│   └── cleveland.csv
│
├── notebooks/
│   ├── RandomForest_Diagnosis.ipynb
│   ├── AdaBoost_Diagnosis.ipynb
│   ├── GradientBoosting_Diagnosis.ipynb
│   └── XGBoost_Diagnosis.ipynb
│
├── src/
│   └── heart_disease_core.py
│
├── app.py               # Web application entry point
├── web_template.py      # UI theming and layout
├── requirements.txt
├── README.md
```

---

## 8. Installation and Usage

### 8.1 Environment Setup
```bash
pip install -r requirements.txt
```

### 8.2 Run the Web Application
```bash
python app.py
```

The application will launch locally and can be accessed via the provided browser link.

---

## 9. Conclusion
This project demonstrates that **classical and ensemble machine learning methods**, when carefully optimized, can deliver strong performance on real-world medical tabular data. The integration of experimentation, comparison, and deployment highlights a complete ML workflow suitable for academic coursework and applied research.

---

## 10. Disclaimer
This system is intended **for educational and research purposes only** and should not be used as a substitute for professional medical diagnosis.
