# 学习站和项目页

大模型算法和图解、代码入口在 [large-models](large-models/README.md)。卡尔曼滤波的阅读顺序在 [kalman](kalman/README.md)。渲染后的原理页是 https://htmlpreview.github.io/?https://github.com/kxhappy/-slam/blob/main/kalman/site/index.html 。

论文按目录分类，不在这里按 surveys 堆在一起。3D 高斯见 [3dgs/papers.md](3dgs/papers.md)，NeRF 见 [nerf/papers.md](nerf/papers.md)。下面只保留核对过的项目页，以及能顺着读代码或论文的教程。没有单独教程的系统不填学习站。

## 学习站

| 内容 | 站点 |
|---|---|
| FAST-LIVO2 论文笔记（英文） | https://learnslam.info/ |
| FAST-LIVO2 中文注释、论文公式和代码对照 | https://github.com/cchester25/FAST_LIVO2_Noted |
| 上面那份笔记的思维导图 | https://www.mubu.com/doc/w8Dd21eztg |
| FAST-LIO2 论文阅读笔记 | https://guoyongyu.github.io/papernote/FAST-LIO2/ |
| ikd-Tree 按 FAST-LIO2 调用顺序的中文注释 | https://github.com/KennyWGH/ikd-Tree-detailed |
| GS-SLAM 与 MonoGS 的方法笔记 | https://kvynlim.github.io/industry-research/30-autonomy-stack/localization-mapping/slam-methods/gs-slam-monogs |
| 语义 SLAM 综述的项目页和系统表 | https://thanhnguyencanh.github.io/Semantic-Slam-survey/ |

## 激光惯性与多传感器

| 论文 | 链接 | 项目或教程 |
|---|---|---|
| 3D Gaussian Splatting | https://arxiv.org/abs/2308.04079 | https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/ |
| FAST-LIO | https://arxiv.org/abs/2010.08196 | [笔记](lidar-inertial/fast-lio.md) |
| ikd-Tree | https://arxiv.org/abs/2102.10808 | [中文注释](https://github.com/KennyWGH/ikd-Tree-detailed) |
| FAST-LIO2 | https://arxiv.org/abs/2107.06829 | [阅读笔记](https://guoyongyu.github.io/papernote/FAST-LIO2/) |
| Point-LIO | https://doi.org/10.1002/aisy.202200459 | |
| Voxel-SLAM | https://arxiv.org/abs/2410.08935 | |
| Wildcat | https://arxiv.org/abs/2205.12595 | |
| GLIM | https://arxiv.org/abs/2407.10344 | https://koide3.github.io/glim/ |
| R-VoxelMap | https://arxiv.org/abs/2601.12377 | |
| FAST-LIVO | https://arxiv.org/abs/2203.00893 | [笔记](multi-sensor/fast-livo.md) |
| FAST-LIVO2 | https://arxiv.org/abs/2408.14035 | https://learnslam.info/ |
| FAST-LIVO2 边缘版 | https://arxiv.org/abs/2501.13876 | [笔记](multi-sensor/fast-livo2-constrained.md) |
| OKVIS2-X | https://arxiv.org/abs/2510.04612 | |

## 3D 高斯 SLAM

| 论文 | 链接 | 项目或教程 |
|---|---|---|
| 高斯 SLAM 与 NeRF SLAM 综述，T-RO 2026 | https://doi.org/10.1109/tro.2026.3666139 | |
| 3DGS-SLAM 性能综述 | https://arxiv.org/abs/2602.04251 | |
| 高斯 SLAM 综述，IoT Journal 2025 | https://ieeexplore.ieee.org/document/11143231 | |
| 协作高斯 SLAM 综述 | https://arxiv.org/abs/2510.23988 | |
| GS-SLAM | https://arxiv.org/abs/2311.11700 | https://gs-slam.github.io/ |
| SplaTAM | https://arxiv.org/abs/2312.02126 | https://spla-tam.github.io/ |
| Gaussian Splatting SLAM（MonoGS） | https://arxiv.org/abs/2312.06741 | https://rmurai.co.uk/projects/GaussianSplattingSLAM/ |
| Photo-SLAM | https://arxiv.org/abs/2311.16728 | https://huajianup.github.io/research/Photo-SLAM/ |
| Gaussian-SLAM | https://arxiv.org/abs/2312.10070 | |
| RTG-SLAM | https://arxiv.org/abs/2404.19706 | |
| LoopSplat | https://arxiv.org/abs/2408.10154 | https://loopsplat.github.io/ |
| HI-SLAM2 | https://arxiv.org/abs/2411.17982 | https://hi-slam2.github.io/ |
| LightSplat（IROS 2026 SLAM） | https://arxiv.org/abs/2609.07274 | |
| WildGS-SLAM | https://arxiv.org/abs/2504.03886 | https://wildgs-slam.github.io/ |
| MemGS | https://arxiv.org/abs/2509.13536 | |
| RTGS | https://arxiv.org/abs/2510.06644 | https://github.com/UMN-ZhaoLab/RTGS |

