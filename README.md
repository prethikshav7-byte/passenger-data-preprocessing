# passenger-data-preprocessing

# 🚢 Passenger Data Preprocessing

 ## Overview

This project demonstrates basic data preprocessing techniques used in machine learning, including categorical encoding and feature scaling.

---

## Dataset

The dataset contains the following features:

* Gender
* City
* Size
* Age
* Fare

---

##  Tasks Performed

###  Categorical Encoding

* **Gender** → Label Encoding
* **City** → One-Hot Encoding (with drop_first to avoid dummy variable trap)
* **Size** → Ordinal Encoding

  * Small = 0
  * Medium = 1
  * Large = 2

---

###  Feature Scaling

* Applied **RobustScaler** to:

  * Age
  * Fare

 RobustScaler is used because the dataset contains an outlier (Fare = 450), and this scaler is resistant to outliers.

---

## 🛠️ Tools & Libraries Used

* Python
* Pandas
* Scikit-learn
* Google Colab

---

##  File

* `passenger_data_preprocessing.ipynb`

---

##  How to Run

1. Open the notebook in Google Colab
2. Run all cells
3. View the processed dataset

---

##  Author
Prethiksha

---
