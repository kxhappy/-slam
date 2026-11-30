# FAST-LIVO

Chunran Zheng, Qingyan Zhu, Wei Xu, Xiyuan Liu, Qizhi Guo, Fu Zhang. FAST-LIVO: Fast and Tightly-coupled Sparse-Direct LiDAR-Inertial-Visual Odometry. *IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 4003–4009, October 2022.

- arXiv: <https://arxiv.org/abs/2203.00893>
- PDF: <https://arxiv.org/pdf/2203.00893>
- DOI: <https://doi.org/10.1109/IROS47612.2022.9981107>
- 代码: <https://github.com/hku-mars/FAST-LIVO>

## 技术摘要

雷达前端是 FAST-LIO2：原始点到平面，地图是 ikd-Tree。视觉不再提 ORB 或角点，也不做三角化和滑窗。地图点附上以前观测到的图像块，新图像把这些点投进来，最小化 8×8 图像块的光度误差，做的是帧到地图，不是帧到帧。遮挡点和深度不连续的点在投影时剔除。

雷达残差和光度残差都进同一个误差状态迭代卡尔曼滤波，但一次更新只有一路：雷达帧只加雷达残差，图像帧只加光度残差。两路不在同一次更新里堆叠。IMU 负责预测。

NTU-VIRAL 九条序列里，八条优于 FAST-LIO2、R2LIVE、SVO2.0，以及去掉回环后的 DVL-SLAM。`sbs_01` 因为无人机运动造成图像模糊，加上图像后略差于只跑 FAST-LIO2。台式机上整帧平均 36.75 ms；同期 R2LIVE 前端约 45 ms，视觉滑窗再加约 59 ms。文中还在 Qualcomm RB5 上跑通。支持旋转式和固态雷达。

没有曝光时间状态，没有针对雷达近盲区的光线投射，没有回环。图像质量差时，这套异步融合不会自动丢掉视觉。

## 和后文的关系

FAST-LIVO2 把「一次只更新一路」改成先雷达、后图像的顺序更新，并把两套地图收成一张体素图。第一代适合用来看直接法视觉是怎么挂到 FAST-LIO2 上的，新实现以第二代为准。
