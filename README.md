# 🫀 Heart Disease Detection

A machine learning project that predicts the 10-year risk of heart disease using patient health data and Logistic Regression.

---

## 📁 Dataset

- **File:** `Heart Disease.csv`
- **Size:** 4,240 rows × 16 columns
- **Target:** `Heart Disease (in next 10 years)` (binary: 0 or 1)
- **Class Distribution:**
  - No Heart Disease: 3,596
  - Heart Disease: 644 *(imbalanced dataset)*
> 🔒 Dataset is not included in this repository. Provided by faculty for academic purposes only.

---

## 🔄 Project Pipeline

### 1. Data Analysis
- Loaded dataset using pandas
- Checked for null values and class distribution
- Visualized class imbalance with a bar chart

### 2. Data Preprocessing
- **Missing values:**
  - `BPMeds` (categorical) → filled with **mode**
  - All other numeric columns → filled with **median**
- **Encoding:**
  - `gender` column encoded with `LabelEncoder` (Male = 1, Female = 0)

### 3. Feature Scaling
- Applied `StandardScaler` to all feature columns to normalize variance across features

### 4. Train/Test Split
- 75% training / 25% testing
- `random_state=1` for reproducibility

### 5. Model Training
- **Algorithm:** Logistic Regression (`max_iter=5000`)

### 6. Evaluation
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1 Score

---

## 📊 Results

| Metric | Score |
|--------|-------|
| Accuracy | 85.6% |
| Precision | 76.5% |
| Recall | 8.0% |
| F1 Score | 0.145 |

> ⚠️ Low recall due to class imbalance (85% negative class). The model tends to predict "No Heart Disease" for most cases, inflating accuracy while missing true positive cases. SMOTE or class weighting is recommended for improvement.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading & manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Visualization |
| `scikit-learn` | Preprocessing, modeling, evaluation |

---

## 📂 Project Structure

```
heart-disease-detection/
├── heart-disease-detection.ipynb   # Main notebook
├── Heart-Disease                   # Not included — faculty dataset
└── README.md
```