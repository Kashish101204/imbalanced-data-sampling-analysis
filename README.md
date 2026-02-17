# 📊 Sampling Techniques for Handling Imbalanced Data

## 📌 Overview

This project focuses on handling **imbalanced datasets** using different **sampling techniques** and analyzing their impact on the performance of various **machine learning models**.

Imbalanced datasets are common in real-world scenarios such as **fraud detection**, where one class significantly outnumbers the other. In such cases, traditional models may become biased toward the majority class.

---

## 🎯 Objective

* Convert an imbalanced dataset into a balanced dataset
* Apply different **sampling techniques**
* Train multiple **machine learning models**
* Compare performance using **accuracy**
* Identify the best sampling technique for each model

---

## 📂 Dataset

The dataset used is a **credit card fraud detection dataset**, where:

* Class `0` → Non-fraudulent transactions
* Class `1` → Fraudulent transactions

### 🔍 Original Class Distribution

* Majority class (0): 763
* Minority class (1): 9

This shows a **highly imbalanced dataset**.

---

## ⚖️ Data Balancing

To handle imbalance, **Random Oversampling** was used.

### Why Oversampling?

* Prevents loss of data (unlike undersampling)
* Increases representation of minority class
* Helps models learn better patterns

### Method:

* Minority class samples were duplicated using sampling with replacement
* Final dataset was shuffled

### 📊 Balanced Distribution

* Class 0: 763
* Class 1: 763

---

## 🧪 Sampling Techniques Used

Five sampling techniques were applied to create different subsets of data:

### 1. Simple Random Sampling

Randomly selects a subset of data points.

✔ Easy to implement
❌ May not preserve structure

---

### 2. Systematic Sampling

Selects every *k-th* data point.

✔ Simple and fast
❌ Sensitive to ordering

---

### 3. Stratified Sampling

Maintains the same class distribution while sampling.

✔ Preserves class balance
✔ More reliable

---

### 4. Cluster Sampling

Divides data into clusters and selects entire clusters.

✔ Efficient for large datasets
❌ May lose diversity

---

### 5. Bootstrap Sampling

Sampling with replacement to create new datasets.

✔ Adds variability
✔ Improves robustness

---

## 🤖 Machine Learning Models

Five models were trained and evaluated:

| Model               | Description                     |
| ------------------- | ------------------------------- |
| Logistic Regression | Linear model for classification |
| Decision Tree       | Tree-based model                |
| Random Forest       | Ensemble of decision trees      |
| SVM                 | Support Vector Machine          |
| KNN                 | Distance-based model            |

---

## ⚙️ Methodology

1. Load dataset
2. Perform data preprocessing
3. Balance dataset using oversampling
4. Apply five sampling techniques
5. Split data into training and testing sets
6. Train five machine learning models
7. Evaluate using **accuracy score**
8. Store results in a comparison table
9. Visualize results using a bar graph

---

## 📊 Results Table

| Model               | Simple Random | Systematic | Stratified | Cluster   | Bootstrap |
| ------------------- | ------------- | ---------- | ---------- | --------- | --------- |
| Logistic Regression | 0.939         | 0.928      | 0.893      | 0.836     | **0.944** |
| Decision Tree       | **0.995**     | 0.987      | 0.995      | 0.984     | 0.987     |
| Random Forest       | **1.000**     | **1.000**  | **1.000**  | **1.000** | **1.000** |
| SVM                 | 0.991         | 0.974      | 0.958      | 0.918     | **0.997** |
| KNN                 | 0.981         | 0.961      | 0.958      | 0.869     | **0.993** |

---

## 📈 Result Analysis

### 🔹 Logistic Regression

* Best: **Bootstrap Sampling**
* Reason: More diverse data improves linear model performance

### 🔹 Decision Tree

* Best: **Simple Random Sampling**
* Reason: Tree models are robust to data variation

### 🔹 Random Forest

* Best: All techniques performed equally well
* Reason: Ensemble learning handles imbalance effectively

### 🔹 SVM

* Best: **Bootstrap Sampling**
* Reason: Benefits from diverse data and scaling

### 🔹 KNN

* Best: **Bootstrap Sampling**
* Reason: Distance-based model improves with more samples

---

## 📊 Graph Explanation
<img width="715" height="355" alt="image" src="https://github.com/user-attachments/assets/66058f36-4366-4ab5-96a2-d45f014c0350" />

A bar graph was plotted to compare accuracies across models and sampling techniques.

### Insights:

* Bootstrap sampling consistently performs well
* Cluster sampling performs worst due to loss of information
* Random Forest achieves highest accuracy overall

---

## ⚠️ Limitations

* Accuracy can be misleading for imbalanced datasets
* Oversampling may cause **overfitting**
* Duplicate data may leak into train/test split

---

## 💡 Improvements

* Use **F1-score, Precision, Recall** instead of accuracy
* Apply **SMOTE** instead of random oversampling
* Use **cross-validation** for better evaluation

---

## 🏆 Conclusion

* Sampling techniques significantly impact model performance
* **Bootstrap Sampling** performed best overall
* **Random Forest** showed highest robustness
* Choice of sampling method depends on dataset and model

---

## 🧠 Key Learnings

* Class imbalance affects model performance
* Accuracy alone is not sufficient
* Sampling techniques help balance datasets
* Different models react differently to sampling methods

---

## 📌 Note

This project demonstrates how combining **sampling techniques with machine learning models** can improve performance on imbalanced datasets.

---

## 🚀 Author

Kashish Gupta
