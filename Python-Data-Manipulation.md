### Pandas Data Series: Create and display a one-dimensional array-like object containing an array of data
> `import pandas as pd`
> ` ds = pd.Series([1,2,3,4])`
> ` print(ds)`

### Output the type of data and Convert series to list
> `print(type(ds))`
> `print(ds.tolist())`
> `print(type(ds.tolist()))`

### Compare two series
> `print(ds1 == ds2)`

> `pd.to_numeric(ds)`
> `pd.DataFrame(data = dict)`
> `df.ix[:,4]` get a column from data frame and it's a series