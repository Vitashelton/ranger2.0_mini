# 13. ranger_nav 统一启动教程

## 13.0 前置准备（一次性）

### 13.0.1 创建 ranger_nav_ws 并编译

```bash
# 在 Jetson 上
mkdir -p /home/robot/ranger_nav_ws/src
mv /home/robot/agilex_ws/src/ranger_nav /home/robot/ranger_nav_ws/src/

source /opt/ros/humble/setup.bash
source /home/robot/livox_ws/install/setup.bash
source /home/robot/agilex_ws/install/setup.bash

cd /home/robot/ranger_nav_ws
colcon build --symlink-install
```

### 13.0.2 配置环境变量（可选，写入 ~/.bashrc）

```bash
echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc
echo 'source /home/robot/livox_ws/install/setup.bash' >> ~/.bashrc
echo 'source /home/robot/agilex_ws/install/setup.bash' >> ~/.bashrc
echo 'source /home/robot/ranger_nav_ws/install/setup.bash' >> ~/.bashrc
```

### 13.0.3 创建地图保存目录

```bash
mkdir -p /home/robot/maps
```

---

## 13.1 建图模式（SLAM Mapping）

### 终端 1：CAN + 底盘初始化

```bash
# 每次开机后执行一次
sudo modprobe gs_usb

sudo ip link set can1 down 2>/dev/null
sudo ip link set can1 type can bitrate 500000 restart-ms 100
sudo ip link set can1 up
```

### 终端 2：Livox 网络初始化

```bash
# 每次开机后执行一次
sudo nmcli dev set enP8p1s0 managed no
sudo ip addr flush dev enP8p1s0
sudo ip addr add 192.168.1.5/24 dev enP8p1s0
sudo ip link set enP8p1s0 up
ip -4 addr show enP8p1s0
```

### 终端 3：一键 SLAM

```bash
# 如果在 ~/.bashrc 里配了 source，以后只需要 source ranger_nav_ws
source /opt/ros/humble/setup.bash
source /home/robot/livox_ws/install/setup.bash
source /home/robot/agilex_ws/install/setup.bash
source /home/robot/ranger_nav_ws/install/setup.bash

# 一键启动底盘 + Livox + 静态TF + 点云转 /scan + slam_toolbox + RViz
ros2 launch ranger_nav ranger_full.launch.py mode:=mapping
```

**等效于原来 5 个终端的工作。**

### 终端 4：键盘遥控（可选）

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

### 保存地图

```bash
# 开一个新终端
ros2 run nav2_map_server map_saver_cli -f /home/robot/maps/ranger_map
```

---

## 13.2 导航模式（Nav2 Navigation）

需要先用 13.1 建好并保存地图。

```bash
source /opt/ros/humble/setup.bash
source /home/robot/livox_ws/install/setup.bash
source /home/robot/agilex_ws/install/setup.bash
source /home/robot/ranger_nav_ws/install/setup.bash

# 一键导航：定位 + map_server + planner + controller + behavior + lifecycle
ros2 launch ranger_nav ranger_full.launch.py mode:=nav
```

在 RViz2 中用 **2D Pose Estimate** 设初始位姿，用 **Nav2 Goal** 设目标点。

---

## 13.3 分步启动（调试用）

如果不想一键启动，可以分步排查：

```bash
# 底盘单独启动
ros2 launch ranger_nav ranger_base.launch.py

# 传感器单独启动（Livox + 点云转换 + 静态TF）
ros2 launch ranger_nav ranger_sensors.launch.py

# SLAM 单独启动（依赖底盘 + 传感器已在运行）
ros2 launch ranger_nav ranger_slam.launch.py

# Nav2 单独启动（依赖底盘 + 传感器 + 定位已在运行）
ros2 launch ranger_nav ranger_nav.launch.py map:=/home/robot/maps/ranger_map.yaml
```

---

## 13.4 调试检查

```bash
# 确认 TF 树完整（预期: map -> odom -> base_link -> livox_frame）
ros2 run tf2_tools view_frames

# 确认 topic
ros2 topic list | grep -E "scan|odom|map|plan|costmap|cmd_vel"

# 确认 /scan 频率
ros2 topic hz /scan

# 确认底盘连接
ros2 topic echo /system_state --once
```

---

## 13.5 参数调优

下列参数可能需要根据实际环境微调：

| 文件 | 参数 | 默认值 | 说明 |
|------|------|--------|------|
| `config/slam_toolbox_mapping.yaml` | `minimum_travel_distance` | 0.2 | 建图时最小位移（设小=更密） |
| `config/slam_toolbox_mapping.yaml` | `resolution` | 0.05 | 地图分辨率 |
| `config/nav2_params.yaml` | `inflation_radius` | 0.55 | 膨胀半径（过大会堵路） |
| `config/nav2_params.yaml` | `max_vel_x` | 1.0 | 最大线速度（安全起见偏保守） |
| `config/nav2_params.yaml` | `max_vel_theta` | 1.5 | 最大角速度 |
| `config/nav2_params.yaml` | `FollowPath.sim_time` | 2.5 | DWB 前向仿真时间 |
| `config/nav2_params.yaml` | `xy_goal_tolerance` | 0.15 | 目标位置容忍度 |

需要调参时直接改 `config/*.yaml`，然后 `colcon build` 或直接重启 launch。

---

## 13.6 对比：优化前 vs 优化后

| | 优化前 | 优化后 |
|------|--------|--------|
| 终端数 | 5 个 | 1 个（+ 可选的键盘遥控） |
| `publish_odom_tf` | 原来忘开（false） | 默认 true |
| 静态 TF | 需要手动敲命令 | 自动发布 |
| slam_toolbox 报错 | Failed to compute odom pose | 修复 |
| 配置管理 | 散落在命令行参数里 | 集中在 YAML 文件 |
| 模式切换 | 手动杀进程重启 | `mode:=mapping / nav` 一键切换 |
