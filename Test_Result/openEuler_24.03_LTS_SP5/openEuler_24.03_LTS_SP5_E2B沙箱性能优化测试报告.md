![avatar](../../images/openEuler.png)

版权所有 © 2026 openEuler社区

您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

## 修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/23 | V1.0 | 完成 | 朱涛 |

**关键词**：KASandbox，E2B，沙箱启动，快照，并发性能，性能优化

**摘要**：本报告针对openEuler 24.03 LTS-SP5环境下KASandbox E2B沙箱的启动与快照性能优化开展测试，覆盖单实例启动、批量沙箱并发启动以及Snapshot、暂停、恢复全生命周期。基于Kungpeng 950-7592C硬件环境进行测试，全部指标达成优化目标。

# 1 特性概述

本需求关注KASandbox E2B沙箱在启动与快照全生命周期上的性能，以及启动和快照链路优化对平台并发承载能力的提升。验收标准包括：单实例启动、批量沙箱并发启动、快照全生命周期等关键指标优化；启动与快照链路优化显著缩短关键路径耗时，提升平台并发承载能力。


# 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| KASandbox E2B 沙箱性能优化（KASandbox 1.1.4、e2b-infra 2026.30-54，openEuler 24.03 LTS-SP5） | 2026-12-16 | 2026-12-18 |

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| TaiShan 500 | Kunpeng 950 7592C，DDR5 6400MT/s *24, Nvme 3.5T *2 | openEuler 24.03 LTS-SP5，KASandbox Nomad部署 |


# 3 测试结论概述

## 3.1 测试整体结论

本次围绕E2B沙箱启动与快照性能优化开展功能与性能测试。E2B 功能回归测试通过；测试11项基线性能指标耗时全部下降，耗时降幅为57.95%～98.21%，单实例启动、100并发启动及Snapshot、暂停、恢复关键路径耗时均明显缩短，性能优化目标达成，并发承载能力在关键路径耗时维度得到支持。测试期间共发现问题1项（KASandbox#139），为配置易用性次要缺陷，当前状态为已验收，无遗留问题。综合评估，新增特性及性能质量良好，测试通过。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 质量良好 |
| 功能测试 | 新增特性测试 | 不涉及 |
| 兼容性测试 | 兼容性测试 | 不涉及 |
| DFX专项测试 | 性能测试 | 质量良好 |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | 文档有效性测试 | 不涉及 |
| 其他测试 | 其他专项测试 | 不涉及 |

## 3.2 约束说明

1. **测试范围约束**：本报告仅覆盖openEuler 24.03 LTS-SP5、鲲鹏950平台的E2B沙箱性能优化及e2b_validator功能回归，不包含其他机型、其他产品线及其他专项测试。第三批调优按工作簿备注列示，不将klp_sec_reuse计入本批；性能与功能测试环境分别按各自记录列示，不对两者作同一时刻配置的推断。
2. 测试需要配置150410 个 2 MiB 大页， nbd模块参数nbds_max=4096
3. 需要针对性能调整KASandbox的环境变量：

    ```bash
    export MAX_STARTING_INSTANCES_SCOPE=vm
    export E2B_SNAPSHOT_SLOT_SCOPE_VM=true
    export E2B_VMM_SPAWNER=4
    export E2B_FC_SETPGID=true
    export E2B_VMM_EXIT_NETPOLL=true
    export E2B_SLOT_DISABLE_IPV6=true
    export E2B_FW_KEEPER_CLOSE=true
    export E2B_THROWAWAY_SLOT_RETURN_NOW=true
    export E2B_NBD_ASYNC_TEARDOWN=true
    export E2B_NBD_WRITE_BUF_POOL=true
    export E2B_NBD_FAIL_FAST=true
    export E2B_NBD_QUIET_DISCONNECT=true
    export E2B_UFFD_PREFETCH_COPIERS=48
    export E2B_NUMA_SPREAD_WORKERS=true
    export E2B_MEMFD_COPY_PWRITE=true
    export E2B_SKIP_UNCHANGED_MAX_BLOCKS=16
    export E2B_CACHE_META_SKIP_FSYNC=true
    export E2B_FS_STORE_LINK=true
    export FC_PREGROW_STACK_KB=512
    export E2B_PAUSE_DEFER_FC_EXIT=true
    export E2B_CHECKPOINT_EXPEDITE_EXPORT=true
    export E2B_INHERIT_PREFETCH=all
    export E2B_HARVEST_FAULT_ONLY=true
    export E2B_FF_OVERRIDES='{"defer-rootfs-export":true,"use-memfd":true,"memfd-background-copy":true,"memfd-export-skip-unchanged":true,"pause-resume-prefetch-harvest":true,"pause-resume-prefetch-consume":true,"resume-prefetch-source":"both","resume-last-cycle-prefetch-max-mib":128,"memory-prefetch-coalesce-max-mb":4,"uffd-minor":true,"firecracker-versions":{"v1.14":"v1.14.4_optimized"},"freeze-user-cgroup":false}'
    ```

