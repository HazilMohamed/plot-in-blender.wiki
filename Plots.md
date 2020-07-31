plot-in-blender can be used to plot the following:
- [BarPlot](#BarPlot)
- [CountPlot](#CountPlot)
- [HistPlot](#HistPlot)
- [PiePlot](#PiePlot)
- [ScatterPlot2D](#ScatterPlot2D) 
- [ScatterPlot3D](#ScatterPlot3D)
- [SurfacePlot](#SurfacePlot)

### BarPlot
A BarPlot shows the relationship between a numeric and a catagoric variable. Each entity of the categoric variable is represented as a bar. The size of the bar represents its numeric value.

Syntax
```python
bl.barplot(x, y, bar_material, number_material, grid_material)
```
Keyword Arguments:
```
x                   : The array of values passed by user. It must be of number data type.
y                   : The array of categoric values respected to x array.
```
Optional arguments:
```
bar_material        : The material color for bars in plot. Default color is Red.
number_material     : The material color for numbers in plot. Default color is White.
grid_material       : The material color for grid in plot. Default color is White.
```
Example for using BarPlot:
```python
import plotinblender as bl
x = ["May","February","December","September","August"]
y = [6,3,1,5,9]
bl.barplot(x=x, y=y, bar_material=(0,1,1,1), number_material=(5,2,4,1), grid_material=(4,8,1,4))
```

### CountPlot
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
Example for using CountPlot:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("tips.csv")
x = df["day"].values
cat = df["sex"].values
bl.countplot(x=x, cat=cat, number_material=(5,2,4,1), grid_material=(4,8,1,4))
```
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
### PiePlot
A pieplot (or a pie chart) is a circular statistical graphic, which is divided into slices to illustrate numerical proportion.

Syntax
```python
bl.pieplot(x, y)
```
Keyword Arguments:
```
x                   : The array of values passed by user. It must be of number data type.
y                   : The array of categorical values respected to x array.           
```
Example for using PiePlot:
```python
import plotinblender as bl

x = [6,3,1,5,9]
y = ["May","February","December","September","August"]
bl.pieplot(x, y)
```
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
Example for using ScatterPlot2D:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("tips.csv")
x = df["total_bill"].values
y = df["tip"].values
cat = df["sex"].values
bl.scatterplot(x=x, y=y, cat=cat, number_material=(5,2,4,1), grid_material=(4,8,1,4),)
```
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
Example for using ScatterPlot3D:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("tips.csv")
x = df["total_bill"].values
y = df["tip"].values
z = df["day"].values
cat = df["sex"].values
bl.scatterplot(x=x, y=y, z=z, cat=cat, number_material=(5,2,4,1), grid_material=(4,8,1,4))
```
### SurfacePlot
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
Example for using SurfacePlot:
```python
import plotinblender as bl
import pandas as pd
import numpy as np

df = pd.read_csv("mount.csv",index_col=0)
bl.surfaceplot(z=df.values, number_material=(5,2,4,1), grid_material=(4,8,1,4), gradient="forest")
```
