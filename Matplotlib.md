## Matplotlib

|  What  |  How  |
|----|----|
|| **Set up and read data** |
| Import matplotlib| `import matplotlib as mpl` <br> `import matplotlib.pyplot as plt` |
|| **Create plots** |
| Scatter plot | `plt.scatter(df.columnx, df.columny,  color='blue')` |
| Line plot (in red) | `plt.plot(xarray, yarray, '-r')` |
| Bar plot | `plt.bar(categories_array, numerical_array)` |
| Horizontal bar plot | `plt.barh(categories_array, numerical_array)` |
| Histogram | `plt.hist(data)` |
| Visualize a matrix as a color map | `plt.matshow(matrix, cmap=colormap)` |
| Plot an image <br> *X can be scalar, RGB or RGBA* | `plt.imshow(X)` |
|| **Decorate plots** |
| Add title | `plt.title("title")` |
| Add axis label | `plt.xlabel("label")` <br> `plt.ylabel("label")` |
| Add grid | `plt.grid(True)` |
| Add text to plot | `plt.text(x, y, text)` |
| Annotate a chart | an arrow: <br> `plt.annotate('', xy=(32, 70), xytext=(28, 20), xycoords='data', arrowprops=dict(arrowstyle='->', connectionstyle='arc3', color='blue', lw=2))` <br> a piece of text <br> `plt.annotate('a piece of text', xy=(28, 30), rotation=72.5, va='bottom', ha='left')` |
| Add a colorbar | `plt.colorbar()` |
