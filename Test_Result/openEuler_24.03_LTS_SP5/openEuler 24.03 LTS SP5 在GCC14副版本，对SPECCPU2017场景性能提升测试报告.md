![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订   版本 | 修改描述                                                     | 作者   |
| ---------- | ----------- | ------------------------------------------------------------ | ------ |
| 2026/09/15 | v1.0        | GCC14.3 增强副版本性能提升，自研特性迁移，使能增强副版本在 SPECCPU2017 对比开源性能提升 15% | 林涵杰 |

关键词：GCC14.3，自研特性迁移，SPECCPU2017

摘要：本报告针对 openEuler 24.03 LTS SP5 上 GCC14.3 增强副版本开展功能与性能测试。功能测试覆盖基础功能及自研特性迁移后的编译选项验证；性能测试基于 SPECCPU2017 INT rate 负载，对比开源 GCC 14.3.0。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| GCC    | GNU Compiler Collection | GNU 编译器套件 |
| SPEC CPU | Standard Performance Evaluation Corporation CPU Benchmark | CPU 性能基准测试套件 |
| PGO    | Profile-Guided Optimization | 配置文件引导优化 |

# 1     特性概述

GCC14.3 增强副版本管理，自研特性迁移，使能增强副版本在 SPECCPU2017 对比开源性能提升 15%。相关特性包括：

- 新增特性：
  - 自研性能优化特性迁移：覆盖指令与向量化、过程间优化、循环与 if-conversion、PGO 与后端流水等编译选项，详细清单见 4.1.2。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称                | 测试起始时间 | 测试结束时间 |
| ----------------------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 | 2026/9/11    | 2026/9/15    |

该特性于openEuler 24.03 LTS Next 版本上进行了全量的测试，并在 SP5 RC8 发布后对功能进行了验证，确认特性已生效且能通过功能测试。

描述特性测试的硬件环境信息

| 硬件型号         | 硬件配置信息                     | 备注         |
| ---------------- | -------------------------------- | ------------ |
| Kunpeng 920 6426 | (docker) openEuler 24.03 LTS SP4 | 基础功能测试 |
| Kunpeng 950      | openEuler 24.03 LTS SP3          | 性能测试     |

# 3     测试结论概述

## 3.1   测试整体结论

功能测试：覆盖基础功能测试及自研特性迁移后的编译选项验证。基础功能测试与基线一致，自研特性迁移所列编译选项接受性、编译通过及代码生成正确性验证通过，未发现问题，无遗留风险，整体质量良好。

性能测试：基于 SPECCPU2017 INT rate 负载对比开源 GCC 14.3.0，性能提升 15.96%，符合 15% 的需求，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 基础功能测试 | 基础功能测试（dejagnu、bstest、llvmcase、Anghabench、jotai、codedb、fuzz） | 测试通过 |
| 新增特性测试 | 自研特性迁移编译选项验证 | 测试通过 |
| 性能测试 | SPECCPU2017 INT rate | 测试通过 |
| 资料测试 | 文档无明显错误 | 测试通过 |

## 3.2   约束说明

无。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

不涉及。

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

不涉及。

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1. | -mmul-widen128<br/> -fkernel-pgo<br/> -mcpu=tsv110<br/> -fbuiltin-will-return<br/> -farray-widen-compare<br/> -fcrypto-accel-aes<br/> -fif-conversion-gimple<br/> -fuaddsub-overflow-match-all<br/> -ficp -ficp-speculatively <br/> -floop-crc<br/> -floop-sve-mode-opt<br/> -fipa-prefetch<br/> -fipa-ic<br/> --param=ipa-prefetch-distance-factor=100<br/> --param=ipa-prefetch-locality=3<br/> -fipa-struct-reorg=6<br/> -fipa-reorder-fields<br/> -fipa-struct-sfc<br/> -fipa-struct-sfc-bitfield<br/> -fipa-struct-sfc-shadow<br/> -ffind-with-sve<br/>  -floop-elim<br/> -fifcvt-allow-complicated-cmps<br/> --param=ifcvt-allow-register-renaming=2<br/> -ftree-slp-late<br/> -fif-split<br/> -fipa-struct-dfc<br/> -fipa-struct-dfc-bitfield<br/> -fipa-struct-dfc-shadow<br/> -fipa-alignment-propagation<br/> -fipa-localize-array<br/> -fipa-array-dse | <font color=green>■</font> | 编译选项接受性、编译通过及代码生成正确性验证通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.3 功能测试明细

**（1）基础功能测试**

- dejagnu、bstest、llvmcase、Anghabench、jotai、codedb、fuzz 测试项与基线一致。
- llvmcase 与 dejagnu 对比基线均无新增失败，测试通过。

**（2）自研特性迁移验证**

- 4.1.2 所列编译选项及参数完成接受性、编译通过、代码生成正确性验证，全部通过。
- 迁移特性覆盖 128 位乘法、SVE 向量化、过程间优化、循环优化、if-conversion、PGO 及后端流水优化等方向。

## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

SPECCPU2017 结果如下（单 P，192 线程）：

| 子项                  | gcc14.3.0 | 副版本gcc14.3 | 性能提升 |
| --------------------- | --------- | ------------- | -------- |
| 500.perlbench_r       | 540       | 560           | 3.70%    |
| 502.gcc_r             | 534       | 545           | 2.06%    |
| 505.mcf_r             | 407       | 1030          | 153.07%  |
| 520.omnetpp_r         | 279       | 324           | 16.13%   |
| 523.xalancbmk_r       | 419       | 485           | 15.75%   |
| 525.x264_r            | 1350      | 1310          | -2.96%   |
| 531.deepsjeng_r       | 611       | 667           | 9.17%    |
| 541.leela_r           | 573       | 677           | 18.15%   |
| 548.exchange2_r       | 1580      | 1560          | -1.27%   |
| 557.xz_r              | 353       | 349           | -1.13%   |
| SPECrate2017_int_base | 570       | 661           | 15.96%   |

**结论**：在 SPECCPU2017 INT rate 场景下，增强副版本 GCC14.3 对比开源 GCC 14.3.0 性能提升 15.96%，符合 15% 的需求。

### 4.3.2 可靠性/韧性测试结论

不涉及。

### 4.3.3 安全测试结论

不涉及。

## 4.4 资料测试结论

| 测试类型 | 测试内容     | 文档链接                                                     | 测试结论   |
| -------- | ------------ | ------------------------------------------------------------ | ---------- |
| 文档测试 | 外部文档测试 | https://gitcode.com/openeuler/compiler-docs/pull/108<br/>https://gitcode.com/openeuler/compiler-docs/pull/113 | 未发现问题 |

## 4.5 其他测试结论

无。

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称                | 测试用例数 | 用例执行结果 | 发现问题单数 |
| ----------------------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 | 11         | 成功         | 0            |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*
