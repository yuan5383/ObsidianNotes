---
date: 2026-04-25
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
title: Epoch粒子追踪轨迹
---

### 需求

需要根据粒子ID进行追随，对于3D模型，Z轴进行映射到XOY平面，时间作为色卡（文件）

### 代码

```python
import os
import numpy as np
import sdf_helper as sh
import matplotlib.pyplot as plt
from matplotlib.collections import LineCollection

# ================= 常数 =================
me = 9.11e-31
c = 3e8

# ================= 读取 =================
def load_particles(base_dir, step):
    path = os.path.join(base_dir, f"idall{step:04d}.sdf")
    return sh.getdata(path)

def get_data(data):
    ids = data.Particles_ID_subset_teste_Electron.data

    px = data.Particles_Px_subset_teste_Electron.data
    py = data.Particles_Py_subset_teste_Electron.data
    pz = data.Particles_Pz_subset_teste_Electron.data

    x = data.Grid_Particles_subset_teste_Electron.data[0]
    y = data.Grid_Particles_subset_teste_Electron.data[1]

    gamma = np.sqrt(1 + (px**2 + py**2 + pz**2) / (me**2 * c**2))
    beta_z = pz / (gamma * me * c)

    return ids, x, y, gamma, beta_z


# ================= 参数 =================
base_dir = "/media/lan/80t/pengfan/epochV4.19.7/epoch3d/激光对撞2/"

step_start = 53
step_end   = 230
step_ref   = 190

# ================= Step190筛选 =================
data_ref = load_particles(base_dir, step_ref)

ids, x, y, gamma, beta_z = get_data(data_ref)

mask = (
    (x > 16e-6) & (x < 26e-6) &
    (gamma > 10) &
    (beta_z > 0.9)
)

ids_sel = ids[mask]

np.random.seed(0)
track_ids = np.random.choice(ids_sel, min(500, len(ids_sel)), replace=False)

# ================= 轨迹 =================
traj_x = {pid: [] for pid in track_ids}
traj_y = {pid: [] for pid in track_ids}
traj_t = {pid: [] for pid in track_ids}

steps = np.arange(step_start, step_end + 1)

for step in steps:

    data = load_particles(base_dir, step)
    ids, x, y, gamma, beta_z = get_data(data)

    idx_map = {pid: i for i, pid in enumerate(ids)}

    for pid in track_ids:

        i = idx_map.get(pid)

        if i is not None:
            traj_x[pid].append(x[i])
            traj_y[pid].append(y[i])
            traj_t[pid].append(step)
        else:
            traj_x[pid].append(np.nan)
            traj_y[pid].append(np.nan)
            traj_t[pid].append(np.nan)

# ================= 绘图（正确渐变版） =================
fig, ax = plt.subplots()

for pid in track_ids:

    x = np.array(traj_x[pid])
    y = np.array(traj_y[pid])
    t = np.array(traj_t[pid])

    mask = ~np.isnan(x)

    if np.sum(mask) < 2:
        continue

    x = x[mask]
    y = y[mask]
    t = t[mask]

    # -------- 构造线段 --------
    points = np.array([x, y]).T.reshape(-1, 1, 2)
    segments = np.concatenate([points[:-1], points[1:]], axis=1)

    # 归一化时间
    norm = (t[:-1] - step_start) / (step_end - step_start + 1e-12)

    lc = LineCollection(
        segments,
        cmap='plasma',
        norm=plt.Normalize(0, 1)
    )

    lc.set_array(norm)
    lc.set_linewidth(0.8)
    lc.set_alpha(0.8)

    ax.add_collection(lc)

ax.set_xlabel("x (m)")
ax.set_ylabel("y (m)")
ax.set_title("Particle trajectories (true colored lines)")

ax.axis('equal')
ax.grid(alpha=0.3)

plt.colorbar(lc, ax=ax, label="normalized time")
plt.savefig("2.pdf",format="pdf",dpi=600)
plt.show()

```

### 解析

`track_ids` 是一个列表，里面装着 500 个电子的 ID 号（例如 `[12345, 67890, ...]`）。

这行代码创建了三个**字典**，等价于

```python
traj_x = {pid: [] for pid in track_ids}
# 等价于
traj_x = {}
for pid in track_ids:
    traj_x[pid] = []

track_ids = [101, 102, 103]
traj_x = {pid: [] for pid in track_ids}
print(traj_x)
# 输出：{101: [], 102: [], 103: []}


idx_map = {pid: i for i, pid in enumerate(ids)}
# 等价于下：
idx_map = {}
for i, pid in enumerate(ids):
    idx_map[pid] = i   # 注意这里：键是 pid，值是 i
    
for i, pid in enumerate(ids):
# `enumerate(ids)` 会依次产生 `(0, 101)`, `(1, 102)`, `(2, 103)` i表示索引

```



```python
import numpy as np
x = np.array([1.0, np.nan, 2.5, np.nan, 3.0])
print(np.isnan(x))
# 输出: [False  True False  True False]
```

`~` 是取反
- `np.sum(mask)` 计算 `mask` 中 `True` 的个数，即**有效点的数量**。
- 如果有效点少于 2，就无法构成一条线段（至少需要两个点才能连线），因此跳过这个粒子，不画它的轨迹。
- `continue` 表示直接进入下一个 `pid` 的循环，不再执行下面的绘图代码。

### 使用


### 效果


### 其它


