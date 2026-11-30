# FAST-LIVO2 on Resource-Constrained Platforms

Bingyang Zhou, Chunran Zheng, Ziming Wang, Fangcheng Zhu, Yixi Cai, Fu Zhang. FAST-LIVO2 on Resource-Constrained Platforms: LiDAR-Inertial-Visual Odometry with Efficient Memory and Computation. *IEEE Robotics and Automation Letters*, 10(8):7931–7938, August 2025.

- arXiv: <https://arxiv.org/abs/2501.13876>
- PDF: <https://arxiv.org/pdf/2501.13876>
- DOI: <https://doi.org/10.1109/LRA.2025.3581125>
- 代码: 论文作者页与 FAST-LIVO2 仓库的相关论文列表；以仓库实际链接为准

## 技术摘要

这是 FAST-LIVO2 的计算和内存版本，不是新的传感器融合模型。顺序更新的误差状态迭代卡尔曼滤波保留。视觉侧增加退化感知的自适应选帧：雷达约束已经够强时少做视觉更新，把视觉耗时降下来。

地图拆成两层。近处维护一张雷达和视觉统一的局部图，远处保留一张更省内存的长期视觉图，用来在精度和内存之间折中。

Hilti 上的论文结果：相对 FAST-LIVO2，单帧运行时间减少 33%，内存降低 47%，RMSE 平均高约 3 cm。该文给出的平均 RMSE 是 6.3 cm，FAST-LIVO2 是 3.4 cm，仍优于 FAST-LIO2 和文中多数 LIVO 系统。纹理少的长走廊和楼梯上，少用视觉反而优于原版 LIVO2。过曝的室外和很暗的大房间里，精度会低于 FAST-LIO2。实验平台包括 x86 和 ARM。

读这篇之前应先读 FAST-LIVO2。它不解决 GNSS、轮速、回环，也不替换点到平面和光度模型。
