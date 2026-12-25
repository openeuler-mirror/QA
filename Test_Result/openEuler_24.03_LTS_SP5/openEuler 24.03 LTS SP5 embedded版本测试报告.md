![openEuler ico](../../images/openEuler.png)

版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订版本 | 修改章节 | 修改描述                                          | 作者    |
| ---------- | -------- | -------- | ------------------------------------------------- | ------- |
| 2026/12/25 | 1.0.0    | 全部     | 基于版本测试执行数据输出版本测试报告初稿 | @Elono  |

摘要：

本文主要描述openEuler 24.03 LTS SP5 embedded版本的整体测试过程，详细叙述测试覆盖情况，并通过问题分析对版本整体质量进行评估和总结。

缩略语清单：

| 缩略语      | 英文全名                         | 中文解释                           |
| ----------- | -------------------------------- | ---------------------------------- |
| oEE         | openEuler Embedded               | openEuler 嵌入式发行版             |
| MicRun      | MicRun Container Runtime         | 实时容器运行时（containerd shim）  |
| mugen       | -                                | openEuler 社区用例测试框架         |
| RT          | Real-Time                        | 实时                               |
| PREEMPT_RT  | PREEMPT_RT patch                 | Linux 内核实时抢占补丁             |
| MPI         | Message Passing Interface        | 业界标准通信规范                   |
| cyclictest  | -                                | 内核调度延迟测量工具（rt-tests）   |
| K3s         | K3s                              | 轻量级 Kubernetes 发行版           |
| RTOS        | Real-Time Operating System       | 实时操作系统                       |
| OCI         | Open Container Initiative        | 开放容器倡议（容器镜像与运行时标准） |
| Xen         | Xen Hypervisor                   | Xen 虚拟化底座                     |

# 1   概述

openEuler是一款开源操作系统。当前openEuler内核源于Linux，支持鲲鹏及其它多种处理器，能够充分释放计算芯片的潜能，是由全球开源贡献者构建的高效、稳定、安全的开源操作系统，适用于数据库、大数据、云计算、人工智能等应用场景。

本文主要描述openEuler 24.03 LTS SP5 embedded版本的总体测试活动，按照社区开发模式进行运作，结合社区release-manager团队制定的版本计划规划相应的测试计划及活动。测试报告覆盖新需求（实时容器运行时MicRun、软实时调优）、继承需求的测试执行情况和评估，并结合各类专项测试活动和版本问题单总体情况进行整体的说明和质量评估。

# 2   测试版本说明

openEuler 24.03 LTS SP5 embedded版本基于openEuler 24.03-LTS-Next分支拉出SP5分支，同时构建Linux 5.10与6.6双内核镜像，覆盖aarch64、arm、x86-64三种架构共21款交付镜像，面向嵌入式场景交付实时容器运行时（MicRun）、软实时调优两项嵌入式新特性。发布范围相较24.03 LTS版本主要变动：

1.  新增交付【嵌入式】实时容器运行时（MicRun）特性，交付 qemu-aarch64-micrun-rt-kernel6、kp920-micrun-rt-kernel6 镜像（Linux 6.6内核基线），详情请见[openEuler-24.03-LTS-SP5 release plan](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/release-plan.md)
2.  新增交付【嵌入式】软实时调优特性（kernel6 + PREEMPT_RT）
3.  交付硬件范围扩展：新增ok3568、ok-a40i、phytium（D3000M/S5000C/E2000/D2000/D3000/FT-2000/4系列）等镜像交付
4.  修复bug和cve，软件版本选型升级，详情请见[版本变更说明](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/release-change.yaml)

本版本交付镜像范围（架构 × 硬件 × 镜像）如下：

