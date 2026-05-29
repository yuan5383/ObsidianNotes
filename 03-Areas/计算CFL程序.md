```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
严格 CFL 条件时间步计算器（简洁版）
计算 1D / 2D / 3D 模拟的最大稳定时间步长 (Δt)
默认最大传播速度为光速 (c = 3e8 m/s)
"""

import math

def compute_dt_strict(nx, Lx, ny=None, Ly=None, nz=None, Lz=None, cfl=0.5, vmax=3e8):
    dx = Lx / nx
    dt_1d = cfl * dx / vmax

    dt_2d = dt_3d = None

    if ny and Ly:
        dy = Ly / ny
        dt_2d = cfl / (vmax * math.sqrt(1/dx**2 + 1/dy**2))

    if nz and Lz:
        dz = Lz / nz
        dy_val = dy if ny and Ly else dx
        dt_3d = cfl / (vmax * math.sqrt(1/dx**2 + 1/dy_val**2 + 1/dz**2))

    return dt_1d, dt_2d, dt_3d

def main():
    print("=== 严格 CFL 条件时间步计算器 ===")
    print("请选择模拟维度：1D / 2D / 3D")
    dim = input("请输入选项 (1/2/3): ").strip()

    nx = int(input("x 方向网格数 nx: "))
    Lx = float(input("x 方向长度 Lx (米): "))

    cfl_input = input("CFL 数 (默认 0.5): ").strip()
    cfl = float(cfl_input) if cfl_input else 0.5

    vmax_input = input("最大传播速度 vmax (m/s, 默认 3e8): ").strip()
    vmax = float(vmax_input) if vmax_input else 3e8

    ny = Ly = nz = Lz = None
    if dim in {"2", "3"}:
        ny = int(input("y 方向网格数 ny: "))
        Ly = float(input("y 方向长度 Ly (米): "))
    if dim == "3":
        nz = int(input("z 方向网格数 nz: "))
        Lz = float(input("z 方向长度 Lz (米): "))

    dt1, dt2, dt3 = compute_dt_strict(nx, Lx, ny, Ly, nz, Lz, cfl, vmax)

    print("\n=== 计算结果 ===")
    print(f"1D 最大稳定时间步长: {dt1:.3e} s")
    if dt2: print(f"2D 最大稳定时间步长: {dt2:.3e} s")
    if dt3: print(f"3D 最大稳定时间步长: {dt3:.3e} s")
    print(f"使用最大传播速度: {vmax:.3e} m/s")
    print("维度越高，时间步越小（考虑最坏传播方向，对角线）。")

if __name__ == "__main__":
    main()

```