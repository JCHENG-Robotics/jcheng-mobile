# Acceptance report — jcheng-mobile

> Status: **partially verified (static)** as of 2026-12-06 for v0.2.0 with the
> `jcheng-interfaces` v0.8.0 pin, `safety.class: intent_source` and a Jazzy
> baseline. The last hardware run is 2026-12-03 on the Orin (M10 + ICP + SLAM +
> Nav2 static, no motion); motion, accuracy, lease and e-stop gates remain
> unverified.
> Operator: JerichoCheng. Reviewer: pending.
> Scope: the capability contract, the no-hardware boundary, the offline build,
> the launch/URDF configuration, and the 2026-11-25 (Pi 5) / 2026-12-03 (Orin)
> static hardware bring-ups (no motion).
> All offline gates pass; the static `/scan`, `/odom` and `/map` gates pass.
> The capability is **not accepted for deployment**: motion, accuracy, lease and
> e-stop gates are unverified. No motion command was sent.

## Contract status (2026-12-07)

Main still pins `jcheng-interfaces` v0.8.0 in [capability.yaml](capability.yaml) and declares `intent_source`. The v0.9.0 changelog note from [#13](https://github.com/JCHENG-Robotics/jcheng-mobile/pull/13) did not change the manifest or its contract hash. The static bring-up and unverified motion status are unchanged.

## Progress through 2026-12-10

No code, manifest or evidence change after the 2026-12-09 docs-sync merge. The
gates re-ran on 2026-12-10: contract/no-hardware/launch/intent tests are **51
passed**; no ROS build or hardware run was repeated. The manifest still pins
v0.8.0, so the v0.9.0 migration remains open. Motion, navigation, odometry
accuracy and drift stay **unverified**, and `collision_monitor` stays unusable
due to M10 self-occlusion. No claim is promoted to hardware.

## 1. Gates

| Gate | Command | Level | Result | Evidence |
|---|---|---|---|---|
| Contract tests | `python3 -m pytest -q tests` | L0 | pass (51 tests, 2026-12-03) | `tests/test_contract.py` |
| No-hardware scan | `python3 -m pytest -q tests/test_no_hardware.py` | L0 | pass | `tests/test_no_hardware.py` |
| ROS build (Jazzy) | `colcon build --packages-select jcheng_mobile_bringup` | L0 | local Jazzy build 2026-12-02; CI job is now Jazzy-only | `.github/workflows/ci.yml` |
| URDF expansion | `xacro .../jcheng_mobile.urdf.xacro` | L0 | pass | CI `mobile-ci` |
| Launch description | `ros2 launch ... --show-args` | L0 | pass | 2026-11-24 offline check |
| M10 driver parameter cross-check | bench package check | L0 | pass | `jcheng-mobile-bench` (predecessor bench) |
| Hardware `/scan` | 2026-11-25 static, Pi 5 | L5 | pass | `evidence/20261125_static_bringup/README.md` |
| Hardware `/odom` + `/map` | 2026-11-25 static, Pi 5 | L5 | pass (static; no accuracy/motion claim) | same evidence |
| Hardware `/scan` (Orin/Jazzy) | 2026-12-03 static, LSLIDAR M10 | L5 | pass: 9.99 Hz, 1000 points/frame, 0.36°, 12 m | `evidence/20261203_orin_static/README.md` |
| Hardware `/odom` + `/map` + Nav2 (Orin) | 2026-12-03 static | L5 | pass: ICP 10 Hz (sub-mm static noise), `/map`, `Managed nodes are active` | same evidence |
| VMR chassis telemetry cross-check | 2026-12-03 static | L5 | pass: odom/pose 20 Hz, active faults 0 (not a motion claim) | same evidence |
| Measured geometry applied (Jazzy) | 2026-12-03 static | L5 | pass: TF `base_link -> laser_link` = (-0.225, 0.200, -0.980); footprint 0.66 x 0.60 m; inflation 0.75 m; Nav2 lifecycle active | same evidence |
| Planner-only path (Jazzy) | 2026-12-03 static | L5 | pass: `ComputePathToPose` succeeded, `error_code=0`, 1.01 ms; path not executed | same evidence |
| Collision monitor (Jazzy) | 2026-12-03 static | L5 | stoppable but **unusable**: self-occluded M10 reports `STOP (footprint)` with no obstacle; board test inconclusive | same evidence |
| Motion / navigation | — | L5 | not run | — |

## 2. Verified claims

| Claim | Level | Evidence |
|---|---|---|
| The manifest declares layer L3, `hardware_access: none`, scope `base`, lease and a deadman bound; the implemented system-side freshness is 200 ms and the deadman 300 ms, both provisional, and the stamp comparison is same-host only | L0 | `capability.yaml`; `test_contract.py` |
| The contract hash matches interfaces v0.8.0 (`sha256:bbaf1edc…`) and the class is `intent_source` | L0 | `capability.yaml`; `test_contract.py` |
| Intent mapping, lease rejection, freshness and limits are covered without ROS (intent ported 2026-11-27) | L0 | `tests/test_intent.py`; `tests/test_intent_node.py` |
| No device path, serial/CAN/GPIO access, motor topic or fabricated odometry exists in the package | L0 | `test_no_hardware.py` |
| The package builds and the URDF expands | L0 | CI `mobile-ci` |
| The launch description starts no motor bridge | L0 | `mobile_nav.launch.py` review; no vendor publisher |
| Static `/scan` at 10 Hz, frame `laser_link`, 0.36° spacing | L5 | `evidence/20261125_static_bringup/README.md` |
| Static ICP `/odom` at 10 Hz and `map -> odom`; Nav2 lifecycle active | L5 | same evidence |
| Jazzy Nav2 accepts `::` pluginlib class names, auto-discovers BT plugins, and configures the trimmed launch without route/docking | L1 | `nav2_params.yaml`; `launch/`; `tests/test_launch.py` |
| CPU-only planner produces a valid path on the live SLAM map | L5 | `evidence/20261203_orin_static/README.md` |
| The measured M10 pose is reflected exactly in TF and the costmap footprint/inflation | L5 | same evidence |

## 3. Not verified

| Item | Reason | Risk |
|---|---|---|
| Mount pose and footprint | Measured 2026-12-03: M10 (-0.225, +0.200, -0.980) m, yaw 0; footprint x [-0.66, 0], y [-0.30, 0.30]. Chassis height, wheel geometry and arm overhang remain unmeasured | The 2D footprint may under-cover the arm overhang; URDF z layout is approximate |
| Motion, navigation and drift | Static only; no motion or accuracy run | `/jcheng/intent/base` intent and localization are unproven in motion |
| `/odom` accuracy and drift | Not measured | Navigation would trust unbounded drift |
| `/map` correctness | Not measured | An unknown or empty map must be treated as no-go |
| Lease, deadman and base limits at runtime | No system-layer integration run | `/jcheng/intent/base` is unproven as intent |
| Intent channel on the robot | 2026-11-25 static evidence predates the 2026-11-27 intent port; no re-run | The `/cmd_vel` removal and lease gate are static-only |
| Jazzy Nav2 parameter values | The plugin names/launch are migrated to Jazzy, but costmap/controller values are still the Humble 1.1.20 tuning and have not been validated in Jazzy motion | Jazzy Nav2 behaviour in motion is unknown |
| Collision monitor as a safety function | The monitor configures, but the current self-occluded mount reports `STOP (footprint)` with no obstacle; the height band does not filter a LaserScan, and a board test was inconclusive | It cannot be used as an obstacle stop until relocated or masked |
| Same-host liveness (200 ms freshness / 300 ms deadman) | System values are provisional; no integration run | A cross-host deployment would compare unrelated monotonic clocks |
| Physical e-stop and motor bridge | Outside this repository | No safety-rated stop |

## 4. Limitations

- The base has no wheel encoders or IMU; odometry is laser-based and fails
  without `/scan`.
- An empty or unknown map is no-go, not free space.
- No hardware e-stop, brake or bumper exists in this repository or the base
  platform.
- The mount and footprint were measured 2026-12-03; chassis height and wheel
  geometry remain provisional, and the 2D footprint does not include any arm
  overhang.
- The 2026-11-25 static run used the placeholder LiDAR pose; the 2026-12-03
  Orin run used the measured pose, but still validates the graph, not accuracy.
- The 2026-11-25 run predates the 2026-11-27 intent port, the 2026-12-02
  v0.8.0 contract re-pin and the Jazzy baseline; those changes are covered by
  offline tests only.
- `safety.class: intent_source` is an admission classification, not motion
  authority: the system lease, deadman, limits and stop latch still decide.
- The M10 driver, Nav2 1.3 (Jazzy) and `diagnostic_updater` are installed in
  the target environment; they are not part of this repository.
- The static run measured host load ~9 and 57 °C with the perception stack
  running; CPU headroom is not established for navigation.
- License status is inconsistent with the rest of the ecosystem: this
  repository carries an MIT `LICENSE` from initialization, while the other new
  repositories have none and the review is pending. The file is retained
  pending review ([LICENSE-REVIEW.md](LICENSE-REVIEW.md)); it is not a settled
  ecosystem grant.

## 5. Sign-off

| Role | Name | Date |
|---|---|---|
| Operator | JerichoCheng | 2026-12-06 |
| Reviewer | pending | — |

## 6. Machine-readable report

None. Per-run reports, when produced, must validate against
`jcheng-interfaces/schemas/acceptance-report.v1.schema.json`.
