---
date: 2026-01-17 13:40:17
status: done
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
  - code/python
alias:
rating: ⭐
title: 循环文件
---
### 需求

循环读取文件
### 代码

```python
# 基础路径
base_path = '/media/lan/4248e56e-6d9a-4026-afad-e8b1d59ceab0/pengfan/epochV4.19.7/epoch3d/测试LG2/'

# 循环处理0004到0008
for i in range(3, 7):

	file_path = base_path + f'field{i:04d}.sdf'
	# data = sh.getdata(os.path.join(base_path, "density0018.sdf"))
	print(f"处理文件: field{i:04d}.sdf")

```
### 解析

循环读取文件进行绘图的前置步骤：

两者都是合并文件路径，合成对应的文件路径
```python
file_path = base_path + f'field{i:04d}.sdf'
sh.getdata(os.path.join(base_path, "density0018.sdf"))
```

`for i in range(3, 7):`其中`i`表示了文件的序号。

### 使用


### 效果


### 其它


