# Orin static bring-up — M10 + ICP + SLAM + Nav2 (2026-12-03)

First run of the mobile stack on the reflashed Orin (Ubuntu 24.04.5,
JetPack 7 RT 6.8.12, ROS 2 Jazzy). **No motion**: the VMR executor was not
started and the intent node had no lease.

## Setup

- LSLIDAR M10 on `/dev/lslidar_m10` (udev symlink from `1a86:55d4`, serial
  `58EB004720`), driver `Lslidar_ROS2_driver` `LS-S1_V1.0` / `e231396…`.
- `jcheng_mobile_bringup` 0.2.0 + Jazzy fixes (plugin class names,
  collision_monitor in the chain, trimmed navigation launch).
- VMR telemetry ran with `publish_tf:=false` so the ICP odometry owned
  `odom -> base_link`.

```bash
source /opt/ros/jazzy/setup.bash
source ~/ckw/ws/install/setup.bash
export ROS_DOMAIN_ID=42

ros2 run lslidar_driver lslidar_driver_node \
  --ros-args --params-file ~/ckw/src/lslidar_m10.yaml &
ros2 launch jcheng_mobile_bringup mobile_nav.launch.py      # Nav2 active
python3 ~/ckw/src/mobile-baseline/baseline_probe.py --duration 30
```

## Results (30 s, stationary)

| Signal | Result |
|---|---|
| `/scan` | 9.99 Hz, frame `laser_link`, 1000 points/frame, 0.36°, range 12 m |
| ICP `/odom` | 9.99 Hz; static std x 0.46 mm, y 0.58 mm, yaw 5.6e-5 rad |
| `/map` | published, frame `map` |
| Nav2 | lifecycle_manager: `Managed nodes are active` |
| VMR odom / pose | 19.98 Hz each |
| VMR diagnostics | `active=0 total=26` (the two persistent faults are gone) |
| VMR localization | `status=0`, `confidence=0.00`, map pose 28.7198/−0.0343/0.0390 |
| VMR clock offset | odom 38.97 s, loc 38.98 s, scan 39.18 s behind host |
| TF `base_link -> laser_link` | placeholder 0.12 / 0.00 / 0.03, yaw 0 |

Raw summary: [baseline.json](baseline.json).

## Navigation authority decision (2026-12-04)

The owner chose **mobile-owned navigation** on the Ti5/VMR: M10 + ICP +
slam_toolbox + Nav2 on the Orin own `map -> odom -> base_link`; the VMR
chassis is the executor and its own map navigation is not used for autonomous
goals. VMR telemetry runs read-only with `publish_tf:=false` and
`publish_map_odom:=false`; its localization is a cross-check topic. SG1-SG4
chassis safety scanners remain the low-level safety layer.

## Measured geometry (2026-12-03)

Datum `base_link` = arm-mount centre, 1.35 m above the floor.

| Item | Value |
|---|---|
| M10 scan centre | (-0.225, +0.200, -0.980) m rel. base_link; 0.370 m above floor; yaw 0 |
| Chassis outline | x in [-0.66, 0.00] m; y in [-0.30, +0.30] m |
| base_link height | 1.35 m above floor |

Applied to the launch laser arguments, the URDF and the Nav2/collision-monitor
footprint; the inflation radius was raised to 0.75 m (>= the 0.738 m
circumscribed radius). Re-ran the static stack: `tf2_echo base_link
laser_link` reports exactly (-0.225, 0.200, -0.980), Nav2 reaches
`Managed nodes are active`, and the non-circular collision-check warning is
gone. Chassis height, wheelbase/track/wheel diameter and the arm overhang are
still unmeasured.

## Planner-only and collision monitor (2026-12-03)

- `ComputePathToPose` (planner-only, no controller) on the live SLAM map:
  **SUCCEEDED**, `error_code=0`, planning time 1.01 ms, goal `(0.5, 0)` in
  `map`. The path was not executed.
- `collision_monitor` configures/activates, but the current M10 mount is
  **self-occluded**: with no obstacle it still reports `STOP (footprint)`.
  A single frame has 194/827 points below 0.35 m in persistent sectors
  `-79..-33 deg` and `+122..+169 deg` (robot body/arms). A board at 0 deg did
  not change the outcome, so the earlier "board produced STOP" reading was
  self-occlusion. Jazzy's Scan source transforms points to base_link and
  discards z, so `min/max_height` are inert for `LaserScan`.
- Consequence: the M10 must be relocated to a clear mount (or the self sectors
  masked with `angle_disable_min/max`) before collision_monitor can be used.
  A synthetic `/scan` publisher also failed to advance the monitor's source
  stamp; the zero-velocity input had to come from a Python node.

## Not verified

- Chassis height and wheel geometry are still placeholders; the 2D footprint
  does not include any arm overhang.
- No motion, no odometry drift comparison, no Nav2 behaviour in motion.
- The chassis localization confidence is 0.00 even with `status=0`; do not
  treat it as a safety measurement.
