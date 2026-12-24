版权所有 © 2023 openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期  | 修订版本 | 修改描述 | 作者  |
| --- | --- | --- | --- |
| 2026/12/15 | V1.0 | 填写 UniversalDataPrefetch特性测试报告：44 条 lit 用例执行结果、用例校准清单等 | 赵状状 |

关键词： UniversalDataPrefetch、软件数据预取、预取距离、miss 密度

摘要：
本报告针对 openEuler 24.03 LTS SP5 版本 llvm-toolset-20 中的 UniversalDataPrefetch（通用数据预取）特性开展功能测试。测试以 lit 框架驱动 44 条用例（asm 33 条、ir 5 条、e2e 6 条），覆盖开关/画像/调试信息三必选项、延迟与 miss 密度阈值边界、循环结构与 load 模式、调优选项、ThinLTO 跨模块、以及端到端正确性。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| AutoFDO | Automatic Feedback-Directed Optimization | 自动反馈优化，基于采样执行画像 |
| ThinLTO | Thin Link Time Optimization | thinlto时优化，支持跨模块函数导入 |

# 1 特性概述

UniversalDataPrefetch 是 AArch64 数据预取插入 pass，依据 ARM SPE 采集的 **load 延迟画像**在编译期插入软件预取指令（`prfm`/`prfum`）。

基本能力：

1. **三层候选**：Layer 1 = 循环内 delinquent load；Layer 2 = 循环所调未内联 callee 中的 load；Layer 3 = 不在任何循环中的 load。
2. **两个放置方向**：Direction B = 循环内按距离前推 N 次迭代；Direction A = 调用点前一次性预取。
3. **三必选项**：`-mllvm -enable-universal-prefetcher`（开关，默认关，开启时替换默认 `LoopDataPrefetch`）、`-g -fdebug-info-for-profiling`（画像按 函数名+行偏移+discriminator 匹配）、`-mllvm -prefetch-profile-file=<afdo>`（负载画像专用入口，与 `-fprofile-sample-use` 的执行画像彼此独立）。

# 2 特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| openEuler 24.03 LTS SP5+ llvm-toolset-20-20.1.8-20.oe2403sp5 | 2026/12/10 | 2026/12/15 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注  |
| --- | --- | --- |
| 鲲鹏950 | aarch64，CPU | NA  |

# 3 测试结论概述

## 3.1 测试整体结论

UniversalDataPrefetch 特性，共计执行 44 个用例（asm 33、ir 5、e2e 6），覆盖三必选项开关、延迟/miss 密度/距离/预算阈值边界、循环结构与 load 模式、调优选项与 ThinLTO 跨模块、端到端正确性；校准用例后 44 通过、0 失败，主要功能路径（画像匹配 → 过滤 → 预取插入 → 二进制中可见 prf 指令 → 程序语义不变）工作正常，无问题，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 不涉及 |
| 功能测试 | 新增特性测试 | 执行 44 条，44通过、0 失败 |
| 兼容性测试 | 兼容性测试 | 不涉及 |
| DFX专项测试 | 性能测试 | Zlib/LevelDB性能提升2%+ |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | 资料测试 | 不涉及 |
| 其他测试 | 其他  | 不涉及 |

## 3.2 约束说明

1. **三必选项必须同时具备**，缺任一则不插入预取：`-mllvm -enable-universal-prefetcher`、`-g -fdebug-info-for-profiling`、`-mllvm -prefetch-profile-file=<afdo>`。
2. aarch64环境。

## 3.3 问题分析

### 3.3.1 问题统计

*本节内容根据测试过程中发现的问题进行系统性的分析和总结*

|     | 问题总数 | 严重  | 主要  | 次要  | 不重要 |
| --- | --- | --- | --- | --- | --- |
| 数目  | 0   | 0   | 0   | 0   | 0   |
| 百分比 | 0%  | 0%  | 0%  | 0%  | 0%  |

### 3.3.2 遗留问题影响以及规避措施

*无*

# 4 详细测试结论

## 4.1 功能测试

针对 UniversalDataPrefetch（通用数据预取）特性开展功能测试。测试以 lit 框架驱动 44 条用例（asm 33 条、ir 5 条、e2e 6 条），覆盖开关/画像/调试信息三必选项、延迟与 miss 密度阈值边界、循环结构与 load 模式、调优选项、ThinLTO 跨模块、以及端到端正确性。

### 4.1.1 继承特性测试结论

| 序号  | 组件/特性名称 | 特性质量评估 | 备注  |
| --- | --- | --- | --- |
| 1   | 仅针对 UniversalDataPrefetch 新增特性测试 | NA  | NA  |

### 4.1.2 新增特性测试结论

| 序号  | 组件/特性名称 | 特性质量评估 | 备注  |
| --- | --- | --- | --- |
| 1   | UniversalDataPrefetch（LLVM 20 通用数据预取） | <font color=green>■</font> | 44 条用例：44 通过、0 失败； |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

| 兼容性项 | 测试内容 | 测试结论 |
| --- | --- | --- |
| NA  | NA  | NA  |

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| --- | --- | --- | --- |
| Zlib | 性能提升2%+ | 2.03% | 性能目标达成 |
| LevelDB | 性能提升2%+ | 7.21% | 性能目标达成 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| NA  | NA  | NA  |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| NA  | NA  | NA  |

## 4.4 资料测试结论

无

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| NA  | NA  | NA  |

# 5 测试执行

## 5.1 测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| openEuler 24.03 LTS SP5 + llvm-toolset-20-20.1.8-20 | 44  | 通过 44、失败 0 | 0   |

## 5.2 后续测试建议

无

# 6 附件

无