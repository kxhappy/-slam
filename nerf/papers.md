# NeRF 与神经隐式论文

编号均在 arXiv 上核对过标题。项目页和学习站见 [链接表](../links.md)。

## 原始模型和抗锯齿

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| NeRF | https://arxiv.org/abs/2003.08934 | 用体渲染从图像拟合一个场景 |
| Mip-NeRF | https://arxiv.org/abs/2103.13415 | 用锥形采样减轻近处走样 |
| Mip-NeRF 360 | https://arxiv.org/abs/2111.12077 | 无界场景，前景和背景分开 |
| Zip-NeRF | https://arxiv.org/abs/2304.06706 | 把抗锯齿接到网格编码上 |
| BARF | https://arxiv.org/abs/2104.06405 | 位姿和辐射场一起估计，给后来的 SLAM 提供相机优化方式 |

## 加速

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| Direct Voxel Grid Optimization | https://arxiv.org/abs/2111.11215 | 去掉大 MLP，直接优化体素 |
| Plenoxels | https://arxiv.org/abs/2112.05131 | 球谐系数放在稀疏体素里 |
| Instant-NGP | https://arxiv.org/abs/2201.05989 | 多分辨率哈希，训练从小时降到秒级 |
| TensoRF | https://arxiv.org/abs/2203.09517 | 用张量分解降低体素存储 |
| K-Planes | https://arxiv.org/abs/2301.10241 | 用平面分解表示空间和时间 |

## 大场景

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| Mega-NeRF | https://arxiv.org/abs/2112.10703 | 把城市场景拆成可并行训练的 NeRF 块 |
| Block-NeRF | https://arxiv.org/abs/2202.05263 | 按街区切换多个 NeRF，用于大规模驾驶场景 |

## 动态

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| D-NeRF | https://arxiv.org/abs/2011.13961 | 规范空间加变形场，拟合动态 |
| Nerfies | https://arxiv.org/abs/2011.12948 | 从随意拍摄的视频重建可变形物体 |
| HyperNeRF | https://arxiv.org/abs/2106.13228 | 拓扑变化时，变形场不够用 |

## 少视角

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| pixelNeRF | https://arxiv.org/abs/2012.02190 | 一张或几张图条件化一个 NeRF，而不是每个场景从头训 |
| RegNeRF | https://arxiv.org/abs/2112.00724 | 稀疏视角下的几何正则 |
| FreeNeRF | https://arxiv.org/abs/2303.07418 | 限制频率，减轻少样本训练的过拟合 |

## 表面

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| NeuS | https://arxiv.org/abs/2106.10689 | 用有符号距离场替代体密度，表面更清楚 |
| VolSDF | https://arxiv.org/abs/2106.12052 | 把距离场转成体密度再渲染 |
| Neuralangelo | https://arxiv.org/abs/2306.03092 | 哈希编码加上数值梯度，提高表面细节 |
| BakedSDF | https://arxiv.org/abs/2302.14859 | 把神经距离场烘焙成可实时渲染的网格 |

## 语言

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| LERF | https://arxiv.org/abs/2303.09553 | 把 CLIP 特征嵌进辐射场，用文本查询三维位置 |

## 用于 SLAM

机制写在 [slam.md](slam.md)。

| 论文 | 链接 |
|---|---|
| iMAP | https://arxiv.org/abs/2103.12352 |
| NICE-SLAM | https://arxiv.org/abs/2112.12130 |
| NICER-SLAM | https://arxiv.org/abs/2302.03594 |
| Vox-Fusion | https://arxiv.org/abs/2210.15858 |
| ESLAM | https://arxiv.org/abs/2211.11704 |
| Co-SLAM | https://arxiv.org/abs/2304.14377 |
| Point-SLAM | https://arxiv.org/abs/2304.04278 |
| PIN-SLAM | https://arxiv.org/abs/2401.09101 |
| LIN-SLAM | https://arxiv.org/abs/2610.21199 |
| DINO-SLAM | https://arxiv.org/abs/2507.19474 |
| MSN-SLAM | https://arxiv.org/abs/2608.09146 |
| 隐式 SLAM 普查，2024 | https://doi.org/10.3390/wevj15030085 |
| 高斯与 NeRF SLAM 综述，T-RO 2026 | https://doi.org/10.1109/tro.2026.3666139 |
