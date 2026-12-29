# cyberrt_host (v1.0)

`cyberrt_host` is a standalone host runtime distribution of **Cyber RT**
(derived from [Baidu Apollo Cyber RT](https://github.com/ApolloAuto/apollo) and
[wheelos/core](https://github.com/wheelos/core)) adapted for native Linux
builds—including **Ubuntu 24.04 ARM64 / NVIDIA Jetson Orin (Python 3.12)**—without
requiring a Docker container at runtime.

It provides the complete Cyber RT middleware stack:
- Publish/subscribe channels (INTRA zero-copy, SHM / Iceoryx, Fast-DDS RTPS)
- Service/client RPC & parameter service
- Component / TimerComponent dynamic loading (`mainboard`, `cyber_launch`)
- Coroutine scheduling, topology discovery & diagnostics (`cyber_monitor`, `cyber_channel`, `cyber_node`, `cyber_service`, `cyber_diag`)
- Record & replay with `io_uring` support (`cyber_recorder`)
- Built-in Python 3.12 bindings (`pycyber` with bundled `protobuf 7.36.2`, zero extra `pip install` required at runtime)

---

## Native Build & Local Deployment (Ubuntu 24.04 ARM64 / Jetson Orin)

### 1. Install Build Prerequisites

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake ninja-build patchelf zip unzip curl libpcap0.8t64
```

Install **Bazel `8.8.1`** (matching `.bazelversion`):

```bash
curl -fsSL https://releases.bazel.build/8.8.1/release/bazel-8.8.1-linux-arm64 -o /tmp/bazel
curl -fsSL https://releases.bazel.build/8.8.1/release/bazel-8.8.1-linux-arm64.sha256 -o /tmp/bazel.sha256
sed -i "s/bazel-8.8.1-linux-arm64/bazel/" /tmp/bazel.sha256
(cd /tmp && sha256sum -c bazel.sha256)
sudo install -m 0755 /tmp/bazel /usr/local/bin/bazel
rm -f /tmp/bazel /tmp/bazel.sha256
bazel --version
```

### 2. Build from Source

```bash
# Build development runtime (tools + CPU examples)
bazel build --config=ci --config=arm64 //:core

# Build installable Debian package (tools-only runtime -> /opt/cyberrt_host)
bazel build --config=ci --config=arm64 //:core_deb

# Optional: C++ libraries only
bazel build --config=ci --config=arm64 //cyber
```

> On x86_64 hosts, omit `--config=arm64`.

### 3. Install & Activate (One-Line `source`)

```bash
sudo apt install ./bazel-bin/cyberrt-host_1.0_arm64.deb
source /opt/cyberrt_host/bin/setup.bash
cyber_diag
```

Once sourced, all Cyber RT CLI tools (`mainboard`, `cyber_launch`,
`cyber_monitor`, `cyber_recorder`, `cyber_channel`, `cyber_node`,
`cyber_service`, `cyber_diag`) and Python bindings (`from pycyber import cyber, record`)
are immediately available.

> Note: Due to Debian packaging rules prohibiting underscores in `Package` names,
> the `.deb` package name is `cyberrt-host`, installing into `/opt/cyberrt_host`.

### 4. Run Built-in Component Example (Without Installing `.deb`)

```bash
source bazel-bin/core/bin/setup.bash
cyber_launch start launch/timer_component_example/timer.launch
```

The timer component logs `timer_component_example: Write drivermsg`. Stop with `Ctrl+C`.

### 5. Run Core Tests

```bash
bazel test --config=ci --config=arm64 //cyber/message/... //tests/integration_test:core_tool_matrix_tests
```

---

## Build Targets Overview

| Target | Output | Purpose |
| --- | --- | --- |
| `//cyber` | C++ core libraries | Library-only build check |
| `//:core` | `bazel-bin/core/` | Relocatable dev runtime (tools + CPU examples) |
| `//:core_deb` | `bazel-bin/cyberrt-host_1.0_arm64.deb` | System installable tools-only runtime (`/opt/cyberrt_host`) |

Runtime products follow a single relocatable directory layout activated via
`bin/setup.bash`. See [runtime/README.md](runtime/README.md) for details.

---

## Documentation

- [Documentation home](docs/README.md)
- [Concepts](docs/concepts/runtime-model.md)
- [Examples](docs/examples/index.md)
- [Tools](docs/guides/tools/index.md)
- [Python](docs/guides/python/index.md)
- [Development and integration](docs/development/index.md)
- [GPU and zero-copy](docs/guides/gpu-zero-copy.md)
- [Runtime configuration](docs/reference/configuration.md)
- [CLI reference](docs/reference/cli/index.md)

---

## License & Attribution

Licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE)).
Based on [Baidu Apollo Cyber RT](https://github.com/ApolloAuto/apollo) and
[wheelos/core](https://github.com/wheelos/core).
