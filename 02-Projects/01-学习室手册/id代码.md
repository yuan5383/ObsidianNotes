---
date: 2026-01-10 11:06:15
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
rating: ⭐
title: id代码
---

### 需求

选择固定参考文件的电子数据（ID），观察宏粒子的运动变化特征。
### 代码

```python
import sdf_helper as sh
import numpy as np
import matplotlib.pyplot as plt
import os
import imageio

# ========基本路径与文件设置========
# ========SDF 文件所在目录========
base_path = '/media/lan/4248e56e-6d9a-4026-afad-e8b1d59ceab0/pengfan/epochV4.19.7/epoch3d/single1'

# 文件名前缀与后缀（如 idall0250.sdf）
file_prefix = 'idall'
file_suffix = '.sdf'

# ----------------------------------------------------------
# 能量单位换算
# EPOCH 中 Ek 是 J，这里用 MeV 做显示
# 注意：这里 *2 相当于 2 MeV 作为筛选阈值
# ----------------------------------------------------------
MeV_to_J = 1.602176634e-13 * 2  # 2 MeV in Joule

# ----------------------------------------------------------
# GIF 输出设置
# ----------------------------------------------------------
gif_path = 'tracked_electrons.gif'  # 最终 GIF 文件名
tmp_folder = 'tmp_frames'           # 中间帧图片保存目录
# 确保存在一个叫 `tmp_folder` 的文件夹，如果已经存在就什么也不做，不会报错。
os.makedirs(tmp_folder, exist_ok=True)


# ==========================================================
# 读取某一帧电子数据的函数
# ==========================================================
def load_electron_frame(index):
    """
    读取指定时间步(index)的电子数据：
    返回：
        pid : 电子粒子 ID（用于跨帧追踪）
        Ek  : 电子动能（J）
        x,y,z : 电子空间位置（m）
    """
    file = os.path.join(base_path, f"{file_prefix}{index:04d}{file_suffix}")
    d = sh.getdata(file)

    # 粒子 ID
    pid = d.Particles_ID_subset_teste_Electron.data

    # 电子动能（单位：J）
    Ek  = d.Particles_Ek_subset_teste_Electron.data

    # 粒子空间坐标（单位：m）
    x, y, z = d.Grid_Particles_subset_teste_Electron.data

    return pid, Ek, x, y, z

# ==========================================================
# 1. 在参考帧中选取高能电子（锁定粒子 ID）
# ==========================================================
ref_index = 250  # 参考时间帧

pid, Ek, x, y, z = load_electron_frame(ref_index)

# ----------------------------------------------------------
# 只选动能 ≥ 2 MeV 的高能电子
# ----------------------------------------------------------
mask = Ek >= MeV_to_J
pid = pid[mask]

# ----------------------------------------------------------
# 为了避免粒子过多，随机抽样最多 20 万个
# ----------------------------------------------------------
Nsample = min(200_000, pid.size)
tracked_pid = set(np.random.choice(pid, Nsample, replace=False))

# 随机挑选这些电子（不重复）
print(f"Selected {len(tracked_pid)} electrons from frame {ref_index}")

# ==========================================================
# 2. 在多个时间帧中追踪这些电子并作图
# ==========================================================
frame_indices = np.arange(150, 300, 1)  # 时间帧范围
frame_files = []                        # 用于存储 PNG 文件名

for idx in frame_indices:

    # 读取当前帧电子数据
    pid_frame, Ek_frame, x_frame, y_frame, _ = load_electron_frame(idx)

    # 只保留在参考帧中被选中的那批电子（按 PID 匹配）
    mask = np.isin(pid_frame, list(tracked_pid))

    # 单位换算：m → μm，J → MeV
    x_plot = x_frame[mask] * 1e6
    y_plot = y_frame[mask] * 1e6
    Ek_plot = Ek_frame[mask] / MeV_to_J

    print(f"Frame {idx}: {x_plot.size} particles")

    # 绘制散点图：x–y 空间分布，颜色表示能量
    plt.figure(figsize=(7, 6))
    sc = plt.scatter(
        x_plot, y_plot,
        c=Ek_plot,
        s=1,
        cmap='viridis',
        alpha=0.5
    )

    plt.xlabel("x (μm)")
    plt.ylabel("y (μm)")
    plt.title(f"Tracked electrons @ frame {idx}")
    plt.colorbar(sc, label="Ek (MeV)")
    plt.tight_layout()


    # 保存当前帧为 PNG
    frame_file = os.path.join(tmp_folder, f"frame_{idx:04d}.png")
    plt.savefig(frame_file, dpi=150)
    plt.close()

    frame_files.append(frame_file)

# ==========================================================
# 3. 将所有帧合成为 GIF 动画
# ==========================================================
with imageio.get_writer(gif_path, mode='I', duration=1.5) as writer:
    for file in frame_files:
        image = imageio.imread(file)
        writer.append_data(image)

print(f"GIF saved to {gif_path}")

```

### 解析


```python
with imageio.get_writer(gif_path, mode='I', duration=1.5) as writer:
	for file in frame_files:
	image = imageio.imread(file)
	writer.append_data(image)
print(f"GIF saved to {gif_path}")

```

① `with imageio.get_writer(...) as writer:`
* `imageio.get_writer()` 用来创建一个 **写入 GIF 的对象**

* 参数解释：

| 参数             | 含义                                      |
| -------------- | --------------------------------------- |
| `gif_path`     | GIF 文件保存路径，例如 `'tracked_electrons.gif'` |
| `mode='I'`     | ‘I’ 表示 **写入多帧图像**，即动画 GIF               |
| `duration=1.5` | 每一帧显示时间，单位秒，这里每帧 1.5 秒                  |
* `with ... as writer:`
* **上下文管理器**
* 作用：
* 打开 GIF 文件准备写入
* 写完后自动关闭、保存
* ⚠️ 不用手动 `writer.close()`，非常安全

 ② `for file in frame_files:`
* `frame_files` 列表里存的就是前面生成的 PNG 文件路径
* 循环每一张图片，把它加入 GIF

 ③ `image = imageio.imread(file)`
* 读取 **PNG 文件** 到一个 **数组**（图片数据）
* 数据类型是 `(高度, 宽度, 颜色通道)` 的 NumPy 数组

 ④ `writer.append_data(image)`
* 把这张图片添加到 GIF 文件里
* GIF 的帧顺序 = `frame_files` 列表顺序
* duration 参数控制每帧显示时长

 ⑤ `print(f"GIF saved to {gif_path}")`
* 打印提示信息
* 说明 GIF 已经生成完成，路径是你指定的 `gif_path`


 简单类比（人话翻译）这段代码可以理解成：

1. 打开一个 GIF 文件（像打开一个空白动画画布）
2. 遍历每一张 PNG（画好的帧）
3. 一张一张贴到画布上
4. 设置每张帧显示 1.5 秒
5. 保存关闭 GIF 文件

注意点：
1. **顺序很重要**
* PNG 文件名按时间步排序 → GIF 动画才连贯
1. **duration 可以调节动画快慢**
* 1 秒 → 每帧显示 1 秒
* 0.1 秒 → 动画更快
1. **文件大小**
* PNG 数量越多，分辨率越高 → GIF 越大
* 你可以通过压缩或降低 dpi 调节


### 使用


### 效果

创建gif动图
### 其它


