[Welcome to the dlio wiki!
](https://zhuanlan.zhihu.com/p/530352793)

本文参照的是同济大学Zhong Wang, Lin Zhang及其团队在IEEE TRANSACTIONS ON MULTIMEDIA上发表的论文《D-LIOM: Tightly-coupled Direct LiDAR-Inertial Odometry and Mapping》和在GitHub上开源的代码。

本文针对的是论文中提及的在LIO部分的贡献点（其他的贡献点本文不做讨论，感兴趣的朋友可以通过下面的论文链接研读讨论）：

在前端，Zhong Wang团队提出了一个紧密耦合的直接激光雷达-惯性里程计，它以直接的方式将扫描记录到概率子图中，而不是使用特征提取和匹配，结合了IMU预积分，激光雷达里程计，并将估计的重力先验化为局部因子图，实时联合估计低漂移的相关态；
D-LIOM支持与6轴IMU配合的传感器配置初始化，不论机器人载体是静态或运动状态，都可以完成imu的初始化功能并使得估计状态与重力对齐。D-LIOM前端还可以利用imu预积分的功能完成多激光雷达输入和点云去畸变。（附上相关链接：[论文地址](https://link.zhihu.com/?target=https%3A//ieeexplore.ieee.org/document/9760190) & [代码地址](https://link.zhihu.com/?target=https%3A//github.com/peterWon/dlio)）
根据作者发布在知乎上的文章：[MCGA：Make Cartographer 3D Great Again - 欧西特的文章 - 知乎](https://zhuanlan.zhihu.com/MCGA%EF%BC%9AMake%20Cartographer%203D%20Great%20Again%20-%20%E6%AC%A7%E8%A5%BF%E7%89%B9%E7%9A%84%E6%96%87%E7%AB%A0%20-%20%E7%9F%A5%E4%B9%8E)，可以了解到其工作是在google开源的cartographer上进行的“深入”的优化，个人认为该文章和工作很有参考意义，而且其开源的论文和代码我相信也确实能表达出作者希望“Make Cartographer 3D Great Again”的思想。


https://zhuanlan.zhihu.com/p/502669343
从上述分析出发，笔者作了以下针对性的设计, 提出了D-LIOM：

在初始化阶段，我们借鉴VIO里面的方法，借用NDT配准获取一定时间窗口内的相对位姿，同时我们对前后两帧点云之间的IMU作预积分，然后将预积分值与NDT相对位姿值对齐来估计初始时刻的重力向量，从而将系统与世界系对齐。
在前端，我们将IMU预积分、子地图配准值以及在线估计的重力构建为一个局部因子图，从而对位姿和IMU bias和重力进行联合优化。这样，一方面可以在bias合理估计下通过IMU预积分推算更为准确的下一时刻的位姿，另一方面 也可以利用预积分的相对运动值对点云进行运动畸变纠正。经纠正后的点云与子地图进行匹配获得高精度的激光到子地图的位姿，保证在子地图范围内的低飘移。此外，在初始化阶段估计重力的方法同样可以迁移到局部窗口下，利用过去经优化后的相对位姿与IMU预积分估计高精度的重力向量。最后，将三者构建在局部因子图下优化，从而使得前端照着“优化->估计->再优化->...->”这种方式不断迭代下去。
在后端，我们借助图像特征点匹配技术来检测回环。具体地，由于单帧点云具有稀疏性，难以提取稳定的回环特征，而通过SLAM过程累计的多帧点云使得子地图具备了视觉上的位置特征。因此，我们将概率子地图投影到2D平面，进而将2D子地图与子地图匹配来寻找回环。进一步地，由于2D submap-to-submap的匹配能确定3-DoF的刚体变换，又因为每一张3D子地图的相对重力方向的位姿已知（得益于前端对重力的在线估计与优化），因此我们在寻找回环的时候同时获取了5-DoF的子地图到子地图的回环约束初始值。这样，在具体执行帧到子地图的回环约束建立时，我们可以将该5-DoF初始值转换到scan-to-submap的初始值，最后一项待确定的值仅为z值。对于z值的确定，我们可以在竖直方向进行快速匹配来确定。这样一种submap-to-submap的回环检测方式一方面避免了原Cartographer3D暴力匹配的低效性，另一方面其检测回环的同时可以获得几何匹配的初值进一步提升了回环约束建立的效率和成功率。

回到google cartographer本身，原生cartographer对于重力向量的估算和对bias处理方式较为简单直接，依靠的是ImuTracker这个类，而其设计的出发点个人理解是想用“指数滑动平均”公式来估计slow motion情景下的重力向量，保证orientation在重力方向的低漂移。具体的来说就是原生的ImuTracker适应简单的室内场景中慢速的建图定位场景，而在室外的3D场景、低速的SLAM和定位，更甚者在无人驾驶中使用相同的PoseExtrapolator类处理思路的话就不会再适用了。如此一来，顺着上述的思路安排优化的方向，应该是需要添加实时估计bias和预积分的功能来处理相对更复杂的情景了。