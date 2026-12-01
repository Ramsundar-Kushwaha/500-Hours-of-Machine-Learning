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

<hr>

### Numpy Arrays and Pandas Dataframes integration

Scikit-learn work directly with both numpy and pandas DataFrames

#### A. Numpy Interation

- Numpy arrays are commonly used for numerical computations in machine learning.
- Scikit-Learn accepts numpy arrays directly.
- Most scikit-learn operations internall works with numerical array representation.

Example:

```
import numpy as np
from sklearn.linear_model import LinearRegression

x = np.array([
    [1200, 2, 5],
    [1500, 3, 4],
    [1800, 3, 2]
])

y = np.array([2500000, 3200000, 4000000])

model = LinearRegression()
model.fit(x, y)
pritn(model.predict(np.array([[2000, 4, 1]])))
```

#### B. Pandas DataFrame Integration

- Pandas DataFrames store data in tabular format.
- They provide column names, making datasets easier to understand and manage.
- Scikit-Learn can directly accept pandas DataFrames as input.

Example:

```
import pandas as pd
from sklearn.linear_model import LinearRegression

data = {
    'area': [1200, 1500, 1800],
    'bedrooms': [2, 3, 3],
    'age': [5, 4, 2],
    'price': [2500000, 3200000, 4000000]
}

df = pd.DataFrame(data)

x = df[['area', 'bedrooms', 'age']]
y = df['price']

model = LinearRegression()
model.fit(x, y)

print(model.predict(pd.DataFrame([[2000, 4, 1]], columns=['area', 'bedrooms', 'age'])))
```