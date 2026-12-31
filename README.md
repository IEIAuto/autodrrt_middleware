# AutoDRRT Middleware (`autodrrt_middleware`)

[English](README.md) | [简体中文](README.zh-CN.md)

Shared middleware and optimized Autoware / Cyber RT runtime stacks for **AutoDRRT 4.0** across x86_64, NVIDIA Jetson Orin/Thor, and Horizon Journey 6 (J6) platforms.

## Repository Layout

```text
autodrrt_middleware/
├── autoware_opt/    # Optimized Autoware.Universe stack (common, external, launch, simulator, perception/BEVDet/VLA, localization, planning, control, sensing, system, vehicle)
├── cyberrt_host/    # Standalone Cyber RT host runtime (Bazel 8.8.1, INTRA/SHM/Iceoryx/Fast-DDS RTPS/NVMM zero-copy)
└── .github/
    └── CODEOWNERS   # * @IEIAuto/maintainers
```

## Components

### `autoware_opt/`
Complete, self-contained **Autoware.Universe (Humble)** runtime & application stack enhanced with AutoDRRT modules (`autodrrt.perception` BEVDet/VLA, `gpu_utils`, `localization_gnss`, real-time scheduling hooks, and vehicle interface adaptations). Consolidated from the legacy `autodrrt_core` and `autodrrt_application` repositories.

### `cyberrt_host/` (v1.0)
Standalone native Linux distribution of **Cyber RT** (derived from Apollo Cyber RT and `wheelos/core`), supporting ARM64 (Ubuntu 24.04 / Jetson Orin) and x86_64 builds without requiring a runtime Docker container.

- Build & usage guide: [`cyberrt_host/README.md`](cyberrt_host/README.md)
- `cyberrt_host/COLCON_IGNORE` is included so `colcon build` skips this Bazel project while building `autoware_opt/`.

## Quick Start

```bash
# Build autoware_opt with colcon (ROS 2 Humble)
source /opt/ros/humble/setup.bash
colcon build --base-paths autoware_opt --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

# Or build cyberrt_host standalone with Bazel 8.8.1 (omit --config=arm64 on x86_64)
cd cyberrt_host
bazel build --config=ci --config=arm64 //:core
```

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
