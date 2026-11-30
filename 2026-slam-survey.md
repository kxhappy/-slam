# 2026 年 SLAM 技术详解

调研截止 2026 年 11 月。数字只在同一基准、同一协议下比较：Hilti 得分越高越好，ATE 越低越好。跨数据集的厘米和米不能相加。

本文件在仓库根目录：`2026-slam-survey.md`。文中的论文用 arXiv 或 DOI 链接阅读。本地若已下载 arXiv PDF，文件名与 [papers/catalog.md](papers/catalog.md) 对应，PDF 不放进本仓库。

## 结论

没有一个系统同时拿下定位精度、稠密几何、照片级外观和机载实时。按任务拆开：

| 任务 | 现在用 | 原因 |
| --- | --- | --- |
| 激光 + IMU，要回环和全局点云 | Voxel-SLAM | 同一套自适应体素贯穿初始化、里程计、局部 BA、回环和分层全局 BA |
| 只要低延迟激光里程计 | FAST-LIO2 | 纯 CPU、直接点云配准、ikd-Tree，工程最成熟 |
| 剧烈角运动 | Point-LIO | 按每个激光点的真实时刻更新状态 |
| Hilti 公开榜激光惯性最高分 | Wildcat，563.8 | 连续时间激光惯性，含在线位姿图和离线全局优化 |
| 公里级、可导航占据地图，可接 GNSS | OKVIS2-X | 子图占据栅格与估计器紧耦合，VBR 约 9 km |
| 无人机彩色点云，要 30 ms 级 | FAST-LIVO2 | 激光和图像顺序更新同一张体素图 |
| 无标定手机视频 | VGGT-SLAM 2.0 或 MASt3R-SLAM | 几何基础模型直接出点图，再做增量对齐和回环 |
| 室内可渲染地图 | LoopSplat、HI-SLAM2、LightSplat | 3D 高斯负责外观；导航仍另存体素或网格 |
| 连续曲面，Orin 级算力 | LIN-SLAM（代码未公开）或 PIN-SLAM | 几何前端保实时，神经 SDF 做全局一致网格 |
| 高速、逆光 | DEVO 作补充 | 事件相机里程计，6 自由度极限机动仍开放 |

三个可单独引用的数字：VGGT-SLAM 2.0 无标定 TUM 平均 ATE **4.1 cm**；OKVIS2-X 终局 BA 的 EuRoC 平均 ATE **2.8 cm**；OKVIS2-X 激光配置 Hilti 得分 **438**。

## 六类技术怎么工作

SLAM 同时估计自身位姿和地图。差别主要在三处：用什么测量、地图长什么样、误差在滤波里消掉还是留在滑窗里重线性化。

### 1. 激光惯性

激光给出米级到厘米级的距离，不依赖纹理和光照。单帧点云稀疏，而且扫描过程中传感器在动，点的时间戳并不相同。IMU 以数百赫兹积分，给出短时运动，用来去畸变、预测位姿、在几何退化时撑住几个自由度。

两条估计路线：

- **滤波。** FAST-LIO2、Point-LIO 只保留当前状态。IMU 把状态推到下一时刻，激光点对地图产生残差，用迭代误差状态卡尔曼滤波更新。旧测量被边缘化，速度快，线性化误差会积累，所以它们本质是里程计。
- **滑窗与束调整。** Voxel-SLAM 把最近若干帧的位姿和体素平面一起优化。平面参数可以从点和位姿算出来，不必全部当自由变量。窗口之外的约束交给回环和分层全局 BA。

地图有三种常见形态。ikd-Tree 存原始点，查询近邻快，增量插入和删除便宜。体素平面把一个格子收成一个概率平面，配准时用点到平面，楼梯和薄结构可以通过自适应分辨率保住。子图因子图先把一段扫描合成局部地图，再在子图之间优化，适合大场景。

激光会在长走廊、玻璃、重复结构里退化：沿运动方向没有足够平面，滤波器在这个方向上没有信息。Voxel-SLAM 用连续多帧的退化检测触发重启和新会话，等回到有几何的地方再靠回环接上。

### 2. 多传感器

相机在激光退化的方向上提供纹理约束，激光在黑暗、运动模糊和尺度上补相机。紧耦合把两种残差放进同一个状态；松耦合先各自出里程计再融合，初值差时容易优化到局部极小。

FAST-LIVO2 用顺序更新：先用激光残差更新误差状态，再用光度残差更新。两种测量维度不同，分开更新比堆成一个巨大雅可比更稳。地图是同一套体素：激光写几何，图像把小块贴到激光点上，光度对齐时使用激光平面的法向。

OKVIS2-X 走因子图。重投影、IMU 预积分、子图对齐、可选的 GNSS 位置都是因子。占据栅格按子图存储，子图之间用地图对齐因子拴在估计器上，所以地图会跟着回环变形，而不是只留在里程计坐标系里。深度可以来自双目网络、多视图网络或激光。GNSS 时有时无，掉线期间靠视觉惯性顶住。

### 3. 视觉与几何基础模型

