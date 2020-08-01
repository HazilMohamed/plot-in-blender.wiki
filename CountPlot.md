A countplot shows the counts of observations in each categorical bin using bars. Each entity of the categoric variable is represented as a bar. The size of the bar represents its count.

Syntax:
```python
bl.countplot(x, cat, number_material, grid_material)
```
Keyword Arguments:
```
x                   : The array of values passed by user. It must be of number data type.
```
Optional arguments:
```
cat                 : The array of categorical values respected to each value in array x. 
number_material     : The material color for numbers in plot. Default color is White.
grid_material       : The material color for grid in plot. Default color is White.
```
Example:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("tips.csv")
x = df["day"].values
cat = df["sex"].values
bl.countplot(x=x, cat=cat, number_material=(5,2,4,1), grid_material=(4,8,1,4))
```
<p align="center"><img src="https://raw.githubusercontent.com/HazilMohamed/plot-in-blender/master/res/wiki/countplot.png"></p>

