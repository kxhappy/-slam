# 分类索引

检索截止 2026-11。本地 `slam-papers/workroom1/papers` 里的 PDF 不上传，下表用 arXiv 或 DOI 对应同一篇。全部论文链接和学习站见 [links.md](links.md)。

四条需要单独展开的研究线：

- [3D 高斯 SLAM](surveys/3dgs-slam.md)
- [NeRF 与神经隐式 SLAM](surveys/nerf-slam.md)
- [语义 SLAM](surveys/semantic-slam.md)
- [端到端 SLAM](surveys/end-to-end-slam.md)

已有系统的横向对比仍在 [2026-slam-survey.md](2026-slam-survey.md)。FAST-LIO / FAST-LIVO 的逐篇笔记在 `papers/01` 到 `papers/06`。

## 激光惯性

地图是点、体素平面或连续时间轨迹。目标是低延迟位姿和几何，不负责照片级外观。

| 系统 | 链接 | 在本仓库 |
|---|---|---|
| FAST-LIO2 | https://arxiv.org/abs/2107.06829 | [笔记](papers/03-fast-lio2.md) |
| ikd-Tree | https://arxiv.org/abs/2102.10808 | [笔记](papers/02-ikd-tree.md) |
| FAST-LIO | https://arxiv.org/abs/2010.08196 | [笔记](papers/01-fast-lio.md) |
| Point-LIO | https://doi.org/10.1002/aisy.202200459 | 调研正文 |
| Voxel-SLAM | https://arxiv.org/abs/2410.08935 | 调研正文 |
| Wildcat | https://arxiv.org/abs/2205.12595 | 调研正文 |
| GLIM | https://arxiv.org/abs/2407.10344 | 调研正文 |
| R-VoxelMap | https://arxiv.org/abs/2601.12377 | 调研正文 |

## 多传感器

激光、相机、IMU，部分系统再加 GNSS。

| 系统 | 链接 | 在本仓库 |
|---|---|---|
| FAST-LIVO | https://arxiv.org/abs/2203.00893 | [笔记](papers/04-fast-livo.md) |
| FAST-LIVO2 | https://arxiv.org/abs/2408.14035 | [笔记](papers/05-fast-livo2.md) |
| FAST-LIVO2 边缘版 | https://arxiv.org/abs/2501.13876 | [笔记](papers/06-fast-livo2-constrained.md) |
| OKVIS2-X | https://arxiv.org/abs/2510.04612 | 调研正文 |

## 经典视觉

| 系统 | 链接 |
|---|---|
| ORB-SLAM3 | https://arxiv.org/abs/2007.11898 |

## 3D 高斯

本地已有的是这一类里的重建和回环系统。语义高斯、实时高斯和单目高斯在 [3D 高斯调研](surveys/3dgs-slam.md)。

| 系统 | 链接 |
|---|---|
| SplaTAM | https://arxiv.org/abs/2312.02126 |
| LoopSplat | https://arxiv.org/abs/2408.10154 |
| HI-SLAM2 | https://arxiv.org/abs/2411.17982 |
| LightSplat（IROS 2026 SLAM） | https://arxiv.org/abs/2609.07274 |
| WildGS-SLAM | https://arxiv.org/abs/2504.03886 |

## 神经隐式

| 系统 | 链接 |
|---|---|
| PIN-SLAM | https://arxiv.org/abs/2401.09101 |
| LIN-SLAM | https://arxiv.org/abs/2610.21199 |

视觉 NeRF SLAM 的前代和 2025–2026 的子图系统在 [NeRF 调研](surveys/nerf-slam.md)。

## 端到端与前馈几何

| 系统 | 链接 |
|---|---|
| DROID-SLAM | https://arxiv.org/abs/2108.10869 |
| DROID-SLAM in the Wild | https://arxiv.org/abs/2603.19076 |
| MASt3R-SLAM | https://arxiv.org/abs/2412.12392 |
| VGGT-SLAM 1.0 | https://arxiv.org/abs/2505.12549 |
| VGGT-SLAM 2.0 | https://arxiv.org/abs/2601.19887 |

可微 BA 和前馈点图的分界在 [端到端调研](surveys/end-to-end-slam.md)。

## 事件相机

| 系统 | 链接 |
|---|---|
| DEVO | https://arxiv.org/abs/2312.09800 |

## 数据与评测

| 材料 | 链接 |
|---|---|
| Oxford Spires | https://arxiv.org/abs/2411.10546 |
| Hilti SLAM Challenge 2022 | https://hilti-challenge.com/leaderboard-2022 |

## 语义

本地 PDF 里没有以语义地图为主的系统。WildGS-SLAM 用视觉基础模型的不确定性处理动态区域，归在高斯类。语义主线从 SemanticFusion、Kimera 到开放词汇高斯，写在 [语义调研](surveys/semantic-slam.md)。
