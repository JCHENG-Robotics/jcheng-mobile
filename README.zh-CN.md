# jcheng-mobile

**简体中文** | [English](README.md)

> **状态：实验性 / 静态接入部分验证（2026-11-25 Pi 5 Humble；2026-12-03 Orin
> Jazzy）；运动未验证。v0.2.0 将契约 pin 迁移到 `jcheng-interfaces` v0.8.0 并声明
> `intent_source`；生态基线自 2026-12-02 起为 Jazzy。Jazzy Nav2 迁移与实测
> M10/底盘轮廓已应用，但导航尚未在运动下运行。** 本仓库是 JCHENG 生态的 L3 移动底盘能力。
> 它消费 2D 激光扫描，估计真实激光里程计、建图并发布底盘意图。它**不**打开设备、
> 不驱动电机、不伪造里程计。
> 本文为英文主文档的中文对照；如有歧义，以英文版为准。

## 契约状态（2026-12-07）

主线的 [capability.yaml](capability.yaml) 仍固定为 `jcheng-interfaces` v0.8.0，能力类别仍为 `intent_source`。合并的 v0.9.0 变更日志条目没有改动清单或契约哈希。

## 进展（截至 2026-12-10）

2026-12-09 合并 2026-12-07 文档同步（`589527b`）之后没有代码变更。#13 的标题是迁移到 v0.9.0，但只修改了 `CHANGELOG.md`；`capability.yaml` 仍声明 `interfaces: ">=0.8,<0.9"` 与契约哈希 `sha256:bbaf1edc…`，因此清单迁移仍**未完成**，不沿用任何 0.9.0 结论。离线测试为 51 passed（2026-12-10 本地运行，无变化）。运动、导航、里程计精度与漂移仍为**未验证**：仅有的硬件证据是 2026-11-25 Pi 5 与 2026-12-03 Orin 的静态接入，且 `collision_monitor` 因 M10 安装自遮挡仍不可用。

## 范围与边界

| 项 | 本仓库 |
|---|---|
| 层 | L3 能力（`capability.yaml`：`hardware_access: none`） |
| 输入 | `/scan`（LSLIDAR M10，10 Hz，frame `laser_link`），来自系统/硬件层 |
| 输出 | `/jcheng/intent/base`（带租约的底盘意图，JSON 信封）、`/odom`（RTAB-Map ICP 激光里程计）、`/map`（slam_toolbox）、`/tf` |
| 运动授权 | 意图源（interfaces v0.8.0 起声明为 `intent_source`；仅意图，不授予运动权威），scope `base`，需要租约；系统侧新鲜度 200 ms / deadman 300 ms（暂定），liveness 仅限同主机 |
| 不在范围 | M10 串口/设备驱动、电机桥、急停、轮式里程计（底盘没有编码器） |
| 禁止 | `/cmd_vel`、电机驱动话题、伪造里程计、`/dev/*`、串口/CAN/GPIO 访问 |

系统/硬件层拥有 M10 驱动与电机桥。本仓库消费 `/scan` 并产生意图；它绝不发布
`/ros_robot_controller/*`，也不打开串口。Nav2 速度被重映射到内部的
`/jcheng/nav2/cmd_vel`，经 intent 节点校验后再发布到 `/jcheng/intent/base`；
本仓库绝不发布 `/cmd_vel`。`tests/test_no_hardware.py` 的静态扫描强制执行设备边界。

`/jcheng/intent/base` 是临时、**test-only** 信封，不是 `jcheng-interfaces`
契约；在 `base-intent-and-lease-holder` 提案被接受并打 tag 之前，它一直只是临时格式。
带租约的 intent 通道已于 2026-11-27 移植到 `main`；能力 pin 于 2026-12-02 迁移到
interfaces v0.8.0，manifest 因此可声明 `intent_source`。两者都不改变该信封的状态。其 `stamp_ns` 是移动端主机在接收时的 `time.monotonic_ns()`：系统侧只有与移动端
**运行在同一主机**时，才能用它自己的单调时钟与之比较。系统侧已实现的值为
200 ms 新鲜度与 300 ms deadman，均为暂定值；域 42 守卫与 Nav2 重映射仍属静态
事实、未在硬件上验证。

