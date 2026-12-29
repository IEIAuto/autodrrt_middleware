# AutoDRRT Middleware (`autodrrt_middleware`)

Shared middleware runtime distributions and bridges for **AutoDRRT 4.0** across x86_64, NVIDIA Jetson Orin/Thor, and Horizon Journey 6 (J6) platforms.

## Repository Layout

```text
autodrrt_middleware/
├── cyberrt_host/    # Standalone Cyber RT host runtime (Bazel 8.8.1, INTRA/SHM/Iceoryx/Fast-DDS RTPS/NVMM zero-copy)
└── .github/
    └── CODEOWNERS
```

## Components

### `cyberrt_host` (v1.0)
Standalone native Linux distribution of **Cyber RT** (derived from Apollo Cyber RT and `wheelos/core`), supporting ARM64 (Ubuntu 24.04 / Jetson Orin) and x86_64 builds without requiring a runtime Docker container.

- Build & usage guide: [`cyberrt_host/README.md`](cyberrt_host/README.md)
- Note: `cyberrt_host/COLCON_IGNORE` is included so `colcon build` in ROS 2 workspaces skips this Bazel project automatically.

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
