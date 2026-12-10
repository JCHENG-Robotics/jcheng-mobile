# jcheng-mobile roadmap

> Status: **v0.2.0** as of 2026-12-02; progress synced to 2026-12-06. The
> capability contract and offline stack are complete; the pin moved to
> `jcheng-interfaces` v0.8.0 with `safety.class: intent_source`, and the
> ecosystem baseline is Jazzy. The Jazzy Nav2 migration (class names, BT
> auto-discovery, collision_monitor chain, trimmed launch) and the measured
> M10/footprint/inflation values are applied. Static hardware bring-up is
> partially verified on the Pi 5 (2026-11-25) and Orin (2026-12-03); motion has
> not started, and collision_monitor is blocked by sensor self-occlusion.

## Contract status (2026-12-07)

Main still pins `jcheng-interfaces` v0.8.0 in [capability.yaml](capability.yaml) and declares `intent_source`. The v0.9.0 changelog note from [#13](https://github.com/JCHENG-Robotics/jcheng-mobile/pull/13) did not change the manifest or its contract hash. A verified manifest migration remains open.

## Progress through 2026-12-10

No code change after the 2026-12-09 docs-sync merge. The manifest still pins
v0.8.0 (`>=0.8,<0.9`, `sha256:bbaf1edc…`); #13 only edited the changelog, so the
v0.9.0 migration stays **Planned**. The offline suite is 51 passed (2026-12-10).
Motion, navigation, odometry accuracy and drift remain **Unverified**; the
static bring-up evidence keeps its 2026-11-25 / 2026-12-03 scope and
`collision_monitor` stays blocked by M10 self-occlusion.

## Current state

| Item | State | Evidence |
|---|---|---|
| Contract-compliant skeleton and manifest | Complete (2026-11-24) | `capability.yaml`; `tests/test_contract.py` |
| Contract pin `jcheng-interfaces` `>=0.8,<0.9` | Complete (2026-12-02) | `capability.yaml`; `tests/test_contract.py` |
| `safety.class: intent_source` (v0.8.0 enum) | Complete (2026-12-02) | `capability.yaml`; `tests/test_contract.py` |
| Jazzy-only build and Python 3.12 CI | Complete (2026-12-02) | `.github/workflows/ci.yml` |
| Lease-gated intent channel on `main` | Complete, offline/static (2026-11-27) | `jcheng_mobile_bringup/intent_node.py`; `tests/test_intent*.py` |
| No-hardware boundary scan | Complete | `tests/test_no_hardware.py` |
| ICP odometry, SLAM and Nav2 configuration | Complete, offline | `ros2_ws/src/jcheng_mobile_bringup/` |
| Jazzy Nav2 migration | Complete, offline/static (2026-12-03): `::` class names, BT auto-discovery, collision_monitor in the chain, trimmed `navigation_launch_mobile.launch.py` | `config/nav2_params.yaml`; `launch/`; `tests/test_launch.py` |
| Build, xacro and launch description | Complete, offline | 2026-11-24 validation |
| M10 `/scan` integration | Verified on Orin (2026-12-03): 9.99 Hz, 1000 points, 0.36°, 12 m | `evidence/20261203_orin_static/README.md` |
| Mount pose, footprint and inflation | Measured/applied (2026-12-03): M10 (-0.225, +0.200, -0.980) m yaw 0; footprint x [-0.66, 0], y [-0.30, 0.30]; inflation 0.75 m; chassis height/wheels unmeasured | `nav2_params.yaml`; `evidence/20261203_orin_static/README.md` |
| Static ICP odometry, SLAM and Nav2 | Verified on Orin (2026-12-03): ICP 10 Hz, `/map`, Nav2 active; planner-only path succeeded; motion/drift unverified | `evidence/20261203_orin_static/README.md` |
| Collision monitor on hardware | Configured/active but blocked (2026-12-03): self-occluded M10 reports `STOP (footprint)` with no obstacle; relocate or mask | `evidence/20261203_orin_static/README.md` |
| Navigation on hardware | Not started | — |
| Motion through `jcheng-system` lease/deadman | Not started | Integration contract documented only |

## Milestones

| Milestone | Scope | State | Exit criterion | Evidence |
|---|---|---|---|---|
| M0 | Contract-compliant skeleton | Complete (2026-11-24) | Contract and no-hardware tests pass | `tests/` |
| M1 | Offline build and configuration | Complete (2026-11-24); Jazzy-only build 2026-12-02 | `colcon build`, `xacro`, launch description pass | CI `mobile-ci` (`mobile-gate` job) |
| M2 | Hardware input validation | In progress: Orin `/scan` pass and measured mount applied; chassis height/wheels pending | `/scan` at 10 Hz, calibrated mount pose, no duplicate TF | `evidence/20261203_orin_static/README.md` |
| M3 | Mapping and localization on hardware | In progress: Orin static `/odom` + `/map` + Nav2 pass; motion/drift unverified | `/odom` and `/map` update; map matches the room | `evidence/20261203_orin_static/README.md` |
| M4 | Supervised navigation through the system boundary | Not started | Lease, deadman, e-stop and base limits enforced; supervised run | — |

## Next

1. **M2 — finish the hardware input.** `/scan`, the static TF and the measured
   mount/footprint pass; chassis height, wheelbase/track/wheel diameter and the
   arm overhang remain unmeasured. Relocate the M10 or mask the self sectors
   before using `collision_monitor`. Prerequisites: the system/hardware layer
   owns the driver and `/scan`.
2. **M3 — validate odometry and mapping in motion.** The static graph passes;
   now confirm ICP odometry does not drift unbounded in a short supervised run
   and that `map -> odom -> base_link` stays consistent.
3. **M4 — supervised navigation.** Route `/jcheng/intent/base` through the
   system lease, system-side deadman (300 ms provisional) and base limits; the
   physical e-stop remains outside this repository.

## Out of scope

- The LSLIDAR M10 serial driver, udev rules and `/dev/lslidar_m10`.
- The vendor motor controller and `/ros_robot_controller/set_motor_speeds`.
- Open-loop or fabricated odometry; the base has no wheel encoders or IMU.
- The physical e-stop, brake and bumper.

## Dependencies

- `jcheng-interfaces` `>=0.8,<0.9`, contract hash
  `sha256:bbaf1edc9142c928443609fb8845ef21c79d2d131cac4761ab5f24be7eb817e3`.
- `jcheng-system` `>=0.1,<0.2` for the lease, deadman and base authority.
- Every hardware run requires separate, explicit operator authorization.
