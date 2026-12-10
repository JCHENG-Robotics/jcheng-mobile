# jcheng-mobile

**English** | [简体中文](README.zh-CN.md)

> **STATUS: EXPERIMENTAL / STATIC BRING-UP PARTIALLY VERIFIED (2026-11-25 Pi 5
> Humble; 2026-12-03 Orin Jazzy); motion unverified. v0.2.0 moves the contract
> pin to `jcheng-interfaces` v0.8.0 and declares `intent_source`; the ecosystem
> baseline is Jazzy as of 2026-12-02. The Jazzy Nav2 migration and the measured
> M10/footprint geometry are applied, but navigation has not run in motion.**
> This is the L3 mobile-base capability for the JCHENG ecosystem. It consumes a
> 2D LiDAR scan, estimates real laser odometry, maps, and publishes chassis
> intent. It does **not** open devices, drive motors, or fabricate odometry.
> English canonical; the Chinese README is a translation.

## Contract status (2026-12-07)

Main still pins `jcheng-interfaces` v0.8.0 in [capability.yaml](capability.yaml) and declares `intent_source`. The v0.9.0 changelog note from [#13](https://github.com/JCHENG-Robotics/jcheng-mobile/pull/13) did not change the manifest or its contract hash.

## Progress through 2026-12-10

No code changed after the 2026-12-09 merge of the 2026-12-07 docs sync
(`589527b`). #13 is titled as a v0.9.0 migration but only edited `CHANGELOG.md`;
`capability.yaml` still declares `interfaces: ">=0.8,<0.9"` with contract hash
`sha256:bbaf1edc…`, so the manifest migration remains **open** and no 0.9.0
claim is carried forward. The offline suite is 51 passed (local run 2026-12-10,
unchanged). Motion, navigation, odometry accuracy and drift remain
**unverified**: the only hardware evidence is the static Pi 5 (2026-11-25) and
Orin (2026-12-03) bring-up, and `collision_monitor` is still unusable because
the M10 mount is self-occluded.

## Scope and boundary

| Item | This repository |
|---|---|
| Layer | L3 capability (`capability.yaml`: `hardware_access: none`) |
| Inputs | `/scan` (LSLIDAR M10, 10 Hz, frame `laser_link`) from the system/hardware layer |
| Outputs | `/jcheng/intent/base` (lease-gated base intent, JSON envelope), `/odom` (RTAB-Map ICP laser odometry), `/map` (slam_toolbox), `/tf` |
| Motion authority | intent source (declared `intent_source` since interfaces v0.8.0; intent only, no motion authority), scope `base`, lease required; system-side freshness 200 ms / deadman 300 ms (provisional), liveness same-host only |
| Not in scope | M10 serial/device driver, motor bridge, e-stop, wheel odometry (the base has no encoders) |
| Forbidden | `/cmd_vel`, motor-driver topics, fake odometry, `/dev/*`, serial/CAN/GPIO access |

The system/hardware layer owns the M10 driver and the motor bridge. This
repository consumes `/scan` and produces intent; it never publishes
`/ros_robot_controller/*` or opens a serial port. Nav2 velocity is remapped to
the internal `/jcheng/nav2/cmd_vel`, validated by the intent node and
republished on `/jcheng/intent/base`; `/cmd_vel` is never published. The static
scan in `tests/test_no_hardware.py` enforces the device boundary.

`/jcheng/intent/base` is a provisional, **test-only** envelope, not a
`jcheng-interfaces` contract; it stays provisional until the
`base-intent-and-lease-holder` proposal is accepted and tagged. The
lease-gated intent channel was ported onto `main` on 2026-11-27; the
capability pin moved to interfaces v0.8.0 on 2026-12-02, which also lets the
manifest declare `intent_source`. Neither changes the envelope status. Its `stamp_ns`
is the mobile host's `time.monotonic_ns()` at receipt: the system intake may
compare it with its own monotonic clock **only when both run on the same
host**. The implemented system values are 200 ms freshness and a 300 ms
deadman, both provisional and system-side; the domain-42 guard and Nav2 remaps
remain static/unverified on hardware.

## Layout

```text
jcheng-mobile/
├── capability.yaml                 # admission manifest
├── docs/INTEGRATION.md             # discovery, lease, topics, failure semantics
├── tests/test_contract.py          # manifest contract checks
├── tests/test_no_hardware.py       # static no-hardware scan
├── tests/test_launch.py            # domain guard and Nav2 remap checks
├── tests/test_intent.py            # ROS-free intent mapping/guard
├── tests/test_intent_node.py       # node lease/domain/QoS wiring
├── VERSION
├── CHANGELOG.md
├── LICENSE
└── ros2_ws/src/jcheng_mobile_bringup/
    ├── launch/mobile_nav.launch.py # ICP odom + SLAM + Nav2; no hardware drivers
    ├── launch/navigation_launch_mobile.launch.py # trimmed Jazzy Nav2 chain (no route/docking)
    ├── config/nav2_params.yaml     # MPPI Omni, costmaps, collision_monitor
    ├── config/slam_toolbox.yaml    # online-async mapping
    ├── config/icp_odometry.yaml    # real laser odometry, /scan -> /odom
    └── urdf/jcheng_mobile.urdf.xacro
```

## Requirements

- Runtime target: ROS 2 Jazzy on Ubuntu 24.04 (ecosystem baseline as of
  2026-12-02). The contract tests run on Python 3.12; the legacy ArmPi Ultra
  Pi 5 Humble container is frozen and is not a supported target.
- `ros-jazzy-nav2-bringup`, `ros-jazzy-nav2-mppi-controller`,
  `ros-jazzy-slam-toolbox`, `ros-jazzy-rtabmap-odom` installed in the target
  environment.
- A `/scan` publisher owned by the system/hardware layer. The M10 driver is
  not part of this repository.
- LiDAR mount pose and chassis footprint are **measured** as of 2026-12-03
  (base_link datum = arm-mount centre, 1.35 m above the floor): M10 at
  (-0.225, +0.200, -0.980) m with yaw 0; chassis 0.66 x 0.60 m with x in
  [-0.66, 0.00]. Chassis height and wheel geometry remain provisional.

## Build and run

```bash
colcon build --base-paths ros2_ws/src --packages-select jcheng_mobile_bringup
source install/setup.bash

ros2 launch jcheng_mobile_bringup mobile_nav.launch.py \
  lease_id:=<granted-lease> holder:=jcheng-mobile
```

If the system layer already publishes `base_link -> laser_link`, pass
`publish_laser_tf:=false` to avoid duplicate TF. The launch defaults now use the
measured 2026-12-03 pose (`laser_x=-0.225`, `laser_y=0.200`, `laser_z=-0.980`,
`laser_yaw=0`). Use `start_slam:=false` or `start_nav2:=false` for staged
checks. `domain` is fixed to 42: the launch sets `ROS_DOMAIN_ID=42` and aborts on
any other value.

The Jazzy migration uses `nav2_navfn_planner::NavfnPlanner` and
`nav2_behaviors::*` class names, leaves the BT plugin list empty for Jazzy
auto-discovery, keeps `collision_monitor` in the velocity chain
(`cmd_vel_smoothed` -> monitor -> `/jcheng/nav2/cmd_vel`), and runs the trimmed
`navigation_launch_mobile.launch.py` without `route_server` or `docking_server`.
The collision-monitor height band is documentation only (Jazzy's Scan source
discards z), and the current M10 mount is self-occluded: the monitor reports
`STOP (footprint)` with no obstacle, so it is not usable until the sensor is
relocated or the self sectors are masked.

The launch starts no motor bridge and publishes no `/cmd_vel`. It publishes
`/jcheng/intent/base` only while a lease is supplied and Nav2 input is fresh;
the system layer must apply its own lease, deadman, e-stop and base limits
before any motor moves. Domain 42 is necessary but is not a safety proof, and
the remap topology is static/unverified on hardware.

## Tests

```bash
python3 -m pytest -q tests
```

- `test_contract.py` validates the capability manifest fields, the contract
  hash shape, scope/lease/deadman, domain 42 and the topic surface (no
  `/cmd_vel`).
- `test_no_hardware.py` rejects device paths, serial/CAN/GPIO access, motor
  driver topics, the vendor mecanum node and the bench open-loop odometry.
- `test_launch.py` pins the domain guard and the scoped Nav2 remaps.
- `test_intent.py` covers mapping, limits, freshness, sequence and lease
  rejection without ROS.
- `test_intent_node.py` pins the node's lease/domain/QoS wiring statically.

## Validation status

- Contract pin: `jcheng-interfaces` `>=0.8,<0.9` (hash `bbaf1edc…`) adopted
  2026-12-02, with `safety.class: intent_source`. This is an admission-level
  change only: no runtime behaviour changed and no motion authority is granted.
- Offline: YAML parse, `py_compile`, `colcon build`, `xacro` expansion, launch
  description generation, and M10 driver parameter cross-check (in the
  predecessor bench package) passed on 2026-11-24.
- **Static bring-up partially verified (2026-11-25, Pi 5 Humble, no motion):**
  M10 `/scan` 10 Hz, RTAB-Map ICP `/odom` 10 Hz, slam_toolbox `/map` 1 Hz,
  `map -> odom`, and Nav2 `controller_server` / `planner_server` /
  `bt_navigator` active. At that time `/cmd_vel` had publishers but no base
  subscriber; the 2026-11-27 intent change removes that surface, but it has not
  been re-run on the robot.
- **Orin/Jazzy static bring-up (2026-12-03, no motion):** LSLIDAR M10 on
  `/dev/lslidar_m10` at 9.99 Hz / 1000 points / 0.36°, RTAB-Map ICP `/odom` at
  9.99 Hz with sub-millimetre static noise, slam_toolbox `/map`, and
  lifecycle_manager `Managed nodes are active`. The VMR chassis telemetry
  published odom/pose at 20 Hz with no active exceptions. Planner-only
  `ComputePathToPose` succeeded (1.01 ms, goal not executed). The measured
  2026-12-03 mount/footprint is applied and the TF check reports exactly
  (-0.225, 0.200, -0.980); nothing moved.
  Evidence: [evidence/20261203_orin_static/README.md](evidence/20261203_orin_static/README.md).
- **Collision monitor is not usable yet (2026-12-03):** with the measured mount
  the M10 is self-occluded, so `collision_monitor` reports `STOP (footprint)`
  with no obstacle (194/827 points in the body sectors). Relocate the sensor or
  mask the self sectors first.
- **Motion unverified.** No base or arm motion; no accuracy claim. Chassis
  height, wheelbase/track/wheel diameter and the arm overhang remain
  unmeasured, and the driver/Nav2 packages live on the target Orin.
- Evidence:
  [evidence/20261125_static_bringup/README.md](evidence/20261125_static_bringup/README.md),
  [evidence/20261203_orin_static/README.md](evidence/20261203_orin_static/README.md).

Full report: [ACCEPTANCE.md](ACCEPTANCE.md).

## Related

- `JCHENG-Robotics/jcheng-interfaces` — contract schema and hash.
- `JCHENG-Robotics/jcheng-system` — safety, authority, motion, hardware bridge.
- `JCHENG-Robotics/jcheng-ops` — operations and watchdogs.
- `docs/INTEGRATION.md` — discovery, lease and failure semantics.

## License

This repository contains an MIT `LICENSE` added at initialization. That
predates the organization license-review policy: the other new repositories
(`jcheng-interfaces`, `jcheng-system`, `jcheng-perception`, `jcheng-ops`,
`.github`) have no `LICENSE`, and the review is pending. The file is **retained
pending review**; see [LICENSE-REVIEW.md](LICENSE-REVIEW.md). The inconsistency
is recorded in
[`JCHENG-Robotics/.github/ACCEPTANCE.md`](https://github.com/JCHENG-Robotics/.github/blob/main/ACCEPTANCE.md).
Do not treat this file as the organization-wide licensing decision.
