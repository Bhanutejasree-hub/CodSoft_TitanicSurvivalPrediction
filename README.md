#  Titanic Survival Prediction using Machine Learning

##  Project Overview
This project predicts whether a passenger survived the Titanic disaster using Machine Learning. The model is trained on the Titanic dataset after performing data preprocessing, feature engineering, and classification.

The objective is to understand the complete Machine Learning workflow, including data cleaning, preprocessing, model training, and performance evaluation.

---

##  Objectives
- Analyze the Titanic dataset.
- Handle missing values.
- Encode categorical features.
- Train a Machine Learning classification model.
- Predict passenger survival.
- Evaluate the model's performance.

---

##  Dataset
The dataset contains information about Titanic passengers, including:

- PassengerId
- Survived (Target Variable)
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

Target Variable:
- **Survived**
  - 0 → Did Not Survive
  - 1 → Survived

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

#   Data Preprocessing

The following preprocessing steps were performed:

- Loaded the Titanic dataset.
- Checked dataset information.
- Identified missing values.
- Filled missing Age values using the median.
- Filled missing Embarked values using the mode.
- Removed the Cabin column because of excessive missing values.
- Encoded categorical columns (Sex and Embarked) using Label Encoding.
- Removed unnecessary columns:
  - PassengerId
  - Name
  - Ticket



##  Machine Learning Model

Model Used:

- Random Forest Classifier

Dataset Split:

- Training Data: 80%
- Testing Data: 20%


##  Model Evaluation

The model was evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

These evaluation metrics help measure how accurately the model predicts passenger survival.


## ⚠ Challenges Faced

During the development of this project, a few issues were encountered and resolved:

- Initially, Logistic Regression produced a **"ValueError: Input y contains NaN"** because the target column contained missing values during experimentation.
- The issue was resolved by properly handling missing values before model training.
- Different preprocessing approaches were explored before selecting the final workflow.
- Random Forest Classifier was ultimately used as the final model after successful preprocessing.

These challenges helped improve understanding of data preprocessing and the importance of handling missing values correctly.


##  Learning Outcomes

Through this project, I learned:

- Data preprocessing techniques
- Handling missing values
- Feature encoding
- Train-test splitting
- Classification using Random Forest
- Model evaluation using various metrics
- Debugging common Machine Learning errors


##  Conclusion

This project demonstrates a complete Machine Learning classification pipeline using the Titanic dataset. Starting from data preprocessing to model training and evaluation, it showcases the importance of clean data and proper feature preparation. Additionally, resolving issues such as missing values and model training errors provided valuable practical experience in building reliable Machine Learning models.