经典视觉 SLAM 提取 ORB 一类角点，用描述子匹配，再做重投影误差的局部 BA 和位姿图。它在纹理丰富、标定准确的 EuRoC 上仍然强，CPU 就能实时。暗光、运动模糊、重复纹理和错误标定会让特征匹配失败。ORB-SLAM3 在 Hilti 纯视觉上的得分只有 22.3，就是这个原因。

几何基础模型换了一条路。DUSt3R、MASt3R、VGGT 直接从图像回归公共坐标系里的稠密点图，位姿、内参和深度是这个点图的结果，而不是先匹配再三角化。单次前向能处理的帧数受显存限制，VGGT 在 24 GB 的 4090 上大约 60 帧。SLAM 的做法是把长视频切成有重叠帧的子图，再把子图对齐。

未标定相机的重建有射影歧义。只做相似变换（旋转、平移、尺度）对齐子图，有时对不齐。VGGT-SLAM 1.0 因此在 SL(4) 上估计 15 自由度单应。2.0 改成关键帧因子图：重叠帧必须共享位置、旋转和标定，再求一个一致尺度，用来去掉 15 自由度漂移和平面退化。

这些模型在训练轨迹附近很准。Oxford Spires 表明，离开采集轨迹后，辐射场和新视角都会变差，几何仍不如多视图立体。手机视频可以靠它们得到稠密地图；机器人导航仍要激光或度量深度把尺度固定下来。

### 4. 3D 高斯溅射

3D 高斯用一组椭球近似场景。每个高斯有中心、协方差、不透明度和颜色。渲染就是把高斯投影到图像上做 alpha 合成，所以可以对照片做光度损失，也可以对深度做几何损失。

和神经辐射场相比，高斯的光栅化快，局部增删也直接。SLAM 里有两种接法：

- **高斯本身承担跟踪。** SplaTAM 渲染当前高斯，用光度、深度和轮廓残差对齐新帧，再在没见过的区域加高斯。短序列渲染质量高，没有回环，长轨迹会漂，帧率大约 0.4 FPS。
- **跟踪和地图分开。** LoopSplat、LightSplat、HI-SLAM2 用稀疏特征或学习稠密 SLAM 跟踪，高斯子图负责外观。回环时用高斯配准或位姿图，再按关键帧锚点变形高斯。这样才有全局一致的可能。

高斯存的是外观。碰撞检测、占据判断和规划需要网格或体素。牛津 Spires 的结论也适用于这里：高斯容易记住训练视角，不能代替度量地图。

动态物体会把运动写进高斯，产生鬼影。2025–2026 的方向是用不确定性或光流把运动区域降权，而不是先跑一个固定类别的检测器。WildGS-SLAM 用 DINOv2 特征预测逐像素不确定性，跟踪和建图都按这个权重进行。

### 5. 神经隐式

神经隐式用网络表示连续的有符号距离场：查询一个三维点，得到它到表面的距离。表面是距离为零的等值面，所以可以抽出网格，孔洞比离散点云少。

代价是每次跟踪和建图都要反复查询网络和梯度。PIN-SLAM 把场景收成稀疏、可优化的神经点，点可以随着位姿图变形，回环后地图跟着弯，而不是推倒重来。配准不做最近点搜索，而是点到隐式模型。体素哈希让索引接近传感器帧率，但 Newer College 上每帧仍大约 180–280 ms，部分序列失败。

LIN-SLAM 不把神经查询放进高频滤波器。几何激光惯性前端继续以激光频率输出；关键帧、去畸变点云和协方差异步交给神经后端做跟踪、持续建图和全局修正。后端接受的修正通过一个地图到里程计的变换回到前端，不打断局部估计。论文报告 Stereo-Cam 每帧约 49 ms，并在 Jetson Orin NX 上跑完 1.47 km。代码写明接收后发布。

### 6. 事件相机

事件相机的像素独立响应亮度变化，时间分辨率到微秒，动态范围高，没有传统曝光的运动模糊。输出是异步事件流，不是图像。

DEVO 把事件堆成体素网格，用网络给每个位置打分，只跟踪高分补丁，再用循环更新器细化光流和位姿。训练在仿真事件上完成，真实数据上明显强于早期纯事件方法。它是视觉里程计：没有占据地图，也没有传统意义上的全局 BA。EvSLAM 2026 指出，已有成功多集中在正面快速抖动或纯旋转；平移和旋转都很大的 6 自由度机动还没有被解决。工程上把它接到 IMU 或激光旁边，主定位仍用常规传感器。

## 激光惯性系统

### Voxel-SLAM

