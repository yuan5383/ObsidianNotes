---
date: 2026-02-07 18:01:30
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
---
```WarpX
#################################
####### GENERAL PARAMETERS ######
#################################
max_step = 100           # 最大迭代步数，生产运行可设为1000或更高
amr.n_cell = 32 32 256   # 网格数量 (X, Y, Z)，Z方向分辨率更高
amr.max_grid_size = 64   # AMReX最大网格块尺寸
amr.blocking_factor = 32 # AMReX最小网格块尺寸
geometry.dims = 3        # 空间维度为3D
geometry.prob_lo     = -30.e-6 -30.e-6 -56.e-6  # 物理域左下角坐标 (m)
geometry.prob_hi     =  30.e-6  30.e-6  12.e-6  # 物理域右上角坐标 (m)
amr.max_level = 0        # AMR最大层级，0表示不使用自适应网格

#################################
####### Boundary condition ######
#################################
boundary.field_lo = periodic periodic pec  # X/Y方向周期，Z方向理想导体
boundary.field_hi = periodic periodic pec  # X/Y方向周期，Z方向理想导体

#################################
############ NUMERICS ###########
#################################
warpx.verbose = 1                    # 输出详细信息等级
warpx.do_dive_cleaning = 0           # 不做电场散度清理
warpx.use_filter = 1                  # 对电磁场做滤波，减少数值噪声
warpx.cfl = 1.                        # CFL系数，决定时间步长
warpx.do_moving_window = 1            # 开启移动窗口
warpx.moving_window_dir = z           # 移动窗口沿Z方向
warpx.moving_window_v = 1.0           # 移动窗口速度，单位光速
warpx.do_dynamic_scheduling = 0       # 不启用动态负载调度
warpx.serialize_initial_conditions = 1 # 序列化初始条件，便于调试
algo.particle_shape = 3               # 粒子形状阶数（高阶可减小噪声）



#################################
############ LASER  #############
#################################
lasers.names        = laser1
laser1.profile      = Gaussian               # 高斯光束
laser1.position     = 0. 0. 9.e-6           # 激光注入位置
laser1.direction    = 0. 0. 1.              # 激光传播方向
laser1.polarization = 0. 1. 0.              # 激光偏振方向
laser1.e_max        = 16.e12                # 最大电场强度 (V/m)
laser1.profile_waist = 5.e-6                # 光束腰 (m)
laser1.profile_duration = 15.e-15           # 光脉冲持续时间 (s)
laser1.profile_t_peak = 30.e-15             # 光脉冲峰值时间 (s)
laser1.profile_focal_distance = 100.e-6     # 焦点到天线距离 (m)
laser1.wavelength = 0.8e-6                  # 激光波长 (m)

#################################
# Diagnostics
#################################
diagnostics.diags_names = diag1
diag1.intervals = 100                       # 每100步输出一次
diag1.diag_type = Full                      # 全场诊断
diag1.fields_to_plot = Ex Ey Ez Bx By Bz jx jy jz rho # 输出场与电流
diag1.format = openpmd                       # 输出格式

# Reduced diagnostics (Field Probe)
warpx.reduced_diags_names = FP
FP.type = FieldProbe
FP.intervals = 10                            # 每10步输出一次
FP.integrate = 0
FP.probe_geometry = Line                      # 探针沿线
FP.x_probe = 0
FP.y_probe = 0
FP.z_probe = -56e-6
FP.x1_probe = 0
FP.y1_probe = 0
FP.z1_probe = 12e-6
FP.resolution = 300                           # 探针采样点数
FP.do_moving_window_FP = 1                    # 随移动窗口采集
```



```WarpX
#################################
####### GENERAL PARAMETERS ######
#################################
max_step = 100           # 最大迭代步数，生产运行可设为1000或更高

amr.n_cell = 32 32 256   # 网格总数（每个方向的格点数），x=32, y=32, z=256
# 生产计算中可以使用更精细的网格，例如 64 64 512、

amr.max_grid_size = 64   
# 每个 AMReX 子网格（Box）的最大尺寸（格点数）
# 用于将整个计算域划分为多个子网格，以便并行计算

amr.blocking_factor = 32 
# 每个 AMReX 子网格的最小尺寸（格点数）
# 用于域划分，保证网格块大小是 blocking_factor 的整数倍


geometry.dims = 3        # 空间维度为3D
geometry.prob_lo     = -30.e-6 -30.e-6 -56.e-6  # 物理域左下角坐标 (m)
geometry.prob_hi     =  30.e-6  30.e-6  12.e-6  # 物理域右上角坐标 (m)

amr.max_level = 0        # AMR 最大层数（层级数），0 表示没有细化
# 1 可能不稳定，>1 暂不支持
```


```WarpX
#################################
############ 数值设置 ###########
#################################

warpx.verbose = 1                   # 输出详细信息的级别；1表示打印基础信息
warpx.do_dive_cleaning = 0          # 是否进行散度清理（0 = 关闭）
warpx.use_filter = 1                # 是否使用滤波器来减少数值噪声
warpx.cfl = 1.                      # CFL数；1表示时间步长达到CFL限制
warpx.do_moving_window = 1          # 是否启用移动窗口
warpx.moving_window_dir = z         # 移动窗口的方向（这里为 z 方向，上边界）
warpx.moving_window_v = 1.0         # 移动窗口速度（单位为光速）
warpx.do_dynamic_scheduling = 0     # 是否启用动态负载均衡（0 = 关闭；生产环境建议设为1）
warpx.serialize_initial_conditions = 1  # 是否序列化初始条件（生产环境建议设为0，以单核生成初始的条件，比如粒子数密度、电场等）

# 粒子形状因子阶数
algo.particle_shape = 3  # 第三阶粒子形状因子，用于粒子插值
```


```
#################################
############ PLASMA #############
#################################
particles.species_names = electrons   # 粒子物种名
electrons.charge = -q_e               # 电子电荷
electrons.mass = m_e                  # 电子质量
electrons.injection_style = "NUniformPerCell"     # 均匀注入
electrons.num_particles_per_cell_each_dim = 1 1 1 # 每个cell每维粒子数
electrons.xmin = -20.e-6
electrons.xmax =  20.e-6
electrons.ymin = -20.e-6
electrons.ymax =  20.e-6
electrons.zmin =  0
electrons.profile = constant          # 均匀密度
electrons.density = 2.e23             # 密度 (m^-3)
electrons.momentum_distribution_type = "at_rest" # 初始静止
electrons.do_continuous_injection = 1            # 持续注入，适应移动窗口

# 添加自定义整数属性：关注区域
electrons.addIntegerAttributes = regionofinterest
electrons.attribute.regionofinterest(x,y,z,ux,uy,uz,t) = "(z>12.0e-6) * (z<13.0e-6)"  # z在12~13μm

# 添加自定义实数属性：初始能量
electrons.addRealAttributes = initialenergy
electrons.attribute.initialenergy(x,y,z,ux,uy,uz,t) = "ux*ux + uy*uy + uz*uz"
```