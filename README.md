# PlaceMux — Phase 1 Task 4
## The Pre-Processing Protocol

---

## 📌 Overview
This project builds a fitted, leak-free preprocessing pipeline
for the PlaceMux student-to-job matching platform.
The pipeline handles missing values, scales numeric features,
and encodes categorical features consistently at both
train and inference time.

---

## 🎯 Objective
- Define required transforms per feature type
- Build preprocessing pipeline using ColumnTransformer
- Fit pipeline ONLY on training data (no leakage)
- Save fitted preprocessor for inference reuse

---

## 🗂️ Project Structure
---

## ⚙️ Pipeline Structure
---

## 🚀 How to Run

### 1. Clone the repo
```bash
git clone https://github.com/pavankatta133-pavan/PlaceMux_Task4.git
cd PlaceMux_Task4
```

### 2. Create virtual environment
```bash
python -m venv myenv
myenv\Scripts\activate
```

### 3. Install libraries
```bash
pip install -r requirements.txt
```

### 4. Open notebook
```bash
jupyter notebook placemux_phase1_task4.ipynb
```

---

## ✅ Pitfalls Avoided

| Pitfall | How Avoided |
|---------|-------------|
| Fitting scaler on all data | fit_transform() on train only |
| Train/serve drift | Saved preprocessor as .pkl file |
| Dropping rows with missing values | Used SimpleImputer inside pipeline |

---

## 🛠️ Tools & Stack

| Tool | Purpose |
|------|---------|
| Python 3.14 | Core language |
| Pandas | Data loading |
| Scikit-learn | Pipeline, Imputer, Scaler, Encoder |
| Joblib | Save/load preprocessor |
| Git | Version control |

---

## ✅ Definition of Done

- [x] Feature transform plan defined
- [x] Numeric pipeline: Impute → Scale
- [x] Categorical pipeline: Impute → Encode
- [x] Pipeline fitted on train data only
- [x] No leakage across splits verified
- [x] Preprocessor saved to artifacts/
- [x] Git committed and pushed to GitHub

---

## 👤 Author
**Pavan**
AI / ML Developer — PlaceMux Phase 1