4. 部署形态为Nomad 单机部署形态

## 3.3 问题分析

### 3.3.1 问题统计

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| --- | --- | --- | --- |
| [KASandbox#139](https://atomgit.com/src-openeuler/KASandbox/issues/139) | API GOGC与build-kernel-cmdline-args缺少.env/部署级配置入口，生产调整需修改Nomad作业或重启orchestrator | 次要 | 已验收 |

|  | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| --- | --- | --- | --- | --- | --- |
| 数目 | 1 | 0 | 0 | 1 | 0 |
| 百分比 | 100% | 0% | 0% | 100% | 0% |

### 3.3.2 遗留问题影响以及规避措施

无遗留问题。

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | E2B 功能 | <font color=green>■</font> | 共116条用例全部通过；覆盖模板与沙箱创建、生命周期管理、命令执行、文件上传下载、文件系统及监控、签名URL、网络、快照、暂停/恢复、检查点恢复、PTY、模板SDK等 |
<font color=red>●</font>：表示特性不稳定，风险高　<font color=blue>▲</font>：表示特性基本可用，遗留少量问题　<font color=green>■</font>：表示特性质量良好

### 4.1.2 新增特性测试结论

测试类型	测试内容	测试结论
新增特性	本需求不包含新增特性	不涉及

## 4.2 兼容性测试结论


测试类型	测试内容	测试结论
兼容性测试	本报告测试范围不包含兼容性测试专项	不涉及

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| --- | --- | --- | --- |
| 沙箱创建 | 1并发（单实例启动） | 40.0 → 12.7 ms；降低27.3 ms，降幅68.25%| 通过 |
| 沙箱创建 | 100并发（端到端） | 310.6 → 130.6 ms；降低180.0 ms，降幅57.95%| 通过 |
| 沙箱创建 | 500并发（端到端，同批次明细补充） | 1811.0 → 594.1 ms；降低1216.9 ms，降幅67.19% | 通过 |
| 快照Snapshot | 1并发（整批wall） | 178.0 → 30.5 ms；降低147.5 ms，降幅82.87%| 通过 |
| 快照Snapshot | 10并发（整批wall） | 362.9 → 52.1 ms；降低310.8 ms，降幅85.64%| 通过 |
| 快照Snapshot | 100并发（整批wall） | 3209.6 → 289.1 ms；降低2920.5 ms，降幅90.99%| 通过 |
| 间隔暂停Pause | 1并发（整批wall） | 57.3 → 11.2 ms；降低46.1 ms，降幅80.45%| 通过 |
| 间隔暂停Pause | 10并发（整批wall） | 199.4 → 16.2 ms；降低183.2 ms，降幅91.88%| 通过 |
| 间隔暂停Pause | 100并发（整批wall） | 3081.0 → 55.1 ms；降低3025.9 ms，降幅98.21% | 通过 |
| 间隔恢复Resume | 1并发（整批wall） | 66.1 → 14.4 ms；降低51.7 ms，降幅78.21%| 通过 |
| 间隔恢复Resume | 10并发（整批wall） | 151.8 → 30.0 ms；降低121.8 ms，降幅80.24% | 通过 |
| 间隔恢复Resume | 100并发（整批wall） | 758.6 → 185.1 ms；降低573.5 ms，降幅75.60% | 通过 |

注1：计算公式为耗时降低＝原始值－本次值；降幅＝（原始值－本次值）÷原始值×100%；结果保留两位小数。

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 可靠性/韧性测试 | 本报告测试范围不包含可靠性/韧性专项 | 不涉及 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 安全测试 | 本报告测试范围不包含安全专项 | 不涉及 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 资料测试 | 本需求交付范围不涉及资料文档 | 不涉及 |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 其他测试 | 本报告测试范围不包含其他专项测试 | 不涉及 |

# 5 测试执行

## 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| openEuler 24.03 LTS-SP5 | 129 | PASS | 1 |

## 5.2 后续测试建议

NA

# 6 附件
