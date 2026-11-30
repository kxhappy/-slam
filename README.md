# FAST-LIO / FAST-LIVO 论文目录

香港大学 MaRS 实验室（张富团队）两条线的正式论文。检索截止 2026-11。

本仓库**不收录论文 PDF，也不收录全文翻译**。期刊和会议版本的版权在 IEEE，arXiv 预印本的版权在作者，arXiv 许可是发给 arXiv 的非独占分发许可，不是允许第三方再发布全文的开放许可。下面每篇是题录、官方链接，以及独立撰写的中文技术摘要，用来决定先读哪一篇。读原文请打开对应的 arXiv PDF 或 DOI。

没有作者发布的中文译本。第三方博客里的「论文翻译」不能当作译本收进这个仓库。

## FAST-LIO

| 顺序 | 论文 | 发表 | 摘要 |
|---|---|---|---|
| 1 | FAST-LIO | RA-L，2021-04，6(2):3317–3324 | [笔记](papers/01-fast-lio.md) |
| 2 | ikd-Tree | arXiv:2102.10808，未单独期刊发表 | [笔记](papers/02-ikd-tree.md) |
| 3 | FAST-LIO2 | T-RO，2022-08，38(4):2053–2073 | [笔记](papers/03-fast-lio2.md) |

代码：[hku-mars/FAST_LIO](https://github.com/hku-mars/FAST_LIO)（含 FAST-LIO 与 FAST-LIO2），[hku-mars/ikd-Tree](https://github.com/hku-mars/ikd-Tree)。GPLv2。

## FAST-LIVO

| 顺序 | 论文 | 发表 | 摘要 |
|---|---|---|---|
| 4 | FAST-LIVO | IROS 2022，4003–4009 | [笔记](papers/04-fast-livo.md) |
| 5 | FAST-LIVO2 | T-RO，2025，41:326–346 | [笔记](papers/05-fast-livo2.md) |
| 6 | FAST-LIVO2 on Resource-Constrained Platforms | RA-L，2025-08，10(8):7931–7938 | [笔记](papers/06-fast-livo2-constrained.md) |

代码：[hku-mars/FAST-LIVO](https://github.com/hku-mars/FAST-LIVO)，[hku-mars/FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2)。GPLv2，商用需另洽作者。

BibTeX：[references.bib](references.bib)。

## 2026 年 SLAM 调研

论文链接和学习站在 [links.md](links.md)。按任务分类的索引在 [taxonomy.md](taxonomy.md)。横向对比在 [2026-slam-survey.md](2026-slam-survey.md)。四条单独展开的研究线：

- [3D 高斯 SLAM](surveys/3dgs-slam.md)
- [NeRF 与神经隐式 SLAM](surveys/nerf-slam.md)
- [语义 SLAM](surveys/semantic-slam.md)
- [端到端 SLAM](surveys/end-to-end-slam.md)

本地 PDF 的文件名对照仍在 [papers/catalog.md](papers/catalog.md)。PDF 不上传。

## 不在这两条线里

Point-LIO、R2LIVE、R3LIVE、VoxelMap、FAST-Calib 是同一实验室的相邻工作。FAST-LIVO2 的雷达地图用了 VoxelMap 的自适应体素，但那篇论文本身不是 FAST-LIO 或 FAST-LIVO。

## 建议阅读顺序

先读 [FAST-LIO](papers/01-fast-lio.md) 的卡尔曼增益和反传播，再读 [FAST-LIO2](papers/03-fast-lio2.md)。ikd-Tree 只在要改地图结构时读。[FAST-LIVO2](papers/05-fast-livo2.md) 是视觉融合的当前版本，第一代用来对照「为什么改成顺序更新」。资源受限那篇是在 LIVO2 上做帧选择和内存，不是新的传感器模型。