香港大学 MaRS 的完整激光惯性 SLAM。论文 [arXiv:2410.08935](https://arxiv.org/abs/2410.08935)，代码 [hku-mars/Voxel-SLAM](https://github.com/hku-mars/Voxel-SLAM)。

它把四种数据关联放进五个模块，模块共用一种自适应体素图。短时关联是当前帧对局部地图；中时关联是滑窗内多帧一起看同一批平面；长时关联是回到旧地方；多地图关联是把以前的会话也放进回环。

初始化只用约 1 秒的激光和 IMU，做一次激光惯性 BA，同时估计各帧状态、局部地图和重力。静止或已经在运动都能启动。FAST-LIO2 用开头一小段加速度方向当重力，初始加速度很大时重力方向会错，里程计从第一帧就散。Voxel-SLAM 在初始角速度约 83 度/秒的林地带上仍能初始化。

里程计用体素平面做扫描到地图，目标是低延迟，给控制和后面的 BA 一个初值。配准后检查用到的平面是否退化。偶尔一帧退化靠 IMU 顶住；连续多帧退化就结束当前会话，把原点挪开并重新初始化，避免新点和旧点叠在一起。

局部建图把新扫描放进滑窗，用 BALM2 一类的激光惯性 BA 同时修状态和局部平面。窗口大约 10 帧时可以和 10 Hz 里程计一起在机载电脑上跑。滑出窗口的帧变成关键帧。

回环用 BTC 二进制三角描述子，在当前会话和历史会话里检索。命中后先做位姿图，再做关键帧 BA，把关键帧收成子图。会话结束时对全部子图做分层全局 BA，再自上而下更新每一帧。没有检索到回环的序列，全局 BA 仍然能靠长时平面关联把误差降下来。这是它和“里程计加一个回环边”的差别。

Hilti 手持窄楼梯上，完整系统 RMSE 为 hilti03 2.9 cm、hilti05 13.8 cm、hilti07 7.8 cm、hilti13 0.8 cm。同表 FAST-LIO2 为 32、55、72、16 cm。hilti05 的 13.8 cm 说明窄楼梯仍然难。MARS-LVIG 的百米高空下视、UrbanNav 城市道路上，完整系统也多数字列领先。Hilti 手持序列上，里程计约 8 ms，局部建图约 13 ms，整条链路约 27 ms。

适合手持、无人机和车载的激光惯性建图，尤其是要多会话和全局一致点云的时候。它不看图像，黑暗没问题，纹理退化没问题，玻璃和长走廊仍要靠重启和回环补。

### FAST-LIO2

激光惯性里程计的默认前端。论文 [arXiv:2107.06829](https://arxiv.org/abs/2107.06829)，代码 [hku-mars/FAST_LIO](https://github.com/hku-mars/FAST_LIO)。

状态在流形上用迭代误差状态卡尔曼滤波估计。IMU 负责传播，并把每个激光点沿传播轨迹反补偿，去掉扫描期间的运动畸变。测量更新直接用原始点，不提取边和平面特征。特征提取在无结构、小视场固态激光上会把点滤光；直接法保留细小结构，也因此能覆盖旋转式和固态激光。

地图是增量 k-d 树 ikd-Tree。它支持近邻查询、插入、删除、树上降采样和再平衡。传统 k-d 树每帧重建太慢，所以老系统把建图降到 1 Hz。ikd-Tree 让扫描到地图和地图更新一起达到数十到上百赫兹，ARM 和机载电脑也能跑。卡尔曼增益被改写成与状态维度同阶，而不是与点数同阶。

它没有回环，也没有全局 BA。短时精度高，长走廊和重复场景的漂移要靠后面的回环模块。LTA-OM 就是在它外面加地点识别。Voxel-SLAM 的局部 BA 在楼梯上比它更稳。需要一个可维护、低延迟、纯 CPU 的里程计时，从它开始。

### Point-LIO

高带宽激光惯性里程计。论文 DOI [10.1002/aisy.202200459](https://doi.org/10.1002/aisy.202200459)，代码 [hku-mars/Point-LIO](https://github.com/hku-mars/Point-LIO)。

FAST-LIO2 以一整帧扫描为单位更新。帧内各点时刻不同，去畸变依赖 IMU 传播的质量。Point-LIO 在每个点的真实采样时刻更新状态，点与点之间用 IMU 传播。扫描不再被攒成一帧，运动畸变从模型里消失。输出可以到 4–8 kHz，作者测试到约 75 rad/s 的剧烈转动，IMU 饱和时仍能继续。

代价是没有回环和全局地图优化。它适合抖动大、角速度高、控制器要高频反馈的平台。平稳巡航、要全局地图时，Voxel-SLAM 或 FAST-LIO2 加回环更合适。

### Wildcat

CSIRO 的连续时间激光惯性 SLAM。论文 [arXiv:2205.12595](https://arxiv.org/abs/2205.12595)，产品页 [Wildcat SLAM](https://www.csiro.au/en/research/technology-space/robotics/Wildcat-SLAM)。GitHub 上的 [kekeliu-whu/Wildcat-SLAM](https://github.com/kekeliu-whu/Wildcat-SLAM) 是第三方演示实现，不是官方软件。

连续时间轨迹让任意时刻都有位姿，因此每个激光点可以落到自己的时刻上，扫描畸变和 IMU 约束都能写在同一条轨迹上。Hilti 官方对冠军方案的说明是：滑窗优化做激光惯性里程计，在线位姿图修正漂移，再用离线全局优化吃进非因果信息。2022 年 Hilti 榜总分 563.8，高于后来 OKVIS2-X 激光配置的 438 和 FAST-LIVO2 的 403。它不用相机。

产品形态还包括多机器人共享地图、ROS 接口和嵌入式 CPU。官方代码不公开，论文和榜单可以用来定性能上限，复现和二次开发应使用 Voxel-SLAM、GLIM 或 FAST-LIO2。

### GLIM

GPU 加速的测距 SLAM 框架。论文 [arXiv:2407.10344](https://arxiv.org/abs/2407.10344)，主页 [koide3.github.io/glim](https://koide3.github.io/glim/)，代码 [koide3/glim](https://github.com/koide3/glim)。

普通位姿图把扫描匹配的相对位姿当成高斯约束。重叠很小时代价函数不连续，这个高斯的均值和协方差都不可靠，硬加回环会把图拉坏。GLIM 在因子图上直接最小化子图之间的配准误差，不先把匹配结果压成一个相对位姿。重叠很小的子图对也能提供约束。IMU 以紧耦合因子进入全局优化，并用子图端点限制单段 IMU 积分时间。配准误差在 GPU 上并行计算，全局优化可以在线跑。

它故意用离散时间位姿。作者认为固态激光和深度相机的点几乎同时采集，IMU 预测已经能去掉不大的畸变，连续时间在同步良好时带来的精度有限。传感器覆盖旋转激光、Livox、固态激光、RealSense 和 Azure Kinect。扩展槽可以插入显式回环或视觉惯性约束。界面支持手动改正失败的回环。

适合要全局一致点云、机器上有 NVIDIA GPU 的建图。它不负责视觉纹理和照片级渲染。

### R-VoxelMap

在线激光里程计的体素地图改进。论文 [arXiv:2601.12377](https://arxiv.org/abs/2601.12377)，仓库地址由论文给出：[NKU-MobFly-Robotics/R-VoxelMap](https://github.com/NKU-MobFly-Robotics/R-VoxelMap)。

VoxelMap 把一个体素里的全部点拟合成一个平面。离群点会拉偏平面，大平面会被切碎，不同物理平面又可能被并成一个。R-VoxelMap 在每个体素里用 RANSAC 拟合平面，把离群点推到更深的八叉树层继续拟合，并用点的分布做有效性检查，避免错误合并。

KITTI 里程计训练序列上，作者报告平均 ATE：R-VoxelMap 2.570 m，VoxelMap 3.304 m，FAST-LIO2 4.698 m，KISS-ICP 4.598 m。KITTI 单条轨迹数公里，这个 ATE 是对齐后的绝对误差，不能和室内几厘米的 Hilti 误差比。它主要是里程计地图结构，不是带多会话全局 BA 的完整 SLAM。

## 多传感器系统

### OKVIS2-X

苏黎世联邦理工的多传感器 SLAM，T-RO 于 2025 年 8 月接收。论文 [arXiv:2510.04612](https://arxiv.org/abs/2510.04612)，代码 [ethz-mrl/OKVIS2-X](https://github.com/ethz-mrl/OKVIS2-X)。

OKVIS2 本身是关键帧视觉惯性因子图。OKVIS2-X 加上三类因子和一种地图：网络或传感器深度、激光、GNSS，以及分块的稠密占据体。子图避免一张巨大体素吃掉全部内存，所以能覆盖公里级。子图对齐因子把地图误差送回估计器，回环和终局 BA 之后，占据栅格跟着位姿一起变一致。回环使用 DBoW2。相机到 IMU 的外参可以在线标定。

深度有两种来源。立体网络和多视图网络可以在没有激光时建几米内的占据；激光把有效距离放到约 30 m，完整度更高。Hilti 的 exp04–exp06 上，网络深度网格精度约 4.2 cm、完整度 64%；激光为 2.9 cm、78%。远平面分别设在 3 m 和 30 m，所以这两个完整度不能解释成同距离的覆盖率。

EuRoC 双目惯性、非因果、11 序列平均 ATE：ORB-SLAM3 3.5 cm，MAVIS 3.4 cm，OKVIS2-X 3.0 cm，终局 BA 2.8 cm。Hilti 纯视觉惯性终局得分约 167 到 178，同榜 ORB-SLAM3 为 22.3。加上激光后，在线得分 246，终局 BA 438；FAST-LIVO2 的在线得分 403，VILENS 326。Wildcat 不用相机，得分 564。exp03 是暗室，前视相机整幅发黑，激光把这段救回来。exp07 是长走廊，激光沿行走方向退化，作者报告这段大约 11 cm。

VBR 罗马驾驶数据用来证明尺度，序列长度到约 9 km，场景里有动态物体和光照变化。GNSS 可以在室内外切换时断续加入。

适合需要可导航占据地图、多相机、以及室外 GNSS 的车或手持平台。配置和标定比 FAST-LIVO2 重。拿它的终局得分和 FAST-LIVO2 的在线得分比高低时，要记住一个含全局 BA，一个是因果滤波。

### FAST-LIVO2

直接法激光–惯性–视觉里程计，T-RO 2024。论文 [arXiv:2408.14035](https://arxiv.org/abs/2408.14035)，代码 [hku-mars/FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2)。边缘设备版本 [arXiv:2501.13876](https://arxiv.org/abs/2501.13876)。

误差状态迭代卡尔曼滤波顺序吃激光和图像。激光模块把原始点注册到统一体素图，不提边点面点。视觉模块不做 ORB 或 FAST 角点，直接最小化光度误差。图像块贴在激光点上，光度对齐使用并更新体素里的平面法向，参考图像块在对齐后动态更换。曝光时间在线估计。几何看不见、图像需要新点时，按需做射线投射。

作者在 Hilti 与 NTU-VIRAL 共 25 条序列上的平均 RMSE 为 4.4 cm，上一代 FAST-LIVO 为 13.7 cm。i7-10700K 上激光约 17 ms、图像约 13 ms，合计约 30 ms，满足 10 Hz。ARM 上平均约 78 ms。黑暗但结构丰富的序列里，图像几乎没有信息，误差会略高于纯 FAST-LIO2。

Hilti 榜上它的得分 402.93，是在线系统。没有 OKVIS2-X 那种子图占据和终局 BA。2025 年的轻量版用退化感知的视觉选帧和长期视觉地图，把每帧时间降约 33%、内存降约 47%，RMSE 增加约 3 cm。

适合无人机和手持设备上的实时彩色点云。要公里级占据栅格和 GNSS 时用 OKVIS2-X。

## 视觉系统

### ORB-SLAM3

稀疏视觉与视觉惯性 SLAM。论文 [arXiv:2007.11898](https://arxiv.org/abs/2007.11898)，代码 [UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3)。

ORB 特征负责跟踪和地点识别。局部地图做重投影 BA，回环和地图合并走位姿图，需要时再做本质图优化。Atlas 多地图允许跟踪丢失后新建地图，以后再合并。支持单目、双目、RGB-D，针孔和鱼眼，可带 IMU。视觉惯性是紧耦合的，IMU 预积分进入局部 BA，单目尺度变得可观。

EuRoC 上它仍是强基线，OKVIS2-X 表中的非因果平均 ATE 为 3.5 cm。Hilti 纯视觉得分 22.3，大量控制点误差超出 1–10 cm 的得分区间。特征点在低纹理、暗光和运动模糊里太少。它适合标定好的双目或 RGB-D、CPU 实时、需要一个长期维护的稀疏地图的场合。稠密导航图和野外无标定视频要用后面的系统。

### MASt3R-SLAM

用双视图三维先验做实时稠密单目 SLAM，CVPR 2025。论文 [arXiv:2412.12392](https://arxiv.org/abs/2412.12392)，主页 [edexheim.github.io/mast3r-slam](https://edexheim.github.io/mast3r-slam/)，代码 [rmurai0610/MASt3R-SLAM](https://github.com/rmurai0610/MASt3R-SLAM)。

MASt3R 输入两张图，输出公共坐标系里的两张点图、置信度和用于匹配的特征。点图已经隐含了位姿和几何，所以系统不再假设一个固定的针孔内参，只假设所有光线经过同一个光心。这样变焦、畸变和时变内参都能进同一套跟踪。

匹配不用全局暴力搜索。参考点图先变成单位射线，再迭代地把查询点的投影像素拉到射线夹角最小的位置，得到像素对应。跟踪相对当前关键帧估计位姿，并在前端把点图做局部融合。关键帧的 MASt3R 特征进入检索库。候选回环要重新解码，匹配数够了才加边。后端用二阶优化同时整理位姿和稠密几何。已知标定时，系统可以收紧模型，精度更高。

标定 TUM 平均 ATE 3.0 cm，无标定 6.0 cm。无标定 DROID-SLAM 在同表为 15.8 cm。速度约 15 FPS，依赖 GPU。大场景的显存和绝对尺度仍是限制：单目点图的尺度来自网络先验，不是米制测量。机器人要米，需要深度、激光或已知尺寸的物体。

### VGGT-SLAM 2.0

用 VGGT 子图做实时稠密前馈 SLAM，RSS 2026。论文 [arXiv:2601.19887](https://arxiv.org/abs/2601.19887)，1.0 论文 [arXiv:2505.12549](https://arxiv.org/abs/2505.12549)，代码 [MIT-SPARK/VGGT-SLAM](https://github.com/MIT-SPARK/VGGT-SLAM)。

VGGT 一次前向给出深度、置信度、位姿和标定，但显存只够大约几十帧。1.0 把长视频切成共享重叠帧的子图，在 SL(4) 上估计 15 自由度单应，用来吸收未标定重建的射影歧义。这个高维对齐会带来漂移，平面场景还会退化，而且因子图只对齐子图、不修正子图内部的关键帧误差。

2.0 的因子图以每个关键帧为节点。子图内部有内边，相邻子图的重叠帧有外边。重叠的两帧被约束成同一个位置、旋转和标定，再估计一个一致尺度。全局优化因此回到更接近相似变换的自由度，同时仍允许 VGGT 的内参未知。回环检索仍可用外部图像检索；VGGT 某一层注意力不用微调就能判断两帧是否真的重叠，用来拒绝办公室隔间这类假回环，并因此敢接受更多真回环。回环子图可以只有两帧。

无标定 TUM 九序列平均误差 4.1 cm，低于 1.0 的 SL(4) 结果 5.3 cm、ViSTA-SLAM 5.2 cm、无标定 MASt3R-SLAM 6.0 cm。3090 上大约 8 FPS。论文演示了 Jetson Thor 上的在线运行，场景从公寓到约 390 平方米的谷仓，并可加上开放词汇物体检测。尺度仍然只到相似变换，不是绝对米制。

## 高斯溅射系统

### HI-SLAM2

单目几何感知高斯 SLAM，T-RO 2025。论文 [arXiv:2411.17982](https://arxiv.org/abs/2411.17982)，主页 [hi-slam2.github.io](https://hi-slam2.github.io/)，代码 [Willyzw/HI-SLAM2](https://github.com/Willyzw/HI-SLAM2)。

只输入 RGB。跟踪来自学习式稠密 SLAM，再叠单目深度先验，用网格尺度对齐把先验深度的尺度拉稳。地图是 3D 高斯，所以渲染快，也能抽出网格。回环时做位姿图 BA，高斯锚在关键帧上，关键帧一动，高斯立即变形，不必整张地图重新优化。离线还可以再做一次位姿和场景的全 BA，然后联合细化高斯。

作者在 Replica、ScanNet、ScanNet++、Waymo 和 ETH3D 上比较。ETH3D 上，在 ATE 上限 0.5 m 的成功曲线下，AUC 高于 ORB-SLAM3、DPVO、DPV-SLAM 和 MASt3R-SLAM。若干室内指标上超过使用深度的 SplaTAM 和 MonoGS。验证场景以室内和驾驶数据为主。它适合要单目可渲染重建、并且能接受 GPU 的场合。

### LoopSplat

用高斯配准做回环的 RGB-D SLAM，3DV 2025 oral。论文 [arXiv:2408.10154](https://arxiv.org/abs/2408.10154)，主页 [loopsplat.github.io](https://loopsplat.github.io/)，代码 [GradientSpaces/LoopSplat](https://github.com/GradientSpaces/LoopSplat)。

前端一边跟踪一边建高斯子图。相机离开当前子图超过阈值后，子图封存，新开一张。后端在重访时直接配准高斯，同时用它们的几何和外观，得到回环边，再做位姿图，子图随位姿更新。

ScanNet 上，作者表中的平均 ATE 约 8.4 cm，MonoGS 约 15.2 cm，SplaTAM 约 16.6 cm。ScanNet++ 的五段平均约 2.05 cm，同表 Gaussian-SLAM 约 3.08 cm，SplaTAM 在含失败段时被拉到约 89 cm。它证明高斯可以当回环特征，而不只是渲染层。速度仍在研究系统量级，不能直接接机器人控制回路。

### LightSplat

这里指 IROS 2026 的实时 RGB-D 高斯 SLAM。论文 [arXiv:2609.07274](https://arxiv.org/abs/2609.07274)，代码 [saguru23/LightSplat](https://github.com/saguru23/LightSplat)。

另有一篇 CVPR 2026 的 LightSplat，做开放词汇三维理解，主页在 `vision3d-lab.github.io/lightsplat`。那不是这个 SLAM。

SLAM 版把跟踪和建图拆开。局部稀疏特征负责快速跟踪，双线程后端逐步建高斯子图。回环用特征加速的高斯配准，再做位姿图。作者报告平均约 8 FPS，重建接近当时的高斯 SLAM，并在真实机器人平台上跑过。它仍需要深度相机和 GPU。若目标是房间级可渲染地图、又希望比 SplaTAM 更接近在线，这是更接近部署的一档。

### SplaTAM

最早把 3D 高斯用于稠密 RGB-D SLAM 的系统之一，CVPR 2024。论文 [arXiv:2312.02126](https://arxiv.org/abs/2312.02126)，主页 [spla-tam.github.io](https://spla-tam.github.io/)，代码 [spla-tam/SplaTAM](https://github.com/spla-tam/SplaTAM)。

地图只有高斯。跟踪时渲染当前地图，用颜色、深度和轮廓残差对齐新帧。轮廓告诉系统哪里已经有密度。未见区域按结构化方式加高斯，已见区域更新现有高斯。渲染和可见性判断因此比隐式场直接。

TUM 三序列平均 PSNR 约 23.5 dB，是短序列渲染的强结果，帧率约 0.41 FPS。没有回环。ScanNet 一类长序列上，作者对比表里的跟踪误差会到数十厘米。它适合离线或短轨迹的高保真重建，不适合边走边用的定位。

## 神经隐式系统

### LIN-SLAM

轻量激光惯性神经 SLAM。论文 [arXiv:2610.21199](https://arxiv.org/abs/2610.21199)。截至 2026 年 11 月，论文写明接收后开源代码，没有公开仓库。

几何前端以激光频率做激光惯性估计，输出去畸变扫描、位姿和不确定性。关键帧接口把这些交给神经后端。后端跟踪、持续学习有符号距离场，并做全局修正。修正通过地图到里程计的变换作用回前端，前端滤波器本身不被神经查询堵住。选择性处理完整扫描，避免每一帧都做完整的神经更新。

Newer College 与 M2DGR 共 12 条、覆盖 32、64、128 线的实验里，作者报告平均 ATE 低于 PIN-SLAM、CLID-SLAM、FAST-LIO2 和 Point-LIO。Stereo-Cam 上每帧时间从 PIN-SLAM 的约 257 ms、CLID-SLAM 的约 248 ms 降到约 49 ms。Unitree Go2、Jetson Orin NX、禾赛 16 线：走廊约 1.47 km、22 分钟，终点闭合 0.141 m；地下室约 0.86 km，终点闭合 0.073 m。平均处理时间低于 10 Hz 激光的 100 ms 周期。GPU 平均占用 82% 和 87%。同平台上作者报告 FAST-LIO2 提前发散，Point-LIO 的终点误差为 34 m 和 0.61 m。这是终点闭合，不是全轨迹 ATE，也是他们自己的走廊数据。

适合已经有激光和 IMU、希望在边缘 GPU 上得到连续表面的机器人。落地前先确认代码是否发布。在那之前用 PIN-SLAM，或用 FAST-LIO2 出里程计、离线再做表面重建。

### PIN-SLAM

基于神经点的激光 SLAM，T-RO 2024。论文 [arXiv:2401.09101](https://arxiv.org/abs/2401.09101)，代码 [PRBonn/PIN_SLAM](https://github.com/PRBonn/PIN_SLAM)。

地图是稀疏可优化的神经点，每个点携带局部隐式距离场。跟踪不做最近点对应，而是把当前点注册到隐式模型。建图增量更新局部距离场。回环用神经点特征检索。位姿图调整时，神经点是弹性的，地图跟着变形，回环后可以直接抽出一致的网格。体素哈希负责索引。输入可以是激光或 RGB-D。

它在中等 GPU 上接近传感器帧率，但公开对比里 Newer College 常在 180–280 ms 每帧，Multi-Cam 部分序列失败。全局网格质量是它的长处，机载实时是它的短处。LIN-SLAM 的设计就是把这个后端从高频状态估计里拆出去。

## 事件相机系统

### DEVO

单目事件视觉里程计，3DV 2024。论文 [arXiv:2312.09800](https://arxiv.org/abs/2312.09800)，代码 [tum-vision/DEVO](https://github.com/tum-vision/DEVO)。

事件被堆成体素网格。补丁选择网络输出分数图，推理时按分数采样少量补丁。循环更新器细化这些补丁的光流，再估计位姿。监督用仿真数据里的位姿和深度生成光流。真实事件上，作者相对早期纯事件方法把误差最多降到原来的约 3%，并经常接近使用双目或 IMU 的方法。

它不建全局地图，也不做回环。EvSLAM 2026 的基准说明，高速且同时有大平移的 6 自由度运动仍会失败。把 DEVO 放在事件相机旁，用它渡过模糊和眩光；轨迹的米制尺度和长期一致交给 IMU、激光或常规相机。

## 同一基准内的数字

Hilti 得分把落在 1–10 cm 的控制点误差累加，越高越好。榜单：[Hilti SLAM Challenge 2022](https://hilti-challenge.com/leaderboard-2022)。FAST-LIVO2 是在线分，OKVIS2-X 的 438 含终局 BA。Voxel-SLAM 的楼梯数字来自另一套 Hilti 手持轨迹，单位是 RMSE 厘米。

Hilti 手持楼梯，绝对轨迹误差（厘米）：

| 序列 | FAST-LIO2 | Point-LIO | Voxel-SLAM 完整系统 |
| --- | ---: | ---: | ---: |
| hilti03 | 32 | 23 | 2.9 |
| hilti05 | 55 | 44 | 13.8 |
| hilti07 | 72 | 45 | 7.8 |
| hilti13 | 16 | 9.2 | 0.8 |

来源：Voxel-SLAM Table II。hilti05 是窄楼梯。

Hilti-Oxford 含激光定位得分：

| 方法 | 得分 | 说明 |
| --- | ---: | --- |
| VILENS | 325.8 | 视觉惯性激光 |
| FAST-LIVO2 | 402.9 | 在线 |
| OKVIS2-X | 438.1 | 激光配置，终局 BA |
| Wildcat | 563.8 | 只用激光惯性 |

来源：OKVIS2-X Table IV。

EuRoC 双目惯性、非因果、11 序列平均 ATE（厘米）：

| 方法 | 平均 ATE |
| --- | ---: |
| ORB-SLAM3 | 3.5 |
| MAVIS | 3.4 |
| OKVIS2-X | 3.0 |
| OKVIS2-X 终局 BA | 2.8 |

来源：OKVIS2-X Table II，原表单位为米。

无标定 TUM RGB-D 九序列平均位姿误差（厘米）：

| 方法 | 平均误差 |
| --- | ---: |
| DROID-SLAM | 15.8 |
| MASt3R-SLAM | 6.0 |
| VGGT-SLAM 1.0，SL(4) | 5.3 |
| VGGT-SLAM 2.0 | 4.1 |

来源：VGGT-SLAM 2.0 Table I。标定条件下 MASt3R-SLAM 平均为 3.0 cm。

KITTI 里程计训练序列平均 ATE（米，轨迹数公里，只在这张表内比较）：

| 方法 | 平均 ATE |
| --- | ---: |
| FAST-LIO2 | 4.698 |
| KISS-ICP | 4.598 |
| VoxelMap | 3.304 |
| R-VoxelMap | 2.570 |

来源：R-VoxelMap Table II。

## 仍然开放的问题

动态场景的可用路线是不预设类别的运动模型。[WildGS-SLAM](https://wildgs-slam.github.io/)（代码 [GradientSpaces/WildGS-SLAM](https://github.com/GradientSpaces/WildGS-SLAM)）用 DINOv2 不确定性给动态区域降权。[DROID-SLAM in the Wild](https://moyangli00.github.io/droid-w/)（代码 [MoyangLi00/DROID-W](https://github.com/MoyangLi00/DROID-W)）把不确定性写进稠密 BA。DROID-SLAM 原文 [arXiv:2108.10869](https://arxiv.org/abs/2108.10869)，代码 [princeton-vl/DROID-SLAM](https://github.com/princeton-vl/DROID-SLAM)。这些还没有进入 Voxel-SLAM 或 FAST-LIO2 的默认后端。

辐射场和前馈几何模型记住采集轨迹。Oxford Spires 用地面激光扫描仪做真值，辐射场的几何不如多视图立体，离开轨迹的新视角明显变差。数据 [oxford-spires](https://dynamic.robots.ox.ac.uk/datasets/oxford-spires/)，说明 [ori-drs](https://ori-drs.github.io/datasets/oxford-spires/)，评测代码 [oxford_spires_dataset](https://github.com/ori-drs/oxford_spires_dataset)，期刊版 [IJRR](https://journals.sagepub.com/doi/10.1177/02783649251369905)。

长走廊、重复结构和玻璃仍让激光在运动方向上失去约束。OKVIS2-X 在 Hilti exp07 上把约 11 cm 的误差归到这个原因。暗室则相反，激光补上失效的相机。绝对尺度、跨季节外观变化、以及多机器人地图合并，在公开的实时系统里仍然没有同时解决。

## 链接

| 系统 | 论文 | 主页 | 代码 |
| --- | --- | --- | --- |
| Voxel-SLAM | https://arxiv.org/abs/2410.08935 | — | https://github.com/hku-mars/Voxel-SLAM |
| FAST-LIO2 | https://arxiv.org/abs/2107.06829 | — | https://github.com/hku-mars/FAST_LIO |
| Point-LIO | https://doi.org/10.1002/aisy.202200459 | — | https://github.com/hku-mars/Point-LIO |
| Wildcat | https://arxiv.org/abs/2205.12595 | https://www.csiro.au/en/research/technology-space/robotics/Wildcat-SLAM | https://github.com/kekeliu-whu/Wildcat-SLAM （非官方） |
| GLIM | https://arxiv.org/abs/2407.10344 | https://koide3.github.io/glim/ | https://github.com/koide3/glim |
| R-VoxelMap | https://arxiv.org/abs/2601.12377 | — | https://github.com/NKU-MobFly-Robotics/R-VoxelMap |
| OKVIS2-X | https://arxiv.org/abs/2510.04612 | — | https://github.com/ethz-mrl/OKVIS2-X |
| FAST-LIVO2 | https://arxiv.org/abs/2408.14035 | — | https://github.com/hku-mars/FAST-LIVO2 |
| FAST-LIVO2 边缘版 | https://arxiv.org/abs/2501.13876 | — | 同上仓库的后续工作 |
| ORB-SLAM3 | https://arxiv.org/abs/2007.11898 | — | https://github.com/UZ-SLAMLab/ORB_SLAM3 |
| MASt3R-SLAM | https://arxiv.org/abs/2412.12392 | https://edexheim.github.io/mast3r-slam/ | https://github.com/rmurai0610/MASt3R-SLAM |
| VGGT-SLAM 2.0 | https://arxiv.org/abs/2601.19887 | — | https://github.com/MIT-SPARK/VGGT-SLAM |
| VGGT-SLAM 1.0 | https://arxiv.org/abs/2505.12549 | — | 同上仓库 |
| HI-SLAM2 | https://arxiv.org/abs/2411.17982 | https://hi-slam2.github.io/ | https://github.com/Willyzw/HI-SLAM2 |
| LoopSplat | https://arxiv.org/abs/2408.10154 | https://loopsplat.github.io/ | https://github.com/GradientSpaces/LoopSplat |
| LightSplat（IROS 2026 SLAM） | https://arxiv.org/abs/2609.07274 | — | https://github.com/saguru23/LightSplat |
| SplaTAM | https://arxiv.org/abs/2312.02126 | https://spla-tam.github.io/ | https://github.com/spla-tam/SplaTAM |
| LIN-SLAM | https://arxiv.org/abs/2610.21199 | — | 代码未公开 |
| PIN-SLAM | https://arxiv.org/abs/2401.09101 | — | https://github.com/PRBonn/PIN_SLAM |
| DEVO | https://arxiv.org/abs/2312.09800 | — | https://github.com/tum-vision/DEVO |
| DROID-SLAM | https://arxiv.org/abs/2108.10869 | — | https://github.com/princeton-vl/DROID-SLAM |
| WildGS-SLAM | — | https://wildgs-slam.github.io/ | https://github.com/GradientSpaces/WildGS-SLAM |
| DROID-SLAM in the Wild | — | https://moyangli00.github.io/droid-w/ | https://github.com/MoyangLi00/DROID-W |
| Hilti 2022 榜 | — | https://hilti-challenge.com/leaderboard-2022 | — |
| Oxford Spires | https://journals.sagepub.com/doi/10.1177/02783649251369905 | https://dynamic.robots.ox.ac.uk/datasets/oxford-spires/ | https://github.com/ori-drs/oxford_spires_dataset |
