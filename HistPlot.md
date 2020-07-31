### HistPlot
A histplot is a graphical representation that organizes a group of data points into user-specified ranges.

Syntax
```python
bl.histplot(x, bins, cat, number_material, grid_material)
```
Keyword Arguments:
```
x                   : The array of values passed by user. It must be of number data type.
```
Optional arguments:
```
bins                : The class interval for blocking the data values.
cat                 : The array of categorical values respected to each value in array x. 
number_material     : The material color for numbers in plot. Default color is White.
grid_material       : The material color for grid in plot. Default color is White.
```
Example for using HistPlot:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("tips.csv")
x = df["day"].values
cat = df["sex"].values
bl.histplot(x=x, bins=30, cat=cat, grid_material=(4,8,1,4), number_material=(5,2,4,1))
```