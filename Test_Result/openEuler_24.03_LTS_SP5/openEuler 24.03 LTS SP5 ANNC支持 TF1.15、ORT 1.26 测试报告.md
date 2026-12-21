![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订   版本 | 修改描述                                                     | 作者   |
| ---------- | ----------- | ------------------------------------------------------------ | ------ |
| 2026/12/09 | v1.0        | 基于TF1.15/ORT1.26 完成ANNC特性使能，通过融合算子、矩阵乘优化完成指定模型/算子性能优化 | 林涵杰 |

关键词：ANNC，TF1.15，ORT1.26，图算融合，tensordot

摘要：本报告针对 openEuler 24.03 LTS SP5 上基于 TF1.15 与 ORT1.26 完成 ANNC 特性使能开展功能与性能测试。功能测试覆盖插件自动加载、图优化正确性、tensordot 模式匹配与替换、多融合算子及 ORT EP 接入与 pipeline 优化；同时复测 3 项继承特性（TF 原生 Embedding 图优化、layout matmul 常量打包折叠、核心图算融合算子适配鲲鹏 950）。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| ANNC   | AI Native Neural Compiler | AI 图编译器 |
| TF     | TensorFlow | 开源深度学习框架 |
| ORT    | ONNX Runtime | ONNX 推理运行时 |
| GEMM   | General Matrix Multiply | 通用矩阵乘 |

# 1     特性概述

ANNC支持推理框架onnxruntime 1.26和TF 1.15，通过融合算子、矩阵乘优化完成指定模型/算子性能优化，时延平均降低5%，挑战10%。相关能力包括：

- 新增特性：
  - ANNC适配TF 1.15版本；
  - tensordot 模式匹配与算子替换；
  - ANNC支持batch matmul等融合算子优化；
  - ONNX Runtime EP 接入与 pipeline 优化；
- 继承特性：
    - TF 原生 Embedding 算子图优化；
    - layout matmul 常量数据打包折叠优化；
    - 核心图算融合算子适配鲲鹏 950。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称                    | 测试起始时间 | 测试结束时间 |
| --------------------------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC6 | 2026/12/05   | 2026/12/09   |

描述特性测试的硬件环境信息

| 硬件型号    | 硬件配置信息                    | 备注     |
| ----------- | ------------------------------- | -------- |
| Kunpeng 950 | openEuler 24.03 LTS SP5(docker) | 功能测试 |
| Kunpeng 950 | openEuler 24.03 LTS SP5(docker) | 性能测试 |

# 3     测试结论概述

## 3.1   测试整体结论

功能测试：覆盖插件自动加载、图优化正确性、tensordot 模式匹配与替换、多融合算子、ORT EP 接入与 pipeline 优化，共 8 个用例全部通过；另复测 3 项继承特性，全部通过，未发现问题，无遗留风险，整体质量良好。

性能测试：测试项一**基于单算子模拟负载 TF1.15 tensordot（GEMM=3 权重预打包）三用例平均时延降低11.67%**，达到 5% 目标并超过 10% 挑战值；测试项二**基于模拟负载 ORT1.26 四模型端到端平均时延降低 13.29%**，达到 5% 目标并超过 10% 挑战值，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | -------- |
| 继承特性测试 | 继承特性：TF 原生 Embedding 算子图优化 | 测试通过 |
| 继承特性测试 | 继承特性：layout matmul 常量数据打包折叠优化 | 测试通过 |
| 继承特性测试 | 继承特性：核心图算融合算子适配鲲鹏 950 | 测试通过 |
| 功能测试 | ANNC 插件自动加载验证 | 测试通过 |
| 功能测试 | 图优化正确性验证 | 测试通过 |
| 功能测试 | tensordot 模式匹配验证 | 测试通过 |
| 功能测试 | tensordot 算子替换正确性验证 | 测试通过 |
| 功能测试 | fusedmarkedmul/batchedmatmuladd 融合正确性 | 测试通过 |
| 功能测试 | layernorm/fusedtensordotmatmul 融合正确性 | 测试通过 |
| 功能测试 | ANNC EP 接入验证 | 测试通过 |
| 功能测试 | EP 捕获与 pipeline 优化正确性 | 测试通过 |
| 性能测试 | TF1.15 tensordot 图算融合 | 测试通过 |
| 性能测试 | ORT1.26 四模型图算融合 | 测试通过 |
| 资料测试 | 文档无明显错误 | 测试通过 |

## 3.2   约束说明

性能测试相关软件版本：

| 软件/组件 | 版本约束 |
| --------- | -------- |
| ANNC | 0.1.0-1.20261126gitc4f2446f |
| TensorFlow | 1.15.0 |
| ONNX Runtime | 1.26.0 |
| Python | TF1.15 组 3.7.16；ORT 组 3.11.6 |
| NumPy | 1.19.5 / 1.26.4 |
| protobuf | 3.20.3 |
| GCC | 12.3.1 |
| LLVM/MLIR | 20 |
| GEMM-ASM | 0.1.0（build ID `b53cc4e6…`） |
| 容器规格 | 16C32T |

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

不涉及。

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | TF 原生 Embedding 算子图优化提高推理性能 | <font color=green>■</font> | 4 组 KP Embedding 融合与 fast codegen 均 rc=0，生成 KPFused* 算子；模式识别用例 3/3 PASS |
| 2 | layout matmul 常量数据打包折叠优化 | <font color=green>■</font> | packb 打包 kernel、rhs_packing=packed/prepacked、annc_jit_packed_rhs_v1 均生成；端到端 prepack P01/P02/P03 的 packing_verified 均为 True |
| 3 | 核心图算融合算子适配鲲鹏 950 | <font color=green>■</font> | 融合内核为 ARM aarch64.so，含 mlir_ciface_fused_tensordot_matmul_* 入口；KP 融合 fast codegen 成功 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | ANNC 插件自动加载验证 | <font color=green>■</font> | 插件加载与初始化完成，推理无报错 |
| 2 | 图优化正确性验证 | <font color=green>■</font> | 与基线一致 |
| 3 | tensordot 模式匹配验证 | <font color=green>■</font> | 模式正确识别 |
| 4 | tensordot 算子替换正确性验证 | <font color=green>■</font> | 替换后与基线一致 |
| 5 | fusedmarkedmul/batchedmatmuladd 融合正确性 | <font color=green>■</font> | 融合前后输出一致 |
| 6 | layernorm/fusedtensordotmatmul 融合正确性 | <font color=green>■</font> | 融合前后输出一致 |
| 7 | ANNC EP 接入验证 | <font color=green>■</font> | Session 创建成功 |
| 8 | EP 捕获与 pipeline 优化正确性 | <font color=green>■</font> | pipeline 结果与基线一致 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.3 功能测试明细

**（1）插件加载与图优化**

- TC-AR1-001：插件加载与初始化流程完成，推理无报错，输出 `shape=(64,256)`。
- TC-AR1-002：优化后输出与基线一致，`shape=(64,256)`，`max_abs=1.907e-05`，在允许误差内。

**（2）tensordot 模式匹配与多融合算子**

- TC-AR2-001：tensordot 模式被正确识别，实例数=1，输出 `shape=(8,16,24)`。
- TC-AR2-002：替换后输出与基线一致，`max_abs=0.000e+00`。

**（3）支持batch matmul等融合算子优化**

- TC-AR3-001：`markedmul=(8,16,24)`、`batchedmatmuladd=(8,16,24)`，融合前后输出一致。
- TC-AR3-002：`layernorm=(8,32)`、`tensordotmatmul=(8,16,16)`，融合前后输出一致。

**（4）ORT EP 接入与 pipeline**

- TC-AR4-001：ORT Session 创建成功、模型被捕获，输出 `shape=(8,32)`，捕获算子 `['Add','MatMul']`。
- TC-AR4-002：pipeline 优化结果与基线一致，`max_abs=0.000e+00`，捕获算子 `['Add','MatMul']`。

**（5）继承特性**

- TF 原生 Embedding 图优化：`annc-opt` 对 action-id-gather、embedding-padding、sparse-segment-reduce、target-behavior-interaction 4 组图执行配置化融合，退出码均为 0，生成 `KPFusedEmbeddingActionIdGatherR2x2`、`KPFusedEmbeddingPadding(Fast)`、`KPFusedSparseSegmentReduceI64Mean`、`KPFusedTargetBehaviorInteraction`；`annc-asm --annc-fast-codegen` 退出码均为 0。
- layout matmul 常量打包折叠：`gemm-pack-and-abi.mlir` rc=0（`packb` 3 处、生成 NEON 微内核）；`gemm-jit-prepack-shared-input.mlir` rc=0（`rhs_packing=packed/prepacked`、`annc_jit_packed_rhs_v1`）；端到端 prepack P01/P02/P03 的 `measurement_complete`、`numeric_correct`、`fusion_executed`、`packing_verified` 均为 True。
- 核心图算融合算子适配鲲鹏 950：融合内核为 ARM aarch64 共享对象，含 `_mlir_ciface_fused_tensordot_matmul_66333456` 入口；`packing.jsonl` 记录 `packed=true` 及 `packed_fused_tensordot_matmul_66333456` 符号。

## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

性能测试包含两个测试项：测试项一基于单算子模拟负载 TF1.15 tensordot 验证图算融合性能，测试项二基于模拟负载 ORT1.26 四模型验证图算融合性能。

#### 4.3.1.1 **性能结果（测试项一：单算子模拟负载 TF1.15 tensordot，GEMM=3）**

平均时延

| 用例         | 原生 TF（μs） | ANNC（μs） | 时延降低率 |
| ------------ | ------------: | ---------: | ---------: |
| P01          |         93.99 |      86.53 |      7.93% |
| P02          |        645.74 |     566.92 |     12.21% |
| P03          |      8,320.85 |   7,084.82 |     14.85% |
| **算术平均** |             — |          — | **11.67%** |

P99 时延

| 用例         | 原生 TF（μs） | ANNC（μs） | 时延降低率 |
| ------------ | ------------: | ---------: | ---------: |
| P01          |        104.92 |      97.68 |      6.90% |
| P02          |        659.45 |     583.87 |     11.46% |
| P03          |      8,384.24 |   7,372.59 |     12.07% |
| **算术平均** |             — |          — | **10.14%** |

#### 4.3.1.2 **性能结果（测试项二：模拟负载 ORT1.26 四模型）**

平均时延

| 模型         | 原生 ORT（μs） | ANNC（μs） | 时延降低率 |
| ------------ | -------------: | ---------: | ---------: |
| `model1`     |        10,628.6 |    8,194.7 |     22.90% |
| `model2`     |        24,153.6 |   22,116.7 |      8.43% |
| `model3`     |         9,499.6 |    8,235.9 |     13.30% |
| `model4`     |       101,671.1 |   92,992.8 |      8.54% |
| **算术平均** |               — |          — | **13.29%** |

P99 时延

| 模型         | 原生 ORT（μs） | ANNC（μs） | 时延降低率 |
| ------------ | -------------: | ---------: | ---------: |
| `model1`     |       20,210.8 |   13,902.1 |     31.21% |
| `model2`     |       51,287.3 |   45,932.2 |     10.44% |
| `model3`     |       17,412.7 |   14,508.1 |     16.68% |
| `model4`     |      212,022.0 |  190,921.8 |      9.95% |
| **算术平均** |              — |          — | **17.07%** |

**结论**

1. 测试项一平均时延降低 **11.67%** ，达到 **5%** 目标并超过 **10%** 挑战值。
2. 测试项二的四个模型四类特殊融合站点命中数与参考文档预期完全一致（27/21、33、50/3、27/15），无 dropped；四模型端到端平均时延降低**13.29%**，达到 5% 目标并超过 10% 挑战值，四个模型均为正向提升。

### 4.3.2 可靠性/韧性测试结论

不涉及。

### 4.3.3 安全测试结论

不涉及。

## 4.4 资料测试结论
| 测试类型 | 测试内容     | 文档链接                                             | 测试结论   |
| -------- | ------------ | ---------------------------------------------------- | ---------- |
| 文档测试 | 外部文档测试 | https://gitcode.com/openeuler/compiler-docs/pull/122 | 未发现问题 |

## 4.5 其他测试结论

无。

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称                | 测试用例数 | 用例执行结果 | 发现问题单数 |
| ----------------------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC6 | 18         | 成功         | 0            |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*