## 目录

```text
jcheng-mobile/
├── capability.yaml                 # 准入清单
├── docs/INTEGRATION.md             # 发现、租约、话题、失败语义
├── tests/test_contract.py          # 清单契约检查
├── tests/test_no_hardware.py       # 静态无硬件扫描
├── tests/test_launch.py            # 固定域与 Nav2 重映射检查
├── tests/test_intent.py            # ROS-free 意图映射/校验
├── tests/test_intent_node.py       # 节点租约/域/QoS 静态检查
├── VERSION
├── CHANGELOG.md
├── LICENSE
└── ros2_ws/src/jcheng_mobile_bringup/
    ├── launch/mobile_nav.launch.py # ICP odom + SLAM + Nav2；无硬件驱动
    ├── config/nav2_params.yaml     # MPPI Omni、代价地图、速度平滑
    ├── config/slam_toolbox.yaml    # online-async 建图
    ├── config/icp_odometry.yaml    # 真实激光里程计，/scan -> /odom
    └── urdf/jcheng_mobile.urdf.xacro
```

## 依赖

- 运行目标：Ubuntu 24.04 上的 ROS 2 Jazzy（2026-12-02 起的生态基线）。契约测试在
  Python 3.12 上运行；旧 ArmPi Ultra Pi 5 的 Humble 容器已冻结，不再是支持目标。
- 目标环境安装 `ros-jazzy-nav2-bringup`、`ros-jazzy-nav2-mppi-controller`、
  `ros-jazzy-slam-toolbox`、`ros-jazzy-rtabmap-odom`。
- 由系统/硬件层拥有的 `/scan` 发布者。M10 驱动不属于本仓库。
- LiDAR 安装位姿与底盘轮廓已于 2026-12-03 **实测**（base_link 基准 = 机械臂
  安装中心，离地 1.35 m）：M10 位于 (-0.225, +0.200, -0.980) m，yaw 0；
  底盘 0.66 x 0.60 m，x 范围 [-0.66, 0.00]。底盘高度与轮系几何仍为暂定值。

## 构建与运行

```bash
colcon build --base-paths ros2_ws/src --packages-select jcheng_mobile_bringup
source install/setup.bash

ros2 launch jcheng_mobile_bringup mobile_nav.launch.py \
  lease_id:=<系统授予的租约> holder:=jcheng-mobile
```

如果系统层已经发布 `base_link -> laser_link`，传入 `publish_laser_tf:=false`
以避免重复 TF。launch 默认值现使用 2026-12-03 实测位姿（`laser_x=-0.225`、
`laser_y=0.200`、`laser_z=-0.980`、`laser_yaw=0`）。分阶段检查可用
`start_slam:=false` 或 `start_nav2:=false`。`domain` 固定为 42：launch 会设置
`ROS_DOMAIN_ID=42`，其他取值直接中止。

Jazzy 迁移使用 `nav2_navfn_planner::NavfnPlanner` 与 `nav2_behaviors::*`
类名，BT 插件列表留空以启用 Jazzy 自动发现，并将 `collision_monitor` 保留在
速度链中（`cmd_vel_smoothed` -> monitor -> `/jcheng/nav2/cmd_vel`）；同时运行
裁剪后的 `navigation_launch_mobile.launch.py`，不启动 `route_server` 与
`docking_server`。collision_monitor 的高度带仅为文档说明（Jazzy 的 Scan 源丢弃
z），且当前 M10 安装自遮挡：无障碍时也会报 `STOP (footprint)`，因此在移动
传感器或屏蔽自身扇区前不可用。

launch 不启动电机桥，也不发布 `/cmd_vel`。只有在提供租约且 Nav2 输入新鲜时，
才会发布 `/jcheng/intent/base`；系统层必须先应用自己的租约、deadman、急停与
底盘限幅，电机才会动作。域 42 是必要条件，不是安全证明；重映射拓扑仍是静态
事实，未在硬件上验证。

## 测试

```bash
python3 -m pytest -q tests
```

