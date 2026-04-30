---
date: 2026-01-17 13:26:03
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
rating: ⭐
---

### 需求

python绘图全局设置
### 代码

```python
import sdf_helper as sh
import numpy as np
import matplotlib.pyplot as plt


plt.rcParams["font.family"] = "Times New Roman" # 设置全局字体为 Times New Roman
plt.rcParams["axes.linewidth"] = 1.5 # 坐标轴边框线宽
plt.rcParams["axes.labelsize"] = 20 # 坐标轴标签字体大小
plt.rcParams["xtick.minor.visible"] = True # 显示 x 轴次刻度
plt.rcParams["ytick.minor.visible"] = True # 显示 y 轴次刻度
plt.rcParams["xtick.direction"] = "in" # x 轴刻度线向内
plt.rcParams["ytick.direction"] = "in" # y 轴刻度线向内

plt.rcParams["xtick.labelsize"] = 18 # x 轴刻度字体大小
plt.rcParams["ytick.labelsize"] = 18 # y 轴刻度字体大小
plt.rcParams["xtick.top"] = False # 不显示上方 x 轴刻度
plt.rcParams["ytick.right"] = False # 不显示右侧 y 轴刻度

# 如果需要所有文本（包括数学符号）都严格使用 Times New Roman，可以这样设置：
# plt.rcParams["mathtext.default"] = "rm"  # 数学符号默认使用罗马字体
# plt.rcParams["mathtext.fontset"] = "custom"
# plt.rcParams["mathtext.rm"] = "Times New Roman"
# plt.rcParams["mathtext.it"] = "Times New Roman:italic"
# plt.rcParams["mathtext.bf"] = "Times New Roman:bold"
```


### 使用


### 效果


### 其它


