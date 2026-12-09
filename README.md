# 🩺 Breast Cancer Diagnosis Classification using Machine Learning

An end-to-end Machine Learning classification project built in **Python** and **Google Colab** to predict whether a tumor is **Malignant** or **Benign** based on diagnostic features. The model achieves **~96.49% accuracy** using a Random Forest Classifier.

---

## 📌 Project Overview
Early and accurate detection of breast cancer is critical for effective treatment. This project demonstrates a complete Data Science workflow—from data loading and preprocessing to model training, evaluation, and visual interpretation of key medical indicators.

### Key Highlights:
- **Dataset:** Wisconsin Breast Cancer Diagnostic Dataset (569 samples, 30 numerical features) via `scikit-learn`.
- **Algorithm:** Random Forest Classifier (`n_estimators=100`).
- **Performance:** Achieved **96.49% test accuracy** with minimal false negatives.
- **Visualizations:** Confusion Matrix heatmap and Top 10 Feature Importance horizontal bar chart.

---

## 🛠️ Tech Stack & Libraries
- **Language:** Python 3
- **Environment:** Google Colab
- **Data Manipulation:** `Pandas`, `NumPy`
- **Machine Learning:** `Scikit-Learn`
- **Data Visualization:** `Matplotlib`, `Seaborn`

---

## 📊 Workflow & Methodology
1. **Data Loading & Preparation:** Loaded the diagnostic dataset and structured it into a Pandas DataFrame.
2. **Train-Test Split:** Split the dataset into **80% training** and **20% testing** sets (`random_state=42`) to prevent data leakage.
3. **Model Training:** Trained an ensemble **Random Forest Classifier** to capture non-linear relationships across cell nuclei measurements.
4. **Evaluation & Insights:**
   - Evaluated classification performance using accuracy metrics and a **Confusion Matrix**.
   - Extracted and plotted the **Top 10 Most Important Features** (such as *worst area*, *worst concave points*, and *mean concave points*) driving the model's predictions.

---

## 🚀 How to Run This Project
1. Click the **"Open in Colab"** badge at the top of the `.ipynb` notebook in this repository.
2. Run the cells sequentially (`Shift + Enter`) to load the dataset, train the model, and generate the evaluation plots.
3. No external CSV downloads or local environment setups are required.

---

## 📈 Future Improvements
- Compare performance against other algorithms (XGBoost, Support Vector Machines, and Logistic Regression).
- Perform hyperparameter tuning using `GridSearchCV`.
- Deploy the trained model as an interactive web app using **Streamlit**.
