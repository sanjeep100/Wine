Wine Quality Prediction

Coursework 1 for CU6051NP Artificial Intelligence (Informatics College Pokhara / London Metropolitan University).

This project proposes a machine learning solution that predicts the quality score of red and white wine from laboratory measurements. It is a conceptual design: the models have not yet been built or tested.

Dataset

UCI Wine Quality (Cortez et al., 2009)

6,497 wines (1,599 red, 4,898 white)
11 physicochemical features
Target: quality score (0 to 10 scale)
Algorithms
Linear Regression (baseline)
Ridge Regression
Decision Tree
Random Forest
K-Nearest Neighbours
Proposed Workflow
Combine the red and white data and add a wine type column.
Split into 80% training and 20% test data.
Scale features for Ridge Regression and KNN, using training data only.
Tune and compare the models with cross-validation.
Train the best model on all the training data.
Check it once on the test data using MAE, RMSE and R².
Planned Tools

Python, pandas, matplotlib, scikit-learn and Jupyter Notebook.

Further Work
Build and test the five models.
Handle the unbalanced quality scores.
Try Gradient Boosting.
Make a simple app for entering wine measurements.
