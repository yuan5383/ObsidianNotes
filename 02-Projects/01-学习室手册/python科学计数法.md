---
date: 2026-01-17 15:20:39
status: inprogress
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
  - code/python
alias:
rating: ⭐
title: python科学计数法
---
### 需求

色卡、以及坐标的科学计数法
### 代码

```python
import matplotlib.pyplot as plt
import numpy as np


fig, ax = plt.subplots(figsize=(8, 6))
data = np.random.randn(100, 100) * 1e6
im = ax.imshow(data, cmap='viridis')


# 垂直色卡 - 使用 y轴
cbar = fig.colorbar(im, ax=ax, orientation='vertical')
cbar.set_label('Vertical Colorbar')
cbar.ax.ticklabel_format(axis="y", style="sci", scilimits=(0, 0),useMathText=True)

# 水平色卡 - 使用 x轴
cbar2 = fig.colorbar(im, ax=ax, orientation='horizontal')
cbar2.set_label('Horizontal Colorbar')
cbar2.ax.ticklabel_format(axis="x", style="sci", scilimits=(0, 0),useMathText=True)


plt.show()
```
### 解析

`useMathText=True` 是让Matplotlib使用数学文本模式（LaTeX风格）来渲染科学计数法！

也是科学计数。
`ax.ticklabel_format(axis="y", style="sci", scilimits=(0, 0))`

### 使用


### 效果

![[Pasted image 20260117152806.png]]

### 其它


