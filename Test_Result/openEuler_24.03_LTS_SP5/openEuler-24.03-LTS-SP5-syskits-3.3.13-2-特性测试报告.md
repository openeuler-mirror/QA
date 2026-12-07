# openEuler 24.03 LTS SP5 syskits 3.3.13-2 特性测试报告

版权所有 © 2023 openEuler 社区

本文依据 openEuler 社区特性测试报告模板 V1.1（@disnight）编写，采用 CC BY-SA 4.0 许可协议。 [社区测试报告模板](https://atomgit.com/openeuler/QA/blob/master/Test_Result/openEuler%20XX%E7%89%88%E6%9C%ACXX%E7%89%B9%E6%80%A7%E6%B5%8B%E8%AF%95%E6%8A%A5%E5%91%8A%E6%A8%A1%E6%9D%BF.md) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

**修订记录**

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026-11-30 | V1.0 | 整理 syskits 3.3.13-2 的特性测试报告 | 陈浩然 |
| 2026-12-02 | V1.1 | 补充 aarch64 RPM 自测和双架构性能结果 | 陈浩然 |
| 2026-12-04 | V1.2 | 补充兼容性测试结论及 `SKIP` 项说明、双架构性能测试结论。标明资料测试不涉及，精简测试环境说明，补齐问题单统计和后续测试建议。 | 陈浩然 |

**关键词**　syskits、基础系统命令、数据管线、RPM

**摘要**　本报告提供 syskits 3.3.13-2 纳入 openEuler 24.03 LTS Next Everything 的构建验证、`x86_64` 和 `aarch64` 环境的 RPM 功能及 DFX 自测、源码自动化测试和 GNU coreutils 兼容性测试结果。

**缩略语清单**

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| RPM | RPM Package Manager | RPM 软件包管理器及其软件包格式 |
| LTS | Long-Term Support | 长期支持版本 |
| vCPU | Virtual Central Processing Unit | 虚拟机的虚拟处理器 |

## 1 特性概述

syskits 是以 Rust 实现的基础系统命令工具集，提供 `ls`、`cp`、`sort` 等常用命令，也可通过 `syskits data` 进行结构化数据处理。本次将 syskits 3.3.13-2 作为独立 RPM 引入 openEuler 24.03 LTS Next Everything。用户通过 `syskits <子命令>` 调用，系统中的 GNU coreutils 可同时使用。 [社区源码仓库](https://atomgit.com/openeuler/syskits) · [RPM 打包仓库](https://atomgit.com/src-openeuler/syskits) · [Everything 集成 PR #2845](https://atomgit.com/openeuler/release-management/pull/2845)

## 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| `syskits-3.3.13-2.oe2403next.x86_64.rpm`（openEuler 24.03 LTS Next） | 2026-11-29 | 2026-12-02 |
| `syskits-3.3.13-2.oe2403next.aarch64.rpm`（openEuler 24.03 LTS Next） | 2026-12-01 | 2026-12-02 |
| syskits 源码提交 `252777562d34809e3f3fb7fe6b1dc9915bc5cd15`（CTyunOS 4 25.07） | 2026-11-29 | 2026-11-29 |
| GNU 兼容性测试用 syskits 源码提交 `edf7cb54224305574a58fb978efe79369a8b4db1`（CTyunOS 4 25.07） | 2026-11-30 | 2026-11-30 |

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| VMware 虚拟机，AMD Ryzen 7 H 260 w/ Radeon 780M Graphics | `x86_64`，4 vCPU，系统可见内存 7.2 GiB | openEuler RPM 自测环境 |
| QEMU/KVM 虚拟机 | `aarch64`，4 vCPU，配置内存 8 GiB | openEuler RPM 自测环境 |

| 环境项 | 实测信息 |
| --- | --- |
| RPM 自测系统 | openEuler 24.03 (LTS-Next)，覆盖 `x86_64` 和 `aarch64`。 |
| 内核版本 | `6.6.0-176.0.0.156.20261011.fbe8a0a46ab0.oe2403next.x86_64` 和 `6.6.0-176.0.0.156.20261011.fbe8a0a46ab0.oe2403next.aarch64`。 |
| 安装镜像 | 社区日构建批次 `openeuler-2026-10-13-00-44-05`。 [x86_64 ISO](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-Next/openeuler-2026-10-13-00-44-05/ISO/x86_64/openEuler-24.03-LTS-Next-x86_64-dvd.iso) · [aarch64 ISO](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-Next/openeuler-2026-10-13-00-44-05/ISO/aarch64/openEuler-24.03-LTS-Next-aarch64-dvd.iso) |
| RPM 共存测试环境的 GNU coreutils | `coreutils-9.4-24.oe2403next.x86_64` 和 `coreutils-9.4-24.oe2403next.aarch64`。 [aarch64 镜像 RPM 清单](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-Next/openeuler-2026-10-13-00-44-05/ISO/aarch64/openEuler-24.03-LTS-Next-aarch64.rpmlist) |
| 源码自动化测试环境 | CTyunOS 4 25.07，`x86_64`，内核 `6.6.0-0001.ctl4.x86_64`，`rustc 1.88.0`、`cargo 1.88.0` |
| GNU 兼容性套件基线 | openEuler coreutils `9.4-21`，提交 `e89fe97281803a9ad88f4db28a629772c110676f` |

RPM 自测使用 2026-11-29 上午构建的 `x86_64` 和 `aarch64` 样包。源码自动化测试所用源码对应 3.3.13 上游源码包及 3.3.13-2 的六个打包补丁。 [打包 PR #5](https://atomgit.com/src-openeuler/syskits/pull/5)

## 3 测试结论概述

### 3.1 测试整体结论

目标环境的 `x86_64` 和 `aarch64` 均完成本地 RPM 安装、卸载及 GNU coreutils 共存验证。基础命令、数据管线和 DFX 用例的执行记录见附件。EulerMaker 的双架构构建均通过。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 本次为目标 Everything 仓的新增软件包，功能验证见 4.1.2。 |
| 功能测试 | 新增特性测试 | 两种架构均执行了安装、卸载、基础命令和数据管线用例。 |
| 兼容性测试 | 与 GNU coreutils 共存 | 两套 `ls`、`cp` 入口均可使用，系统命令归属保持为 GNU coreutils。 |
| 兼容性测试 | GNU coreutils 适配套件 | root 和普通用户分别运行默认 `make check`，两份日志均记录 0 项失败、0 项错误。统计范围见 4.2。 |
| DFX 专项测试 | 性能测试 | 两种架构的 `tail -n` 和 `head -n` 输出校验均通过。耗时和峰值 RSS 见 4.3.1。 |
| DFX 专项测试 | 可靠性/韧性测试 | 两种架构各执行 5 项故障处理用例，场景见 4.3.2。 |
| DFX 专项测试 | 安全测试 | 两种架构均验证了命令入口权限和普通用户文件读写权限，场景见 4.3.3。 |
| 资料测试 | 不涉及 | 不涉及 |
| 其他测试 | 构建验证与源码自动化测试 | 构建结果见 4.5。 |

### 3.2 约束说明

1. RPM 提供 `/usr/bin/syskits` 和 `/usr/libexec/syskits/` 下的子命令入口。安装卸载使用本地 RPM 验证。SELinux 上下文、`chroot` 和终端相关用例分别需要启用 SELinux、具备相应权限或从交互终端执行。
2. RPM 的许可证字段为 `MulanPSL-2.0`。运行时链接依赖由 `glibc`、`libgcc`、`libacl` 和 `libselinux` 提供。两种架构的目标虚机均在禁用软件仓库后完成本地 RPM 安装，验证了各自环境可满足所需的运行依赖。
3. 构建材料包括 `syskits-v3.3.13.tar.gz`、`vendor.tar.xz`、spec 文件和打包补丁。spec 使用归档中的 Rust 依赖离线构建，Rust 和 Cargo 的构建要求均为 1.88.0 或以上。EulerMaker 验证使用 `openEuler-24.03-LTS-Next:everything` 作为地基工程。 [目标分支打包材料](https://atomgit.com/src-openeuler/syskits/tree/openEuler-24.03-LTS-Next)

### 3.3 问题分析

#### 3.3.1 问题统计

未发现相关问题

#### 3.3.2 遗留问题影响以及规避措施

未发现相关问题

## 4 详细测试结论

### 4.1 功能测试

#### 4.1.1 继承特性测试结论

不涉及继承特性。

#### 4.1.2 新增特性测试结论

以下测试在 openEuler 24.03 LTS Next 的 `x86_64` 和 `aarch64` 虚机上分别执行。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | RPM 本地安装与卸载 | 通过 | 安装后可查询到 RPM 版本 `3.3.13-2.oe2403next`，命令版本为 `3.3.13`。卸载后清理 syskits 命令入口，系统命令仍可使用。 |
| 2 | 基础命令功能 | 已完成核心用例验证 | 覆盖 122 个命令的 173 项用例，涉及文件和目录操作、文本处理、摘要校验、进程和系统信息等。 |
| 3 | 数据管线功能 | 所测核心场景可用 | 共 21 项用例，覆盖 `select`、`where`、排序、分组聚合、格式转换、文本和外部命令。语法错误及 JSON 解析失败分别返回 2 和 1。 |

### 4.2 兼容性测试结论

在 openEuler 24.03 LTS Next 的 `x86_64` 和 `aarch64` 虚机上，安装 syskits 前后，`/usr/bin/ls` 和 `/usr/bin/cp` 均归属当前架构的 GNU coreutils RPM。两套 `cp` 均生成与源文件相同的副本，两套 `ls` 均列出相同文件。卸载 syskits 后，系统的 `ls` 和 `cp` 正常工作。

在 CTyunOS 4 25.07 的 `x86_64` 环境中，对源码构建的 syskits 运行基于 openEuler coreutils `9.4-21` 的适配套件。测试源码与社区合入提交 `252777562d34809e3f3fb7fe6b1dc9915bc5cd15` 的源码树一致。两次均运行适配后的默认 `make check`，普通用户场景复用 root 构建的同一 syskits 二进制。

| 运行身份 | 总计 | PASS | SKIP | FAIL | ERROR |
| --- | ---: | ---: | ---: | ---: | ---: |
| root | 613 | 491 | 122 | 0 | 0 |
| 普通用户 `nobody` | 613 | 506 | 107 | 0 | 0 |

跳过原因包括身份要求、SELinux 或辅助工具等环境条件、耗时用例的默认设置及套件适配。表格照录日志统计。执行方式和日志摘要见详细 RPM 测试报告的源码自动化测试章节。

**兼容性测试结论**　本次兼容性测试通过。两种架构的 syskits RPM 均可与系统 GNU coreutils 共存，适配套件以两种身份运行时均记录 0 项失败、0 项错误。结论基于实际验证的共存行为和命令用例，`SKIP` 项不影响上述已验证范围内的兼容性结论。

### 4.3 DFX专项测试结论

#### 4.3.1 性能测试结论

`tail -n` 输入 2,000,000 行（196,000,000 字节），`head -n` 输入 65,536 行（268,435,456 字节）。每种实现在每种架构上分别测量七轮，取整段管道的耗时中位数。峰值 RSS 通过 `os.wait4()` 读取被测进程的 `ru_maxrss`，取七轮中的最大值。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| --- | --- | --- | --- |
| `tail -n 1000000` | `x86_64` | syskits `0.358283 s`、`105,852 KiB`。GNU coreutils `0.372011 s`、`97,704 KiB`。 | syskits 耗时低约 3.7%，峰值 RSS 高约 8.3%。 |
| `tail -n 1000000` | `aarch64` | syskits `0.274219 s`、`104,956 KiB`。GNU coreutils `0.273680 s`、`97,348 KiB`。 | syskits 耗时高约 0.2%，峰值 RSS 高约 7.8%。 |
| `head -n -32768` | `x86_64` | syskits `0.446381 s`、`141,840 KiB`。GNU coreutils `0.468760 s`、`133,536 KiB`。 | syskits 耗时低约 4.8%，峰值 RSS 高约 6.2%。 |
| `head -n -32768` | `aarch64` | syskits `0.364086 s`、`140,984 KiB`。GNU coreutils `0.374599 s`、`133,092 KiB`。 | syskits 耗时低约 2.8%，峰值 RSS 高约 5.9%。 |

对比以同一架构的 GNU coreutils 为基准。两种架构的 `tail` 均输出最后 1,000,000 行，`head` 均输出前 32,768 行，输出逐字节校验通过。

本次两项用例中，syskits 的耗时中位数和七轮最大峰值 RSS 与同架构 GNU coreutils 的相对差异均在 15% 以内。两种架构的性能测试均通过。

#### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 输出失败与重试 | 以 `/dev/full` 模拟 `cat` 写出失败，再改用普通文件重试。 | 首次退出码为 `1`，提示 `No space left on device`。重试退出码为 `0`，输出校验通过。 |
| 文件状态与重试 | `cp` 批量复制部分失败、`mv -T` 目标冲突、`sort` 临时目录不可用。检查失败后的文件状态，修复条件后重试。 | 对应实测截图见详细 RPM 测试报告第七章用例 02 至 04。 |
| 管道关闭 | `head` 读取两行后关闭管道，检查 `yes` 是否因 `SIGPIPE` 退出，以及接收的两行是否正确。 | 实测截图见详细 RPM 测试报告第七章用例 05。 |

#### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| RPM 命令入口权限 | 核对 `/usr/bin/syskits` 的 RPM 归属，确认入口是 `root:root` 所有、权限为 `0755` 的普通文件。 | 实测截图见详细 RPM 测试报告第六章用例 01。 |
| 普通用户的文件读写权限 | 以 `nobody` 运行 `cat` 和 `cp`，验证授权读写以及受保护文件的读取和覆盖限制。 | 实测截图见详细 RPM 测试报告第六章用例 02。 |

### 4.4 资料测试结论

不涉及

### 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| EulerMaker 构建验证 | `x86_64`，产物 `syskits-3.3.13-2.oe2403next.x86_64.rpm` | 通过。 [构建任务](https://eulermaker.openeuler.openatom.cn/package/build-record?osProject=syskits_24.03_LTS_Next&packageName=syskits&jobId=cbs.A41129215045843K7RLYB5PC) |
| EulerMaker 构建验证 | `aarch64`，产物 `syskits-3.3.13-2.oe2403next.aarch64.rpm` | 通过。 [构建任务](https://eulermaker.openeuler.openatom.cn/package/build-record?osProject=syskits_24.03_LTS_Next&packageName=syskits&jobId=cbs.A41129215042782H6UWUWWLE) |
| 源码自动化测试 | CTyunOS 上执行 `cargo test --all` | 14,377 项通过，0 项失败，61 项忽略，退出码 0。 |

上述 EulerMaker 任务在 3.3.13-2 打包变更合入后于 2026-11-29 晚间完成。默认 Cargo 运行的 61 项忽略包含 51 项文档示例、7 项 `factor` 用例及 `compat_test`、`tac`、`ctengine` 各 1 项，具体原因见附件的源码自动化测试章节。

## 5 测试执行

### 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| syskits `3.3.13-2.oe2403next` RPM 安装与功能自测（`x86_64`、`aarch64`） | 每种架构 197 | 已执行 3 项安装、卸载和共存用例，173 项基础命令用例及 21 项数据管线用例。 | 0 |
| syskits `3.3.13-2.oe2403next` RPM DFX 专项自测（`x86_64`、`aarch64`） | 每种架构 9 | 性能 2 项、可靠性 5 项、安全 2 项。性能输出校验及其余用例的截图记录见 4.3。 | 0 |
| syskits 3.3.13-2 对应源码 | 14,438 | 通过 14,377，失败 0，忽略 61。 | 0 |
| GNU coreutils 适配套件，root 运行 | 613 | PASS 491，SKIP 122，FAIL 0，ERROR 0。 | 0 |
| GNU coreutils 适配套件，普通用户运行 | 613 | PASS 506，SKIP 107，FAIL 0，ERROR 0。 | 0 |

### 5.2 后续测试建议

暂无

## 6 附件

- [syskits 3.3.13-2 RPM 测试报告（PDF）](./syskits%203.3.13-2%20RPM%20测试报告.pdf)
