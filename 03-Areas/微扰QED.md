---
date: 2026-05-07 13:03:46
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias: 线性QED
---
反粒子的存在与QED真空有关。在量子力学和QFT中，真空定义为能量最低的状态，即希尔伯特空间的基态，其能量有限且非零（Weinberg 1995）。QED真空是没有物质粒子和光子的状态。真空中电场和磁场的平均值为零，但方差不为零，因此QED真空存在涨落（Milonni and Smith 1975），这是QFT本质且普遍的一部分。即使超强激光场在真空中产生单个粒子对，也会导致雪崩式QED级联的快速发展（Fedotov et al. 2010; Elkina et al. 2011）。该级联会迅速耗尽入射激光脉冲，限制可达到的激光强度。

常规微扰QED计算通常以耦合常数（精细结构常数）$\alpha = e^2/(4\pi\epsilon_0\hbar c) \approx 1/137$ 的级数展开表示。费曼发展了一套规则来绘制费曼图并写出QED过程的数学表达式。图1展示了一些最低阶QED过程的费曼图。

### 这一节到底讲了哪几层意思？

#### **1. QED 真空与涨落（第1段前半）**
- 作者先介绍 QED 真空不是“空的”，而是充满量子涨落（虚粒子对不断产生湮灭）。
- 这一点看似与“线性”无关，但其实是在**铺垫强场 QED 的必要性**：在超强激光下，真空可以变成“可击穿的”，产生真实粒子（Schwinger 效应）。
- **目的**：告诉读者，即使是最简单的 QED 真空，也蕴含着丰富的非线性潜力，只是需要足够强的场才能激发。

#### **2. 微扰 QED 的基本方法（第1段后半）**
- 常规 QED 计算是 **以 $\alpha$ 为小参数的微扰展开**。
- 引入费曼图和费曼规则。
- **目的**：这是线性 QED 的核心技术工具。

#### **3. 示例：康普顿散射（第2段）**
- 作者选择康普顿散射作为典型例子：[[微扰QED下的康普顿散射]]，是因为：
  - 它是线性 QED 中最简单的真实散射过程。
  - 它的微分截面有解析表达式——**克莱因-仁科公式**。
  - 该公式与实验高度吻合，证明了微扰 QED 在弱场下的精确性。
- **目的**：给出一个具体的、可验证的线性 QED 计算结果，让读者知道“在弱场下，我们可以精确地计算这种过程”。

#### **4. 引出 Breit-Wheeler 过程（第2段末尾）**
- 作者提到“类似方法可计算 Breit-Wheeler 过程的截面”。
- **目的**：为后文（第3节“Lepton pairs generation”）埋下伏笔。Breit-Wheeler 过程是光子-光子对产生的重要机制，在强场下会被大幅增强。

### 参考文献

[1] Yu T P, Liu K, Zhao J, et al. Bright X/γ-ray emission and lepton pair production by strong laser fields: a review[J]. Reviews of Modern Plasma Physics, 2024, 8(1): 24-83.

> The existence of anti-particles relates to the QED vacuum. In quantum mechanics and QFT (Weinberg 1995), the vacuum is defined as the state with the lowest possible energy, i.e., the ground state of the Hilbert space, which is finite and non-zero. QED vacuum is a state with no matter particles and photons. In QED vacuum, the electric and magnetic fields have zero average values but their variances are not zero, so the QED vacuum contains fluctuation (Milonni and Smith 1975), which are an essential and ubiquitous part of QFT. Even a single pair created by a super-strong laser field in vacuum would cause the fast development of an avalanche-like QED cascade (Fedotov et al. 2010; Elkina et al. 2011). The cascade rapidly depletes the incoming laser pulse and limits the attainable intensities of the laser. Conventional perturbative QED calculation is usually expressed as a series expansion with respect to the coupling constant (fine-structure constant) $\alpha = e^2 /4\pi \epsilon_0\hbar c\approx 1 / 137$, with $\hbar$ the reduced Planck constant. Feynman developed a series of rules to draw diagrams and then to write down the mathematical expressions of QED processes. The Feynman diagrams of some lowest-order QED processes are shown in Fig. 1.


