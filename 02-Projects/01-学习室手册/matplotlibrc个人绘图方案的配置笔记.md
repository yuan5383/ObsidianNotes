---
date: 2026-03-09 10:39:45
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
---
# matplotlibrc 配置笔记（修订版）

`matplotlibrc` 用于配置 **matplotlib 的默认绘图参数**，例如：

- 字体
- 字号
- 线宽
- 坐标轴样式
- 配色
- DPI

通过统一配置，可以避免在每个脚本中重复设置绘图参数，使所有项目保持一致的科研绘图风格。

---

# 1. matplotlibrc 的查找顺序与优先级

matplotlib 会按以下顺序查找 `matplotlibrc` 配置文件（越靠前优先级越高）：

1. **环境变量 `MATPLOTLIBRC` 指定的文件**
2. **当前工作目录**中的 `matplotlibrc`
3. **用户配置目录**中的 `matplotlibrc`
4. **matplotlib 安装目录**中的默认 `matplotlibrc`

查找逻辑示意：

```
MATPLOTLIBRC
      ↓
./matplotlibrc
      ↓
~/.config/matplotlib/matplotlibrc
      ↓
.../site-packages/matplotlib/mpl-data/matplotlibrc
```

如果存在多个配置文件，matplotlib **只会使用优先级最高的那个**。

---

# 2. 推荐的用户级配置目录（全局生效）

为了实现 **一次配置，多项目复用**，推荐在 **用户级配置目录**中创建 `matplotlibrc`。

可以使用下面代码查看当前 matplotlib 的配置路径：

```python
import os
import matplotlib

# 环境变量是否指定 matplotlibrc
print("MATPLOTLIBRC =", os.environ.get("MATPLOTLIBRC"))

# 用户配置目录
print("config dir =", matplotlib.get_configdir())

# matplotlib 安装目录
print("install dir =", os.path.dirname(matplotlib.__file__))

# mpl-data 数据目录
print("mpl-data =", matplotlib.get_data_path())
```

---

# 3. 用户配置目录位置

## Windows

推荐路径：

```
C:\Users\<username>\.config\matplotlib\matplotlibrc
```

旧路径（仍兼容）：

```
C:\Users\<username>\.matplotlib\matplotlibrc
```

---

## Linux / macOS

推荐路径：

```
~/.config/matplotlib/matplotlibrc
```

旧路径（仍支持）：

```
~/.matplotlib/matplotlibrc
```

说明：

- `.config` 路径符合 **XDG 规范**
    
- 新版本 matplotlib 优先使用 `.config`
    

---

# 4. 创建用户级 matplotlib 配置

如果目录不存在，可以创建：

Linux / macOS：

```bash
mkdir -p ~/.config/matplotlib
```

Windows（PowerShell）：

```powershell
mkdir $HOME\.config\matplotlib
```

---

# 5. 复制默认 matplotlibrc

建议从 **matplotlib 默认模板**复制，而不是复制当前配置。

## Linux / macOS

```bash
mkdir -p ~/.config/matplotlib
cp $(python -c "import matplotlib; print(matplotlib.get_data_path())")/matplotlibrc ~/.config/matplotlib/
```

- `python -c "import matplotlib; print(matplotlib.get_data_path())"`：
    - 直接在命令行中运行 Python 命令，打印出 Matplotlib 的数据路径。
- `mkdir -p ~/.config/matplotlib`：
    - 如果配置目录不存在，就创建它。
- `cp .../matplotlibrc ~/.config/matplotlib/`：
    - 把默认的配置文件复制过去。


---

## Windows（PowerShell）


### 第 1 步：用 Python 找出配置文件路径

在 PowerShell 中运行：

```powershell
python -c "import matplotlib; print(matplotlib.get_data_path() + '\\matplotlibrc')"
```

输出类似：`C:\Python39\lib\site-packages\matplotlib\mpl-data\matplotlibrc`

### 第 2 步：创建目标文件夹

```powershell
mkdir "%USERPROFILE%\.config\matplotlib"
```


### 第 3 步：复制文件

把上面输出的路径手动粘贴替换下面命令中的 `你的路径`：

```powershell
copy "你的路径" "%USERPROFILE%\.config\matplotlib\"
```

这样就获得一份 **完整可修改的配置模板**。

---

# 6. 字体配置（推荐方案）

科研绘图通常需要：

- 中文字符
- 英文字符
- 数学符号

matplotlib 不会真正合成字体，而是 **按顺序 fallback**。

推荐配置：

```
font.family : serif
font.serif  : Times New Roman, SimSun
```

含义：

```
Times New Roman → 英文和数字
SimSun → 中文字符
```

如果系统找不到某字体，会自动使用后面的字体。

---

# 7. 安装字体

## Linux

将字体文件（`.ttf` 或 `.otf`）复制到用户目录：

```
~/.local/share/fonts/
```

刷新字体缓存：

```bash
fc-cache -fv
```

---

## Windows

复制字体到：

系统字体：

```
C:\Windows\Fonts\
```

或用户字体：

```
C:\Users\<username>\AppData\Local\Microsoft\Windows\Fonts\
```

---

# 8. 刷新 matplotlib 字体缓存

matplotlib 会缓存字体列表。

缓存目录：

Linux / macOS：

```
~/.cache/matplotlib
```

Windows：

```
C:\Users\<username>\.matplotlib
```

如果字体无法识别，可以删除缓存目录。

matplotlib 下次启动会自动重新生成缓存。

---

# 9. 确认当前生效配置

可以通过以下代码查看当前使用的 `matplotlibrc`：

```python
import matplotlib
print(matplotlib.matplotlib_fname())
```

输出路径就是 **当前实际使用的配置文件**。

---

# 10.测试代码

```python
import matplotlib.pyplot as plt
from matplotlib import font_manager


# 创建一个图像和坐标系
fig, ax = plt.subplots(figsize=(3,0.5))

# 使用合成字体更加简介
ax.set_xlabel(r"(a) X 轴，单位为 m")

# 显示图形
plt.show()
```

## 效果图

![[Pasted image 20260123110218.png]]

