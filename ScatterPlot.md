### ScatterPlot2D
 A scatterplot in two dimension is used to display the relationship between two quantitative variables.

Syntax
```python
bl.scatterplot(x, y, cat, number_material, grid_material)
```
Keyword Arguments:
```
x                   : The array of quantitative values passed by user. It must be of number data type.
y                   : The array of quantitative values passed by user. It must be of number data type.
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
x = df["total_bill"].values
y = df["tip"].values
cat = df["sex"].values
bl.scatterplot(x=x, y=y, cat=cat, number_material=(5,2,4,1), grid_material=(4,8,1,4))
```
<p align="center"><img src="https://raw.githubusercontent.com/HazilMohamed/plot-in-blender/master/res/wiki/scatterplot2d.png"></p>
### ScatterPlot3D
A scatterplot in three dimension is used to display the relationship between three quantitative variables.

Syntax
```python
bl.scatterplot(x, y, z, cat, number_material, grid_material)
```
Keyword Arguments:
```
x                   : The array of quantitative values passed by user. It must be of number data type.
y                   : The array of quantitative values passed by user. It must be of number data type.
z                   : The array of quantitative values passed by user. It must be of number data type.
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
x = df["total_bill"].values
y = df["tip"].values
z = df["size"].values
cat = df["sex"].values
bl.scatterplot(x=x, y=y, z=z, cat=cat, number_material=(5,2,4,1), grid_material=(4,8,1,4))
```
<p align="center"><img src="https://raw.githubusercontent.com/HazilMohamed/plot-in-blender/master/res/wiki/scatterplot3d.png"></p>