| 架构    | 硬件                                      | 交付镜像                                                                                     | 内核版本      |
| :------ | :---------------------------------------- | :------------------------------------------------------------------------------------------- | :------------ |
| aarch64 | hieulerpi1                                | hieulerpi1-tiny、hieulerpi1                                                                  | Linux 5.10    |
| aarch64 | kp920                                     | kp920-idustry、kp920-idustry-kernel6、kp920-micrun-rt-kernel6                                | 5.10 / 6.6    |
| aarch64 | qemu-aarch64                              | qemu-aarch64、qemu-aarch64-kernel6、qemu-aarch64-clang、qemu-aarch64-clang-kernel6、qemu-aarch64-micrun-rt-kernel6、oee-docker-image | 5.10 / 6.6 |
| aarch64 | raspberrypi4-64                           | raspberrypi4-64、raspberrypi4-64-kernel6、raspberrypi4-64-clang、raspberrypi4-64-clang-kernel6 | 5.10 / 6.6 |
| aarch64 | ok3588 / ok3568                           | ok3588、ok3568（本版本新增交付）                                                             | Linux 5.10    |
| aarch64 | phytium                                   | phytium（本版本新增交付）                                                                    | Linux 5.10/6.6 |
| arm     | ok-a40i / qemu-arm32                      | ok-a40i（本版本新增交付）、qemu-arm32                                                        | Linux 5.10    |
| x86-64  | x86-64                                    | x86-64                                                                                       | Linux 5.10    |

## 2.1 版本测试计划

openEuler 24.03 LTS SP5 embedded版本按照社区release-manager团队制定的嵌入式版本计划和开发进展，共规划7轮测试（B001~B007），详细的版本信息和测试时间如下表：

