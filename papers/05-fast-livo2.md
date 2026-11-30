# FAST-LIVO2

Chunran Zheng, Wei Xu, Zuhao Zou, Tong Hua, Chongjian Yuan, Dongjiao He, Bingyang Zhou, Zheng Liu, Jiarong Lin, Fangcheng Zhu, Yunfan Ren, Rong Wang, Fanle Meng, Fu Zhang. FAST-LIVO2: Fast, Direct LiDAR–Inertial–Visual Odometry. *IEEE Transactions on Robotics*, 41:326–346, 2025.

- arXiv: <https://arxiv.org/abs/2408.14035>
- PDF: <https://arxiv.org/pdf/2408.14035>
- DOI: <https://doi.org/10.1109/TRO.2024.3502198>
- 代码: <https://github.com/hku-mars/FAST-LIVO2>（2025-01-23 发布）
- 数据与手持设备: 仓库 README 中的 FAST-LIVO2-Dataset、LIV_handhold

## 技术摘要

IMU、雷达和图像仍走误差状态迭代卡尔曼滤波。雷达与图像维度不同，也不能在图像金字塔的每一层都和雷达残差拼成同一次更新，所以改成顺序更新：IMU 预测之后先融合雷达，再融合图像。在两路测量噪声对状态条件独立时，这和把两路一起更新等价。论文写明这是为了改进第一代的异步更新。

两路共用一张体素图，结构来自 VoxelMap：哈希表管理边长 0.5 m 的根体素，内部八叉树存不同尺度的平面，平面带中心、法向和不确定度。雷达不提边缘或平面特征，直接注册原始点并更新几何。视觉点就是这些雷达点，附上参考图像块；新图像最小化光度误差。对齐时使用雷达平面作为先验，法向还可以在另一线程里精修，默认配置关闭精修。参考图像块会随新的观测视角更新。

逆曝光时间作为随机游走状态在线估计，第一帧固定为 1，避免全体曝光同时为零时退化。雷达近距离没有点时，用按需光线投射给视觉补深度。异步采样的雷达点按相机时刻重组成扫描。时间偏移假定已经标定，外参不在线估计，去畸变仍是 IMU 反传播。

公开实验使用 Hilti 和 NTU-VIRAL 共 25 条序列，对照包括 R3LIVE、LVI-SAM 和 FAST-LIO2。自有数据 20 条、约 67 分钟，包含走廊、地库、矿洞、弱纹理和曝光剧变。论文中的机载实验把状态估计、轨迹规划和跟踪放在同一台机载电脑上，并给出雷达退化段。默认配置里曝光估计打开，雷达点按 1:3 做时间降采样，光度噪声取常数。

它仍然是里程计，没有 GNSS、轮速和回环。视觉约束能补雷达退化，但坏图像需要在系统外丢掉；第一代的 `sbs_01` 已经说明这一点。

## 和后文的关系

资源受限版本不改这套观测模型，改的是哪些图像帧值得更新，以及视觉地图怎样少占内存。
