# FAST-LIO

Wei Xu, Fu Zhang. FAST-LIO: A Fast, Robust LiDAR-Inertial Odometry Package by Tightly-Coupled Iterated Kalman Filter. *IEEE Robotics and Automation Letters*, 6(2):3317–3324, April 2021.

- arXiv: <https://arxiv.org/abs/2010.08196>
- PDF: <https://arxiv.org/pdf/2010.08196>
- DOI: <https://doi.org/10.1109/LRA.2021.3064227>
- 代码: <https://github.com/hku-mars/FAST_LIO>

## 技术摘要

雷达侧仍提取边缘点和平面点。这些特征和 IMU 放进同一个迭代扩展卡尔曼滤波，而不是先做松耦合里程计再融合。扫描期间载体在动，每个点按自己的采样时刻，用 IMU 运动学模型反传播到帧末，再参与配准。

计算上的改动是卡尔曼增益。常规实现要对测量维数的矩阵求逆，一帧上千个特征就会很重。新公式与常规公式等价，求逆尺寸等于状态维数。论文在机载电脑上的结果是：一帧超过 1200 个有效特征，该步的全部迭代在 25 ms 内完成。

地图当时用的是静态 k-d 树，点云合并后往往要重建。这是 FAST-LIO2 和 ikd-Tree 要去掉的开销。系统是里程计，没有回环、GNSS 和轮速。结构弱时由 IMU 先验短时约束，不会把退化方向的信息显式置零。

## 和后文的关系

FAST-LIO2 保留这套滤波和反传播，去掉手工特征，换成原始点到平面，并把地图换成 ikd-Tree。同一仓库在 2021-07 之后默认跑的是 FAST-LIO2。
