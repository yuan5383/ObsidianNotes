---
date: 2026-01-14 20:29:52
status: done
excerpt: 学习室任务
tags:
  - python手册编写
alias:
rating: ⭐
---
# 1. 创建新环境

假设你想创建一个 Python 3.11 的隔离环境，叫做 `myenv`：

```bash
conda create -n myenv python=3.11
```

解释：

- `-n myenv` → 环境名字叫 `myenv`

- `python=3.11` → 指定 Python 版本

- conda 会自动安装 Python 以及最基础的 pip、setuptools 等工具

---

# 2. 激活环境

```bash
conda activate myenv
```

- 激活后，所有 pip 或 conda 安装的包都会在 `myenv` 里

- 系统 Python 不会被污染


---

# 3. 安装常用包

- 用 conda 安装大型库（推荐）：

```bash
conda install numpy scipy matplotlib
```

- 用 pip 安装自己写的源码包或 PyPI 最新包：

```bash
pip install -e C:\Users\pengfan\Desktop\test
```

---

# 4.  切换 / 退出环境

- 退出当前 conda 环境回系统默认 Python：


```bash
conda deactivate
```

- 查看已有环境：

```bash
conda env list
```

---

# 5.  删除环境（不再需要时）

```bash
conda remove -n myenv --all
```

- 会把整个环境，包括安装的包全部删除

- 不会影响其他环境或系统 Python

---

# 6.  小结

| 操作                                            | 实验室比喻          |
| --------------------------------------------- | -------------- |
| `conda create -n myenv`                       | 建一个新隔离实验室      |
| `conda activate myenv`                        | 走进这个实验室开始实验    |
| `conda install / pip install`                 | 在实验室里放置仪器和材料   |
| `conda deactivate`                            | 走出实验室回到公共区域    |
| `conda remove`                                | 拆掉整个实验室        |
| `conda config --set auto_activate_base false` | 禁止自动激活 base 环境 |
