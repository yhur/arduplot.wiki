Welcome to the arduplot wiki!

FAQ:

### 1. How can I plot the data of sub second interval?
=> Current arduplot is designed to plot the data of some seconds intervals. So if you want to plot the data with shorter interval like 100 mili seconds or less, then find the plotserialdata.py and modify the following line. This is shared by @lemonkey. Thank you.

```python
ani = animation.FuncAnimation(fig, animate,  interval=1000)
```

to
```python
ani = animation.FuncAnimation(fig, animate,  interval=100)
```
