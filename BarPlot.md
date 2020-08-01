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
Example:
```python
import plotinblender as bl
x = ["May","February","December","September","August"]
y = [6,3,1,5,9]
bl.barplot(x=x, y=y, bar_material=(0,1,1,1), number_material=(5,2,4,1), grid_material=(4,8,1,4))
```
<p align="center"><img src="https://raw.githubusercontent.com/HazilMohamed/plot-in-blender/master/res/wiki/barplot.png"></p>

