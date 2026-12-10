# Changelog

All notable changes to this project are documented here. Format based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Measured M10 mount and chassis geometry (2026-12-03): M10 at
  (-0.225, +0.200, -0.980) m, yaw 0, relative to the arm-mount `base_link`
  datum; chassis 0.66 x 0.60 m (x [-0.66, 0.00]). Applied to the launch laser
  arguments, the URDF, the costmap footprint and the collision-monitor
  polygon; inflation raised to 0.75 m (>= the 0.738 m circumscribed radius).
  Chassis height, wheelbase/track/wheel diameter and the arm overhang remain
  unmeasured.
- Orin/Jazzy static bring-up evidence (2026-12-03, no motion): M10 9.99 Hz /
  1000 points, ICP odometry 9.99 Hz with sub-millimetre static noise, SLAM map,
  Nav2 lifecycle active, VMR telemetry 20 Hz, active faults 0. A planner-only
  `ComputePathToPose` succeeded (1.01 ms) and was not executed.

### Fixed

- Nav2 parameter plugin names now use the Jazzy pluginlib class form:
  `nav2_navfn_planner::NavfnPlanner` and `nav2_behaviors::{Spin,BackUp,
  DriveOnHeading,Wait}`. The Humble slash form made `planner_server` fail to
  configure on Nav2 1.3.14 and aborted the navigation bring-up (2026-12-03,
  found on the Orin with the M10). The BT `plugin_lib_names` list is left empty
  so Jazzy auto-discovers its plugin set instead of conflicting on duplicate
  `ComputePathToPose` IDs.
- Jazzy starts `docking_server` and `route_server` from
  `navigation_launch.py`; without their parameter sections lifecycle configure
  failed and aborted bring-up. `nav2_params.yaml` adds the Jazzy
  docking/route parameter sections (upstream defaults; the capability never
  calls them), and the trimmed `navigation_launch_mobile.launch.py` omits the
  two servers. The launch file is named `*.launch.py` so `setup.py` installs it.
- Jazzy always launches `collision_monitor`, so `nav2_params.yaml` now carries
  a `collision_monitor` section (footprint polygon + `/scan` source). The
  smoother output is no longer remapped to the exec topic: `cmd_vel_smoothed`
  feeds collision_monitor, and only its `cmd_vel` output is redirected. This
  keeps collision monitoring in the velocity chain instead of bypassing it.
- collision_monitor exposed a mount problem on 2026-12-03: with the M10 at
  (-0.225, +0.200) inside the 0.66 x 0.60 chassis, the robot body fills
  `-79..-33 deg` and `+122..+169 deg` below 0.35 m, so the monitor reports
  `STOP (footprint)` even with no obstacle. A board at 0 deg did not change
  the result. Relocate the sensor to a clear mount (or mask the self sectors)
  before treating collision_monitor as usable. Jazzy's Scan source discards z,
  so `min_height`/`max_height` are inert for a LaserScan. The `collision_monitor`
  height band was also corrected to the M10 plane (-1.20..-0.70 m); with the
  old 0.15..2.0 m band it filtered every point.

## [0.2.0] — 2026-12-02

Admission and toolchain release. The capability is back inside the ecosystem
admission surface after being held at the v0.3.0 pin: it now declares the
`intent_source` class that interfaces v0.8.0 provides, and the repository is
Jazzy-only.

### Changed

- Documentation sync (2026-12-10): no code change after the 2026-12-09 docs-sync
  merge. The manifest still pins `jcheng-interfaces` v0.8.0; #13 only edited
  this changelog, so the v0.9.0 migration stays open. Offline suite: 51 passed
  (2026-12-10). Motion, navigation, odometry accuracy and drift stay
  unverified; no claim is promoted.

