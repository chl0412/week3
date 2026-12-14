# Week 3 · ROS 服务、坐标变换与四轮车仿真

陈颢朗 · 组 2 · 2025020096

[实验报告终稿](Week3/陈颢朗-组2-2025020096-第3周/doc/team_陈颢朗_week3_final.md) · [个人作业目录](Week3/陈颢朗-组2-2025020096-第3周/) · [TF 树](Week3/陈颢朗-组2-2025020096-第3周/frames.pdf) · [运动录包](Week3/陈颢朗-组2-2025020096-第3周/bags/week3.bag)

在 Ubuntu 20.04 和 ROS Noetic 中完成求和服务、Turtlesim 坐标变换和 Gazebo 四轮车实验。录包包含 19.04 秒的直行、转向、倒车和停车数据，共 2,100 条消息。

| 实验 | 主要文件 |
| --- | --- |
| 两整数求和 | [服务接口](Week3/陈颢朗-组2-2025020096-第3周/srv/AddTwoInts.srv) · [服务端](Week3/陈颢朗-组2-2025020096-第3周/scripts/add_two_ints_server.py) · [客户端](Week3/陈颢朗-组2-2025020096-第3周/scripts/add_two_ints_client.py) |
| 车体与相机 | [动态 TF](Week3/陈颢朗-组2-2025020096-第3周/scripts/pose_to_tf.py) · [静态 TF](Week3/陈颢朗-组2-2025020096-第3周/launch/sensors.launch) · [RViz 配置](Week3/陈颢朗-组2-2025020096-第3周/rviz/) |
| 四轮车 | [车模](Week3/陈颢朗-组2-2025020096-第3周/urdf/week3.urdf.xacro) · [场景](Week3/陈颢朗-组2-2025020096-第3周/worlds/week3.world) · [启动文件](Week3/陈颢朗-组2-2025020096-第3周/launch/car.launch) |
| 轨迹回放 | [录包统计](Week3/陈颢朗-组2-2025020096-第3周/logs/bag_info.txt) · [回放配置](Week3/陈颢朗-组2-2025020096-第3周/rviz/replay.rviz) |

## 关闭 Gazebo 后的 RViz 回放

![以 odom 为固定系，橙色箭头表示四轮车的历史位姿](Week3/陈颢朗-组2-2025020096-第3周/images/05_replay.png)
