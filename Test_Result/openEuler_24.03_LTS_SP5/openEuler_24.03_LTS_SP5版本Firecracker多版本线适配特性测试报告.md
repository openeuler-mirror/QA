![avatar](../../images/openEuler.png)

版权所有 © 2026 openEuler社区
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | -------- | -------- | ---- |
| 2026/10/30 | V1.0 | 测试报告初版，完成 openEuler 24.03 LTS SP5 上 Firecracker 多版本线适配测试 | @houhc7 |

关键词：openEuler、Firecracker、E2B、AgentEnv、microVM、多版本线、aarch64、x86_64、RPM

摘要：本报告针对 openEuler 24.03 LTS SP5 上 Firecracker 1.12、1.14、1.15 三个版本线的多版本适配特性开展测试。基于 Kunpeng 920-7270Z（aarch64）物理机与 x86_64 虚拟机环境，覆盖双架构 RPM 构建、三包并存安装与完整性校验、二进制链接方式与版本检查以及 microVM 启动验证，共执行 5 个功能用例，全部通过，未发现问题，无遗留风险，整体质量良好。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| E2B | E2B | 开源沙箱运行平台 |
| RPM | RPM Package Manager | RPM 软件包管理器及其软件包格式 |
| KVM | Kernel-based Virtual Machine | 基于 Linux 内核的虚拟化模块 |
| vCPU | Virtual Central Processing Unit | 虚拟机的虚拟处理器 |
| LTS | Long-Term Support | 长期支持版本 |
| microVM | Micro Virtual Machine | 轻量级微虚拟机 |
| PIE | Position-Independent Executable | 位置无关可执行文件 |
| rootfs | Root Filesystem | 根文件系统 |

# 1 特性概述

解决 E2B 依赖 Firecracker 1.12、AgentEnv 依赖 Firecracker 1.15 导致的版本割裂问题。引入 AgentEnv，建立 Firecracker 双分支并行维护机制。

本特性在同一个 spec 中统一构建 Firecracker 1.12、1.14、1.15 三个版本线，分别以 `firecracker`、`firecracker-1.14`、`firecracker-1.15` 三个 RPM 包交付并安装至独立路径，覆盖 aarch64 和 x86_64 双架构，支持同机并存安装。

# 2 特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 | 2026.10.28 | 2026.10.29 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 |
| -------- | ------------ |
| Kunpeng 920-7270Z | 主频 2.7 GHz，核数 128，线程数 256 |
| x86_64 虚拟机 | 2 vCPU / 2 GiB，开启嵌套 KVM |

被测软件包版本信息：

| 版本线 | RPM |
| ------ | --- |
| 1.12 | `firecracker-1.12.1-6.54a1c1a.oe2403sp5` |
| 1.14 | `firecracker-1.14-1.14.4-2.621718e.oe2403sp5` |
| 1.15 | `firecracker-1.15-1.15.1-2.90288c3.oe2403sp5` |

# 3 测试结论概述

## 3.1 测试整体结论

Firecracker 多版本线适配特性，共计执行 5 个用例，覆盖构建测试、包安装与完整性测试、二进制检查、microVM 启动测试，在 Kunpeng 920-7270Z（aarch64）与 x86_64 虚拟机两种环境下完成验证。5 个用例全部通过，测试过程未发现问题，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 通过，`firecracker`（1.12）双架构构建、安装校验、二进制检查及 microVM 启动均通过 |
| 功能测试 | 新增特性测试 | 通过，`firecracker-1.14`、`firecracker-1.15` 双架构构建、三包并存安装校验、二进制检查及 microVM 启动均通过 |
| 兼容性测试 | 不涉及 | 不涉及 |
| DFX专项测试 | 性能测试 | 不涉及 |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | 不涉及 | 不涉及 |
| 其他测试 | 不涉及 | 不涉及 |

## 3.2 约束说明

1. 自建 PostgreSQL 数据库（请使用 PostgreSQL 14 或 14 以上版本）；

2. 自建 Harbor 仓库；

3. 自建 MinIO 数据库；

4. host 内核及 BIOS 需开启虚拟化支持；

5. openEuler 6.6 内核；

6. 本特性构建及运行依赖均在 openEuler 社区范围内自闭环，无额外外部依赖。

## 3.3 问题分析

### 3.3.1 问题统计

| | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目 | 0 | 0 | 0 | 0 | 0 |
| 百分比 | 0% | 0% | 0% | 0% | 0% |

### 3.3.2 遗留问题影响以及规避措施

| 问题单号 | 问题描述 | 问题级别 | 问题影响和规避措施 | 当前状态 |
| -------- | -------- | -------- | ------------------ | -------- |
| 无 | 无遗留问题 | - | - | - |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

