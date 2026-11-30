# FAST-LIO2

Wei Xu, Yixi Cai, Dongjiao He, Jiarong Lin, Fu Zhang. FAST-LIO2: Fast Direct LiDAR-Inertial Odometry. *IEEE Transactions on Robotics*, 38(4):2053–2073, August 2022.

- arXiv: <https://arxiv.org/abs/2107.06829>
- PDF: <https://arxiv.org/pdf/2107.06829>
- DOI: <https://doi.org/10.1109/TRO.2022.3141876>
- 代码: <https://github.com/hku-mars/FAST_LIO>

## 技术摘要

两处相对 FAST-LIO 的替换。第一，不再提取边缘和平面特征，降采样后的原始点直接对地图做点到平面。弱结构也能形成约束，旋转式雷达和固态雷达不用各写一套特征。第二，地图用 ikd-Tree 增量维护，配准和建图都在雷达帧率上完成，不再像 LOAM 那样拆成高频里程计和低频建图。

滤波和去畸变沿用 FAST-LIO：IMU 前向传播给先验，反传播把一帧里的点拉到帧末，迭代卡尔曼在流形上更新。状态包含位姿、速度、陀螺和加计零偏、重力。新扫描配准后插入局部地图；地图是当前位置周围的一个立方体，雷达靠近边界时平移这个立方体，并用盒删除丢掉落在外面的点。

论文在 19 条公开序列上对比当时的雷达惯导系统，精度整体更高，单帧耗时更低。文中给出的运行范围包括：室外大场景里程计和建图可达 100 Hz，杂乱室内有最高约 1000 °/s 的转动，平台覆盖 Intel 和 ARM。传感器包括 Velodyne、Ouster 和 Livox。

它仍是里程计。弱几何方向靠 IMU 先验撑住，时间长了会漂。官方没有回环、GNSS 和轮速，也没有按信息矩阵特征值把退化方向清掉。

## 和后文的关系

FAST-LIVO 的雷达子系统直接接这套前端。FAST-LIVO2 保留「原始点、紧耦合迭代卡尔曼」的思路，地图和更新顺序都换了。
