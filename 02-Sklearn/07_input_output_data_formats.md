### Input and Output Data Formats

Scikit-Learn follows a standard format for accepting input and output data.

#### A. Input Data (x)

- Input data contains the features used to train a machine learning model.
- It is generally represented by a 2D array or DataFrame.
- Each row represents one sample (observation).
- Each column represents one feature.

#### B. Output Data (y)
- Output data contains the target values that we want the model to predict.
- It is generally represented by a 1D array or series.
- Each value corresponds to one imput sample.


Example: input and output in scikit learn

```
from sklearn.linear_model import LinearRegression

x = [
    [1200, 2, 5],
    [1500, 3, 4],
    [1800, 3, 2]
]

y = [2500000, 3200000, 4000000]

model = LienarRegression()

model.fit(x, y)

prediction = model.predict([[2000, 4, 1]])

print(prediction)
```