覆盖已有 1.12 版本线（`firecracker-1.12.1-6.54a1c1a.oe2403sp5`）的双架构构建、安装校验、二进制检查及 microVM 启动验证。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 构建测试（firecracker 1.12） | <font color=green>■</font> | EulerMaker aarch64（Build ID: `5a34c748`）、x86_64（Build ID: `5a3e21f8`）双架构构建成功 |
| 2 | 包安装与完整性测试（firecracker 1.12） | <font color=green>■</font> | 双架构本地安装成功，`rpm -V` 无输出；x86_64 依赖为 `rpmlib(...)` 与 `rtld(GNU_HASH)`，aarch64 仅依赖 `rpmlib(...)` |
| 3 | 二进制检查（firecracker 1.12） | <font color=green>■</font> | 安装路径 `/opt/e2b-infra/bin/firecracker`，x86_64 为 `static-pie linked`、aarch64 为 `statically linked`，`--version` 为 `Firecracker v1.12.1` |
| 4 | microVM 启动测试（firecracker 1.12） | <font color=green>■</font> | SP5 x86_64 虚拟机（耗时 2185 ms）与 aarch64 物理机（耗时 142 ms）均正常启动并退出（退出码 0），内核、在线 CPU 及 rootfs 校验通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

覆盖单 spec 多版本线并存交付机制，以及新增的 1.14（`firecracker-1.14-1.14.4-2.621718e.oe2403sp5`）和 1.15（`firecracker-1.15-1.15.1-2.90288c3.oe2403sp5`）版本线验证。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 多版本线构建测试（firecracker-1.14 / 1.15） | <font color=green>■</font> | 单 spec 同批次完成双架构构建（aarch64: `5a34c748`，x86_64: `5a3e21f8`），产出 1.14 与 1.15 双架构 RPM |
| 2 | 三版本并存安装与完整性测试 | <font color=green>■</font> | `firecracker`、`firecracker-1.14`、`firecracker-1.15` 在双架构并存安装成功且无冲突，`rpm -V` 无输出，依赖符合预期 |
| 3 | 二进制检查（firecracker-1.14 / 1.15） | <font color=green>■</font> | 1.14（`/opt/e2b-infra/fc-versions/v1.14.4_621718e/firecracker`，`Firecracker v1.14.4`）与 1.15（`/opt/agentenv/bin/firecracker`，`Firecracker v1.15.1-patch-v1`）在 x86_64 为 `static-pie linked`、aarch64 为 `statically linked` |
| 4 | microVM 启动测试（firecracker-1.14 / 1.15） | <font color=green>■</font> | SP5 x86_64 虚拟机（1.14 耗时 2135 ms，1.15 耗时 2097 ms）与 aarch64 物理机（1.14 耗时 173 ms，1.15 耗时 140 ms）均正常启动并退出（退出码 0），内核、在线 CPU 及 rootfs 校验通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

不涉及

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| 性能测试 | 不涉及 | - | - |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 可靠性/韧性测试 | 不涉及 | - |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 安全测试 | 不涉及 | - |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 资料测试 | 不涉及 | - |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 其他测试 | 不涉及 | - |

# 5 测试执行

## 5.1 测试执行统计数据

测试用例数共 5 个，其中新增用例 5 个。

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 | 5 | 通过 | 0 |

## 5.2 后续测试建议

无

# 6 附件

## 6.1 EulerMaker 双架构构建

1. 在 EulerMaker 上触发 firecracker 构建，选择 aarch64 和 x86_64 两个架构。
2. 查看两个架构的构建结果，记录 Build ID。
3. 核对每个架构产出的 RPM 名称、版本和架构。

| 架构 | Build ID | 构建结果 | 产出 RPM |
| :-- | :-- | :-- | :-- |
| aarch64 | `5a34c748` | 成功 | `firecracker-1.12.1-6.54a1c1a.oe2403sp5.aarch64.rpm` |
| aarch64 | `5a34c748` | 成功 | `firecracker-1.14-1.14.4-2.621718e.oe2403sp5.aarch64.rpm` |
| aarch64 | `5a34c748` | 成功 | `firecracker-1.15-1.15.1-2.90288c3.oe2403sp5.aarch64.rpm` |
| x86_64 | `5a3e21f8` | 成功 | `firecracker-1.12.1-6.54a1c1a.oe2403sp5.x86_64.rpm` |
| x86_64 | `5a3e21f8` | 成功 | `firecracker-1.14-1.14.4-2.621718e.oe2403sp5.x86_64.rpm` |
| x86_64 | `5a3e21f8` | 成功 | `firecracker-1.15-1.15.1-2.90288c3.oe2403sp5.x86_64.rpm` |

构建在 EulerMaker 页面触发，产物核对通过构建结果页面完成。

结论：通过。

