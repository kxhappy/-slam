# 卡尔曼滤波

原理页请打开这个地址，不要点仓库里的 html 文件（那是源码）：

https://htmlpreview.github.io/?https://github.com/kxhappy/-slam/blob/main/kalman/site/index.html

页面按可以照着写的顺序展开这一族：线性 KF、信息形式、EKF、迭代 EKF、UKF、ESKF、不变 EKF、MSCKF，以及它们在 FAST-LIO 里的衔接。标量例子可以逐步预测和更新，UKF 与 EKF 用同一组数字对照，航向例子演示注入后把误差清零。

| 顺序 | 文件 | 读完能做什么 |
|---|---|---|
| 1 | [linear.md](linear.md) | 写出线性卡尔曼滤波，用手算一次更新，换成信息形式，知道协方差为什么必须用 Joseph 形式 |
| 2 | [nonlinear.md](nonlinear.md) | 区分扩展卡尔曼、迭代更新和无迹变换各自近似的是哪一步 |
| 3 | [error-state.md](error-state.md) | 把旋转放在李群上，误差放在切空间，做完注入后把误差清零 |
| 4 | [navigation.md](navigation.md) | 把 IMU、激光和图像接进这套滤波，并读懂本仓库里的 FAST-LIO 与 FAST-LIVO |
| 5 | [papers.md](papers.md) | 原文和可运行的教程 |

建议的练法：先在标量上把 [linear.md](linear.md) 的数字例子算对，再看 [Roger Labbe 的 Python 笔记](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) 里对应的章节。旋转和 IMU 以 Joan Solà 的两篇笔记为手册：[误差状态与四元数](https://arxiv.org/abs/1711.02508)，[机器人状态估计里的李群](https://arxiv.org/abs/1812.01537)。Welch 与 Bishop 的入门讲义在 https://www.cs.unc.edu/~welch/media/pdf/kalman_intro.pdf 。

本仓库里已经用到这套滤波的系统：

- [FAST-LIO](../lidar-inertial/fast-lio.md)、[FAST-LIO2](../lidar-inertial/fast-lio2.md)：流形上的迭代误差状态卡尔曼滤波
- [FAST-LIVO](../multi-sensor/fast-livo.md)、[FAST-LIVO2](../multi-sensor/fast-livo2.md)：同一滤波器，激光和图像顺序更新

粒子滤波、互补滤波不属于这一族。集合卡尔曼滤波只在 [linear.md](linear.md) 末尾用一段说明它仍使用卡尔曼增益，但用样本表示协方差。
