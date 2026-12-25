# openEuler 24.03 LTS SP5 syskits 3.3.13-2 特性测试报告

版权所有 © 2023 openEuler 社区

本文依据 openEuler 社区特性测试报告模板 V1.1（@disnight）编写，采用 CC BY-SA 4.0 许可协议。 [社区测试报告模板](https://atomgit.com/openeuler/QA/blob/master/Test_Result/openEuler%20XX%E7%89%88%E6%9C%ACXX%E7%89%B9%E6%80%A7%E6%B5%8B%E8%AF%95%E6%8A%A5%E5%91%8A%E6%A8%A1%E6%9D%BF.md) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

**修订记录**

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026-11-30 | V1.0 | 整理 syskits 3.3.13-2 的特性测试报告 | 陈浩然 |
| 2026-12-02 | V1.1 | 补充 aarch64 RPM 自测和双架构性能结果 | 陈浩然 |
| 2026-12-04 | V1.2 | 补充兼容性测试结论及 `SKIP` 项说明、双架构性能测试结论。标明资料测试不涉及，精简测试环境说明，补齐问题单统计和后续测试建议。 | 陈浩然 |
| 2026-12-25 | V1.3 | 更新为 openEuler 24.03 LTS SP5 RC9-2 `x86_64` 和 `aarch64` RPM 测试结果，补充双架构测试环境、功能、兼容性、DFX、安全和可靠性测试结论。 | 陈浩然 |

**关键词**　syskits、基础系统命令、数据管线、RPM、openEuler 24.03 LTS SP5

**摘要**　本报告记录 syskits 3.3.13-2 在 openEuler 24.03 LTS SP5 RC9-2 `x86_64` 和 `aarch64` 环境中的 RPM 功能、兼容性和 DFX 测试。RPM 来自 SP5 Everything 仓库，源码自动化测试和 GNU coreutils 兼容性套件作为补充验证。

**缩略语清单**

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| RPM | RPM Package Manager | RPM 软件包管理器及其软件包格式 |
| LTS | Long-Term Support | 长期支持版本 |
| vCPU | Virtual Central Processing Unit | 虚拟机的虚拟处理器 |

## 1 特性概述

syskits 是以 Rust 实现的基础系统命令工具集，提供 `ls`、`cp`、`sort` 等常用命令，也可通过 `syskits data` 进行结构化数据处理。本次测试对象是进入 openEuler 24.03 LTS SP5 Everything 的 `syskits-3.3.13-2` RPM。用户通过 `syskits <子命令>` 调用，系统中的 GNU coreutils 可同时使用。 [社区源码仓库](https://atomgit.com/openeuler/syskits) · [RPM 打包仓库](https://atomgit.com/src-openeuler/syskits/tree/openEuler-24.03-LTS-SP5)

## 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| `syskits-3.3.13-2.oe2403sp5.x86_64.rpm` 和 `syskits-3.3.13-2.oe2403sp5.aarch64.rpm`（openEuler 24.03 LTS SP5 RC9-2） | 2026-12-24 | 2026-12-25 |
| syskits 源码提交 `252777562d34809e3f3fb7fe6b1dc9915bc5cd15`（CTyunOS 4 25.07） | 2026-11-29 | 2026-11-29 |
| GNU 兼容性测试用 syskits 源码提交 `edf7cb54224305574a58fb978efe79369a8b4db1`（CTyunOS 4 25.07） | 2026-11-30 | 2026-11-30 |

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| VMware 虚拟机，AMD Ryzen 7 H 260 w/ Radeon 780M Graphics | `x86_64`，4 vCPU，系统可见内存 7.2 GiB | RPM 自测环境 |
| QEMU/KVM 虚拟机 | `aarch64`，4 vCPU，8 GiB 内存 | RPM 自测环境 |

| 环境项 | 实测信息 |
| --- | --- |
| RPM 自测系统 | openEuler 24.03 LTS SP5 RC9-2，覆盖 `x86_64` 和 `aarch64`。 |
| 内核版本 | `6.6.0-189.5.3.174.oe2403sp5.x86_64` 和 `6.6.0-189.5.3.174.oe2403sp5.aarch64`。 |
| 安装镜像 | 社区构建批次 `rc9-2_openeuler-2026-12-22-06-47-22`。 [x86_64 ISO](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/ISO/x86_64/openEuler-24.03-LTS-SP5-x86_64-dvd.iso) · [aarch64 ISO](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/ISO/aarch64/openEuler-24.03-LTS-SP5-aarch64-dvd.iso) |
| ISO 校验文件 | [x86_64 SHA256 文件](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/ISO/x86_64/openEuler-24.03-LTS-SP5-x86_64-dvd.iso.sha256sum) · [aarch64 SHA256 文件](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/ISO/aarch64/openEuler-24.03-LTS-SP5-aarch64-dvd.iso.sha256sum) |
| 被测 RPM | `syskits-3.3.13-2.oe2403sp5.x86_64.rpm` 和 `syskits-3.3.13-2.oe2403sp5.aarch64.rpm`。 [x86_64 RPM](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/everything/x86_64/Packages/syskits-3.3.13-2.oe2403sp5.x86_64.rpm) · [aarch64 RPM](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/everything/aarch64/Packages/syskits-3.3.13-2.oe2403sp5.aarch64.rpm) |
| SP5 EulerMaker 构建 | 来源分支 `openEuler-24.03-LTS-SP5`，构建工程 `openEuler-24.03-LTS-SP5:everything`。 [x86_64 构建任务](https://eulermaker.openeuler.openatom.cn/package/build-record?osProject=openEuler-24.03-LTS-SP5%3Aeverything&packageName=syskits&jobId=cbs.A41217021013882H9JAJ5TDX)。aarch64 RPM 来自同一 RC9-2 Everything 构建批次。 |
| RPM 共存测试环境的 GNU coreutils | `coreutils-9.4-25.oe2403sp5.x86_64` 和 `coreutils-9.4-25.oe2403sp5.aarch64`。 |
| 源码自动化测试环境 | CTyunOS 4 25.07，`x86_64`，内核 `6.6.0-0001.ctl4.x86_64`，`rustc 1.88.0`、`cargo 1.88.0`。 |
| GNU 兼容性套件基线 | openEuler coreutils `9.4-21`，提交 `e89fe97281803a9ad88f4db28a629772c110676f`。 |

本轮 RPM 功能、DFX、安全和可靠性测试覆盖 `x86_64` 与 `aarch64`。源码自动化测试和 GNU 兼容性套件使用 CTyunOS 4 25.07 `x86_64` 环境。 [打包仓 SP5 分支](https://atomgit.com/src-openeuler/syskits/tree/openEuler-24.03-LTS-SP5)

## 3 测试结论概述

### 3.1 测试整体结论

本轮在 openEuler 24.03 LTS SP5 RC9-2 的 `x86_64` 和 `aarch64` 虚机中完成了对应 RPM 的安装、卸载、基础命令、数据管线、兼容性和 DFX 测试。SP5 `x86_64` EulerMaker 构建已通过，`aarch64` RPM 来自同一 RC9-2 Everything 构建批次。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 不涉及继承特性。 |
| 功能测试 | 新增特性测试 | `x86_64` 和 `aarch64` 安装、卸载、基础命令和数据管线用例通过。 |
| 兼容性测试 | 与 GNU coreutils 共存 | 两种架构的 RPM 共存验证通过。 |
| 兼容性测试 | GNU coreutils 适配套件 | root 和普通用户的既有结果记录 0 项失败、0 项错误，统计范围见 4.2。 |
| DFX 专项测试 | 性能测试 | 两种架构的 `tail -n` 和 `head -n` 用例通过。 |
| DFX 专项测试 | 可靠性/韧性测试 | 两种架构各 5 项故障处理用例通过。 |
| DFX 专项测试 | 安全测试 | 两种架构的命令入口权限和普通用户文件读写权限用例通过。 |
| 资料测试 | 不涉及 | 不涉及 |
| 其他测试 | 构建验证与源码自动化测试 | SP5 构建验证已通过，源码自动化测试结果见 4.5。 |

### 3.2 约束说明

1. RPM 提供 `/usr/bin/syskits` 和 `/usr/libexec/syskits/` 下的子命令入口。安装卸载使用本地 RPM 验证。SELinux 上下文、`chroot` 和终端相关用例分别需要启用 SELinux、具备相应权限或从交互终端执行。
2. RPM 的许可证字段为 `MulanPSL-2.0`。运行时链接依赖由 `glibc`、`libgcc`、`libacl` 和 `libselinux` 提供。安装完成后以 `rpm -qR syskits` 和实际命令执行结果确认运行依赖。
3. 构建材料包括 `syskits-v3.3.13.tar.gz`、`vendor.tar.xz`、spec 文件和打包补丁。spec 使用归档中的 Rust 依赖离线构建，Rust 和 Cargo 的构建要求均为 1.88.0 或以上。SP5 EulerMaker 使用 `openEuler-24.03-LTS-SP5:everything` 作为工程。 [SP5 打包材料](https://atomgit.com/src-openeuler/syskits/tree/openEuler-24.03-LTS-SP5)

### 3.3 问题分析

#### 3.3.1 问题统计

0

#### 3.3.2 遗留问题影响以及规避措施

未发现相关问题

## 4 详细测试结论

### 4.1 功能测试

#### 4.1.1 继承特性测试结论

不涉及继承特性。

#### 4.1.2 新增特性测试结论

以下测试已在 openEuler 24.03 LTS SP5 RC9-2 的 `x86_64` 和 `aarch64` 虚机上分别执行。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | RPM 本地安装与卸载 | 通过 | 安装后核对 RPM 版本 `3.3.13-2.oe2403sp5` 和命令版本 `3.3.13`。卸载后检查 syskits 命令入口和系统命令。 |
| 2 | 基础命令功能 | 通过 | 覆盖文件和目录操作、文本处理、摘要校验、进程和系统信息等核心用例。 |
| 3 | 数据管线功能 | 通过 | 覆盖 `select`、`where`、排序、分组聚合、格式转换、文本和外部命令等核心用例。 |

### 4.2 兼容性测试结论

在 openEuler 24.03 LTS SP5 RC9-2 的 `x86_64` 和 `aarch64` 虚机中，安装 syskits 前后均核对了 `/usr/bin/ls` 和 `/usr/bin/cp` 的 RPM 归属。两套命令均可用，系统命令归属保持为 GNU coreutils。卸载 syskits 后，系统的 `ls` 和 `cp` 继续正常工作，RPM 共存测试通过。

在 CTyunOS 4 25.07 的 `x86_64` 环境中，对源码构建的 syskits 运行基于 openEuler coreutils `9.4-21` 的适配套件。两次默认 `make check` 的既有统计如下。

| 运行身份 | 总计 | PASS | SKIP | FAIL | ERROR |
| --- | ---: | ---: | ---: | ---: | ---: |
| root | 613 | 491 | 122 | 0 | 0 |
| 普通用户 `nobody` | 613 | 506 | 107 | 0 | 0 |

跳过原因包括身份要求、SELinux 或辅助工具等环境条件、耗时用例的默认设置及套件适配。表格照录日志统计。`SKIP` 项不影响已执行范围内的兼容性结论，详细执行方式见 RPM 测试报告的源码自动化测试章节。

### 4.3 DFX专项测试结论

#### 4.3.1 性能测试结论

`tail -n` 输入 2,000,000 行（196,000,000 字节），`head -n` 输入 65,536 行（268,435,456 字节）。每种实现在每种架构上分别测量七轮，取整段管道的耗时中位数。峰值 RSS 通过 `os.wait4()` 读取被测进程的 `ru_maxrss`，取七轮中的最大值。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| --- | --- | --- | --- |
| `tail -n 1000000` | `x86_64` | syskits `0.389003 s`、`106,056 KiB`。GNU coreutils `0.368314 s`、`97,804 KiB`。 | syskits 耗时高约 5.6%，峰值 RSS 高约 8.4%。 |
| `tail -n 1000000` | `aarch64` | syskits `0.322082 s`、`105,016 KiB`。GNU coreutils `0.290281 s`、`97,344 KiB`。 | syskits 耗时高约 11.0%，峰值 RSS 高约 7.9%。 |
| `head -n -32768` | `x86_64` | syskits `0.478115 s`、`141,960 KiB`。GNU coreutils `0.504081 s`、`133,552 KiB`。 | syskits 耗时低约 5.2%，峰值 RSS 高约 6.3%。 |
| `head -n -32768` | `aarch64` | syskits `0.436974 s`、`141,040 KiB`。GNU coreutils `0.384001 s`、`133,088 KiB`。 | syskits 耗时高约 13.8%，峰值 RSS 高约 6.0%。 |

两种架构的 `tail` 均输出最后 1,000,000 行，`head` 均输出前 32,768 行，输出逐字节校验通过。相对同架构 GNU coreutils，耗时最大差异约 13.8%，峰值 RSS 最大差异约 8.4%，均在 15% 的评估范围内，性能测试通过。

#### 4.3.2 可靠性/韧性测试结论

以下五项可靠性用例在 `x86_64` 和 `aarch64` 虚机上分别执行，异常场景下的退出码、错误提示、数据完整性和重试结果均符合预期。

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 输出失败与重试 | 以 `/dev/full` 模拟 `cat` 写出失败，再改用普通文件重试。 | 通过 |
| 文件状态与重试 | `cp` 批量复制部分失败、`mv -T` 目标冲突、`sort` 临时目录不可用。检查失败后的文件状态，修复条件后重试。 | 通过 |
| 管道关闭 | `head` 读取两行后关闭管道，检查 `yes` 是否因 `SIGPIPE` 退出，以及接收的两行是否正确。 | 通过 |

#### 4.3.3 安全测试结论

以下安全用例在 `x86_64` 和 `aarch64` 虚机上分别执行，命令入口权限和普通用户文件读写权限检查均通过。

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| RPM 命令入口权限 | 核对 `/usr/bin/syskits` 的 RPM 归属，确认入口是 `root:root` 所有、权限为 `0755` 的普通文件。 | 通过 |
| 普通用户的文件读写权限 | 以 `nobody` 运行 `cat` 和 `cp`，验证授权读写以及受保护文件的读取和覆盖限制。 | 通过 |

### 4.4 资料测试结论

不涉及

### 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| EulerMaker 构建验证 | `x86_64`，产物 `syskits-3.3.13-2.oe2403sp5.x86_64.rpm` | 通过。 [构建任务](https://eulermaker.openeuler.openatom.cn/package/build-record?osProject=openEuler-24.03-LTS-SP5%3Aeverything&packageName=syskits&jobId=cbs.A41217021013882H9JAJ5TDX) |
| RC9-2 Everything 构建产物 | `aarch64`，产物 `syskits-3.3.13-2.oe2403sp5.aarch64.rpm` | 同一 RC9-2 Everything 批次产物，RPM 下载和安装验证通过。 [aarch64 RPM](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/everything/aarch64/Packages/syskits-3.3.13-2.oe2403sp5.aarch64.rpm) |
| 源码自动化测试 | CTyunOS 上执行 `cargo test --all` | 14,377 项通过，0 项失败，61 项忽略，退出码 0。 |

x86_64 EulerMaker 任务使用 `openEuler-24.03-LTS-SP5` 分支，aarch64 RPM 来自同一 RC9-2 Everything 构建批次。 [x86_64 Everything](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/everything/x86_64/) · [aarch64 Everything](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/rc9-2_openeuler-2026-12-22-06-47-22/everything/aarch64/)

## 5 测试执行

### 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| syskits `3.3.13-2.oe2403sp5` RPM 安装与功能自测（`x86_64`、`aarch64`） | 每种架构 197 | 通过 3 项安装、卸载和共存用例，173 项基础命令用例及 21 项数据管线用例。 | 0 |
| syskits `3.3.13-2.oe2403sp5` RPM DFX 专项自测（`x86_64`、`aarch64`） | 每种架构 9 | 通过性能 2 项、可靠性 5 项和安全 2 项。 | 0 |
| syskits 3.3.13-2 对应源码 | 14,438 | 通过 14,377，失败 0，忽略 61。 | 0 |
| GNU coreutils 适配套件，root 运行 | 613 | PASS 491，SKIP 122，FAIL 0，ERROR 0。 | 0 |
| GNU coreutils 适配套件，普通用户运行 | 613 | PASS 506，SKIP 107，FAIL 0，ERROR 0。 | 0 |

### 5.2 后续测试建议

暂无

## 6 附件

- [syskits 3.3.13-2 RPM 测试报告（PDF）](./syskits%203.3.13-2%20RPM%20测试报告.pdf)
