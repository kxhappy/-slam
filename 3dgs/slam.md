# 3D 高斯 SLAM

检索截止 2026-11。论文按子类列在 [papers.md](papers.md)。学习站在 [链接表](../links.md)。原始 3D Gaussian Splatting 是已知位姿下的离线新视角合成：https://arxiv.org/abs/2308.04079 。SLAM 要同时估计位姿、在线增删高斯，并在重访时保持地图一致。高斯存的是外观，碰撞和占据仍要另建网格或体素。

总览可以先读两篇综述，本文不重复它们的全部表格：

- T-RO 2026，*How NeRFs and 3-D Gaussian Splatting Are Reshaping SLAM*，https://doi.org/10.1109/tro.2026.3666139
- arXiv:2602.04251，按渲染质量、跟踪、速度、内存和动态场景整理 3DGS-SLAM
- IEEE IoT Journal 2025，高斯 SLAM 综述，https://ieeexplore.ieee.org/document/11143231

下面的 Replica / TUM 渲染数字来自 arXiv:2602.04251 的汇总表。各原文的训练轮数和分辨率不一定相同，只说明量级，不作为排行榜。

## 地图是什么

一个高斯有中心、协方差、不透明度和颜色。渲染是把高斯投到图像上做 alpha 合成，所以光度损失和深度损失都能反传。相比 NeRF 的沿射线采样，光栅化快，局部增删也直接。

在线系统比离线 3DGS 多三件事：

1. 位姿未知，跟踪要靠渲染残差或外部几何里程计。
2. 场景在增长，必须决定何时加高斯、何时删掉漂浮点。
3. 长轨迹会漂。只优化当前帧的系统没有全局一致；有回环的系统要把高斯锚在关键帧或子图上，位姿一改，高斯跟着动。

## 2024 年同时出现的四条做法

| 系统 | 发表 | 跟踪 | 地图 | 适用 |
|---|---|---|---|---|
| GS-SLAM | CVPR 2024 | 渲染残差，由粗到细选可靠高斯 | 自适应增加和删除 | 室内 RGB-D，实时渲染 |
| SplaTAM | CVPR 2024，arXiv:2312.02126 | 颜色、深度、轮廓一起对齐 | 每帧跟踪和建图，轮廓引导加高斯 | 短序列渲染强，约 0.2–0.4 FPS，无回环 |
| Gaussian Splatting SLAM（MonoGS） | CVPR 2024 | 对光栅化求解析雅可比，支持单目 | 关键帧更新 | 单目会有尺度问题，高斯数量通常更多 |
| Photo-SLAM | CVPR 2024 | 传统几何特征，不把跟踪做成端到端网络 | 几何基元加金字塔光度特征 | 单目、双目、RGB-D；作者在 Jetson AGX Orin 上做到实时 |

Gaussian-SLAM（arXiv:2312.10070，CC BY）把场景切成子图，子图单独优化，不必整图常驻内存。这是后来 LoopSplat、HI-SLAM2、LightSplat 的共同方向：跟踪和外观分开，回环改的是子图位姿。

arXiv:2602.04251 汇总的 Replica 渲染：Gaussian-SLAM 的 PSNR 42.08、SSIM 0.996；MonoGS 38.94；Photo-SLAM 的 RGB-D 配置 34.96。同表 TUM 上 Gaussian-SLAM 25.05，MonoGS 24.37，SplaTAM 22.80。速度同表：Photo-SLAM 约 35 FPS，GS-SLAM 约 8 FPS，SplaTAM 约 0.23 FPS。高速的那一档把跟踪交回几何前端。

RTG-SLAM（SIGGRAPH 2024）把高斯数量做成预算，社区记录其在 Jetson Orin 上约 25 FPS，面向大规模在线重建。

## 回环和单目

本地已有三篇，机制不同：

- LoopSplat（3DV 2025 oral，arXiv:2408.10154）封存高斯子图，重访时直接配准高斯，再做位姿图。ScanNet 平均 ATE 约 8.4 cm，作者表中的 MonoGS 约 15.2 cm、SplaTAM 约 16.6 cm。
- HI-SLAM2（T-RO 2025，arXiv:2411.17982）只用 RGB。跟踪来自学习式稠密 SLAM 和单目深度先验，高斯锚在关键帧上，回环后立刻变形，不必重优化整张地图。
- LightSplat（IROS 2026 的 SLAM 版本，arXiv:2609.07274）稀疏特征跟踪，后端建高斯子图，作者报告约 8 FPS，并在真实机器人上跑过。另有一篇 CVPR 2026 的 LightSplat 做开放词汇理解，不是这个系统。

DROID-Splat、Splat-SLAM 用 DROID 一类的稠密对应给高斯提供几何，单目深度不再只靠渲染残差。

## 动态、模糊和资源

动态物体会被写进高斯，留下鬼影。WildGS-SLAM（arXiv:2504.03886）用 DINOv2 预测逐像素不确定性，跟踪和建图都按这个权重，不依赖固定类别检测器。

2025 年后的效率工作把问题从「能不能渲染」改成「边缘设备能不能在线」：

- MemGS（arXiv:2509.13536）压缩高斯的内存，并用补丁网格初始化。
- RTGS（arXiv:2510.06644）在算法上剪掉冗余高斯和冗余像素，在硬件上重排渲染和反传。作者报告在边缘 GPU 上四组数据、三个算法达到至少 30 FPS，能量效率最高约为基础实现的 82.5 倍，画质损失很小。代码 https://github.com/UMN-ZhaoLab/RTGS 。
- 协作高斯 SLAM 的综述是 arXiv:2510.23988，集中式和分布式都还没有同时解决终身地图和语义关联。

## 和导航的关系

高斯 SLAM 适合房间级可渲染地图和回放。控制回路仍应使用激光惯性或视觉惯性里程计。牛津 Spires 的结论对这里同样成立：辐射场容易记住采集轨迹，离开轨迹的新视角变差，几何也不如多视图立体或激光。

语义高斯见 [语义 SLAM](../semantic/README.md)。激光前端如何给这些系统提供尺度，见 [2026 调研](../2026-slam-survey.md) 的激光和多传感器两节。
