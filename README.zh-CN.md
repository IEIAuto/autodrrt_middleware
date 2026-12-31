# AutoDRRT 中间件与基础环境层（`autodrrt_middleware`）

[English](README.md) | [简体中文](README.zh-CN.md)

面向 **AutoDRRT 4.0** 的跨平台中间件与优化版基础运行栈仓库，整合优化版 Autoware、分布式与容错 ROS 2 / DDS 栈以及独立版 Cyber RT，支持 x86_64、NVIDIA Jetson Orin / Thor 与地平线征程 6（J6）平台。

## 目录结构

```text
autodrrt_middleware/
├── autoware_opt/                 # 优化版 Autoware.Universe 全栈（common、external、launch、simulator、perception/BEVDet/VLA、localization、planning、control、sensing、system、vehicle）
├── ros2_opt/                     # 分布式计算 + 容错 ROS 2 / DDS 源码栈（已加 COLCON_IGNORE）
│   ├── fmt-8.0.0/                # 内置 fmt 依赖源码
│   └── src/
│       ├── distributed_compute/  # 多 SoC 异构分布式启动与并行执行框架（autoware-distributed-parallel-humble）
│       ├── eProsima/             # 容错优化版 Fast-DDS
│       ├── eclipse-cyclonedds/   # 容错优化版 CycloneDDS
│       ├── ros2/                 # 容错优化版 ROS 2 组件
│       └── extra/                # 配套 ROS 2 / Navigation2 / DDS 依赖
├── cyberrt_host/                 # 独立宿主机版 Cyber RT 运行时（Bazel 8.8.1，支持 INTRA/SHM/Iceoryx/Fast-DDS RTPS/Orin NVMM 零拷贝，已加 COLCON_IGNORE）
└── .github/
    └── CODEOWNERS                # * @IEIAuto/maintainers
```

## 核心组件

### `autoware_opt/`
完整自包含的 **Autoware.Universe (Humble)** 运行时与应用栈，集成 AutoDRRT 增强模块（`autodrrt.perception` BEVDet/VLA、`gpu_utils`、`localization_gnss`、实时调度适配及实车底盘接口适配）。

### `ros2_opt/`
独立维护的容错优化版 **ROS 2 / Fast-DDS / CycloneDDS** 源码树，并内置多 SoC 异构分布式并行计算框架（`src/distributed_compute/`）。

- 说明见 [`ros2_opt/README.md`](ros2_opt/README.md)。
- 目录内已配置 `ros2_opt/COLCON_IGNORE`，执行上层 Autoware `colcon build` 时会自动跳过该独立 ROS 2 源码树。

### `cyberrt_host/`（v1.0）
面向原生 Linux 的独立 **Cyber RT** 发行版（基于 Apollo Cyber RT 与 `wheelos/core`），支持 ARM64（Ubuntu 24.04 / Jetson Orin）与 x86_64 原生编译部署，运行时无需依赖 Docker 容器。

- 详细编译与使用文档：[`cyberrt_host/README.md`](cyberrt_host/README.md)
- 目录内已配置 `cyberrt_host/COLCON_IGNORE`，执行 `colcon build` 编译 `autoware_opt/` 时会自动跳过该 Bazel 工程。

## 快速开始

```bash
# 1. 使用 colcon 编译 autoware_opt（ROS 2 Humble）
source /opt/ros/humble/setup.bash
colcon build --base-paths autoware_opt --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

# 2. 使用 Bazel 8.8.1 单独编译 cyberrt_host（x86_64 主机请去掉 --config=arm64）
cd cyberrt_host
bazel build --config=ci --config=arm64 //:core
```

容错 ROS 2 与多 SoC 分布式计算配置请参见 [`ros2_opt/README.md`](ros2_opt/README.md) 与 [`ros2_opt/src/distributed_compute/autoware-distributed-parallel-humble/README.md`](ros2_opt/src/distributed_compute/autoware-distributed-parallel-humble/README.md)。

## 维护团队

由 `@IEIAuto/maintainers` 维护（见 [`.github/CODEOWNERS`](.github/CODEOWNERS)）。所有变更请通过功能分支与 Pull Request 提交。
