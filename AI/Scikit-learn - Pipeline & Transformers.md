##### why pipelines instead of functions
- data leakage
- compatibility with cv and grid score
- efficient

note : scikit learn refers to estimators as object that has fit() method 
not the probability one
eg : SimpleImputer is an estimator = learns mean by fitting data and then transforms it 
Calling `fit` on the pipeline is the same as calling `fit` on each estimator in turn, `transform` the input and pass it on to the next step.

### Transformer
transformer is also an estimator (we can make a custom estimator too)
Transformer is a class and inherits get_params() and set_params() method form BaseEstimator 
and fit_transform() from TransformerMixin class

and it **must** contain fit(), transform(), fit_transform(), get_params() and set_params(). The method **fit()** fits the pipeline; **transform()** applies the transformation; and the combined **fit_transform()** method fits and then applies the transformation to the same dataset.

so in our code we only need to implement fit() and transform() others are inherited
fit_transform() also we dont need to implement it takes fit and transform and does implicitely

eg  ->

```python
from sklearn.base import BaseEstimator, TransformerMixin
import pandas as pd
import numpy as np

class CustomImputer(BaseEstimator, TransformerMixin):
    def __init__(self):
        # no hyperparameters here, but you could add strategy='mean' etc.
        pass

    def fit(self, X, y=None):
        X = pd.DataFrame(X)
        # identify numeric and categorical columns
        self.num_cols_ = X.select_dtypes(include=["int64", "float64"]).columns
        self.cat_cols_ = X.select_dtypes(include=["object", "category"]).columns

        # compute statistics
        self.num_medians_ = X[self.num_cols_].median()
        self.cat_modes_ = X[self.cat_cols_].mode().iloc[0]

        return self  # always return self

    def transform(self, X):
        X = pd.DataFrame(X).copy()
        # fill missing values
        X[self.num_cols_] = X[self.num_cols_].fillna(self.num_medians_)
        X[self.cat_cols_] = X[self.cat_cols_].fillna(self.cat_modes_)
        return X

```

`__init__` is used when we want to add a strategy lets say we want to impute using mean and not median we can define strategy (ask from user) and store as class variable then just some if else statement

### Pipelines
pipeline is the composite of estimators, all the steps should be a transformer except the last one it could be transformer/predictor/clustering estimator (it doesnt have predict() method )

so a **pipeline of transformers is itself a transformer**

built using `make_pipeline()`
eg : `make_pipeline(StandardScaler(), GaussianNB(priors=None))`

or we can go more customizable way 
```python
numeric_transfomer = Pipeline(steps=[
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

categorical_transformer = Pipeline(steps=[
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("onehot", OneHotEncoder(handle_unknown="ignore"))
])
```

to access parameters in a pipeline
```python
pipe = Pipeline(steps=[("reduce_dim", PCA()), ("clf", SVC())])
pipe.set_params(clf__C=10)
```
syntax is `"estimator_name"__"parameter_name"`

#### Column Transformer
special transformer in scikit-learn that allows you to **apply different transformations to different subsets of columns** in a dataset

we can use the above defined numerical and categorical transformer and apply them to seperate columns using this 
```python
preprocessor = ColumnTransformer(
    transformers=[
        ("num", numeric_transformer, numeric_features),
        ("cat", categorical_transformer, categorical_features)
    ]
)
```


### from function to pipeline

```python
import pandas as pd
from sklearn.model_selection import train_test_split

def basic_preprocess(file_path: str, target_col: str = None, test_size: float = 0.2, random_state: int = 42):
    """
    - Load dataset
    - Show head(5)
    - Train-test split
    - basic insights (column, types, unique values, missing values)
    - Remove constant columns (only 1 unique value)
    - Remove duplicate rows
    """
    df = pd.read_csv(file_path)

    print("first 5 rows:")
    print(df.head(5))

    # train-test split
    if target_col:
        X = df.drop(columns=[target_col])
        y = df[target_col]
        X_train, X_test, y_train, y_test = train_test_split(
            X, y, test_size=test_size, random_state=random_state, stratify=y
        )
        print(f"\n Train shape: {X_train.shape}, Test shape: {X_test.shape}")
    else:
        X_train, X_test = train_test_split(df, test_size=test_size, random_state=random_state)
        y_train = y_test = None
        print(f"\n Train shape: {X_train.shape}, Test shape: {X_test.shape}")

    # some basic insights
    print("\n Column Types:")
    print(X_train.dtypes.value_counts())

    print("\n Unique Value Counts (first 15 cols):")
    for col in X_train.columns[:15]:
        print(f"{col}: {X_train[col].nunique()} unique")

    missing = X_train.isnull().mean().sort_values(ascending=False)
    print("\n Missing values (% of rows):")
    print(missing[missing > 0])

    
    # drop constant columns
    nunique = X_train.nunique()
    constant_cols = nunique[nunique == 1].index.tolist()
    if constant_cols:
        print(f"\n dropping constant columns: {constant_cols}")
        X_train = X_train.drop(columns=constant_cols)
        X_test = X_test.drop(columns=constant_cols, errors='ignore')
    else:
        print("\n no duplicate columns")

    # drop duplicate rows
    before = X_train.shape[0]
    X_train = X_train.drop_duplicates()
    after = X_train.shape[0]
    if before != after:
        print(f"Dropped {before - after} duplicate rows from training data")
    else:
        print(" no duplicate rows")

    return X_train, X_test, y_train, y_test

```

we can use this function honestly too its useful as in it does basic preprocessing and we can add graphs into this function so we get a good boilerplate
then we can use pipeline for transformation of data 

to avoid cv leakage etc 


```python
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.impute import SimpleImputer
from sklearn.base import BaseEstimator, TransformerMixin

class DropConstantColumns(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        self.constant_cols_ = X.columns[X.nunique() == 1].tolist()
        return self

    def transform(self, X):
        return X.drop(columns=self.constant_cols_, errors='ignore')

class DropDuplicateRows(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        return self 

    def transform(self, X):
        return X.drop_duplicates()


# Separate columns
numeric_features = []
categorical_features = []

# Numeric pipeline
numeric_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

# Categorical pipeline
categorical_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(handle_unknown="ignore"))
])

# ColumnTransformer
preprocessor = ColumnTransformer([
    ("num", numeric_pipeline, numeric_features),
    ("cat", categorical_pipeline, categorical_features)
])

# Full pipeline including custom transformers
full_pipeline = Pipeline([
    ("drop_columns", DropConstantColumns()),
    ("drop_rows", DropConstantRows()),
    ("preprocessor", preprocessor)
])

```

ok lets say we did that function only and got our x train x test everything
now we can simply fit and then transform using this pipeline

```python
# Fit and transform training data
X_train_preprocessed = preprocessor.fit_transform(X_train)

# Transform test data
X_test_preprocessed = preprocessor.transform(X_test)

```
note that we dont fit on test data because parameters we get must be correct for test data (say mean on low amt of test data wont actually be correct)

