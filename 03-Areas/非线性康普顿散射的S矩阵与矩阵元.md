---
date: 2026-05-07 13:51:30
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
---
本段继续以非线性康普顿散射为例，具体写出在强场中如何通过 S 矩阵计算该过程。

公式(17)给出激光矢势的具体形式，包含包络函数和偏振。公式(18)将 S 矩阵表达为动量守恒 δ 函数与约化矩阵元 $\mathcal{M}$ 的积分，其中参数 s 表征从激光场吸收的动量（即吸收的光子数）。公式(19)将矩阵元 $\mathcal{M}$ 分解为四组项之和，每项包含一个跃迁算子 $T_j$ 和一个激光相位积分 $C_j$，分别对应不同的动量转移机制。跃迁算子 $T_0, T_{\pm}, T_2$ 包含 Dirac 旋量、偏振矢量和动量因子；积分 $C_0, C_{\pm}, C_2$ 依赖于激光包络、偏振和相位结构。公式(26)给出最终的光子发射概率（角分布和能量分布），其计算涉及复杂的相位积分。

原文指出，由于平面波相位积分复杂，需要引入各种数值和解析方法来评估这些积分。

**意义：**
- 原文直接指出：**计算不容易（not easy）**，原因在于平面波场相位的积分是复杂的（complicated）。
- 原文直接指出：**因此，已经引入了各种数值和解析方法来评估这些积分**。

### 参考文献

[1] Yu T P, Liu K, Zhao J, et al. Bright X/γ-ray emission and lepton pair production by strong laser fields: a review[J]. Reviews of Modern Plasma Physics, 2024, 8(1): 24-83.

> For example, the non-linear Compton scattering process $e(p) + l\gamma_{L}(k)\rightarrow e'(p') + \gamma (k')$ becomes $e_{\nu}(p)\rightarrow e_{\nu}'(p') + \gamma (k')$ in a strong field. Consider a laser pulse described by the potential of a transverse plane wave modified by an envelope function $g$ , the EM vector potential is$$A^{\mu}(\phi) = A_{0}g(\phi)\mathrm{Re}(\epsilon_{+}^{\mu}e^{-i\phi}), \quad (17)$$
> where the temporal pulse shape $g(\phi) = 1/\cosh(\phi/\sigma)$ denotes a hyperbolic secant pulse with width $\sigma$ and $g(\phi) = \exp(-\phi^2/2\sigma^2)$ denotes a Gaussian pulse. The polarization of the background field is described by $\epsilon_{\pm}^{\mu} = \delta_{1}^{\mu}\cos\xi \pm i\delta_{2}^{\mu}\cos\xi$, with $\xi = 0,\pi/2$ denoting linear polarization and $\xi = \pi/4$ for circular polarization. The $S$ matrix can be written based on the Feynman diagram (Seipt and Kämpfer 2011, 2013; Seipt et al. 2016),$$S = -ie\bar{\psi}(p')\gamma^{\mu}\epsilon_{\mu}'e^{ik'\cdot x}\psi(p)$$$$= -ie(2\pi)^{4}\int \frac{ds}{2\pi}\delta^{(4)}(p' + k' - p - sk)\mathcal{M}, \quad (18)$$$$\mathcal{M} = T_{0}C_{0} + T_{+}C_{+} + T_{-}C_{-} + T_{2}C_{2}, \quad (19)$$
> where $\bar{\psi} = \psi^{\dagger}\gamma^{0}$, $\psi^{\dagger}$ is the hermitian conjugate of $\psi$, $s$ parameterizes the momentum transfer by means of momentum conservation $p + sk = p' + k'$, $T_{j}$ denotes the transition operators ... and $d_{p(')} = ma_{0}/(2k\cdot p('))$. The dynamic integrals over the laser phase determining the amplitude of the process are$$C_{0} = \int_{-\infty}^{\infty}d\phi e^{i\phi - \beta f(\phi)}, \quad C_{\pm} = \int_{-\infty}^{\infty}d\phi e^{i\phi - \beta f(\phi)}g(\phi)e^{\mp i\phi}, \quad C_{2} = \int_{-\infty}^{\infty}d\phi e^{i\phi - \beta f(\phi)}g^{2}(\phi)[1 + \cos 2\xi \cos 2\phi],$$
> where $f(\phi) = \int_{0}^{\phi}d\phi' \{g(\phi')\mathrm{Re}(\alpha_{+}e^{-i\phi'} + \beta g(\phi')^{2}[1 + \cos 2\xi \cos 2\phi]\}$, and $\alpha_{\pm} = d_{p}(2\epsilon_{\pm}\cdot p) - d_{p'}(2\epsilon_{\pm}'\cdot p)$, $\beta = d_{p}^{2}(k\cdot p) - d_{p'}^{2}(k\cdot p')$. Since $dW = \frac{|S|^{2}}{VT}d\Pi$, with $d\Pi$ denoting the final state phase space, the angular- and energy-differential photon emission probability is (Seipt and Kämpfer 2011, 2013; Seipt et al. 2016)$$\frac{dW}{d\omega' d\Omega} = \frac{e^{2}\omega'|\mathcal{M}|^{2}}{64\pi^{3}(k\cdot p)(k\cdot p')}, \quad (26)$$
> where $d\Omega = d\phi d\theta$ is the solid angle element about the emitted photon direction. The calculation is not easy because the integrals over the plane-wave field phase is complicated. Thus, various numerical and analytical methods have been introduced to evaluate the integrals. For more details, please see the references (Mackenroth and Di Piazza 2011; Seipt et al. 2016; Fedotov et al. 2023).

