# AutoDRRT Middleware (`autodrrt_middleware`)

[English](README.md) | [简体中文](README.zh-CN.md)

Shared middleware and optimized Autoware / ROS 2 / Cyber RT runtime stacks for **AutoDRRT 4.0** across x86_64, NVIDIA Jetson Orin/Thor, and Horizon Journey 6 (J6) platforms.

## Repository Layout

```text
autodrrt_middleware/
├── autoware_opt/                 # Optimized Autoware.Universe stack (common, external, launch, simulator, perception/BEVDet/VLA, localization, planning, control, sensing, system, vehicle)
├── ros2_opt/                     # Distributed & fault-tolerant ROS 2 / DDS stack (COLCON_IGNORE)
│   ├── fmt-8.0.0/                # Bundled fmt dependency
│   └── src/
│       ├── distributed_compute/  # Multi-SoC heterogeneous distributed launch & parallel execution
│       ├── eProsima/             # Patched Fast-DDS
│       ├── eclipse-cyclonedds/   # Patched CycloneDDS
│       ├── ros2/                 # Patched ROS 2 components
│       └── extra/                # Additional ROS 2 / Navigation2 / DDS dependencies
├── cyberrt_host/                 # Standalone Cyber RT host runtime (Bazel 8.8.1, INTRA/SHM/Iceoryx/Fast-DDS RTPS/NVMM zero-copy, COLCON_IGNORE)
└── .github/
    └── CODEOWNERS                # * @IEIAuto/maintainers
```

## Components

### `autoware_opt/`
Complete, self-contained **Autoware.Universe (Humble)** runtime & application stack enhanced with AutoDRRT modules (`autodrrt.perception` BEVDet/VLA, `gpu_utils`, `localization_gnss`, real-time scheduling hooks, and vehicle interface adaptations).

### `ros2_opt/`
Standalone patched **ROS 2 / Fast-DDS / CycloneDDS** source tree providing fault-tolerant communication together with multi-SoC distributed computing (`src/distributed_compute/`).

- See [`ros2_opt/README.md`](ros2_opt/README.md) for details.
- `ros2_opt/COLCON_IGNORE` is included so top-level Autoware `colcon build` does not rebuild this standalone ROS 2 tree inline.

### `cyberrt_host/` (v1.0)
Standalone native Linux distribution of **Cyber RT** (derived from Apollo Cyber RT and `wheelos/core`), supporting ARM64 (Ubuntu 24.04 / Jetson Orin) and x86_64 builds without requiring a runtime Docker container.

- Build & usage guide: [`cyberrt_host/README.md`](cyberrt_host/README.md)
- `cyberrt_host/COLCON_IGNORE` is included so `colcon build` skips this Bazel project while building `autoware_opt/`.

## Quick Start

```bash
# 1. Build autoware_opt with colcon (ROS 2 Humble)
source /opt/ros/humble/setup.bash
colcon build --base-paths autoware_opt --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

# 2. Build cyberrt_host standalone with Bazel 8.8.1 (omit --config=arm64 on x86_64)
cd cyberrt_host
bazel build --config=ci --config=arm64 //:core
```

For building `ros2_opt/` (fault-tolerant ROS 2 & distributed launch), see [`ros2_opt/README.md`](ros2_opt/README.md) and [`ros2_opt/src/distributed_compute/autoware-distributed-parallel-humble/README.md`](ros2_opt/src/distributed_compute/autoware-distributed-parallel-humble/README.md).

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