## 6.2 RPM 安装与完整性校验

1. 在 openEuler 24.03 LTS SP5 x86_64 虚拟机上安装三个新版 RPM。
2. 在 aarch64 物理机上安装三个新版 RPM。
3. 确认三个包的版本，执行 `rpm -V` 校验文件完整性，并查看 RPM 依赖。

安装与校验命令：

```bash
# 两个架构分别安装本地 RPM
dnf -y --disablerepo='*' install ./firecracker-*.rpm
rpm -qa 'firecracker*' | sort

# 两个架构分别校验文件完整性
rpm -V firecracker firecracker-1.14 firecracker-1.15

# 两个架构分别查看已安装包的依赖
rpm -q --requires firecracker firecracker-1.14 firecracker-1.15 | sort -u
```

| 架构 | 安装结果 | 版本 | 校验结果 |
| :-- | :-- | :-- | :-- |
| x86_64 | 成功 | `1.12.1-6.54a1c1a`<br>`1.14.4-2.621718e`<br>`1.15.1-2.90288c3` | `rpm -V` 无输出；依赖为 `rpmlib(...)` 和 `rtld(GNU_HASH)` |
| aarch64 | 成功 | `1.12.1-6.54a1c1a`<br>`1.14.4-2.621718e`<br>`1.15.1-2.90288c3` | `rpm -V` 无输出；依赖仅 `rpmlib(...)`，无 `rtld(GNU_HASH)` |

> aarch64 二进制为普通静态链接，未产生 `rtld(GNU_HASH)` 依赖；x86_64 为 static-pie，因此多一个 `rtld(GNU_HASH)`。

结论：通过。

## 6.3 二进制链接方式与版本检查

1. 安装后，在 x86_64 上对三个已安装二进制执行 `file` 和 `--version`。
2. 在 aarch64 上对三个已安装二进制执行 `file` 和 `--version`。
3. 核对两个架构的安装路径。

在安装路径上执行：

```bash
file /opt/e2b-infra/bin/firecracker
file /opt/e2b-infra/fc-versions/v1.14.4_621718e/firecracker
file /opt/agentenv/bin/firecracker

/opt/e2b-infra/bin/firecracker --version
/opt/e2b-infra/fc-versions/v1.14.4_621718e/firecracker --version
/opt/agentenv/bin/firecracker --version
```

以上命令在 x86_64 和 aarch64 上分别执行。

| 架构 | 版本 | `file` 结果 | `--version` |
| :-- | :-- | :-- | :-- |
| x86_64 | 1.12 | `static-pie linked` | `Firecracker v1.12.1` |
| x86_64 | 1.14 | `static-pie linked` | `Firecracker v1.14.4` |
| x86_64 | 1.15 | `static-pie linked` | `Firecracker v1.15.1-patch-v1` |
| aarch64 | 1.12 | `statically linked` | `Firecracker v1.12.1` |
| aarch64 | 1.14 | `statically linked` | `Firecracker v1.14.4` |
| aarch64 | 1.15 | `statically linked` | `Firecracker v1.15.1-patch-v1` |

结论：通过。

## 6.4 openEuler SP5 x86_64 虚拟机 microVM 启动验证

测试配置：

| 项目 | 配置 |
| :-- | :-- |
| vCPU | 2 |
| 内存 | 256 MiB |
| guest 内核 | E2B 6.1.158 |
| rootfs | 16 MiB ext4，只读，virtio-blk |
| 基础启动参数 | `console=ttyS0 reboot=k panic=1 pci=off init=/init` |
| 串口 | `ttyS0` |

1. 在虚拟机上安装新版三个 RPM，确认版本为 `1.12.1-6.54a1c1a`、`1.14.4-2.621718e`、`1.15.1-2.90288c3`。
2. 按上表配置分别创建 1.12、1.14、1.15 三个 microVM。
3. 启动 microVM；guest 内的 `/init` 输出 `FCTEST BEGIN`、架构、内核版本、在线 CPU、内存、启动参数和 rootfs 标记，然后执行重启。
4. firecracker 收到 guest 重启事件后退出；核对三个版本的退出码均为 0。
5. 核对 guest 输出包含 `FCTEST END` 和 `FCTEST rootfs-marker: rootfs-readable-ok`。
6. 记录每次启动耗时和 guest 内部 init 耗时。

`vm.json` 按上表配置生成，关键内容如下：

```json
{
  "boot-source": {
    "kernel_image_path": "/root/fctest/x86_64/assets/vmlinux.bin",
    "boot_args": "console=ttyS0 reboot=k panic=1 pci=off init=/init"
  },
  "drives": [
    { "drive_id": "rootfs", "path_on_host": "/root/fctest/x86_64/assets/rootfs.ext4",
      "is_root_device": true, "is_read_only": true }
  ],
  "machine-config": { "vcpu_count": 2, "mem_size_mib": 256 }
}
```

