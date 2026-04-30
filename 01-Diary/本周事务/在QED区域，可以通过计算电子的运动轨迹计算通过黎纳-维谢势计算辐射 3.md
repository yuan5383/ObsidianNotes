---
date: 2026-02-04 22:10:04
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
---
> Following this generalization in three dimensions, the radiative emission process can be treated as two distinct problems: (i) Solving the laser and plasma evolution with relative trajectories, (ii) Solving the emission process from the electron trajectories. The two are couplet when radiation interacts with plasma or beam[^1].

在三维空间下（即考虑电子运动和辐射在 x、y、z 三个方向的真实情况），**辐射发射过程可以分为两个相对独立的问题**。

**第一个问题**：求解**激光与等离子体的演化**，同时得到电子在等离子体中受驱动的轨迹。得到电子轨迹 $x(t),y(t),z(t)$。

**第二个问题**：基于已知的电子轨迹计算**辐射发射**。主要是利用 **Lienard–Wiechert公式**，从轨迹计算辐射功率、光谱、方向等。

**耦合情况**：如果考虑辐射反作用力（比如强辐射导致电子能量损失等情况），那么两个问题就不再严格独立，需要同时考虑**电子轨迹与辐射场的相互作用**。

对于大多数 betatron 辐射计算，可以忽略这种耦合（电子能量损失小），因此常采用**先求轨迹 → 再求辐射**的顺序计算。

[^1]: Paroli, B. & Potenza, M. A. C. Radiation emission processes and properties: synchrotron, undulator and betatron radiation. Adv. Phys.: X 2, 978–1004 (2017).

