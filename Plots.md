plot-in-blender can be used to plot the following:
- [BarPlot](#BarPlot)
- CountPlot
- HistPlot
- PiePlot
- ScatterPlot 2D 
- ScatterPlot 3D
- SurfacePlot

### BarPlot
A BarPlot shows the relationship between a numeric and a catagoric variable. Each entity of the categoric variable is represented as a bar. The size of the bar represents its numeric value.

Syntax
```python
bl.barplot(x, y, grid_material, number_material, bar_material)
```
Arguments passed:
```
x                   : The array of values passed by user. It must be of number data type.
y                   : The array of categoric values respected to x array.
grid_material       : The material color for grid in plot. Default color is White.
number_material     : The material color for numbers in plot. Default color is White.
bar_material        : The material color for bars in plot. Default color is Red.
```
Example for using BarPlot:
```python
import plotinblender as bl
x = ["May","February","December","September","August"]
y = [6,3,1,5,9]
bl.barplot(x=x, y=y, grid_material = (1,1,1,1), number_material = (1,1,1,1), bar_material = (1,0,0,1))
```


