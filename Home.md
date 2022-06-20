[Welcome to the dlio wiki!
](https://zhuanlan.zhihu.com/p/530352793)

本文参照的是同济大学Zhong Wang, Lin Zhang及其团队在IEEE TRANSACTIONS ON MULTIMEDIA上发表的论文《D-LIOM: Tightly-coupled Direct LiDAR-Inertial Odometry and Mapping》和在GitHub上开源的代码。

本文针对的是论文中提及的在LIO部分的贡献点（其他的贡献点本文不做讨论，感兴趣的朋友可以通过下面的论文链接研读讨论）：

在前端，Zhong Wang团队提出了一个紧密耦合的直接激光雷达-惯性里程计，它以直接的方式将扫描记录到概率子图中，而不是使用特征提取和匹配，结合了IMU预积分，激光雷达里程计，并将估计的重力先验化为局部因子图，实时联合估计低漂移的相关态；
D-LIOM支持与6轴IMU配合的传感器配置初始化，不论机器人载体是静态或运动状态，都可以完成imu的初始化功能并使得估计状态与重力对齐。D-LIOM前端还可以利用imu预积分的功能完成多激光雷达输入和点云去畸变。（附上相关链接：[论文地址](https://link.zhihu.com/?target=https%3A//ieeexplore.ieee.org/document/9760190) & [代码地址](https://link.zhihu.com/?target=https%3A//github.com/peterWon/dlio)）
根据作者发布在知乎上的文章：[MCGA：Make Cartographer 3D Great Again - 欧西特的文章 - 知乎](https://zhuanlan.zhihu.com/MCGA%EF%BC%9AMake%20Cartographer%203D%20Great%20Again%20-%20%E6%AC%A7%E8%A5%BF%E7%89%B9%E7%9A%84%E6%96%87%E7%AB%A0%20-%20%E7%9F%A5%E4%B9%8E)，可以了解到其工作是在google开源的cartographer上进行的“深入”的优化，个人认为该文章和工作很有参考意义，而且其开源的论文和代码我相信也确实能表达出作者希望“Make Cartographer 3D Great Again”的思想。

回到google cartographer本身，原生cartographer对于重力向量的估算和对bias处理方式较为简单直接，依靠的是ImuTracker这个类，而其设计的出发点个人理解是想用“指数滑动平均”公式来估计slow motion情景下的重力向量，保证orientation在重力方向的低漂移。具体的来说就是原生的ImuTracker适应简单的室内场景中慢速的建图定位场景，而在室外的3D场景、低速的SLAM和定位，更甚者在无人驾驶中使用相同的PoseExtrapolator类处理思路的话就不会再适用了。如此一来，顺着上述的思路安排优化的方向，应该是需要添加实时估计bias和预积分的功能来处理相对更复杂的情景了。