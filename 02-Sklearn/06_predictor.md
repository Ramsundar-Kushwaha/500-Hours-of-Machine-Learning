### What is Predictor?

A predictor is an estimator in scikit-learn from that learns the relationship between input features and an output variable, and then uses that learned relationship to predict new output.

Based on the task, predictors can be classified into the ```classification```, ```regression``` and ```unsupervised learning``` categories, depending on the task.

<hr>

### 1. Classification predictors

- Used to predict categories or classes
- These predict discrete class labels.
- Example: spam detection, disease classification, sentiment classification.

Common examples:

- ```LogisticRegression``` : Linear model for binary/multi-class classification
- ```KNeighbouresClassifier``` : Classifies based on nearest training examples.
- ```SVC (Support Vector Classification)``` : Finds optimal decision boundaries.
- ```DecisionTreeClassifier``` : Splits data based on feature thresholds
- ```RandomForestClassifier``` : Ensemble of decision trees.
- ```GradientBoostingClassifier``` : Sequential tree ensemble.
- ```GaussianNB``` : Naive Bayes calssifier for Gaussian features

<hr>

### 2. Regression predictors

- Used to predict numerical values.
- Thes predict continous target values.
- Example: house prices, salary, temperature etc.

Common example:

- ```LinearRegression``` - Ordinary least squares regression.
- ```RidgeRegression```, ```Lasso```, ```ElasticNet``` - Regularized lienar regression.
- ```SVR (Support Vector Regression)``` : Non-linear regression with kernels.
- ```GradientBoostingRegressor``` : Ensemble of regression trees.
- ```RandomForestRegressor``` : Ensemble of regression trees

<hr>

### 3. Unsupervised learning predictors

- These model data structure without labels.

- ```KMeans``` : Clustering into 'K' spherical clusters.
- ```DBSCAN``` : Density-based clustering.
- ```PCA``` : Linear dimensionality reduction.
- ```t-SNE``` : Non-linear dimensionality reduction for visualization.

<hr>

### How to choose a predictor?

- Predictor selection is an experimental process
- You don't usually know the best predictor before training.
- For selecting a predictor, you should consider:
    - **1. Problem type:** Regression, classification or clustering?
    - **2. Dataset size:** Small or Large?
    - **3. Data relationships:** Linear or nonlinear?
    - **4. Interpretability:** Do you need to explain the model's decisions?
    - **5. Performance:** Which model performs better on unseen data?
    - **6. Training time:** How much computational power is available?

For example, if you are predicting house prices:

- Start with ```LinearRegression```.
- Try ```Ridge``` and ```Lasso```.
- Try ```DecisionTreeRegressor```.
- Try ```RandomForestRegressor```.
- Compare their performance using appropriate evaluation metrics and cross-validation.

Example:

```
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier

models = [LogisticRegression(), RandomForestClassifier(n_estimators=100)]

for model in models:
    scores = cross_val_score(model, x_trian, y_train, cv=5)
    print(model.__class__.__name__, scores.mean(), scores.std())
```

Pick the model with the 'highest mean score' (or best balance of bias/variance).

**Tune  hyperparameters:** if one model is promising, optimize its parameters with:
- ```GridSearchCV``` (exhaustive search)
- ```RandomizedSearchCV``` (stochastic search)

**In short:**

1. Define the task
2. Pick candidates estimators(predictors)
3. Compare via cross-validation
4. Tune hyperparameters
5. Train final model

This workflow ensures you choose a predictor that is both appropriate for your data and optimal for your problem.

<hr>

### Important methods of predictors

- ```fit()``` : Learns from training data.
- ```predict()``` : Predicts output for new data.
- ```predict_proba()``` : Returns class probablities, if supported.
- ```score()``` : Evaluates the model using its default scoring method, if supported.

Example:

```
from sklearn.datasets import load_iris
from sklearn.model_selection imprt train_test_split
from sklearn.ensemble import RandomForestClassifier

iris = load_iris()
x, y = iris.data, iris.target
x_trian, x_test, y_trian, y_test = train_test_split(x, y, random_state=42)

clf = RandomForestClassifier()
clf.fit(x_train, y_trian)
predictions = cls.predict(x_test)
```