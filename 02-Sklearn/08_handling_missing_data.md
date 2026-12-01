### Handling Missing Data

Missing data handling is one of the most important steps in machine learning's data preprocessing.

In real-world datasets, some values may be missing because of:

- Users not providing information.
- Errors during data collection.
- Sensors or system failure.
- Data corruption.
- Incomplete surveys or words.

Before training a machine learning model, we generally need to handle these missing values.

In python, missing values van be represented using:

- NaN (Numpy)
- None (Python)
- Pd-NA (Pandas)

<hr>

### How to identityfy missing values using pandas?

```
import pandas as pd

data = {
    'A' : [1, , 3],
    'B' : [, 2, 3]
}

df = pd.DataFrame(data)

df.isnull()

# count missing values in each columns
df.isnull().sum()

# check whether a particular value is missing
pd.isna(df['A'])
```

<hr>

### Ways to handle missing values

There are several ways to handle missing values, and one common approach is imputation.

#### SimpleImputer

- ```SimpleImputer``` is a scikit-learn preprocessing class used to replace missing values with a specified statistical value or constant.
- Instead of removing rows containing missing vlaues ```SimpleImputer``` fills those missing values with appropriate replacement values.

Syntax:

```
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy='mean')

x_imputed = imputer.fit_transform(x)
```

here:

- ```SimpleImputer()``` creates an imputer object.
- ```strategy``` defines how missing values should be replaced.
- ```fit()``` learns the replacement values from the trainig data.
- ```transform()``` replaces the missing values.
- ```fit_transform()``` performs both ```fit()``` and ```transform()`` operations.

SimpleImputer supports these strategies:

- ```mean```
    - Replace with column mean.
    - Best suited for numerical data without significant outliers.
    
    Example:

    ```
    from sklearn.impute import SimpleImputer

    imputer = SimpleImputer(strategy='mean')

    x_imputed = imputer.fit_transform(x)
    ```

- ```median```
    - Replace with column median.
    - Best suited for numerical data with outliers or skewness.

    Example:

    ```
    from sklearn.impute import SimpleImputer

    imputer = SimpleImputer(strategy='median')

    x_imputed = imputer.fit_transform(x)
    ```

- ```most_frequent```
    - Repalce with most frequent value.
    - Best suited for categorical data.

    Example:

    ```
    from sklearn.impute SimpleImputer

    imputer = SimpleImputer(strategy='most_frequent')

    x_imputed = imputer.fit_transform(x)
    ```

- ```constant```
    - Replace with a specified value.

    Example:

    ```
    from sklearn.impute import SimpleImputer

    imputer = SimpleImputer(strategy='constant' fill_vlue='unknown')

    x_imputed = imputer.fit_transform(x)
    ```

    Fro numerical data:

    ```
    imputer = SimpleImputer(strategy='constant', fill_value=0)
    ```

    ***Important:*** *Zero is not always a suitable replacement. It can change the meaning and distribution of your data.*