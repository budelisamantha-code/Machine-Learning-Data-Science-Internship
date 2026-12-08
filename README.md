# Machine-Learning-Data-Science-Internship
A hands-on machine learning project exploring the Iris dataset using Python, Pandas, Scikit-learn and Seaborn. Implements and compares Logistic Regression and Decision Tree models through data analysis, cross-validation and performance evaluation.

Multi Class Benchmark Classification Pipeline on Iris Dataset
Data loading.py
- There are no missing values in the dataset, so we don't need to handle them.
- There is one duplicate value in the dataset, based on this context, we don't need to handle them.
- All values are the correct data type, so we don't need to handle them.
- There are outliers in the dataset:
  - Setosa - petal length, petal width, and sepal length.
  - Versicolor - petal length.
  - Virginica - sepal width and sepal length.
- This should be kept in mind when using the StandardScaler since it is sensitive to outliers.
Exploratory data analysis
Which feature appears to separate Setosa from the other two species most clearly?
- Petal length appears to separate Setosa from the other two species most clearly.
- Petal width also appears to separate Setosa from the other two species most clearly.
- Sepal length also appears to separate Setosa from the other two species most clearly.
- Sepal width also appears to separate Setosa from the other two species most clearly.
Do Versicolor and Virginica overlap more than Setosa and Versicolor?
- Yes, Versicolor and Virginica overlap more than Setosa and Versicolor.
Which feature combination appears to provide the clearest separation between all three species?
- Petal length and petal width appear to provide the clearest separation between all three species.
- Petal length and sepal width also provide a good separation between all three species.
- Petal length and sepal length also provide a good separation between all three species.
- Petal width and sepal width also provide a good separation between all three species.
- Petal width and sepal length also provide a good separation between all three species.
Are we supposed to measure horizontally or vertically? Or both? Both.
Modeling
Both Logistic Regression and Decision Tree classifiers were successfully implemented and evaluated using the Iris dataset.

Logistic Regression achieved a testing accuracy of 93.33% and a mean cross-validation accuracy of 95.83%.
The Decision Tree classifier also achieved a testing accuracy of 93.33%, with a mean cross-validation accuracy of 95%.

Although the Decision Tree achieved 100% training accuracy, the difference between its training and testing performance suggests some overfitting.

Overall, Logistic Regression demonstrated slightly better average cross-validation accuracy, while Decision Tree produced more consistent cross-validation results. Neither model demonstrated a clear overall advantage.
