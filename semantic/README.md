# 语义 SLAM

检索截止 2026-11。论文链接和综述项目页见 [链接表](../links.md)。高斯和 NeRF 的表示论文分别在 [3dgs](../3dgs/papers.md) 和 [nerf](../nerf/papers.md)。语义 SLAM 在几何地图上再回答「这是什么」。几何负责位姿和表面，语义负责类别、实例或开放词汇特征。两者分开优化时，分割错了不会立刻毁掉跟踪；绑在一起时，语义能帮助数据关联，错误标签也会拉偏几何。

2026 年的综述是 *Semantic Visual SLAM: A Survey on State of the Art, Challenges, and Future Directions*，Robotics and Autonomous Systems 2026，arXiv:2510.00783，作者标明 CC BY 4.0。项目页 https://thanhnguyencanh.github.io/Semantic-Slam-survey/ ，系统表 https://github.com/thanhnguyencanh/Semantic-Slam-survey 。本文按那张表的三代来写，不把表里每一个系统再抄一遍。

## 封闭类别

早期系统用固定词表的二维分割，再把标签融进三维地图。

| 系统 | 年份 | 地图 | 作用 |
|---|---|---|---|
| SemanticFusion | 2017 | 面元 | 稠密 RGB-D 上融合 CNN 标签，是这条线的起点 |
| CNN-SLAM | 2017 | 稠密深度 | 用网络深度补单目，语义还不是地图主体 |
| PanopticFusion | 2019 | 全景体素 | 同时有物体和背景 |
| QuadricSLAM、EAO-SLAM | 2019–2020 | 二次曲面或长方体 | 物体当成路标，地图稀疏 |
| Kimera | 2020 | 度量–语义网格 | 跟踪、建图和网格分层，代码长期可复现 |
| Hydra | 2022 | 三维场景图 | 从网格往上建房间和物体层 |

这一代的类别在训练时定死。换一个数据集里的新物体，标签要么进背景，要么错分成近邻类。动态物体通常要单独的运动检测，Kimera 和 Hydra 的场景图更适合作为机器人规划的接口。

## 把语义写进连续表示

隐式和高斯地图出现以后，语义不再只是网格上的一个整数。

- SNI-SLAM（2024）在神经隐式 SLAM 里加语义特征。
- NEDS-SLAM（2024）用语义高斯。
- SGS-SLAM（ECCV 2024，arXiv:2402.03246）是第一个把外观、几何和语义放进同一次高斯优化的视觉 SLAM。多通道损失用来减轻只靠颜色和深度时的物体边界糊掉。语义还用来选关键帧。代码 https://github.com/ShuhongLL/SGS-SLAM 。类别仍然是封闭集。
- SemGauss-SLAM（2025）继续用语义高斯做联合优化。综述记录其代码未完全公开。

SGS-SLAM 在 Replica 上同时报位姿、渲染和语义分割。它解决的是「同一张可微地图里几何和标签一致」，不是「没见过的词也能查询」。

## 开放词汇

开放词汇不维护一张固定类别表。二维基础模型给出掩码和语言特征，三维地图保存这些特征或一个可增长的标签。

| 系统 | 年份 | 做法 |
|---|---|---|
| ConceptFusion | 2023 | 把 CLIP 特征融进稠密场，查询是文本 |
| ConceptGraphs | 2024 | 物体级面元图，适合作为语言导航的图 |
| FM-Fusion | 2024 | 开放词汇体素融合 |
| OVSG-SLAM | IROS 2025，https://doi.org/10.1109/iros60139.2025.11246404 | SAM 加视觉语言模型，高斯上用可微的身份编码和身份损失，避免每个高斯都背一个高维嵌入 |
| OpenGS-SLAM | 2025，arXiv:2503.01646 | RAM、YOLO-World 和 SAM 产生可增长的类别；高斯只存一个离散标签。作者在 Replica 上报告语义渲染约 165 FPS，参数量约 300 MB，对比特征高斯的 11 FPS 和约 900 MB；SAM 1.0 配置的 mIoU 61.91，高于 Feature 3DGS 的 48.89 |
| Hier-SLAM++ | 2025 | 层次语义高斯，开放词汇 |
| HAMMER | 2025 | 多机器人语义高斯 |
| LEGS | 2024 | 语言嵌入高斯，偏查询而不是完整 SLAM 后端 |

OpenGS-SLAM 的项目页 https://young-bit.github.io/opengs-github.github.io/ 。它把可学习的高维特征换成不可导的整数标签，速度和存储下来了，新类别要靠二维模型先认出来，三维侧做的是多视角投票。

OVSG-SLAM 走另一端：保留可微身份，让语义损失能更新高斯，计算比直接存 CLIP 向量小。Replica 和 ScanNet 上作者给出跟踪、建图和三维语义的对比。

## 和几何 SLAM 怎么接

语义模块几乎都不替代激光惯性或视觉惯性的前端。可用的接法是：

- 位姿用 FAST-LIO2、ORB-SLAM3 或 OKVIS2-X，语义只做融合。Kimera 是这种分层的代表。
- 位姿和外观一起放在高斯里，语义是额外通道。SGS-SLAM、OVSG-SLAM、OpenGS-SLAM 属于这种。跟踪误差会直接变成标签错位。
- 动态区域用基础模型的不确定性降权，不输出类别。WildGS-SLAM 属于这种，它改善的是几何，不是语义查询。

还没有系统同时做到：开放词汇、大场景不遗忘、回环之后标签仍一致、并且语义更新不把 10 Hz 的导航里程计堵住。综述把这一点列为开放问题。多机器人语义地图还停留在 HAMMER、Kimera-Multi、SlideSLAM 这一档，跨季节的同一物体关联没有进入默认系统。
