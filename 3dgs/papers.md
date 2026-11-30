# 3D 高斯论文

编号均在 arXiv 上核对过标题。项目页和学习站见 [链接表](../links.md)。

## 表示、抗锯齿和密度控制

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| 3D Gaussian Splatting | https://arxiv.org/abs/2308.04079 | 用各向异性高斯和光栅化做实时新视角合成 |
| Mip-Splatting | https://arxiv.org/abs/2311.16493 | 换距离观察时的走样 |
| Scaffold-GS | https://arxiv.org/abs/2312.00109 | 用锚点组织高斯，视图自适应地生成神经高斯 |
| AbsGS | https://arxiv.org/abs/2404.10484 | 绝对梯度，减轻密度控制把细结构抹掉 |
| Pixel-GS | https://arxiv.org/abs/2403.15530 | 按像素感知的梯度决定哪里该加点 |
| Octree-GS | https://arxiv.org/abs/2403.17898 | 用层次细节结构保持大场景实时渲染一致 |

## 压缩和加速

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| Compact 3D Gaussian Representation | https://arxiv.org/abs/2311.13681 | 压缩高斯属性，减小存储 |
| LightGaussian | https://arxiv.org/abs/2311.17245 | 剪枝和蒸馏，作者报告约 15 倍压缩 |
| Mini-Splatting | https://arxiv.org/abs/2403.14166 | 用更少的高斯表示场景 |
| Compressed 3D Gaussian Splatting | https://arxiv.org/abs/2401.02436 | 压缩后加速新视角合成 |

## 大场景

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| VastGaussian | https://arxiv.org/abs/2402.17427 | 把大场景分成可并行优化的块 |
| CityGaussian | https://arxiv.org/abs/2404.01133 | 城市尺度的实时渲染 |

## 动态

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| Dynamic 3D Gaussians | https://arxiv.org/abs/2308.09713 | 用持久跟踪把动态物体和静态背景分开 |
| Deformable 3D Gaussians | https://arxiv.org/abs/2309.13101 | 单目视频上用变形场拟合动态场景 |
| 4D Gaussian Splatting | https://arxiv.org/abs/2310.08528 | 把时间接进高斯，做实时动态渲染 |
| SpotlessSplats | https://arxiv.org/abs/2406.20055 | 丢掉瞬态遮挡，避免漂浮高斯 |

## 表面

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| 2D Gaussian Splatting | https://arxiv.org/abs/2403.17888 | 用二维高斯圆盘贴住表面，几何比三维高斯更稳 |
| SuGaR | https://arxiv.org/abs/2311.12775 | 把高斯对齐到表面后再抽出网格 |
| Gaussian Opacity Fields | https://arxiv.org/abs/2404.10772 | 用透明度场做无界场景的表面重建 |

## 语言和特征

| 论文 | 链接 | 解决的问题 |
|---|---|---|
| Feature 3DGS | https://arxiv.org/abs/2312.03203 | 在高斯上蒸馏二维基础模型的特征 |
| LangSplat | https://arxiv.org/abs/2312.16084 | 三维语言高斯，用文本查询场景 |

稀疏视角的初始化见 GaussianPro（https://arxiv.org/abs/2402.14650）和 DNGaussian（https://arxiv.org/abs/2403.06912）。

## 在线 SLAM

机制写在 [slam.md](slam.md)。

| 论文 | 链接 |
|---|---|
| GS-SLAM | https://arxiv.org/abs/2311.11700 |
| SplaTAM | https://arxiv.org/abs/2312.02126 |
| Gaussian Splatting SLAM（MonoGS） | https://arxiv.org/abs/2312.06741 |
| Photo-SLAM | https://arxiv.org/abs/2311.16728 |
| Gaussian-SLAM | https://arxiv.org/abs/2312.10070 |
| RTG-SLAM | https://arxiv.org/abs/2404.19706 |
| LoopSplat | https://arxiv.org/abs/2408.10154 |
| HI-SLAM2 | https://arxiv.org/abs/2411.17982 |
| SGS-SLAM | https://arxiv.org/abs/2402.03246 |
| WildGS-SLAM | https://arxiv.org/abs/2504.03886 |
| OpenGS-SLAM | https://arxiv.org/abs/2503.01646 |
| MemGS | https://arxiv.org/abs/2509.13536 |
| RTGS | https://arxiv.org/abs/2510.06644 |
| LightSplat | https://arxiv.org/abs/2609.07274 |
| OVSG-SLAM | https://doi.org/10.1109/iros60139.2025.11246404 |
| 3DGS-SLAM 性能综述 | https://arxiv.org/abs/2602.04251 |
| 高斯与 NeRF SLAM 综述，T-RO 2026 | https://doi.org/10.1109/tro.2026.3666139 |