## NeRF 与神经隐式

| 论文 | 链接 | 项目或教程 |
|---|---|---|
| NeRF | https://arxiv.org/abs/2003.08934 | https://www.matthewtancik.com/nerf |
| 隐式 SLAM 普查，2024 | https://doi.org/10.3390/wevj15030085 | |
| iMAP | https://arxiv.org/abs/2103.12352 | |
| NICE-SLAM | https://arxiv.org/abs/2112.12130 | https://pengsongyou.github.io/nice-slam |
| Co-SLAM | https://arxiv.org/abs/2304.14377 | https://hengyiwang.github.io/projects/CoSLAM |
| PIN-SLAM | https://arxiv.org/abs/2401.09101 | |
| LIN-SLAM | https://arxiv.org/abs/2610.21199 | |
| DINO-SLAM | https://arxiv.org/abs/2507.19474 | |
| MSN-SLAM | https://arxiv.org/abs/2608.09146 | |

## 语义 SLAM

| 论文 | 链接 | 项目或教程 |
|---|---|---|
| 语义视觉 SLAM 综述，RAS 2026 | https://arxiv.org/abs/2510.00783 | https://thanhnguyencanh.github.io/Semantic-Slam-survey/ |
| Kimera | https://arxiv.org/abs/1910.02490 | https://github.com/MIT-SPARK/Kimera |
| Hydra | https://arxiv.org/abs/2201.13360 | |
| ConceptFusion | https://arxiv.org/abs/2302.07241 | |
| SGS-SLAM | https://arxiv.org/abs/2402.03246 | https://github.com/ShuhongLL/SGS-SLAM |
| OVSG-SLAM | https://doi.org/10.1109/iros60139.2025.11246404 | |
| OpenGS-SLAM | https://arxiv.org/abs/2503.01646 | https://young-bit.github.io/opengs-github.github.io/ |

## 端到端与前馈几何

| 论文 | 链接 | 项目或教程 |
|---|---|---|
| DROID-SLAM | https://arxiv.org/abs/2108.10869 | https://github.com/princeton-vl/DROID-SLAM |
| DPVO | https://arxiv.org/abs/2208.04726 | https://github.com/princeton-vl/DPVO |
| DROID-SLAM in the Wild | https://arxiv.org/abs/2603.19076 | https://moyangli00.github.io/droid-w/ |
| DUSt3R | https://arxiv.org/abs/2312.14132 | https://dust3r.europe.naverlabs.com/ |
| MASt3R | https://arxiv.org/abs/2406.09756 | |
| MASt3R-SLAM | https://arxiv.org/abs/2412.12392 | https://edexheim.github.io/mast3r-slam/ |
| VGGT | https://arxiv.org/abs/2503.11651 | |
| VGGT-SLAM | https://arxiv.org/abs/2505.12549 | |
| VGGT-SLAM 2.0 | https://arxiv.org/abs/2601.19887 | |

DPV-SLAM（ECCV 2024）是 DPVO 加上回环，论文页没有单独核对到稳定的 arXiv 编号，从 DPVO 仓库和 ECCV 2024 论文集进入。

## 其他

| 论文 | 链接 |
|---|---|
| ORB-SLAM3 | https://arxiv.org/abs/2007.11898 |
| DEVO | https://arxiv.org/abs/2312.09800 |
| Oxford Spires | https://arxiv.org/abs/2411.10546 |
| Hilti 2022 榜 | https://hilti-challenge.com/leaderboard-2022 |
