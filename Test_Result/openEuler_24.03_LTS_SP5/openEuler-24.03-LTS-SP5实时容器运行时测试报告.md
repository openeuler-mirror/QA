![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对本文档的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/22 | V1.0 | 基于 24.03-LTS-SP5.B001 特性测试与 B005 问题回归结果，整合问题单创建特性测试报告 | @Elono |


关键词： MicRun；实时容器；实时容器运行时；containerd；K3s；RuntimeClass；Xen

摘要：本报告汇总 openEuler 24.03-LTS-SP5 实时容器运行时（MicRun）特性的测试执行情况。版本共设计 25 个测试用例，B001 执行 25 个（通过 16、失败 9），测试过程录入问题单 15 个；问题修复、澄清后经 B005 回归验证全部关闭，无遗留问题，功能整体质量基本良好。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| MicRun | MicRun Container Runtime | openEuler Embedded 实时容器运行时（containerd shim，经 Xen 虚拟化承载 RTOS 负载） |
| K3s | K3s | 轻量级 Kubernetes 发行版 |
| RTOS | Real-Time Operating System | 实时操作系统 |
| RuntimeClass | Runtime Class | Kubernetes 运行时类，用于指定 Pod 所使用的容器运行时 |
| OCI | Open Container Initiative | 开放容器倡议（容器镜像与运行时标准） |

# 1     特性概述

MicRun 是 openEuler 提供的实时容器运行时（被测组件 mcs/micrun），以 containerd 插件（shim，runtime_type 为 io.containerd.mica.v2）形态工作，基于 Xen 虚拟化将 UniProton、Zephyr 等 RTOS 实时操作系统作为容器工作负载运行。该特性在 openEuler-24.03-LTS-SP5 版本以 qemu-aarch64-micrun-rt-kernel6、kp920-micrun-rt-kernel6 镜像交付（Linux 6.6 内核基线），面向需要实时性能的业务场景提供实时容器编排能力。特性提供的基本能力包括：

1. 运行时环境：与 containerd 集成注册 MicRun 运行时（handler=micrun）、mica 状态查询、Xen 底座（Domain-0）、运行时调试开关（org.openeuler.micrun.runtime.debug，日志输出至 containerd journal）；
2. 容器接口：ctr run 创建（正向/反向）、ctr task kill 信号处理、ctr container delete 删除、ctr attach 交互（detach/interrupt/EOF 语义与 auto_close 超时自动停止）、kubectl attach 经 API server → kubelet → MicRun 集群链路交互；
3. 注解配置：org.openeuler.micrun.* 注解透传，含 os 白名单（uniproton/zephyr）、firmware_path/firmware_hash、底座配置（pedestal）、资源配置（min_memory_mb、max_vcpu_num）及 OCI 资源字段映射；
4. 生命周期与镜像：create→start→stop→delete 全流程 task 与 Xen 域状态双面一致、mica-image-builder 镜像导入自动解析固件与配置；
5. K3s 云边协同：注册 RuntimeClass 后以 Pod 方式（runtimeClassName: micrun，stdin: true、tty: false）在边侧节点调度 RTOS 工作负载（四重断言：phase=Running 且 restartCount=0、ctr task RUNNING、xl list 存在同 ID Xen 域），删除 Pod 后边侧 task 与 Xen 域同步清理并具备 fallback 强制清理路径；
6. 可靠性与安全：micad 守护进程 destroyLingeringDomain 清理残留域、shim 重启恢复、并发操作一致性；StripHostPathConfig 对路径类注解做穿越防护，路径仅在容器 rootfs 内解析。

# 2     特性测试信息

本特性在 openEuler-24.03-LTS-SP5 版本共开展两轮测试：B001 特性测试（全量用例执行）与 B005 问题单回归。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| 24.03-LTS-SP5.B001 | 2026-11-20 | 2026-12-12 |
| 24.03-LTS-SP5.B005 | 2026-12-21 | 2026-12-22 |

各轮次源码清单：

* 24.03-LTS-SP5.B001：https://gitcode.com/openeuler/yocto-meta-openeuler/commit/8ce150f64ba9febd29473b5e53d5b620faa5edcd
* 24.03-LTS-SP5.B005：https://gitcode.com/openeuler/yocto-meta-openeuler/commit/a9e0d283132286dd86527552323a91cf8869f67b?ref=openEuler-24.03-LTS-SP5

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| 边侧节点：qemu-aarch64（QEMU 仿真） | aarch64 仿真节点，tap+usernet 双网卡（tap 侧 192.168.7.2）；运行 openEuler Embedded、K3s agent、containerd + MicRun shim、Xen（Domain-0：4 VCPU、1536MB 内存） | 仿真平台；使用 qemu-aarch64-micrun-rt-kernel6 镜像（Linux 6.6 内核基线）执行特性用例 |
| 云侧集群：宿主机上的 K3s server 容器 | K3s server 运行于宿主机 Docker 容器，macvlan 接入测试网络 192.168.7.0/24（IP 192.168.7.10） | 云边协同形态 |
| RTOS 工作负载镜像 | docker.io/local/mica-uniproton-app:xen-arm64-0.1（UniProton） | 经 MicRun 以 Xen 虚拟化方式运行；参考[快速入门](https://atomgit.com/openeuler/mcs/blob/master/micrun/docs/quick-start.md)制作 |
| kp920 | 框式设备，armv8.2 架构，64 核，单核心 7nm 工艺，CPU 主频 2.6GHz，DDR4 内存，SATA 3.0 | 版本交付 kp920-micrun-rt-kernel6 镜像对应的物理单板形态；特性用例验证以 qemu-aarch64 仿真环境执行 |

# 3     测试结论概述

## 3.1   测试整体结论

MicRun 实时容器运行时特性共设计 25 个测试用例，B001 执行 25 个（通过 16、失败 9），测试过程录入问题单 15 个；缺陷类问题经修复、其余经澄清为设计内行为或非问题后，于 B005 回归验证全部通过、问题单全部关闭，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 不涉及（本特性为本版本交付的新增特性） |
| 功能测试 | 新增特性测试 | 部分通过：25 个用例首次执行通过 16、失败 9，问题修复后 B005 回归全部通过，问题收敛 |
| 兼容性测试 | RTOS 兼容性测试 | UniProton、Zephyr 兼容性良好，功能表现符合预期 |
| DFX专项测试 | 性能测试 | 本轮未覆盖 |
| DFX专项测试 | 可靠性/韧性测试 | 发现问题若干（issue 5、57、59、60 等），真实缺陷修复后回归通过，其余经澄清关闭 |
| DFX专项测试 | 安全测试 | 通过（路径穿越防护验证通过） |
| 资料测试 | 资料测试 | 通过（rt_container 特性文档检查通过） |
| 其他测试 | 其他测试 | 无 |

## 3.2   约束说明

1. 特性依赖 Xen 底座（Domain-0）与 containerd 运行环境，本版本通过 qemu-aarch64-micrun-rt-kernel6、kp920-micrun-rt-kernel6 镜像交付（Linux 6.6 内核基线），需使用对应镜像部署；
2. auto_close 默认开启（30 秒超时自动回收），需保持容器持续运行时应设置注解 auto_close=false 或 auto_close_timeout=0（issue 47 澄清）；
3. 普通终端下 ctr task attach 的 Ctrl+C 会被终端 ISIG 转为 SIGINT 发给 attach 客户端进程，中断容器应使用 ctr task kill -s INT、nerdctl stop 或容器内 exit（issue 48 澄清）；
4. firmware_hash 注解校验发生在 task start 阶段（ctr container create 为 containerd 纯元数据操作），create 成功不代表固件校验通过（issue 49 澄清）；
5. max_vcpu_num 语义为 vCPU 上限，xl list 短格式 VCPUs 列显示当前在线 vCPU 数，验证注解生效需以 xl list -l 域配置为准（issue 50 澄清）；
6. micad 对 start 失败的控制应答仅返回固定标记 MICA-FAILED，真实原因写入边侧 syslog，排障需在边侧执行 journalctl -u micad（issue 51 澄清）；
7. runtime.json 为运行时核心配置，MicRun 工作目录需具备读写权限（issue 60 澄清）；
8. ctr task delete 后 shim 进程存在约 5 秒收尾窗口，随后自行退出，无永久残留（issue 59 澄清）；
9. 特性在 openEuler 社区范围内依赖自闭环（mcs/micrun、containerd、Xen、K3s 均可公开获得），无需二进制例外。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

无遗留问题。版本测试累计录入的 15 个问题单已全部修复、澄清或判定为设计内行为，并经 24.03-LTS-SP5.B005 回归验证关闭，问题明细及规避措施见附件A。

### 3.3.2 问题统计

版本测试共录入问题单 15 个（mcs 仓 issue 47–60、62，openEuler-Embedded-test 仓 issue 5）。级别按问题对用例判定的影响归类，具体以社区 issue 跟踪为准：

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 15        | 3    | 11   | 1    | 0      |
| 百分比 | 100%     | 20.0%   | 73.3%  | 6.7%  | 0%     |

### 3.3.3 问题详情

| 序号 | 问题单号 | 问题描述 | 问题级别 | 发现版本 | 回归版本 | 当前状态 |
| ---- | -------- | -------- | -------- | -------- | -------- | -------- |
| 1 | [issue 47](https://atomgit.com/openeuler/mcs/issues/47) | ctr attach 连接后 detach，容器状态不是 running（ctr task ls 无显示、nerdctl ps -a 显示 Created） | 严重 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已回归） |
| 2 | [issue 48](https://atomgit.com/openeuler/mcs/issues/48) | ctr attach 连接后发送 Ctrl+C 执行 interrupt 操作，容器状态显示 Created | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 3 | [issue 49](https://atomgit.com/openeuler/mcs/issues/49) | 用不匹配的 firmware_hash 注解创建容器可创建成功，start 时才报错（预期 create 时报错） | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 4 | [issue 50](https://atomgit.com/openeuler/mcs/issues/50) | 使用注解 max_vcpu_num=2 创建并启动容器，xl list VCPUs 列仍为 1 | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 5 | [issue 51](https://atomgit.com/openeuler/mcs/issues/51) | 使用注解 min_memory_mb=<大于宿主总内存> 创建并启动容器，报错信息不明确，显示 unknown | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 6 | [issue 53](https://atomgit.com/openeuler/mcs/issues/53) | 对 running 状态容器再次执行 start，报错 already exists | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 7 | [issue 54](https://atomgit.com/openeuler/mcs/issues/54) | nerdctl ps 查看容器时，CONTAINER ID 字段仅显示 12 字符 | 次要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 8 | [issue 55](https://atomgit.com/openeuler/mcs/issues/55) | 启动 zephyr 容器卡住 60 秒后失败，报 rpmsg tty 超时 | 严重 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已回归） |
| 9 | [issue 56](https://atomgit.com/openeuler/mcs/issues/56) | auto_close=false 启动 zephyr 容器，约 1 分钟后 xen 域被清理 | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 10 | [issue 57](https://atomgit.com/openeuler/mcs/issues/57) | zephyr 容器 rpmsg 超时后 xen 域已清理，但 containerd 查询 task 仍为 RUNNING | 严重 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已回归） |
| 11 | [issue 58](https://atomgit.com/openeuler/mcs/issues/58) | ctr task delete 输出警告：task exit with non-zero exit code 137 | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 12 | [issue 59](https://atomgit.com/openeuler/mcs/issues/59) | kill 信号停止容器后删除，存在 shim 进程短时间残留 | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 13 | [issue 60](https://atomgit.com/openeuler/mcs/issues/60) | runtime.json 设为只读时，容器操作直接报错 | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已补充资料） |
| 14 | [issue 62](https://atomgit.com/openeuler/mcs/issues/62) | qemu 构建失败（经确认系 yocto-meta-openeuler 更改导致，非 MicRun 问题） | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已恢复） |
| 15 | [issue 5](https://gitcode.com/Elono/openEuler-Embedded-test/issues/5) | 创建 micrun 容器后，kill -9 shim 进程 PID，有进程残留；/proc/\<pid\>/cmdline 与 /proc/\<pid\>/environ 接口缺失 | 主要 | 24.03-LTS-SP5.B001 | 24.03-LTS-SP5.B005 | Close（已回归） |

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

不涉及。MicRun 实时容器运行时为本版本交付的新增特性，无继承特性测试。

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | MicRun 运行时基础能力（运行时注册环境就绪、containerd 配置与权限、调试开关） | <font color=green>■</font> | 3/3 用例通过 |
| 2 | MicRun ctr 容器接口（ctr run 创建、task kill 信号、container delete、注解消费、底座配置注解） | <font color=green>■</font> | 5/5 用例通过 |
| 3 | MicRun attach 交互与生命周期语义（ctr attach detach/interrupt 语义、auto-close 超时、attach 应答判据） | <font color=blue>▲</font> | 挖掘问题两个 issue 47、48 |
| 4 | MicRun 容器生命周期与镜像解析（create→start→stop→delete 状态一致性、OCI 镜像导入解析） | <font color=green>■</font> | 2/2 用例通过；issue 49 经澄清为 containerd 架构行为（校验时机在 task start），已补充资料 |
| 5 | MicRun 资源配置与映射（min_memory_mb、max_vcpu_num、OCI 资源字段） | <font color=blue>▲</font> | 已挖掘 issue 50、51 |
| 6 | MicRun K3s 云边协同（kubectl attach 集群链路、RuntimeClass 注册与 Pod 调度、Pod 删除同步清理、注解路径穿越防护） | <font color=green>■</font> | 4 用例 16 步骤全部通过，无新增缺陷 |
| 7 | micad 守护与残留清理（destroyLingeringDomain） | <font color=blue>▲</font> | kill -9 shim 场景挖掘 issue 59（shim 约 5 秒收尾窗口，属设计内行为）与 issue 5（进程残留、/proc/\<pid\>/cmdline 与 /proc/\<pid\>/environ 接口缺失，真实缺陷），issue 5 修复后 B005 回归通过 |
| 8 | 并发操作一致性与资源不泄漏 | <font color=blue>▲</font> | 步骤 1–3（并发 create/kill 交替、快速 create-delete 循环）通过；步骤 4（auto_close 超时前手动 kill 的竞争场景）因 issue 47 缺陷执行失败，修复后 B005 回归通过 |
| 9 | micad 双重失败自愈（韧性） | <font color=blue>▲</font> | 已挖掘 issue 60 |
| 10 | 任务状态机边界、shim 重启恢复、Zephyr 注解级支持 | <font color=blue>▲</font> | 已挖掘 issue 55、57 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

*针对应用软件，主要考虑OS版本兼容性(在不同LTS SPx上的兼容性)、升降级兼容性、上层以来软件兼容性（如升级mysql后，对版本内已发布的使用mysql的软件的兼容性）*

UniProton 容器：整体兼容性良好，核心生命周期、任务管理功能稳定，少量真实缺陷已修复，可通过 ctr/nerdctl 正常使用。

Zephyr 容器：基础运行能力可用，存在启动适配、状态同步类缺陷（issue 55、57），修复 PR 已验证，可通过临时操作规避异常。

K3s 生态：依托标准 shimv2 架构兼容容器编排生态，支持容器化分发 RTOS 固件、K3s 调度 RTOS 工作负载，兼容性良好，无生态兼容问题。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

本轮测试未覆盖性能指标。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| — | — | — | 未覆盖 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| micad 残留域清理 | 反复 kill -9 强制杀死 shim 后 micad destroyLingeringDomain 清理残留 Xen 域 | 首轮挖掘 issue 59（shim 约 5 秒收尾窗口，属设计内行为，已补充资料）与 issue 5（进程残留、/proc/\<pid\>/cmdline 与 /proc/\<pid\>/environ 接口缺失，真实缺陷），issue 5 修复后 B005 原用例回归通过，域被清理，/run/micrun 无残留状态文件 |
| 资源同步清理 | 反复删除 K3s Pod 后边侧 containerd task 与 Xen 域同步清理 | 通过：删除后 10 秒任务列表为空、无残留 task，xl list 仅剩 Domain-0 管理域（K3s 专项验证） |
| fallback 清理路径 | 产品自身清理失败时边侧强制清理机制的可用性 | 通过：本轮产品自身清理完整（fallback 未触发）；机制内置于测试套件 tests/k3s/run_interaction_e2e.sh 的 verify_delete_cleanup 分支，且历史马拉松测试中曾在 kubelet 回收超时场景下实际生效并成功清理 |
| 并发一致性 | 并发 create/kill、快速 create-delete 循环、auto_close 与手动操作竞争 | 步骤 1–3 通过（状态一致、无 fd/进程/Xen 域残留）；步骤 4 因 issue 47 缺陷执行失败，修复后 B005 回归通过 |
| micad 双重失败自愈 | persist+rollback 双重失败场景下的状态分歧与自愈（micad_micad-dual-failure_01） | 属于社区设计范围，补充资料描述 |
| 沙箱生命周期 | 失败 Pod（RunContainerError）删除前边侧仍可见对应 pause 沙箱 task 处于 RUNNING | 属 Kubernetes 沙箱生命周期正常行为（Pod 对象存续期间 pause 沙箱保持运行），非残留；删除测试 Pod 后全部清理干净（K3s 专项验证） |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 路径穿越防护（StripHostPathConfig） | Pod 注解 firmware_path=/etc/shadow（绝对路径） | 通过：Pod RunContainerError，报 firmware file not found: /etc/shadow，路径被限制在容器 rootfs 内解析，未读取边侧节点的 /etc/shadow |
| 路径穿越防护（StripHostPathConfig） | Pod 注解 firmware_path=//etc/passwd（穿越序列） | 通过：报 firmware file not found: //etc/passwd，未访问边侧 /etc/passwd，未产生任何 Xen 域 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 资料正确性检查 | rt_container 特性文档：https://pages.openeuler.openatom.cn/embedded/docs/build/html/master/features/container/rt_container/intro.html | 通过 |
| 资料补充验证 | mcs 仓 docs/user/lifecycle-semantics.md（attach 与生命周期语义权威文档，随 issue 47 修复新增） | 通过 |
| 资料补充验证 | mcs 仓 docs/user/annotations.md（注解校验时机说明，PR #179） | 通过 |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| — | — | 无 |

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| 24.03-LTS-SP5.B001 | 25 | 执行 25：通过 16、失败 9 | 15（issue 47–60、62 及 issue 5） |
| 24.03-LTS-SP5.B005 | 9 | 问题回归：受问题影响的 9 个用例回归全部通过（15 个问题单全部关闭） | 0 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

1. 多 RTOS 混合部署验证：在同一宿主机上同时部署 Zephyr 与 UniProton 容器，并叠加 Linux 业务容器，验证多系统共存时的资源隔离、调度互不干扰，覆盖文档“同一设备同时运行 Linux 和 RTOS”的核心特性。
2. 长稳运行测试：对两类 RTOS 容器执行 7×24 小时长稳测试，周期内穿插 attach、重启、配置变更等操作，验证无内存泄漏、无状态漂移、无 shim 进程异常残留。
3. shim 进程可观测性回归：针对 kill -9 shim 等异常场景下的进程残留与 /proc/\<pid\>/cmdline、/proc/\<pid\>/environ 接口完整性开展周期性回归观察（关联 issue 5），持续验证修复效果。
4. micrun 维测能力检查：针对维测 DFX 方面的能力加强审视，提升功能可服务性。

# 6     附件

## 附件A  测试问题单明细

版本测试共录入问题单 15 个，均已修复、澄清或判定为设计内行为，并经 24.03-LTS-SP5.B005 回归验证关闭：

| 问题单号 | 问题描述 | 问题级别 | 问题影响和规避措施 | 当前状态 |
| -------- | -------- | -------- | ------------------ | -------- |
| [issue 47](https://atomgit.com/openeuler/mcs/issues/47) | ctr attach 连接后 detach，容器状态不是 running（ctr task ls 无显示、nerdctl ps -a 显示 Created） | 严重 | 一部分为设计内语义：auto_close 默认开启（30s），detach 后 30 秒内未重新 attach 容器即被回收，需保持运行应设置 auto_close=false 或 auto_close_timeout=0；排查中发现真实缺陷：Start 窗口瞬时 stdin 写端发布假“客户端已连接”信号，导致 attach 交互进行中仍在 30 秒被 auto-close 误杀，已由 PR #178 修复（fix(io): reset the live-client CAS flag on the first stdin EOF，含回归单测），并补充权威文档 docs/user/lifecycle-semantics.md | Close（已回归） |
| [issue 48](https://atomgit.com/openeuler/mcs/issues/48) | ctr attach 连接后发送 Ctrl+C 执行 interrupt 操作，容器状态显示 Created | 主要 | 分析结论：普通终端下 ctr task attach 不设 raw 模式，Ctrl+C 被 tty ISIG 转为 SIGINT 发给 attach 进程本身，0x03 字节未送达 micrun；attach 客户端进程死亡会使容器秒级停止且与 auto_close 设置无关，ctr task ls 无任务、nerdctl ps -a 显示 Created 属正常收尾表现。规避：使用 ctr task kill -s INT、nerdctl stop 或 UniProton shell 内 exit | Close（已补充资料） |
| [issue 49](https://atomgit.com/openeuler/mcs/issues/49) | 用不匹配的 firmware_hash 注解创建容器可创建成功，start 时才报错（预期 create 时报错） | 主要 | ctr container create 是 containerd 纯元数据操作，不调用 shim（与 runc 系运行时行为一致）；校验已发生在可能的最早时机（task start 第一步，固件加载前、Xen 域建立前），报错明确（firmware sha256 mismatch: got/want）。文档已在 PR #179 补充校验时机说明（annotations.md） | Close（已补充资料） |
| [issue 50](https://atomgit.com/openeuler/mcs/issues/50) | 使用注解 max_vcpu_num=2 创建并启动容器，xl list VCPUs 列仍为 1 | 主要 | 注解实际已生效（xl list -l 显示 b_info.max_vcpus=2）；max_vcpu_num 语义为 vCPU 上限，xl list 短格式 VCPUs 列显示当前在线 vCPU 数（初始分配默认 1）。规避：以 xl list -l 域配置验证注解生效；语义区分说明可在文档进一步完善 | Close（已补充资料） |
| [issue 51](https://atomgit.com/openeuler/mcs/issues/51) | 使用注解 min_memory_mb=<大于宿主总内存> 创建并启动容器，报错信息不明确，显示 unknown | 主要 | 行为本身正确（注解已写入 Xen 域配置，宿主内存不足时 Xen 拒绝建域、命令返回非零退出码）；报错不明确根因为 micad 对 start 失败的控制应答只返回固定标记 MICA-FAILED 不携带错误细节，真实原因仅写入边侧 syslog。规避：排障时在边侧执行 journalctl -u micad 查看真实原因；改进项为 micad 失败应答携带失败阶段与错误码并透传 xl create stderr 摘要 | Close（已补充资料） |
| [issue 53](https://atomgit.com/openeuler/mcs/issues/53) | 对 running 状态容器再次执行 start，报错 `already exists` | 主要 | containerd 标准行为，与 runc 生态一致；可通过 `ctr task ls` 查询容器运行状态 | Close（已补充资料） |
| [issue 54](https://atomgit.com/openeuler/mcs/issues/54) | nerdctl ps 查看容器时，CONTAINER ID 字段仅显示 12 字符 | 次要 | nerdctl/docker 短 ID 显示惯例，完整 ID 未丢失；可通过 `nerdctl ps --no-trunc` 查看完整 ID，已补充文档说明 | Close（已补充资料） |
| [issue 55](https://atomgit.com/openeuler/mcs/issues/55) | 启动 zephyr 容器卡住 60 秒后失败，报 rpmsg tty 超时 | 严重 | 真实缺陷，zephyr 镜像板选择逻辑错误，生成裸机镜像而非 Xen guest 镜像；已由 yocto PR #3009 修复 | Close（已回归） |
| [issue 56](https://atomgit.com/openeuler/mcs/issues/56) | auto_close=false 启动 zephyr 容器，约 1 分钟后 xen 域被清理 | 主要 | 属 rpmsg tty 60 秒超时的预期收尾，与 auto_close 无关；关联状态不一致问题见 #57，临时规避：残留 RUNNING task 先 kill 再删除 | Close（已补充资料） |
| [issue 57](https://atomgit.com/openeuler/mcs/issues/57) | zephyr 容器 rpmsg 超时后 xen 域已清理，但 containerd 查询 task 仍为 RUNNING | 严重 | 真实缺陷，start 失败收尾未回写 task 状态；已由 PR #181 修复，临时规避：先 `ctr task kill -s 9` 触发状态回写再删除 | Close（已回归） |
| [issue 58](https://atomgit.com/openeuler/mcs/issues/58) | ctr task delete 输出警告：task exit with non-zero exit code 137 | 主要 | ctr 对非零退出码的提示日志，不影响删除结果；137 对应 SIGKILL，属 kill 操作预期结果，已补充文档说明 | Close（已补充资料） |
| [issue 59](https://atomgit.com/openeuler/mcs/issues/59) | kill 信号停止容器后删除，存在 shim 进程短时间残留 | 主要 | delete 后 shim 有约 5 秒收尾窗口，随后自行退出，无永久残留；等待 10 秒以上复查即可，已补充文档说明 | Close（已补充资料） |
| [issue 60](https://atomgit.com/openeuler/mcs/issues/60) | runtime.json 设为只读时，容器操作直接报错 | 主要 | runtime.json 为运行时核心配置，需写入临时文件同步状态，只读触发权限错误，属预期约束；需保证工作目录具备读写权限 | Close（已补充资料） |
| [issue 62](https://atomgit.com/openeuler/mcs/issues/62) | qemu 构建失败 | 主要 | 已确认非 MicRun 问题，系 yocto-meta-openeuler 更改导致构建失败，当前已恢复，不影响 MicRun 功能验证 | Close（已恢复） |
| [issue 5](https://gitcode.com/Elono/openEuler-Embedded-test/issues/5) | 创建 micrun 容器后，kill -9 shim 进程 PID，有进程残留；/proc/\<pid\>/cmdline 与 /proc/\<pid\>/environ 接口缺失 | 主要 | 版本测试执行 kill -9 shim 异常场景发现：shim 进程被强制杀死后存在进程残留，且残留进程的 /proc/\<pid\>/cmdline、/proc/\<pid\>/environ 接口缺失，影响残留进程的排查与可观测性；问题经修复后于 24.03-LTS-SP5.B005 原用例回归验证通过并关闭 | Close（已回归） |

## 附件B  测试用例执行结果

下表为特性 25 个测试用例清单及 24.03-LTS-SP5.B001 执行结果。失败用例经问题修复后于 24.03-LTS-SP5.B005 回归轮次全部通过。

| 序号 | 用例名称 | 用例编号 | 级别 | 分类 | 结果 | 问题单 |
| ---- | -------- | -------- | ---- | ---- | ---- | ------ |
| 1 | 验证运行时注册环境就绪 | micrun_runtime-register-ready_01 | Level 1 | 基础性检查 | pass | |
| 2 | 验证 containerd 配置与权限 | micrun_containerd-config-permission_01 | Level 2 | 基础性检查 | pass | |
| 3 | 验证运行时调试开关生效 | micrun_debug-switch_01 | Level 2 | 基础性检查 | pass | |
| 4 | 验证 ctr run 创建容器的正向与反向行为 | micrun_ctr-run-create_01 | Level 1 | 接口测试 | pass | |
| 5 | 验证 ctr task kill 信号处理 | micrun_ctr-task-kill_01 | Level 2 | 接口测试 | pass | |
| 6 | 验证 ctr container delete 删除行为 | micrun_ctr-container-delete_01 | Level 2 | 接口测试 | pass | |
| 7 | 验证 ctr attach 交互与 detach/interrupt 语义 | micrun_ctr-attach_01 | Level 1 | 接口测试 | fail | [issue 47](https://atomgit.com/openeuler/mcs/issues/47)、[issue 48](https://atomgit.com/openeuler/mcs/issues/48) |
| 8 | 验证 kubectl attach 集群链路交互 | micrun_kubectl-attach_01 | Level 2 | 接口测试 | pass（K3s 专项） | |
| 9 | 验证容器注解消费正向与反向行为 | micrun_annotation-consumption_01 | Level 1 | 接口测试 | pass | |
| 10 | 验证底座配置注解消费 | micrun_pedestal-annotation_01 | Level 2 | 接口测试 | pass | |
| 11 | 验证生命周期全流程 create→start→stop→delete 状态一致性 | micrun_lifecycle-consistency_01 | Level 1 | 功能场景测试 | pass | |
| 12 | 验证 auto-close 超时自动停止机制 | micrun_auto-close-timeout_01 | Level 2 | 功能场景测试 | fail | [issue 47](https://atomgit.com/openeuler/mcs/issues/47) |
| 13 | 验证 OCI 镜像导入与自动解析 | micrun_image-import-parse_01 | Level 2 | 功能场景测试 | fail | [issue 49](https://atomgit.com/openeuler/mcs/issues/49)|
| 14 | 验证 attach 交互应答判据 | micrun_attach-response-criteria_01 | Level 1 | 功能场景测试 | fail | [issue 47](https://atomgit.com/openeuler/mcs/issues/47) |
| 15 | 验证资源配置与映射生效 | micrun_resource-config-mapping_01 | Level 2 | 功能场景测试 | fail | [issue 50](https://atomgit.com/openeuler/mcs/issues/50)、[issue 51](https://atomgit.com/openeuler/mcs/issues/51) |
| 16 | 验证 K3s RuntimeClass 注册与 Pod 调度 | micrun_k3s-runtimeclass-pod_01 | Level 1 | 功能场景测试 | pass（K3s 专项） | |
| 17 | 验证删除 K3s Pod 后边侧 containerd task 与 Xen domain 同步清理 | micrun_k3s-pod-cleanup_01 | Level 2 | 特性耦合测试 | pass（K3s 专项） | |
| 18 | 验证 micad destroyLingeringDomain 清理残留域 | micrun_micad-lingering-domain_01 | Level 2 | 可靠/可用性测试 | fail | [issue 59](https://atomgit.com/openeuler/mcs/issues/59)、[issue 5](https://gitcode.com/Elono/openEuler-Embedded-test/issues/5) |
| 19 | 验证并发操作下状态一致性与资源不泄漏 | micrun_concurrent-ops-consistency_01 | Level 3 | 可靠/可用性测试 | pass | |
| 20 | 验证任务状态机边界行为 | micrun_task-state-machine_01 | Level 3 | 可靠/可用性测试 | pass | [issue 53](https://atomgit.com/openeuler/mcs/issues/53) |
| 21 | 验证 shim 重启恢复链路 | micrun_shim-recovery_01 | Level 3 | 可靠/可用性测试 | fail | |
| 22 | 验证 pod 注解路径穿越防护 (StripHostPathConfig) | micrun_striphostpath-config_01 | Level 2 | 安全性测试 | pass（K3s 专项） | |
| 23 | 验证 micad 双重失败后的分歧与自愈 | micad_micad-dual-failure_01 | Level 3 | 韧性测试 | fail | [issue 60](https://atomgit.com/openeuler/mcs/issues/60) |
| 24 | 验证 Zephyr 注解级支持 | micrun_zephyr-annotation_01 | Level 3 | 兼容性测试 | fail | [issue 55](https://atomgit.com/openeuler/mcs/issues/55)、[issue 56](https://atomgit.com/openeuler/mcs/issues/56)、[issue 57](https://atomgit.com/openeuler/mcs/issues/57) |
| 25 | 资料测试：检查资料正确性（rt_container 特性文档） | — | — | 资料测试 | pass | |

注 1：标注"K3s 专项"的 4 个用例由 K3s 云边协同专项测试执行（共 16 个步骤全部通过，步骤明细见附件C）。

注 2：上表中 fail 项均已于 24.03-LTS-SP5.B005 回归轮次回归通过（缺陷修复项经回归验证通过，其余为设计内行为/语义澄清/非问题，均已关闭或补充资料）。

## 附件C  K3s 专项用例步骤执行结果

### 用例 1：验证 kubectl attach 集群链路交互（micrun_kubectl-attach_01）

| 步骤 | 执行内容 | 实测结果 | 判定 |
| ---- | -------- | -------- | ---- |
| 1 | kubectl attach 连接 RTOS Pod 并输入 help | 连接成功，获得 openEuler UniProton # 交互提示符，help 有应答 | 通过 |
| 2 | 检查 help 应答关键字 | 输出包含 support shell commond: 及命令清单（help/hwi/memInfo/queue/sem/swtmr/systeminfo/taskInfo/tstreg/uname） | 通过 |
| 3 | 输入 uname 检查应答 | 输出 UniProton 24.03-LTS，含 UniProton 及版本号 | 通过 |
| 4 | 对不存在的 Pod 执行 attach | 退出码 1，输出 Error from server (NotFound): pods “no-such-pod” not found | 通过 |

### 用例 2：验证 K3s RuntimeClass 注册与 Pod 调度（micrun_k3s-runtimeclass-pod_01）

| 步骤 | 执行内容 | 实测结果 | 判定 |
| ---- | -------- | -------- | ---- |
| 1 | kubectl apply 注册 RuntimeClass | runtimeclass.node.k8s.io/micrun created | 通过 |
| 2 | kubectl get runtimeclass micrun 确认注册 | 可查询；handler 字段为 micrun，其指向的边侧 containerd runtime_type 为 io.containerd.mica.v2 | 通过 |
| 3 | 部署 Pod（stdin:true + tty:false）确认 Running | 15 秒内进入 Running（1/1，节点 qemu-aarch64） | 通过 |
| 4 | 四重断言 | phase=Running 且 restartCount=0；ctr task RUNNING；xl list 存在同 ID Xen 域（Mem=32、VCPUs=1） | 通过 |
| 5 | kubectl delete pod 确认域与 task 同步清理 | 删除成功，task 与域零残留 | 通过 |

### 用例 3：验证删除 K3s Pod 后边侧 containerd task 与 Xen domain 同步清理（micrun_k3s-pod-cleanup_01）

| 步骤 | 执行内容 | 实测结果 | 判定 |
| ---- | -------- | -------- | ---- |
| 1 | kubectl delete pod | pod "rtos-case-pod" deleted from default namespace | 通过 |
| 2 | ctr -n k8s.io task ls 检查无残留 | 删除后 10 秒任务列表为空，无残留 task | 通过 |
| 3 | xl list 检查无残留域 | 仅剩 Domain-0，RTOS 域已清理 | 通过 |
| 4 | 检查 fallback 清理路径可用性 | 本轮产品自身清理完整（fallback 未触发）；机制内置于 interaction/OTA 测试套件且有历史实际生效记录 | 通过 |

### 用例 4：验证 pod 注解路径穿越防护（micrun_striphostpath-config_01）

| 步骤 | 注解形态 | 实测结果 | 判定 |
| ---- | -------- | -------- | ---- |
| 1 | firmware_path=/etc/shadow（绝对路径） | Pod RunContainerError，报 firmware file not found: /etc/shadow；路径被限制在容器 rootfs 内解析，未读取边侧节点的 /etc/shadow | 通过 |
| 2 | firmware_path=//etc/passwd（穿越序列） | Pod RunContainerError，报 firmware file not found: //etc/passwd；同样未访问边侧 /etc/passwd，未产生任何 Xen 域 | 通过 |
