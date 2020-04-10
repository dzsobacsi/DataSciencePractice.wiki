## Pandas

|  What  |  How  |
|----|----|
|| **Set up and read data** |
| Import pandas| `import pandas as pd` |
| Read a csv to a dataframe | `df = pd.read_csv("https:\\....")` |
| Read a Excel to a dataframe | `import xlrd` <br> `df = pd.read_excel("https:\\....", skiprows=range(10), skipfooter=2)` |
|| **General functions** |
| Convert categorical data into dummy variables | `pd.get_dummies(df['column'])` |
|| **Basic info of the dataframe** |
| Head | `df.head()` |
| Data type of each column | `df.dtypes` |
| Number of rows and columns | `df.shape` |
| Column info (name, non-null count, dtype of each column) | `df.info()` |
| Statistical summary | `df.describe()` |
| Covariance of data pairs | `df.cov()` |
| Correlataion of data pairs | `df.corr()` |
| Numpy array of the dataframe | `df.values` |
|| **Manipulate columns** |
| Select some columns | `df[['column1', 'column2']]` |
| Delete a column | `df.drop('price',axis=1, inplace=True)` |
| Rename columns | `df.rename(columns={'OdName':'Country', 'AreaName':'Continent', 'RegName':'Region'}, inplace=True)` |
| Mean of a column | `df['column'].mean()` |
| Count the number of unique values | `df['column'].count_values()` |
|| **Manipulate rows** |
| Set a column as a row index | `df.set_index('Country', inplace=True)` |
| Reset row indices back to numbers | `df.reset_index()` |
|| **Manipulate the dataframe** |
| Transpose the dataframe | `df.transpose()` <br> `df.T`|
| Sort according to a column | `df.sort_values(['column'], ascending=False, inplace=True)` |
| Select a row | `df.loc[index]` |
| Select a part of a row | `df.loc[index, ["names", "of", "the", "columns"]]` |
| Select based on row and column index | `df.iloc[0:5, :]` |
| Filtering | `df[df["column"] == value]` | 
| Select one cell | `df.loc[index, column]` <br> `df.iloc[[x, y]]`|
| Group and sum <br> *after groupby, it is necessary to use some function like sum, count, mean, std, etc.* | `df.groupby("column", axis = 0).sum()` |
|| **Manipulate data** |
| Math operations over the dataframe | `df.add(x)` <br> `df.mul(x)` <br> `df.div(x)` <br> etc. |
| Round to 2 decimals | `df.round(2)` |
| Replace NaN to something |  `df['column'].replace(np.nan, something, inplace=True)`  |
| Remove rows where the value of the given column cannot be converted to a number <br> *The term in the bracket is a boolean vector* | `df = df[pd.to_numeric(df['column'], errors='coerce').notnull()]` |
|| **Plotting** |
| Line plot (either of a series or a dataframe) | `df.plot(kind='line', figsize=(10,6))` |
| Area plot | `df.plot(kind='area', alpha=0.25, stacked=False, figsize=(10,6))` |
| Histogram | `df.plot(kind='hist', figsize=(10,6), xticks=bin_edges)` |
| Bar chart | `df.plot(kind='bar', figsize=(10,6))` |
| Horizontal bar chart | `df.plot(kind='barh', figsize=(10,6))` |
| Pie chart | `df.plot(kind='pie')` |
| Box plot | `df.plot(kind='box')` |
| Scatter plot | `df.plot(kind='scatter', x="columnx", y="columny", s=[bubble_weights])` |