- Contract migration status (2026-12-07): Main still pins `jcheng-interfaces` v0.8.0 in [capability.yaml](capability.yaml) and declares `intent_source`. The v0.9.0 changelog note from [#13](https://github.com/JCHENG-Robotics/jcheng-mobile/pull/13) did not change the manifest or its contract hash.
- Moved the capability pin to `jcheng-interfaces` `>=0.3,<0.4` with contract
  hash `sha256:8bc92d…` (2026-11-29). `safety.class` stays `motion_source`
  because the tagged v0.3.0 `capability-manifest.v1` schema has no
  `intent_source` value; that enum lands on interfaces `main` after the tag,
  so reclassification remains pending a new tag. No code or runtime change.
- CI now runs a Jazzy host build alongside the Humble robot-target build, and
  the contract tests run on Python 3.10 and 3.12. The Pi 5 target remains
  Humble, so the Nav2 parameter set is still the Humble 1.1.20 set; Jazzy Nav2
  parameters are unverified.
- Nav2 no longer publishes `/cmd_vel`. `mobile_nav.launch.py` wraps the Nav2
  include in a scoped remap group: `controller_server:cmd_vel` and
  `velocity_smoother:cmd_vel` keep the `cmd_vel_nav` hop,
  `velocity_smoother:cmd_vel_smoothed` and the blanket `/cmd_vel` go to the
  internal `/jcheng/nav2/cmd_vel`, so the smoother chain is preserved and no
  raw velocity topic leaves the launch.
- The capability now publishes bounded intent on `/jcheng/intent/base`
  (domain 42) instead of `/cmd_vel`. The lease-gated intent channel was ported
  onto `main` on 2026-11-27. `capability.yaml` keeps
  `safety.class: motion_source` because the pinned interfaces contract has no
  `intent_source`; the comment records that this is an intent-only over-claim
  to reclassify after a tag that includes the enum is released.
- `mobile_nav.launch.py` sets `ROS_DOMAIN_ID=42` for every child process,
  declares `domain` (default 42) and aborts on any other value. Domain
  isolation is documented as necessary, not as a safety proof.
- The package description, READMEs and Nav2 params comment now describe the
  intent channel instead of `/cmd_vel`.
- Corrected the integration liveness contract: `stamp_ns` is a same-host
  monotonic value, and the system base intake compares it with its own
  monotonic receive time only when both run on the same host. The implemented
  system-side values are 200 ms freshness and a 300 ms lease deadman, both
  provisional; the envelope is documented as test-only pending the
  `base-intent-and-lease-holder` proposal.
- Capability pin moved to `jcheng-interfaces` `>=0.8,<0.9`, contract hash
  `sha256:bbaf1edc…`, and `safety.class` changed from `motion_source` to
  `intent_source` (2026-12-02). This is an admission classification only: the
  capability still publishes bounded intent and never gains motion authority, a
  device handle or a motor topic. `BaseIntent` remains a proposal and the JSON
  envelope stays repository-local and test-only.
- Toolchain baseline moved from Humble to Jazzy (Ubuntu 24.04, Python 3.12) on
  2026-12-02. The Humble robot-target CI job and the Python 3.10 contract run
  were removed; the legacy ArmPi Ultra Pi 5 Humble container is frozen and
  unsupported. `tf2_ros` static transforms use the Jazzy flag form, and the
  Nav2 remap comments now describe Jazzy Nav2 1.3. Nav2 parameter values are
  still the Humble 1.1.20 tuning and have not been re-validated on Jazzy
  hardware.

### Added

- ROS-free `jcheng_mobile_bringup/intent.py`: `Twist` -> `BaseIntent`
  mapping with lease/holder, `command_id`, strictly increasing `seq`, a local
  stale-input pre-filter, speed limits, duty limit and rate bound.
  Rejections return `None` and never advance state.
- Thin `jcheng_mobile_bringup/intent_node.py`: `lease_id`, `holder`,
  `intent_topic`, `input_topic` and `rate` parameters, explicit
  best-effort/depth-1 QoS, and no publish without a lease or on a domain other
  than 42. The envelope is a provisional, test-only
  `jcheng.mobile.base_intent.v1` JSON on `std_msgs/String`; it is not an
  interfaces contract until the base-intent proposal is accepted and tagged.
- Tests for the intent core, the launch domain/remap boundary and the node's
  static lease/domain/QoS wiring.
- `LICENSE-REVIEW.md`: records the pre-existing MIT `LICENSE`, its origin and
  the pending organization review. The file is retained, not removed
  retroactively.
- Static hardware bring-up evidence (2026-11-25): `/scan` 10 Hz, `/odom` 10 Hz,
  `/map` 1 Hz, `map -> odom`, Nav2 lifecycle active; no motion.
  `evidence/20261125_static_bringup/README.md`.
- `tests/test_contract.py` now pins the interfaces range in addition to the
  contract hash, so a future repin cannot drift by hash alone.

### Fixed

- Costmap `width`/`height` are integers; the MPPI controller's `model_dt`
  matches the 10 Hz controller period. Found during the 2026-11-25 static
  bring-up.

## [0.1.0] — 2026-11-24

### Added

- Initial contract-compliant mobile capability skeleton.
- Input: `/scan` (LSLIDAR M10, 10 Hz) from the system/hardware layer.
- Outputs: real RTAB-Map ICP laser odometry, slam_toolbox map, Nav2 MPPI Omni
  chassis intent on `/cmd_vel`, and the `map -> odom -> base_link` TF chain.
- `capability.yaml`: layer L3, `hardware_access: none`, scope `base`, lease
  required, 500 ms deadman.
- Contract and no-hardware tests (10 tests) and the Humble `mobile-ci` build,
  xacro and gate workflow.
- The previous bench bringup (M10 serial driver, vendor mecanum node, open-loop
  odometry) moved to `jcheng-mobile-bench`; it is intentionally not part of
  this repository.
