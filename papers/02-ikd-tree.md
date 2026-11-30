# ikd-Tree

Yixi Cai, Wei Xu, Fu Zhang. ikd-Tree: An Incremental K-D Tree for Robotic Applications. arXiv:2102.10808, 2021.

这篇没有单独的期刊版本。地图管理、复杂度分析和在雷达惯导里的用法，写进了 FAST-LIO2（T-RO 2022）。

- arXiv: <https://arxiv.org/abs/2102.10808>
- PDF: <https://arxiv.org/pdf/2102.10808>
- 代码: <https://github.com/hku-mars/ikd-Tree>

## 技术摘要

静态 k-d 树在地图每次并入新扫描时都要整体重建。ikd-Tree 只把新点增量插进去，并支持按点删除、按轴对齐盒子删除、重新插入，以及插点时的体素降采样。

删除先打惰性标记，不立刻摘节点。子树不平衡或无效点比例过高时，只重建那棵子树。大子树放到另一线程重建，主线程用操作日志补上重建期间的插入和删除，避免最近邻搜索丢更新。

论文给出插入、盒删除和重建的时间复杂度，并用随机数据和真实雷达点云做了对照。接到当时的 FAST_LIO 上、在 DJI Manifold 2-C 上跑 Livox Avia 时，融合一帧的时间维持在约 1.6 ms；k-d 树增量更新平均约 0.23 ms，约为同实验里静态 k-d 树更新时间的 4%。这个结果把建图速率从原来的约 10 Hz 抬到与 100 Hz 雷达同级。

## 和后文的关系

FAST-LIO2 直接使用这棵树，局部地图是雷达周围一个立方体，走出范围的点用盒删除去掉。FAST-LIVO 的雷达地图仍是 ikd-Tree。FAST-LIVO2 改成哈希体素加八叉树，不再用它。
