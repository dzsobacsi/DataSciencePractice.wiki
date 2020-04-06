## Seaborn

|  What  |  How  |
|----|----|
| Import seaborn| `import seaborn as sns` |
| Boxplot | `ax = sns.boxplot(x="day", y="total_bill", data=tips)` |
| Regplot | `ax = sns.regplot(x="total_bill", y="tip", data=tips)` |
| Pariplot (pariwise scatter plots and hystograms) | `sns.pairplot(df, diag_kind='kde')` |