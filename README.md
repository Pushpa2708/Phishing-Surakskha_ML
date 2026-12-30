# Phishing Website Detection Using Machine Learning

## Project Overview

This project focuses on exploring machine learning techniques for phishing website detection. Phishing websites attempt to deceive users into sharing sensitive information by pretending to be legitimate websites.

The project explores different machine learning classification algorithms to understand how they can be applied to phishing website identification.

## Objectives

- Explore website data for phishing website classification.
- Understand the machine learning classification workflow.
- Implement and compare different classification algorithms.
- Evaluate model performance using training and testing accuracy.
- Explore an autoencoder-based neural network approach.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib
- Seaborn

## Dataset

The project uses a CSV dataset named `5.urldata.csv`, containing website-related data for the phishing website classification task.

The dataset is included in this repository.

## Machine Learning Algorithms Explored

1. Decision Tree Classifier
2. Random Forest Classifier
3. Multi-Layer Perceptron (MLP)
4. XGBoost Classifier
5. Support Vector Machine (SVM)
6. Autoencoder Neural Network

## Project Workflow

1. **Data Loading:** Load the CSV dataset using Python.
2. **Data Preparation:** Remove the Domain column and shuffle the dataset.
3. **Data Splitting:** Split the dataset into training and testing sets using an 80:20 ratio.
4. **Model Implementation:** Explore different machine learning classification algorithms.
5. **Model Evaluation:** Compare training and testing accuracy.
6. **Model Saving:** Include the XGBoost model-saving process using Pickle.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/Pushpa2708/Phishing-Surakskha_ML.git
   ```

2. Navigate to the project folder:

   ```bash
   cd Phishing-Surakskha_ML
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy scikit-learn xgboost tensorflow matplotlib seaborn
   ```

4. Open the Jupyter Notebook.

5. Ensure `5.urldata.csv` is in the location expected by the notebook, then run the cells.

## Learning Outcomes

- Understanding the basic machine learning workflow.
- Working with website-related classification data.
- Exploring multiple machine learning algorithms.
- Understanding training and testing data.
- Comparing model performance using accuracy.
- Learning how to save a machine learning model using Pickle.

## Conclusion

This project explores the application of machine learning in phishing website detection through the implementation and comparison of multiple classification algorithms. It provides practical exposure to data preparation, model development, performance evaluation, and machine learning workflows.
