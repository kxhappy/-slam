# 文献和教程

## 原文和教材型笔记

| 材料 | 链接 | 用来学什么 |
|---|---|---|
| Kalman 1960 | https://doi.org/10.1115/1.3662552 | 状态转移形式的线性滤波 |
| Welch, Bishop, *An Introduction to the Kalman Filter* | https://www.cs.unc.edu/~welch/media/pdf/kalman_intro.pdf | 离散线性滤波的推导和符号 |
| Julier, Uhlmann 1997，无迹变换 | https://doi.org/10.1117/12.280797 | sigma 点，以及它和一阶线性化的差别 |
| Solà，误差状态与四元数 | https://arxiv.org/abs/1711.02508 | 名义状态、误差状态、注入和重置 |
| Solà，李群入门 | https://arxiv.org/abs/1812.01537 | \(\boxplus\)、指数映射、左右误差 |
| Barrau, Bonnabel，不变扩展卡尔曼滤波 | https://arxiv.org/abs/1410.1465 | 误差动力学不依赖估计轨迹时的稳定性 |
| Barrau, Bonnabel，导航问题的几何 | https://arxiv.org/abs/2201.04426 | 带零偏的惯导如何放进同一个群 |
| IterIEKF | https://arxiv.org/abs/2404.10665 | 不变误差上的迭代最大后验更新 |
| MSCKF，ICRA 2007 | https://doi.org/10.1109/ROBOT.2007.364024 | 特征不进状态的视觉惯性滤波 |

## 可跟着做的代码和笔记

| 材料 | 链接 |
|---|---|
| Kalman and Bayesian Filters in Python | https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python |
| PythonRobotics 中的扩展卡尔曼滤波示例 | https://github.com/AtsushiSakai/PythonRobotics |

## 本仓库里的系统

| 笔记 | 滤波在其中的角色 |
|---|---|
| [FAST-LIO](../lidar-inertial/fast-lio.md) | 流形上的迭代误差状态更新，增益按状态维数求逆 |
| [FAST-LIO2](../lidar-inertial/fast-lio2.md) | 同一滤波器，原始点到平面 |
| [FAST-LIVO](../multi-sensor/fast-livo.md) | 一次更新只用雷达或只用图像 |
| [FAST-LIVO2](../multi-sensor/fast-livo2.md) | 先雷达、后图像的顺序更新 |
