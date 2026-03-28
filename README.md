# 📦 Student Performance Analysis & Prediction (Part 4)

## 📌 Overview

This project analyses student performance data using **Pandas, Matplotlib, Seaborn, and Machine Learning (scikit-learn)**.
The goal is to explore patterns in academic performance and build a model to predict whether a student will **Pass or Fail**.

---

## 📂 Project Structure

```
python-assignment-part4/
│── part4_visualization_ml.ipynb
│── students.csv
│── plot1_bar.png
│── plot2_hist.png
│── plot3_scatter.png
│── plot4_box.png
│── plot5_line.png
│── plot6_seaborn_bar.png
│── plot7_seaborn_scatter.png
│── plot8_feature_importance.png
│── README.md
```

---

## 📊 Task 1 — Data Exploration

* Loaded dataset using Pandas
* Checked structure using `.head()`, `.shape`, `.dtypes`
* Generated summary statistics using `.describe()`
* Counted pass/fail students
* Compared average subject scores for pass vs fail students
* Identified the top-performing student based on average score

---

## 📈 Task 2 — Data Visualization (Matplotlib)

Created the following plots:

* 📊 Bar chart — average score per subject
* 📉 Histogram — distribution of math scores
* 🔵 Scatter plot — study hours vs average score (Pass vs Fail)
* 📦 Box plot — attendance distribution
* 📈 Line plot — math vs science scores

All plots were saved as `.png` files and displayed inline.

---

## 🎨 Task 3 — Data Visualization (Seaborn)

* Created bar plots comparing **math & science scores (Pass vs Fail)**
* Created scatter plot with regression lines for **attendance vs performance**
* Saved plots as `.png`

**Comparison:**
Seaborn made plotting easier and more visually appealing with less code, while Matplotlib required more manual customization but provided more control.

---

## 🤖 Task 4 — Machine Learning

Built a **Logistic Regression model** to predict student performance.

### ✔ Steps:

* Feature selection & target separation
* Train-test split (80-20)
* Feature scaling using StandardScaler
* Model training

### 📊 Results:

* Training Accuracy: **1.00**
* Test Accuracy: **1.00** *(due to small dataset)*

### 🔍 Feature Importance:

* English score had the highest impact
* Attendance and study hours were also strong predictors
* All features positively influenced passing probability

### 🧪 New Student Prediction:

* Predicted: **Pass**
* High confidence (~90%)

---

## ⚠️ Important Note

This dataset is very small (15 samples), so model accuracy may not generalize well.
The objective of this project is to demonstrate the **complete ML workflow**, not to achieve perfect accuracy.

---

## 🛠️ Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* scikit-learn

---

## 🚀 How to Run

1. Open the notebook:

   ```
   part4_visualization_ml.ipynb
   ```
2. Run all cells step-by-step
3. Ensure `students.csv` is in the same folder

---

## 👨‍💻 Author

Shivam Singh Bhadauria

---

## ✅ Conclusion

This project demonstrates:

* Data exploration
* Visualization techniques
* Machine learning pipeline
* Model evaluation and interpretation

It provides a complete beginner-to-intermediate level understanding of **data analysis and prediction workflows**.

