# Iris Flower Classification Project

## Project Overview

This project uses **machine learning** to classify Iris flowers into three species: **Setosa, Versicolor, and Virginica**, based on sepal and petal measurements.  

The goal is to build a model that can **predict the species of a flower** given its measurements, and to visualize the data to understand how the features differ among species.  

It’s designed for **beginners in data science** to learn the full workflow:
- Data exploration
- Visualization
- Model training
- Evaluation
- Interactive predictions

---

## Tools & Libraries

- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Joblib  

---

## Dataset

The **Iris dataset** is a classic dataset in machine learning:  

- 150 samples, 50 per species  
- Features measured:
  - Sepal length (cm)
  - Sepal width (cm)
  - Petal length (cm)
  - Petal width (cm)
- Target:  
  - Species: Setosa, Versicolor, Virginica  

Available directly via `scikit-learn`.

---

## Project Steps

1. **Load and Explore Data**  
   - Load dataset into a Pandas DataFrame  
   - Inspect first few rows, check for missing values, explore basic statistics  

2. **Data Visualization**  
   - **Scatter plots** to explore relationships between features  
   - **Histograms** to see distribution of features by species  
   - **Pairplots** to visualize all feature combinations and see clusters/overlaps  

3. **Prepare Data**  
   - Separate features (`X`) and target (`y`)  
   - Split into **training (80%)** and **testing (20%)** sets  

4. **Train the Model**  
   - Use **Random Forest Classifier**  
   - Train on the training set  

5. **Evaluate the Model**  
   - Use **accuracy score**, **confusion matrix**, **classification report**  
   - Assess which species are predicted well and where misclassifications occur  

6. **Save the Model**  
   - Save trained model using **Joblib** for later predictions  

7. **Interactive Prediction Tool**  
   - Users can input **sepal and petal measurements** to predict species  
   - Option to predict multiple flowers in a loop until the user chooses to stop  

---

## Example Predictions

```text
Enter Sepal length (cm): 5.1
Enter Sepal width (cm): 3.5
Enter Petal length (cm): 1.4
Enter Petal width (cm): 0.2

Predicted species: Setosa