以下命令在 `vm.json` 所在目录执行。

三个版本分别启动：

```bash
timeout 60 /opt/e2b-infra/bin/firecracker --no-api --config-file vm.json --id fc-1-12 < /dev/null
timeout 60 /opt/e2b-infra/fc-versions/v1.14.4_621718e/firecracker --no-api --config-file vm.json --id fc-1-14 < /dev/null
timeout 60 /opt/agentenv/bin/firecracker --no-api --config-file vm.json --id fc-1-15 < /dev/null
```

| 版本 | 结果 | 退出码 | 耗时 | guest uptime（运行 / 空闲，秒） |
| :-- | :-- | :-- | :-- | :-- |
| 1.12 | PASS | 0 | 2185 ms | 0.87 / 0.77 |
| 1.14 | PASS | 0 | 2135 ms | 0.94 / 0.67 |
| 1.15 | PASS | 0 | 2097 ms | 0.95 / 0.81 |

> `guest uptime` 取自 guest 内 `/proc/uptime`，两个值分别是 guest 总运行时间和所有 CPU 累计空闲时间，单位秒；`耗时` 是 firecracker 从启动到退出的实际耗时。

结论：通过。guest 输出显示 `FCTEST arch: x86_64`、`FCTEST kernel: 6.1.158+`、`FCTEST cpus-online: 0-1`，并包含 `FCTEST rootfs-marker: rootfs-readable-ok` 和 `FCTEST END`。

## 6.5 aarch64 物理机 microVM 启动验证

测试配置：

| 项目 | 配置 |
| :-- | :-- |
| vCPU | 2 |
| 内存 | 256 MiB |
| guest 内核 | E2B 6.1.158 |
| rootfs | 16 MiB ext4，只读，virtio-blk |
| 基础启动参数 | `console=ttyS0 reboot=k panic=1 pci=off init=/init` |
| 串口 | `ttyS0` |

1. 在 aarch64 物理机上安装新版三个 RPM，确认版本为 `1.12.1-6.54a1c1a`、`1.14.4-2.621718e`、`1.15.1-2.90288c3`。
2. 按上表配置分别创建 1.12、1.14、1.15 三个 microVM。
3. 启动 microVM；guest 内的 `/init` 输出 `FCTEST BEGIN`、架构、内核版本、在线 CPU、内存、启动参数和 rootfs 标记，然后执行重启。
4. firecracker 收到 guest 重启事件后退出；核对三个版本的退出码均为 0。
5. 核对 guest 输出包含 `FCTEST END` 和 `FCTEST rootfs-marker: rootfs-readable-ok`。
6. 记录每次启动耗时和 guest 内部 init 耗时。

`vm.json` 内容如下：

```json
{
  "boot-source": {
    "kernel_image_path": "/root/firecracker-boot-test/aarch64/assets/vmlinux.bin",
    "boot_args": "console=ttyS0 reboot=k panic=1 pci=off init=/init"
  },
  "drives": [
    { "drive_id": "rootfs", "path_on_host": "/root/firecracker-boot-test/aarch64/assets/rootfs.ext4",
      "is_root_device": true, "is_read_only": true }
  ],
  "machine-config": { "vcpu_count": 2, "mem_size_mib": 256 }
}
```

以下命令在 `vm.json` 所在目录执行。

三个版本分别启动：

```bash
timeout 60 /opt/e2b-infra/bin/firecracker --no-api --config-file vm.json --id fc-1-12 < /dev/null
timeout 60 /opt/e2b-infra/fc-versions/v1.14.4_621718e/firecracker --no-api --config-file vm.json --id fc-1-14 < /dev/null
timeout 60 /opt/agentenv/bin/firecracker --no-api --config-file vm.json --id fc-1-15 < /dev/null
```

| 版本 | 结果 | 退出码 | 耗时 | guest uptime（运行 / 空闲，秒） |
| :-- | :-- | :-- | :-- | :-- |
| 1.12 | PASS | 0 | 142 ms | 0.06 / 0.06 |
| 1.14 | PASS | 0 | 173 ms | 0.07 / 0.07 |
| 1.15 | PASS | 0 | 140 ms | 0.07 / 0.07 |

> `guest uptime` 取自 guest 内 `/proc/uptime`，两个值分别是 guest 总运行时间和所有 CPU 累计空闲时间，单位秒；`耗时` 是 firecracker 从启动到退出的实际耗时。

结论：通过。guest 输出显示 `FCTEST arch: aarch64`、`FCTEST kernel: 6.1.158+`、`FCTEST cpus-online: 0-1`，并包含 `FCTEST rootfs-marker: rootfs-readable-ok` 和 `FCTEST END`。