- `test_contract.py` 校验能力清单字段、契约哈希形状、scope/lease/deadman、
  域 42 与话题表面（不含 `/cmd_vel`）。
- `test_no_hardware.py` 拒绝设备路径、串口/CAN/GPIO 访问、电机驱动话题、
  厂商麦克纳姆节点与台架开环里程计。
- `test_launch.py` 固定域守卫与 Nav2 重映射范围。
- `test_intent.py` 覆盖映射、限速、时间戳新鲜度、序号与租约拒绝（无 ROS）。
- `test_intent_node.py` 静态检查节点的租约/域/QoS 接线。

## 验证状态

- 契约 pin：`jcheng-interfaces` `>=0.8,<0.9`（哈希 `bbaf1edc…`）于 2026-12-02 采纳，
  `safety.class` 改为 `intent_source`。这是准入层变化：无运行时行为变化，也不授予
  运动权威。
- 离线：YAML 解析、`py_compile`、`colcon build`、`xacro` 展开、launch 描述生成，
  以及 M10 驱动参数交叉检查（在前身台架包中），于 2026-11-24 通过。
- **静态接入部分验证（2026-11-25，Pi 5 Humble，无运动）：** M10 `/scan` 10 Hz、
  RTAB-Map ICP `/odom` 10 Hz、slam_toolbox `/map` 1 Hz、`map -> odom`，Nav2
  `controller_server` / `planner_server` / `bt_navigator` 均为 active；
  当时 `/cmd_vel` 有发布者但没有底盘订阅者。2026-11-27 的 intent 改造移除了
  该表面，但尚未在机器上重新验证。
- **Orin/Jazzy 静态接入（2026-12-03，无运动）：** LSLIDAR M10（`/dev/lslidar_m10`）
  9.99 Hz / 1000 点 / 0.36°，RTAB-Map ICP `/odom` 9.99 Hz、静态噪声亚毫米，
  slam_toolbox `/map`，lifecycle_manager `Managed nodes are active`。VMR 底盘
  遥测以 20 Hz 发布 odom/pose，无 active 异常。仅规划器 `ComputePathToPose`
  成功（1.01 ms，未执行路径）。2026-12-03 实测安装位/轮廓已应用，TF 检查结果为
  精确的 (-0.225, 0.200, -0.980)；没有运动。
  证据：[evidence/20261203_orin_static/README.md](evidence/20261203_orin_static/README.md)。
- **collision_monitor 暂不可用（2026-12-03）：** 按实测安装位，M10 自遮挡，
  无障碍时 `collision_monitor` 仍报 `STOP (footprint)`（194/827 点位于自身扇区）。
  必须先移动传感器或屏蔽自身扇区。
- **运动未验证。** 没有底盘/机械臂运动，也没有精度结论；底盘高度、轴距/轮距/
  轮径与机械臂外伸仍未测量，驱动/Nav2 包只存在于目标 Orin 上。
- 证据：[evidence/20261125_static_bringup/README.md](evidence/20261125_static_bringup/README.md)、
  [evidence/20261203_orin_static/README.md](evidence/20261203_orin_static/README.md)。

完整报告：[ACCEPTANCE.md](ACCEPTANCE.md)。

## 相关

- `JCHENG-Robotics/jcheng-interfaces` — 契约 Schema 与哈希。
- `JCHENG-Robotics/jcheng-system` — 安全、控制权、运动、硬件桥。
- `JCHENG-Robotics/jcheng-ops` — 运维与看门狗。
- `docs/INTEGRATION.md` — 发现、租约与失败语义。

## 许可

本仓库在初始化时已包含一份 MIT `LICENSE`。这早于组织的许可证审查策略：其余新仓库
（`jcheng-interfaces`、`jcheng-system`、`jcheng-perception`、`jcheng-ops`、
`.github`）都没有 `LICENSE`，审查仍在进行。该文件**保留待审查**；见
[LICENSE-REVIEW.md](LICENSE-REVIEW.md)。该差异记录在
[`JCHENG-Robotics/.github/ACCEPTANCE.md`](https://github.com/JCHENG-Robotics/.github/blob/main/ACCEPTANCE.md)。
不要把这份文件当作组织级许可决定。
