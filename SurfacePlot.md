Surface plots are diagrams of three-dimensional data. It shows a functional relationship between a designated dependent variable (z), and two independent variables (x and y).
Syntax
```python
bl.surfaceplot(z, number_material, grid_material, gradient)
```
Keyword Arguments:
```
z                       : The m*n array of values passed by user. It must be of number data         
```
Optional arguments:
```
number_material     : The material color for numbers in plot. Default color is White.
grid_material       : The material color for grid in plot. Default color is White.
gradient            : The gradient shader of surface. Available gradients are, [flames, forsest, ocean, sunset], "flames" is set to be default.
```
Example:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("mount.csv",index_col=0)
bl.surfaceplot(z=df.values, number_material=(5,2,4,1), grid_material=(4,8,1,4), gradient="forest")
```
<p align="center"><img src="https://raw.githubusercontent.com/HazilMohamed/plot-in-blender/master/res/wiki/surfaceplot.png"></p>