| 版本名称         | 转测时间   | 版本定位                             | 测试策略                                       | 测试状态 |
| :--------------- | :--------- | :----------------------------------- | :--------------------------------------------- | :------- |
| [24.03-LTS-SP5.B001](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/8ce150f64ba9febd29473b5e53d5b620faa5edcd?ref=openEuler-24.03-LTS-Next) | 2026/11/20 | 存量基础OS功能转测及新需求测试     | 开启版本测试，对存量功能及新需求特性验证测试     | 已完成   |
| [24.03-LTS-SP5.B002](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/602f4683823717006732bd1ca078ae81fdcde9ea?ref=openEuler-24.03-LTS-Next) | 2026/11/30 | 存量基础OS功能转测以及问题单回归     | 问题单回归                                     | 已完成   |
| [24.03-LTS-SP5.B003](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/1e2e48edaa4d606d8af15dcb47f8fd02b9caf369?ref=openEuler-24.03-LTS-Next) | 2026/12/7  | 问题单回归                           | 问题单回归                                     | 已完成   |
| [24.03-LTS-SP5.B004](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/8adc2952ed248b62f4827ebd4f1d6dcd59aea9cd?ref=openEuler-24.03-LTS-Next) | 2026/12/15 | 同步社区内核修改                     | 存量功能验证测试及问题单回归                    | 已完成   |
| [24.03-LTS-SP5.B005](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/a9e0d283132286dd86527552323a91cf8869f67b?ref=openEuler-24.03-LTS-SP5) | 2026/12/21 | 问题单回归                           | 问题单回归，安全扫描测试，反复重启测试          | 已完成   |
| [24.03-LTS-SP5.B006](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/1c9be1e18e45309940ec4a6a08c2e2c9b8b4e169?ref=openEuler-24.03-LTS-SP5) | 2026/12/22 | 问题单回归                           | 问题单回归                                     | 已完成   |
| [24.03-LTS-SP5.B007](https://gitcode.com/openeuler/yocto-meta-openeuler/commit/c24f9b315cd89e8b544d5e5950c0c71f284ccae2?ref=openEuler-24.03-LTS-SP5) | 2026/12/25 | 问题单回归                           | 问题单回归                                     | 已完成   |

## 2.2 测试硬件信息

测试的硬件环境如下：

| 硬件型号          | 硬件配置信息                                                                        | 重点场景                                   |
| ----------------- | ----------------------------------------------------------------------------------- | ------------------------------------------ |
| 鲲鹏920 kp920     | 框式设备，armv8.2架构，64核，单核心7nm工艺，CPU主频2.6GHz，DDR4内存，SATA 3.0（1块） | 存量功能测试、软实时调优特性、MicRun平台验证 |
| 海鸥派 hieulerpi1 | 4核ARM Cortex-A55，主频1.4GHz，8G内存，4个DDR4颗粒，2个USB口，千兆网卡（5块）       | 存量功能测试                               |
| 树莓派4B          | Broadcom BCM2711，四核 Cortex-A72 (ARM v8) 64位 @ 1.5GHz，DDR 8G内存（5块）          | 存量功能测试、外设分区构建验证、反复重启专项 |
| qemu（仿真）      | qemu仿真由用户决定cpu核心数以及ddr内存大小（qemu-aarch64 / qemu-arm32 系列镜像）    | mugen基础功能、MicRun特性用例                |
| 工控机 x86-64     | 酷睿i7-10510U，8G内存，256G固态硬盘，4个USB口，支持VGA和HDMI显示（2块）             | 存量功能测试                               |
| 飞腾开发板        | D3000M、S5000C、E2000、D2000、D3000、FT-2000/4系列                                  | 本版本新增交付                             |
| ok3588/ok3568/ok-a40i | 国创ok系列开发板                                                                 | 无物料，由外部客户测试                     |

## 2.3 需求清单

openEuler 24.03 LTS SP5版本交付需求列表详情见[openEuler-24.03-LTS-SP5 release plan](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/release-plan.md)，其中本版本（embedded）涉及的交付需求如下：

| no                                                                   | feature                                    | status     | sig          | owner                                                                                                   | 发布方式   | 涉及软件包列表               |
| :------------------------------------------------------------------- | :----------------------------------------- | :--------- | :----------- | :------------------------------------------------------------------------------------------------------ | :--------- | :--------------------------- |
| [2696](https://atomgit.com/openeuler/release-management/issues/2696) | 【openEuler 24.03 LTS SP5】【嵌入式】实时容器运行时（MicRun） | Developing | sig-Embedded | [@wanminghu](https://atomgit.com/wanminghu),[@aixxxx1](https://atomgit.com/aixxxx1) | Everything | mcs,yocto-meta-openeuler     |
| [2698](https://atomgit.com/openeuler/release-management/issues/2698) | 【openEuler 24.03 LTS SP5】【嵌入式】软实时调优 | Developing | sig-Embedded | [@fanglinxu2025](https://atomgit.com/fanglinxu2025)                                                     | Everything | src-kernel,yocto-meta-openeuler |

# 3 版本概要测试结论

openEuler 24.03 LTS SP5 embedded版本整体测试按照嵌入式版本测试计划，共开展7轮测试（B001~B007）：B001开展存量基础OS功能转测（mugen基础功能自动化验证）与新增特性测试（实时容器运行时MicRun、软实时调优）；B002、B003开展问题单回归；B004结合社区内核修改同步开展存量功能验证与问题单回归；B005开展问题单回归、安全扫描测试与反复重启专项测试，期间发现kp920相关镜像启动失败问题（严重级）；B006、B007开展问题单回归，其中B007完成该问题的原用例回归验证。

openEuler 24.03 LTS SP5 embedded版本共发现问题20个（版本测试问题单6个、mcs仓问题单14个），全部经修复、澄清或判定为非问题后回归关闭，遗留问题0个，风险可控，版本整体质量良好。

# 4 版本详细测试结论

openEuler 24.03 LTS SP5 embedded版本详细测试内容包括：

1、完成基础OS质量保障，对交付镜像开展mugen基础功能自动化验证（qemu-aarch64），B001轮次发现的问题经修复后于B004轮次回归通过，问题发布前闭环；

2、完成新增特性测试：实时容器运行时（MicRun）共设计25个测试用例，软实时调优共设计14个测试用例，发现问题均已修复/澄清并经B005回归验证关闭，测试较充分，质量良好；

3、完成专项测试：安全扫描测试、反复重启专项测试（树莓派4B单板连续复位100次全部成功），测试正常；B005期间发现kp920相关镜像启动失败问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)，严重级），经修复后于B007原用例回归通过，问题发布前闭环；

4、版本交付的21款镜像（aarch64/arm/x86-64三架构、Linux 5.10与6.6双内核基线）按交付范围完成验证。

## 4.1   特性测试结论

### 4.1.1   继承特性评价

对版本交付的继承特性进行评价，用表格形式评价，包括特性列表（与特性清单保持一致）、验证质量评估：

| 序号 | 组件/特性名称              | 测试重点                                                              | 质量评估 | 备注                                                       |
| ---- | -------------------------- | --------------------------------------------------------------------- | :------: | ---------------------------------------------------------- |
| 1    | 基础OS功能（mugen）        | 使用openEuler社区mugen测试框架对交付镜像进行基础功能自动化验证（qemu-aarch64） | <font color=green>█</font> | B001执行发现问题，B004回归mugen全量通过                      |
| 2    | 嵌入式AI框架（MindSpore Lite） | qemu-aarch64环境MindSpore Lite推理功能（ms-demo-class）验证        | <font color=green>█</font> | B001发现推理报错问题（[issue 2](https://gitcode.com/Elono/openEuler-Embedded-test/issues/2)），B002原用例回归通过           |
| 3    | epkg                       | qemu-aarch64环境epkg包管理查询功能验证                                | <font color=green>█</font> | B001发现list查询结果有误（[issue 3](https://gitcode.com/Elono/openEuler-Embedded-test/issues/3)），B002原用例回归通过       |
| 4    | XEN                        | qemu-aarch64包含xen特性镜像构建                                       | <font color=green>█</font> | B001构建失败（[issue 4](https://gitcode.com/Elono/openEuler-Embedded-test/issues/4)），经澄清为非问题关闭                   |
| 5    | 外设分区（树莓派）         | raspberrypi4-64带peripheral_partition特性镜像构建                     | <font color=green>█</font> | B001构建失败（[issue 6](https://gitcode.com/Elono/openEuler-Embedded-test/issues/6)），B003原用例回归通过                   |
| 6    | 单Jailhouse                | 编译带Jailhouse特性镜像并启动，Jailhouse Cell加载验证                  | <font color=green>█</font> | 未发现问题                                                  |
| 7    | 分布式软总线               | 软总线特性镜像构建及设备发现、组网、连接与传输功能验证                 | <font color=green>█</font> | 未发现问题                                                  |
| 8    | 图形化（HMI）              | 树莓派带HMI特性镜像构建与图形界面功能验证                              | <font color=green>█</font> | 未发现问题                                                  |
| 9    | Mica与Jailhouse            | 树莓派Jailhouse环境下Mica跨OS服务（GDB Stub调试）验证                  | <font color=green>█</font> | 未发现问题                                                  |
| 10   | iSula                      | qemu-aarch64环境iSula容器镜像构建与执行验证                           | <font color=green>█</font> | 未发现问题                                                  |
| 11   | 树莓派蓝牙配置（树莓派）   | 树莓派蓝牙设备启动与配置功能验证                                       | <font color=green>█</font> | 未发现问题                                                  |
| 12   | OEbridge                   | OEbridge镜像构建与执行验证                                             | <font color=green>█</font> | 未发现问题                                                  |
| 13   | ZVM                        | qemu-aarch64带ZVM特性镜像构建与执行验证                               | <font color=green>█</font> | 未发现问题                                                  |
| 14   | Rust支持                   | Rust工具链支持及Rust项目构建验证                                       | <font color=green>█</font> | 未发现问题                                                  |

<font color=red>●</font>： 表示特性不稳定，风险高

<font color=blue>▲</font>： 表示特性基本可用，或遗留少量问题

<font color=green>█</font>： 表示特性质量良好

### 4.1.2   新需求评价

| 需求编号                                                                   | 需求标题                                    | 测试覆盖情况     | 质量评估 |
| :------------------------------------------------------------------- | :----------------------------------------- | :--------- | :------------------------- |
| [2696](https://atomgit.com/openeuler/release-management/issues/2696) | 【嵌入式】实时容器运行时（MicRun） |  MicRun实时容器运行时特性共设计25个测试用例，B001执行25个（通过16、失败9），测试过程录入问题单15个（mcs仓[issue 47](https://atomgit.com/openeuler/mcs/issues/47)–[60](https://atomgit.com/openeuler/mcs/issues/60)、[62](https://atomgit.com/openeuler/mcs/issues/62)及[issue 5](https://gitcode.com/Elono/openEuler-Embedded-test/issues/5)，其中严重3、主要11、次要1）；主要覆盖基础性检查、接口测试、功能场景测试、特性耦合、可靠/可用性、安全性、韧性与兼容性（UniProton/Zephyr）测试及资料测试；缺陷类问题经修复、其余经澄清为设计内行为或非问题后，于B005回归轮次受问题影响的9个用例回归全部通过、15个问题单全部关闭，无遗留风险，整体质量良好    | <font color=green>█</font> |
| [2698](https://atomgit.com/openeuler/release-management/issues/2698) | 【嵌入式】软实时调优 |  B001特性测试共计执行14个测试用例，主要覆盖基础性检查、cyclictest 9场景45轮内核调度延迟测试、emt MPI应用周期实时性测试及资料测试，用例全部通过，未发现问题单；性能方面，cyclictest各压力场景5轮平均延迟均满足验收阈值（空载场景平均调度延迟2.113us、最坏4.05us），MPI应用平均端到端步长44-45us（<50us）、稳态业务抖动7-8us（<10us）、稳态零超期，深度隔离与干扰控制效果经反向验证有效；挑战值<5us未达到已列入后续测试建议。B005在RT软实时性能测试复核期间发现kp920相关镜像启动失败问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)，严重级），经修复后于B007原用例回归通过，无遗留风险，整体质量良好   | <font color=green>█</font> |

<font color=red>●</font>： 表示特性不稳定，风险高

<font color=blue>▲</font>： 表示特性基本可用，或遗留少量问题

<font color=green>█</font>： 表示特性质量良好

## 4.2   兼容性测试结论

本版本不涉及兼容性测试。

本版本为嵌入式版本，交付镜像按单板形态烧写部署，均采用断电烧写方式交付，不涉及跨版本升级场景；版本测试活动聚焦存量功能、新需求特性（MicRun、软实时调优）与专项测试（安全扫描、反复重启），未规划南向/北向/虚机等兼容性测试项。涉及 UniProton/Zephyr RTOS 工作负载的兼容性验证已作为 MicRun 特性测试的组成部分，在 4.1.2 新需求评价中体现。

## 4.3   专项测试结论

### 4.3.1 安全测试

按B005版本测试策略开展安全扫描测试，扫描发现的待澄清项均经开发澄清并审视，无影响发布的遗留问题，整体风险可控。

### 4.3.2 可靠性测试

| 测试类型   | 测试内容                                                       | 测试结果  |
| ---------- | -------------------------------------------------------------- | --------- |
| 反复重启   | 树莓派4B单板反复重启专项测试（连续复位100次，SSH自动登录下发reboot并探测重新上线） | 通过：计划复位100次，已尝试100次，复位成功100次、失败0次，单板均正常重新上线 |

### 4.3.3 性能测试

软实时调优特性性能测试在Kunpeng 920（kernel6软实时镜像，Linux 6.6.0-openeuler SMP PREEMPT_RT）上完成，cyclictest与MPI测试在同一台设备执行：

| 指标大项             | 指标小项                                 | 指标值                                                                                       | 测试结果                                       |
| -------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| 软实时补丁           | PREEMPT_RT 启用                          | 6.6.0-openeuler，SMP PREEMPT_RT                                                              | 满足                                           |
| 深度隔离、干扰控制   | isolcpus / nohz_full / rcu_nocbs / irqaffinity / workqueue 等 | 32项核心配置审计 0 FAIL                                                        | 满足                                           |
| 系统时延优化         | 空载调度延迟及压力下增幅                 | 空载平均2.113us / 最坏4.050us；未绑核内存90%-100%、IO 10%-50%压力下平均增幅+0.3%~+3.5%       | 满足（作为优化效果支撑证据）                   |
| 业务抖动（基本目标） | <10us                                    | 稳态轮次（3-5轮）TOT MaxDiff 7-8us                                                           | 稳态满足                                       |
| 业务抖动（挑战目标） | <5us                                     | 稳态最坏 TOT MaxDiff 8us                                                                     | 未达到（差距约2-3us，已列入后续优化建议）      |
| 端到端步长           | <50us（单步完成本周期仿真）              | MPI应用平均44-45us（余量10-12%）、稳态最坏51us、稳态零超期                                   | 满足（平均口径；最坏单步临界超出样本约0.009%） |

### 4.3.4 资料测试

| **手册名称**                  | **测试内容**                                                       | **测试结论** |
| ----------------------------- | ------------------------------------------------------------------ | ------------ |
| 《openEuler Embedded 在线手册》 | 准确性、一致性、完整性、可执行性测试                                | 检视通过     |

新增特性配套资料检视情况：

| **资料名称**                                                               | **测试内容**                    | **测试结论** |
| -------------------------------------------------------------------------- | -------------------------------- | ------------ |
| 软实时特性文档（特性概述、PREEMPT_RT使能与深度隔离内核配置说明、启动参数指导、软实时镜像构建方法） | 资料正确性检查（与实测行为一致） | 通过         |
| rt_container 实时容器特性文档                                               | 资料正确性检查                   | 通过         |
| mcs仓docs/user/lifecycle-semantics.md、docs/user/annotations.md（随问题澄清新增） | 资料补充验证                     | 通过         |

# 5   问题单统计

openEuler 24.03 LTS SP5 embedded版本共发现问题20个（版本测试问题单6个、mcs仓问题单14个），均已修复、澄清或判定为非问题并经回归验证关闭，遗留问题0个。

## 5.1   问题级别统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | :------: | :--: | :--: | :--: | :----: |
| 数目   | 20       | 5    | 14   | 1    | 0      |
| 百分比 | 100%     | 25.0% | 70.0% | 5.0% | 0%     |

## 5.2   问题按测试阶段统计

| 测试阶段             | 发现问题数 | 说明                                                       |
| -------------------- | :--------: | ---------------------------------------------------------- |
| 24.03-LTS-SP5.B001   | 19         | 存量基础OS功能测试及新需求特性测试（MicRun）阶段           |
| 24.03-LTS-SP5.B002   | 0          | 问题单回归                                                 |
| 24.03-LTS-SP5.B003   | 0          | 问题单回归                                                 |
| 24.03-LTS-SP5.B004   | 0          | 存量功能验证及问题单回归                                   |
| 24.03-LTS-SP5.B005   | 1          | 问题单回归、安全扫描测试、反复重启专项测试，发现kp920相关镜像启动失败问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)，严重级） |
| 24.03-LTS-SP5.B006   | 0          | 问题单回归                                                 |
| 24.03-LTS-SP5.B007   | 0          | 问题单回归（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)原用例回归通过）                        |
| 合计                 | 20         |                                                            |

1. B001为存量基础OS功能转测与新需求特性（实时容器运行时MicRun、软实时调优）测试阶段，其中存量功能测试聚焦MindSpore Lite、epkg、XEN、外设分区等基础问题（4个），MicRun特性测试聚焦实时容器运行时功能问题（15个）；

2. B002、B003、B005为问题单回归轮次，分别完成MindSpore Lite与epkg问题（B002）、外设分区构建问题（B003）、MicRun特性全部问题（B005）的原用例回归；

3. B004结合社区内核修改同步完成存量功能验证与问题单回归；

4. B005在问题单回归、安全扫描与反复重启专项测试期间发现kp920相关镜像启动失败问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)，严重级），经修复后于B007原用例回归通过；B006、B007为问题单回归收尾轮次；

5. 版本测试发现问题经修复/澄清后全部闭环，除B005发现的单点问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)）外，回归轮次无其他新增问题，整体呈收敛趋势，版本在发布前具备发布条件。

## 5.3   已解决问题列表

| 问题单 | 问题描述 | 问题级别 | 问题发现活动 | 发现版本 | 回归版本 | 回归策略 | 回归结论 |
| ---------- | -------- | -------- | ------------ | -------- | -------- | -------- | -------- |
| [issue 2](https://gitcode.com/Elono/openEuler-Embedded-test/issues/2) | 【MindSpore Lite】qemu-aarch64环境MindSpore Lite测试，ms-demo-class执行推理报错失败 | 主要 | 版本测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B002 | 原用例回归 | 回归通过 |
| [issue 3](https://gitcode.com/Elono/openEuler-Embedded-test/issues/3) | 【epkg】qemu-aarch64环境epkg list --installed/--available的查询结果有误 | 主要 | 版本测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B002 | 原用例回归 | 回归通过 |
| [issue 4](https://gitcode.com/Elono/openEuler-Embedded-test/issues/4) | 【xen】构建qemu-aarch64包含xen特性镜像失败 | 主要 | 版本测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 非问题关闭 |
| [issue 5](https://gitcode.com/Elono/openEuler-Embedded-test/issues/5) | 【micrun】创建micrun容器后，kill -9 shim进程 PID，有进程残留；/proc/\<pid\>/cmdline 与 /proc/\<pid\>/environ接口缺失 | 主要 | 版本测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 回归通过 |
| [issue 6](https://gitcode.com/Elono/openEuler-Embedded-test/issues/6) | 【外设分区】构建raspberrypi4-64带peripheral_partition特性失败 | 严重 | 版本测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B003 | 原用例回归 | 回归通过 |
| [issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7) | 【RT软实时性能测试】kp920相关镜像启动失败 | 严重 | 版本测试 | 24.03-LTS-SP5.B005 | 24.03-LTS-SP5.B007 | 原用例回归 | 回归通过 |
| [issue 47](https://atomgit.com/openeuler/mcs/issues/47) | ctr attach 连接后 detach，容器状态不是 running（ctr task ls 无显示、nerdctl ps -a 显示 Created） | 严重 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 回归通过 |
| [issue 48](https://atomgit.com/openeuler/mcs/issues/48) | ctr attach 连接后发送 Ctrl+C 执行 interrupt 操作，容器状态显示 Created | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 49](https://atomgit.com/openeuler/mcs/issues/49) | 用不匹配的 firmware_hash 注解创建容器可创建成功，start 时才报错（预期 create 时报错） | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 50](https://atomgit.com/openeuler/mcs/issues/50) | 使用注解 max_vcpu_num=2 创建并启动容器，xl list VCPUs 列仍为 1 | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 51](https://atomgit.com/openeuler/mcs/issues/51) | 使用注解 min_memory_mb=\<大于宿主总内存\> 创建并启动容器，报错信息不明确，显示 unknown | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 53](https://atomgit.com/openeuler/mcs/issues/53) | 对 running 状态容器再次执行 start，报错 already exists | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 54](https://atomgit.com/openeuler/mcs/issues/54) | nerdctl ps 查看容器时，CONTAINER ID 字段仅显示 12 字符 | 次要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 55](https://atomgit.com/openeuler/mcs/issues/55) | 启动 zephyr 容器卡住 60 秒后失败，报 rpmsg tty 超时 | 严重 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 回归通过 |
| [issue 56](https://atomgit.com/openeuler/mcs/issues/56) | auto_close=false 启动 zephyr 容器，约 1 分钟后 xen 域被清理 | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 57](https://atomgit.com/openeuler/mcs/issues/57) | zephyr 容器 rpmsg 超时后 xen 域已清理，但 containerd 查询 task 仍为 RUNNING | 严重 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 回归通过 |
| [issue 58](https://atomgit.com/openeuler/mcs/issues/58) | ctr task delete 输出警告：task exit with non-zero exit code 137 | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 59](https://atomgit.com/openeuler/mcs/issues/59) | kill 信号停止容器后删除，存在 shim 进程短时间残留 | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 60](https://atomgit.com/openeuler/mcs/issues/60) | runtime.json 设为只读时，容器操作直接报错 | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 澄清关闭（已补充资料） |
| [issue 62](https://atomgit.com/openeuler/mcs/issues/62) | qemu 构建失败（经确认系 yocto-meta-openeuler 更改导致，非 MicRun 问题） | 主要 | 新需求特性测试 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | 原用例回归 | 已恢复关闭 |

# 6   版本测试过程评估

## 6.1 问题单分析

本次版本测试从B001到B007，问题整体呈收敛趋势，符合质量预期，风险可控。B001集中发现问题19个：存量基础OS功能测试阶段4个（MindSpore Lite推理报错、epkg查询结果有误、XEN镜像构建失败、树莓派外设分区镜像构建失败），MicRun新需求特性测试阶段15个（实时容器接口、生命周期、Zephyr兼容、可靠性与残留清理等）。B005在专项测试与回归期间发现kp920相关镜像启动失败问题1个（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)，严重级，影响RT软实时性能测试）。全部问题经修复、澄清或判定为非问题后，分别于B002（2个）、B003（1个）、B005（16个）、B007（1个）完成原用例回归关闭。

各阶段问题分析：

1. 存量功能问题集中在镜像构建与基础组件功能（MindSpore Lite、epkg、XEN、外设分区），无系统级阻塞问题，回归后全部通过；

2. MicRun特性问题中3个严重问题（[issue 47](https://atomgit.com/openeuler/mcs/issues/47) attach/auto-close误杀、[issue 55](https://atomgit.com/openeuler/mcs/issues/55) Zephyr镜像板选择错误、[issue 57](https://atomgit.com/openeuler/mcs/issues/57) task状态未回写）均为真实缺陷且已修复回归，其余为containerd生态语义澄清类，已补充资料闭环；

3. 软实时调优特性B001执行14个用例未发现问题单；B005发现的kp920相关镜像启动失败问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)）经修复后于B007原用例回归通过；

4. 反复重启专项测试（100次复位）未发现产品问题。

## 6.2 版本测试迭代基线

| 迭代版本             | 测试项               | 测试子项                                                       |
| -------------------- | -------------------- | -------------------------------------------------------------- |
| 24.03-LTS-SP5.B001   | 存量基础OS功能测试   | qemu-aarch64 mugen基础功能自动化测试                           |
| 24.03-LTS-SP5.B001   | 新需求特性测试       | MicRun实时容器运行时（25用例，qemu-aarch64-micrun-rt-kernel6） |
| 24.03-LTS-SP5.B001   | 新需求特性测试       | 软实时调优（14用例，Kunpeng 920 kernel6软实时镜像）            |
| 24.03-LTS-SP5.B002   | 问题单回归           | MindSpore Lite、epkg问题原用例回归                             |
| 24.03-LTS-SP5.B003   | 问题单回归           | 树莓派外设分区构建问题原用例回归                               |
| 24.03-LTS-SP5.B004   | 存量功能验证及问题单回归 | 社区内核修改同步验证、qemu-aarch64 mugen回归（全量通过）   |
| 24.03-LTS-SP5.B005   | 问题单回归           | MicRun特性受问题影响的9个用例回归（全部通过）                  |
| 24.03-LTS-SP5.B005   | 安全扫描测试         | 版本安全扫描                                                   |
| 24.03-LTS-SP5.B005   | 反复重启专项         | 树莓派4B反复重启100次专项测试                                  |
| 24.03-LTS-SP5.B005   | RT软实时性能测试     | kp920相关镜像启动失败问题（[issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)）                           |
| 24.03-LTS-SP5.B006   | 问题单回归           | 问题单回归                                                     |
| 24.03-LTS-SP5.B007   | 问题单回归           | [issue 7](https://gitcode.com/Elono/openEuler-Embedded-test/issues/7)原用例回归（回归通过）                                  |

# 7   附件

## 遗留问题列表

本版本无遗留问题，版本测试发现的问题单均已修复/澄清并经回归验证关闭。

## 特性测试报告索引

本报告4.1.2、4.3等章节的特性测试数据参考如下特性测试报告：

- 《openEuler-24.03-LTS-SP5软实时调优测试报告》
- 《openEuler-24.03-LTS-SP5实时容器运行时测试报告》
