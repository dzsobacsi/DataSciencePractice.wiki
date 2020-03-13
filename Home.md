# Data Science Notes

## Pandas

|  What  |  How  |
|----|----|
| Import pandas| `import pandas as pd` |
| Read a csv to a dataframe | `df = pd.read_csv("https:\\....")` |
| Head | `df.head()` |
| Data type of each column | `df.dtypes` |
| Statistical summary | `df.describe()` |
| Select some columns | `df[['column1', 'column2']]` |
| Delete a column | `df.drop('price',axis=1, inplace=True)` |
| Replace NaN to something |  `df['column'].replace(np.nan, something, inplace=True)`  |
| Mean of a column | `df['column'].mean()` |
| Count the number of unique values | `df['column'].count_values()` |
| Pairwise correlation of columns | `df.corr()` |

## Seaborn

|  What  |  How  |
|----|----|
| Import seaborn| `import seaborn as sns` |
| Boxplot | `ax = sns.boxplot(x="day", y="total_bill", data=tips)` |
| Regplot | `ax = sns.regplot(x="total_bill", y="tip", data=tips)` |

## Sklearn

### Split data into training and testing data 
```
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x_data, y_data, test_size=0.3, random_state=1)
```

### Polynomial Features
```
from sklearn.preprocessing import PolynomialFeatures
poly = PolynomialFeatures(2)
X_poly = poly.fit_transform(X)
Y_poly = poly.fit_transform(Y)
```

### Linear Regression
```
from sklearn.linear_model import LinearRegression
lre=LinearRegression()
lre.fit(x_train, y_train)
print(lre.score(x_test, y_test))
```

### Ridge Regression
Linear regression with regularization parameter alpha
```
from sklearn.linear_model import Ridge
rdg = Ridge(alpha=0.1)
rdg.fit(x_train, y_train)
rdg.score(x_test, y_test)
```

### Cross Validation
cross_val_score returns a list of R^2-s for each partition used as a test set. In the example below, lr is a trained linear regression model, cv is the number of partitions we use for the cross validation.
```
from sklearn.model_selection import cross_val_score
score = cross_val_score(lr, x_data, y_data, cv=4)
print(score)
print(score.mean())
```

cross_val_predict returns a cross-validated estimate for each input data point
```
from sklearn.model_selection import cross_val_predict
predictions = cross_val_predict(lr, x_data, y_data, cv=4)
print(predictions[:5])
```



## IPython

|  What  |  How  |
|----|----|
| Hide output| `%%capture` |
| Show plots inline in the notebook | `%matplotlib inline` |
