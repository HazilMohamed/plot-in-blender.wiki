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