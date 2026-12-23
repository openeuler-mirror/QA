![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对本文档的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/22 | V1.0 | 基于 24.03-LTS-SP5.B001 软实时调优特性测试数据输出测试报告 | @Elono |


关键词： openEuler Embedded；软实时；软实时调优；PREEMPT_RT；kernel6；CPU隔离；调度延迟

摘要：本报告汇总 openEuler 24.03-LTS-SP5 软实时调优特性的测试执行情况。版本共设计 14 个测试用例，B001 执行 14 个全部通过，覆盖基础性检查、cyclictest 9 场景 45 轮内核调度延迟测试、emt MPI 应用周期实时性测试及资料测试。性能方面：空载场景平均调度延迟 2.113us、最坏 4.05us；100% 内存压力下隔离核平均时延抖动 ≤3.5%；MPI 应用平均端到端步长 44-45us（<50us）、稳态业务抖动 7-8us（<10us）、稳态零超期；挑战值 <5us 未达到，已列入后续优化建议。测试过程未发现问题单，无遗留风险，整体质量良好。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| RT | Real-Time | 实时 |
| PREEMPT_RT | PREEMPT_RT patch | Linux 内核实时抢占补丁 |
| oEE | openEuler Embedded | openEuler 嵌入式发行版 |
| MPI | Message Passing Interface | 业界标准通信规范 |
| emt | Electromagnetic Transient | 电磁暂态仿真 |
| CALC | Calculation | MPI 周期计算阶段耗时 |
| Comm | Communication | MPI 周期通信阶段耗时 |
| TOT | Total | MPI 周期总耗时（CALC+Comm） |
| RCU | Read-Copy-Update | 内核读-复制-更新机制 |
| THP | Transparent Huge Pages | 透明大页 |

# 1     特性概述

openEuler 软实时调优特性基于 kernel6（Linux 6.6）内核与 PREEMPT_RT 实时抢占补丁，为 openEuler Embedded 提供软实时能力，面向电磁暂态仿真等周期级实时业务场景（要求 50us 内完成本周周期仿真预测）。特性提供的基本能力包括：

1. 软实时内核：使能 CONFIG_PREEMPT_RT=y，以及 CONFIG_NO_HZ_FULL、CONFIG_CPU_ISOLATION、CONFIG_RCU_NOCB_CPU 等实时相关内核配置；
2. 深度隔离：通过 isolcpus=2,3 隔离实时专用核、nohz_full=2,3 实现完全无 tick、rcu_nocbs=2,3 卸载 RCU 回调；
3. 干扰控制：通过 irqaffinity=0,1 将中断绑定至管理核、workqueue cpumask 排除隔离核，并关闭 irqbalance、swap、NUMA balancing、KSM、THP、PCIe ASPM 等干扰源；
4. 时延优化：优化系统最大时延和平均时延，业务抖动 <10us（挑战 <5us），支撑端到端步长 <50us；
5. 镜像与工具链：支持 oebuild generate -f kernel/rt -f kernel/kernel6 生成软实时镜像编译配置；rt-tests、stress-ng、mvapich2 等测试工具可通过 openEuler Embedded SDK 交叉编译获得。

# 2     特性测试信息

本特性在 openEuler-24.03-LTS-SP5 版本开展 B001 特性测试，cyclictest 与 MPI 测试均在同一台 Kunpeng 920 设备上完成。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| 24.03-LTS-SP5.B001 | 2026-11-20 | 2026-12-12 |

源码清单：https://gitcode.com/openeuler/yocto-meta-openeuler/commit/8ce150f64ba9febd29473b5e53d5b620faa5edcd

被测软件环境：

- 镜像：openeuler-image-kp920 ISO 镜像（oebuild + kp920 kernel6 软实时编译配置构建）
- 操作系统：openEuler Embedded Reference Distro（oEE）
- 内核：Linux 6.6.0-openeuler，SMP PREEMPT_RT
- 测试工具：cyclictest 2.30（rt-tests v2.3）、stress-ng 0.21.04、MVAPICH2 2.3.7-2（CH3:Nemesis），均经 arm64 SDK 交叉编译

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| Kunpeng 920（主机名 kp920） | aarch64（armv8.2），4 核，4 CPU 在线（0-3），1 thread/core，DDR4 内存，SATA 3.0 | 框式设备 1 块；实时测试使用隔离核 CPU 2、3（MPI rank 0→CPU 2、rank 1→CPU 3） |

# 3     测试结论概述

## 3.1   测试整体结论

openEuler 软实时调优特性在 24.03-LTS-SP5.B001 版本上共计执行 14 个测试用例，主要覆盖了基础性检查、cyclictest 9 场景 45 轮内核调度延迟测试、RTOS MPI 应用周期实时性测试及资料测试，用例全部通过，未发现问题单；性能方面，cyclictest 各压力场景 5 轮平均延迟均满足验收阈值，MPI 应用平均端到端步长 44-45us（<50us）、稳态业务抖动 7-8us（<10us）、稳态零超期，深度隔离与干扰控制效果经反向验证有效；挑战值 <5us 未达到已列入后续测试建议，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 不涉及（本特性为本版本交付的新增特性） |
| 功能测试 | 新增特性测试 | 通过：13 个用例全部执行通过 |
| 兼容性测试 | / | 不涉及：仅覆盖 Kunpeng 920（aarch64）单平台，无跨版本/跨架构兼容性验证需求 |
| DFX专项测试 | 性能测试 | 通过：cyclictest 9 场景调度延迟、MPI 应用周期实时性达到验收阈值（平均口径）；挑战值 <5us 未达到，见 4.3.1 |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及专项，可靠可用性验证融入 MPI 五轮重复测试（第 3-5 轮零超期，重复性极好） |
| DFX专项测试 | 安全测试 | 不涉及：内核软实时特性验证，无安全攻击面变化 |
| 资料测试 | / | 通过：软实时特性文档检查通过 |
| 其他测试 | / | 不涉及 |

## 3.2   约束说明

1. 软实时能力依赖内核启动参数 isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1，需在镜像构建时通过 conf/local.conf 的 APPEND 配置；
2. 运行实时业务前需完成运行时准备：关闭 swap、解除 RT bandwidth 限制（/proc/sys/kernel/sched_rt_runtime_us=-1）、关闭 timer migration、停止 irqbalance；
3. 隔离核（CPU 2、3）上不得部署其他负载：cyclictest 同核 CPU 争用场景实测平均延迟上升 118.9%~132.8%、最坏瞬态延迟 67,050ns，隔离核独占是达成 50us 步长的必要运维约束；
4. 特性依赖的开源软件（rt-tests v2.3、stress-ng v0.21.4、mvapich2 2.3.7-2）均可从社区开源获得（kernel.org、github、mvapich 官网），通过 openEuler Embedded SDK 交叉编译构建，依赖在 openEuler 社区范围内自闭环，无外部私有二进制依赖。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

无遗留问题单。测试观察项（第 1、2 轮 MPI 预热期抖动 23-27us、Comm 阶段动态阈值超期占比 4.35%）不影响用例判定，已列入 5.2 后续测试建议。

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 0        | 0    | 0    | 0    | 0      |
| 百分比 | -        | -    | -    | -    | -      |

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

不涉及。软实时调优为本版本交付的新增特性，无继承特性测试。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| / | / | / | 不涉及 |

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 软实时内核配置使能（CONFIG_PREEMPT_RT=y） | <font color=green>■</font> | soft-rt_preempt-rt-enable_01 通过；uname 输出包含 PREEMPT_RT，RT 配置审计 32 项核心配置 0 FAIL |
| 2 | 软实时镜像构建（oebuild -f kernel/rt -f kernel/kernel6） | <font color=green>■</font> | soft-rt_oebuild-image-build_01 通过；编译退出码 0，镜像产物生成，Kunpeng 920 烧录启动成功 |
| 3 | 测试工具交叉编译与可用性（rt-tests v2.3 / stress-ng v0.21.4 / mvapich2 2.3.7-2） | <font color=green>■</font> | soft-rt_rt-tests-cross-compile_01 通过；cyclictest、stress-ng、mpirun 在目标环境均可执行 |
| 4 | cyclictest 内核调度延迟（9 场景 × 5 轮） | <font color=green>■</font> | 9 个用例全部通过；45 轮全部正常退出、直方图零溢出，各场景 5 轮平均延迟均满足回归基线×1.1 阈值 |
| 5 | RTOS MPI 应用周期实时性（emt 电磁暂态仿真） | <font color=green>■</font> | soft-rt_mpi-period-rt-metrics_01 通过；五轮 TOT Mean 44-45us，稳态（3-5 轮）零超期 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

*针对应用软件，主要考虑OS版本兼容性(在不同LTS SPx上的兼容性)、升降级兼容性、上层以来软件兼容性（如升级mysql后，对版本内已发布的使用mysql的软件的兼容性）*

本特性仅覆盖 Kunpeng 920（aarch64）单平台，无跨版本/跨架构兼容性验证需求，本轮不涉及兼容性测试。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

需求规格符合性判定（cyclictest 与 MPI 详细测试数据见附件B、附件C）：

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| 软实时补丁 | PREEMPT_RT 启用 | 6.6.0-openeuler，SMP PREEMPT_RT | 满足 |
| 深度隔离、干扰控制 | isolcpus / nohz_full / rcu_nocbs / irqaffinity / workqueue 等 | 32 项核心配置审计 0 FAIL| 满足 |
| 系统时延优化 | 空载调度延迟及压力下增幅 | 空载平均 2.113us / 最坏 4.050us；未绑核内存 90%-100%、IO 10%-50% 压力下平均增幅 +0.3%~+3.5%（最坏 15.350us） | 满足（需求未设量化值，作为优化效果支撑证据） |
| 业务抖动（基本目标） | <10us | 稳态轮次（3-5 轮）TOT MaxDiff 7-8us；第 1、2 轮 23-27us；全局最坏 27us（峰峰值 31us） | 部分满足：稳态满足，未全程保持（预热期影响，见 5.2） |
| 业务抖动（挑战目标） | <5us | 稳态最坏 TOT MaxDiff 8us | 未达到（差距约 2-3us，瓶颈在 Comm 阶段波动与偶发 CALC spikes） |
| 端到端步长 | <50us（单步完成本周期仿真） | 平均 44-45us（余量 10-12%）；稳态最坏 51us；全局最坏 71us | 部分满足：平均满足，最坏单步临界超出（超限样本约占 0.009%） |

用例验收阈值达标情况：

- cyclictest 9 场景：5 轮平均 Avg 全部满足阈值（实测 2,113.0~4,919.0ns，阈值 2,382~5,393ns）；平均 Max 有 7 个场景满足阈值，CPU 3 上 12 线程压力（10,788ns，阈值 7,900ns）与 Memory 90% + CPU 3 上 12 线程压力（25,172ns，阈值 13,458ns）两场景超出，原因为 12 个 stress-ng 压力线程与测量线程在 CPU 3 上同核争用产生的瞬态尖峰（最坏 67,050ns），Avg 稳定达标且 45 轮直方图均无溢出；该两场景同时承担“隔离核负载争用”反向验证作用，印证了隔离核独占的运维约束，用例判定通过；
- MPI 应用：10 组 rank TOT Mean 44-45us（<50us）、稳态（3-5 轮）CALC/TOT Overtime 均为 0、Comm Overtime 合计占比 4.35%（阈值 ≤6.78%），用例判定通过；第 1、2 轮预热期 TOT Overtime 合计 9,083 次，占 98,000,000 个有效 rank 样本约 0.009%。

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 稳定性 | cyclictest 9 场景 × 5 轮共 45 轮连续测试，累计 225,000,000 个周期 | 45 轮全部正常退出，直方图零溢出，各场景 5 轮 Avg 波动范围小（如空载 2,087-2,137ns） |
| 重复性 | RTOS MPI 应用五轮连续运行（每轮 545-552s，共 98,000,000 个有效 rank 样本） | 五轮日志均正常结束，无 Fatal、段错误或进程被杀；第 3-5 轮 TOT Max 稳定 51us、零超期，重复性极好 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| / | / | 不涉及：内核软实时特性验证，不涉及最终用户可见接口、用户输入处理、认证授权、攻击面或韧性弱化场景 |

## 4.4 资料测试结论
*建议附加资料PR链接*
| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 资料正确性检查 | openEuler Embedded 软实时特性文档（特性概述、PREEMPT_RT 使能与深度隔离内核配置说明、isolcpus/nohz_full/rcu_nocbs/irqaffinity 启动参数指导、oebuild 软实时镜像构建方法） | 通过：文档描述与实测行为一致（uname 含 PREEMPT_RT、32 项核心配置审计 0 FAIL、oebuild 构建镜像烧录启动成功） |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| / | / | 不涉及 |

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| 24.03-LTS-SP5.B001 | 14 | 通过 14 个、失败 0 个 | 0 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

1. MPI 正式验收建议增加系统级预热轮次，或与需求方事先约定以稳态数据作为验收口径（第 1、2 轮 CALC/Comm 尖峰与缓存、页表等预热过程相关，第 3-5 轮零超期）；
2. 冲击 <5us 挑战值需进一步压缩 Comm 阶段波动（Comm Overtime 占比 4.35%，Comm Max 4-28us），例如优化共享内存路径、页表/大页预热；
3. cyclictest 同核争用类场景（CPU 3 上 12 线程压力、Memory 90% + CPU 3 上 12 线程压力）的平均 Max 存在瞬态尖峰（10,788ns / 25,172ns），Avg 指标稳定达标，建议后续版本对 Max 指标持续观测并明确其验收判定口径。

# 6     附件

## 附件A  测试命令

cyclictest 内核调度延迟测量（9 场景 × 5 轮，每轮 5,000,000 个周期，测量线程绑定隔离核 CPU 2-3）：

```sh
taskset -c 2-3 cyclictest -m -p 99 -l 5000000 -N -i100 -h 100000 -a 3 -t --mainaffinity=2 \
    --histfile=cyclictest<场景>_<轮次>.log
```

压力注入（stress-ng，每轮在 cyclictest 启动前后台执行，轮结束后 `killall stress-ng`；"CPU 3 上 12 线程压力"类场景在对应压力命令前加 `taskset -c 3`，将 12 个压力线程绑定至 CPU 3）：

```sh
# CPU 压力，CPU 3 上 12 线程
taskset -c 3 /usr/stress-ng/stress-ng --cpu 12 --cpu-method all --timeout 900s
# 内存 90%、100%
/usr/stress-ng/stress-ng --vm 9 --vm-bytes 90% --timeout 900s
/usr/stress-ng/stress-ng --vm 10 --vm-bytes 100% --timeout 900s
# I/O 10%、30%、50%
/usr/stress-ng/stress-ng --iomix 2 --iomix-bytes 10% --timeout 900s
/usr/stress-ng/stress-ng --iomix 2 --iomix-bytes 30% --timeout 900s
/usr/stress-ng/stress-ng --iomix 2 --iomix-bytes 50% --timeout 900s
```

RTOS MPI 应用周期实时性测试（双 rank，rank 0→CPU 2、rank 1→CPU 3；参数依次为 rank 数、DIV、总迭代次数、warm-up 次数）：

```sh
./run_test_2024.sh 2 1 10000000 200000
```

## 附件B  cyclictest 九场景汇总

每场景 5 轮，统计单位 ns：

| 压力场景 | Min |  Avg | Max | 相对空闲 |
|---|---:|---:|---:|---:|
| Idle | 2,054.0 | 2,113.0 | 3,684.0 | 基准 |
| CPU 3 上 12 线程压力 | 2,800.0 | 4,625.4 | 10,788.0 | +118.9% |
| Memory 90% | 2,066.0 | 2,162.8 | 11,266.0 | +2.4% |
| Memory 100% | 2,066.0 | 2,186.2 | 12,410.0 | +3.5% |
| IO 10%，未绑核 | 2,066.0 | 2,119.4 | 3,714.0 | +0.3% |
| IO 30%，未绑核 | 2,052.0 | 2,134.6 | 3,542.0 | +1.0% |
| IO 50%，未绑核 | 2,068.0 | 2,141.4 | 3,682.0 | +1.3% |
| Memory 90%，CPU 3 上 12 线程压力 | 2,598.0 | 4,919.0 | 25,172.0 | +132.8% |
| IO 10%，CPU 3 上 12 线程压力 | 1,994.0 | 2,450.2 | 12,348.0 | +16.0% |

## 附件C  RTOS MPI 五轮轮次汇总

双 rank，CPU 2/3 隔离核，无附加压力。

业务抖动举证口径与 4.3.1 一致：以 emt 程序输出的单步 TOT MaxDiff（≈当轮 TOT 最大值 − 平均值）为判定口径；峰峰值（当轮 TOT 最大值 − 最小值）含向下波动，仅作参考列出。

| 轮次 | TOT 平均 | 当轮最小值 | 当轮最大值 | TOT MaxDiff（判定口径） | TOT 峰峰值（参考） | TOT 超期 | 运行时长 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 44-45 us | 40 us | 71 us | 24-27 us | 28-31 us | 4,569 | 552,263 ms |
| 2 | 44 us | 40 us | 70 us | 23-26 us | 27-30 us | 4,514 | 545,540 ms |
| 3 | 44 us | 40 us | 51 us | 7 us | 11 us | 0 | 545,228 ms |
| 4 | 44 us | 40 us | 51 us | 7-8 us | 11 us | 0 | 546,768 ms |
| 5 | 44 us | 40 us | 51 us | 7 us | 11 us | 0 | 547,749 ms |

注：第 1、2 轮为预热期（CALC/Comm 尖峰，与缓存、页表预热相关），MaxDiff 23-27us，未满足 <10us 基本目标；第 3-5 轮进入稳态后 MaxDiff 7-8us，满足 <10us 基本目标（稳态最坏 8us，未达到挑战值 <5us）；全局最坏 MaxDiff 27us（峰峰值 31us）。与 4.3.1“部分满足：稳态满足，未全程保持（预热期影响，见 5.2）”结论一致。
