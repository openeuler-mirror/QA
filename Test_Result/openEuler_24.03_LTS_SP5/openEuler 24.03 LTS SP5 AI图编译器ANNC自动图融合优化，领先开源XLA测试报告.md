![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订   版本 | 修改描述                                     | 作者   |
| ---------- | ----------- | -------------------------------------------- | ------ |
| 2026/12/09 | v1.0        | AI图编译器自动图融合优化，领先开源XLA性能20% | 林涵杰 |

关键词：ANNC，图编译器，图融合，XLA

摘要：本报告针对 openEuler 24.03 LTS SP5 上 ANNC 自动图融合优化特性开展功能与性能测试。功能测试覆盖 KDNN 算子接入与回退、GEMM 常量折叠与复用、目标融合模式识别、优化算子加载注册与自动替换、TF2.20 模型解析及端到端正确性；性能测试基于 Model Zoo 五个推荐模型（wide_and_deep、dlrm、deepfm、dffm、dssm），对比开源 XLA 基线及 ANNC 优化版本的吞吐量。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| ANNC   | AI Native Neural Compiler | AI 图编译器 |
| XLA    | Accelerated Linear Algebra | 加速线性代数编译器 |
| GEMM   | General Matrix Multiply | 通用矩阵乘 |
| KDNN   | Kunpeng Deep Neural Network | 鲲鹏深度神经网络加速库 |
| TF     | TensorFlow | 开源深度学习框架 |

# 1     特性概述

功能要求：实现SVE向量化优化、高性能融合算子、常量折叠优化等。

性能要求：在model zoo模型上平均性能提升20%。

相关特性均由 ANNC V2 图优化管线控制，可按需组合开启：

- 新增特性：
  - 矩阵乘优化：支持接入 KDNN、GEMM 常量折叠、常量预计算复用及 Hip12/SVE GEMM 内核；
  - embedding 融合算子优化：识别 fusedembeddingwithhashbucket、batchedmatmul 等目标模式并替换为融合算子；
  - 支持TF 2.20端到端接入并优化：SavedModel 冻结为 GraphDef 后经 `annc-tf2atir` 解析转换，支持端到端优化。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称                    | 测试起始时间 | 测试结束时间 |
| --------------------------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC7 | 2026/12/05   | 2026/12/09   |

描述特性测试的硬件环境信息

| 硬件型号    | 硬件配置信息                    | 备注     |
| ----------- | ------------------------------- | -------- |
| Kunpeng 950 | openEuler 24.03 LTS SP5(docker) | 功能测试 |
| Kunpeng 950 | openEuler 24.03 LTS SP5(docker) | 性能测试 |

# 3     测试结论概述

## 3.1   测试整体结论 

功能测试：覆盖 KDNN 真实接入与回退、GEMM 常量折叠与复用、目标融合模式识别、优化算子 .so 加载注册与自动替换、TF2.20 模型解析及端到端正确性，未发现问题，无遗留风险，整体质量良好。

性能测试：基于 Model Zoo 五个推荐模型，对比开源 XLA 基线、仅 embedding 融合（GEMM=0）及 embedding 融合+矩阵乘（GEMM=99）三组配置。相对 XLA 基线，**embedding 融合使五模型平均吞吐量提升 10.93%，矩阵乘优化再提升 14.06%，两项同时使能五模型平均提升 26.32%**，达到并超过 20% 性能提升目标，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | -------- |
| 功能测试 | KDNN 算子接入与优化结果正确性 | 测试通过 |
| 功能测试 | KDNN 不可用回退验证 | 测试通过 |
| 功能测试 | GEMM 常量折叠与常量预计算复用 | 测试通过 |
| 功能测试 | 目标融合模式识别（含非目标负例） | 测试通过 |
| 功能测试 | 优化算子加载注册与替换等价性 | 测试通过 |
| 功能测试 | TF2.20 模型解析与结构完整性 | 测试通过 |
| 功能测试 | 优化算子注册与推理自动替换 | 测试通过 |
| 功能测试 | TF2.20 端到端正确性与算子生效确认 | 测试通过 |
| 性能测试 | embedding 融合优化（五模型平均 +10.93%） | 测试通过 |
| 性能测试 | 矩阵乘优化（五模型平均 +14.06%） | 测试通过 |
| 性能测试 | 两项优化同时使能（C/XLA，五模型平均 26.32%） | 测试通过 |
| 资料测试 | 文档无明显错误 | 测试通过 |

## 3.2   约束说明

性能测试相关软件版本：

| 软件/组件 | 版本约束 |
| --------- | -------- |
| ANNC | 0.1.0-1.20261126gitc4f2446f |
| TensorFlow | 2.20.0 |
| Python | 3.11.6 |
| NumPy | 1.26.4 |
| KDNN / GEMM | Hip12/SVE 配置（gemm_config_hip12_sve_v3） |

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

不涉及。

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

不涉及。

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | KDNN 接入与 GEMM 常量折叠 | <font color=green>■</font> | KDNN 接入/回退、GEMM 常量折叠与常量预计算复用均正确 |
| 2 | embedding 融合算子优化 | <font color=green>■</font> | 目标模式正确识别、非目标未误匹配，优化算子加载替换后输出一致 |
| 3 | TF 2.20端到端接入并优化 | <font color=green>■</font> | TF2.20 模型解析无信息丢失，优化算子注册并生效，端到端输出与原生一致 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.3 功能测试明细

**（1）KDNN 接入与 GEMM 常量折叠**

- TC-AR1-001：矩阵乘经 ANNC `--enable-kdnn` 路径编译通过，`rc=0`（KDNN 实现缺失时按设计回退 aarch64）。
- TC-AR1-002：KDNN 优化结果与基线一致，`shape=(64,256)`，`max_abs=0.000e+00`。
- TC-AR1-003：`KDNNDIR` 置空时自动回退默认 MatMul，回退日志命中 `fallback`，结果 `max_abs=0.000e+00`。
- TC-AR1-004：GEMM 常量折叠识别命中，输出 `max_abs=0.000e+00`。
- TC-AR1-005：常量预计算仅执行 1 次，5 次推理输出均正确。

**（2）embedding 融合算子优化**

- TC-AR2-001：`fusedembeddingwithhashbucket` 被识别为融合候选。
- TC-AR2-002：`batchedmatmul` 被识别为融合候选。
- TC-AR2-003：非目标模式未被错误识别/替换。
- TC-AR2-004：`libannc_gemm_codegen.so` 加载成功且具导出符号。
- TC-AR2-005：替换前后输出一致，`shape=(8,16)`，`max_abs=0.000e+00`。
- 使用 `configs/fusion/kp_embedding_patterns.json` 对 4 组 KP Embedding 图执行配置化融合与 fast codegen，均生成对应 `KPFused*` 自定义算子（action-id-gather、embedding-padding、sparse-segment-reduce、target-behavior-interaction）。

**（3）TF 2.20端到端接入并优化**

- TC-AR3-001：TF2.20 SavedModel 冻结为 GraphDef 后由 `annc-tf2atir` 解析，ATIR 含 6 类算子（含 `MatMul`），无 opaque 节点。
- TC-AR3-002：ATIR 结构与原图一致，共 6 类算子。
- TC-AR3-003：2 个优化算子注册成功，重复注册被拦截。
- TC-AR3-004：推理自动触发替换，1 个 MatMul 被融合算子替换且输出正确。
- TC-AR3-005：端到端输出与原生框架一致，`shape=(1,16)`，`max_abs=0.000e+00`。
- TC-AR3-006：优化算子进入执行路径并生效（`fused_embedding_with_hashbucket`、`batched_matmul`、`kdnn_matmul`）。

## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

基于 Model Zoo 五个推荐模型开展性能测试。

**优化配置**

| 用例 | 优化配置 | 运行环境 |
| ---- | -------- | -------- |
| A XLA | 原生 TF Serving 2.20 + 开源 XLA（`global_jit_level=2`，`--xla_cpu_compilation_enabled=true`） | TF intra/inter=24 |
| B 图融合 | A + ANNC V2，`ANNC_GEMM=0`（仅 embedding 及通用图融合） | TF intra/inter=24 |
| C 两项同时 | A + ANNC V2，`ANNC_GEMM=99`（embedding 融合 + 矩阵乘优化） | TF intra/inter=24 |

> 本次 ANNC 使用 V2 工具链：`annc-tf-pipeline-v2`、`libannc_optimizer.so`、`libannc_fused_op.so`（`build-v2`），并开启 `ANNC_ENABLE_LOWERING_CONTEXT_ABI=1`。

**测试配置与绑核**

| 用例 | 模型 | Batch | 压测参数 | Server | Client |
| ---- | ---- | ----- | -------- | ------ | ------ |
| A/B/C | wide_and_deep、dlrm、deepfm、dffm、dssm | 96/256/256/96/530 | 预热 50 请求后，perf_analyzer `-p 8000ms` 多测量窗口稳定后取吞吐；采用固定并发单点 27/47/30/34/33 | 独占绑核 | 独占绑核 |

**性能结果**

| 模型 | Batch | XLA | B 图融合（XLA+GEMM=0） | C 两项同时（XLA+GEMM=99） | embedding 融合（B/A） | 矩阵乘优化（C/B） | 两项对 XLA（C/A） |
|---|---:|---:|---:|---:|---:|---:|---:|
| wide_and_deep | 96 | 85,978 | 88,663 | 107,123 | +3.12% | +20.82% | +24.59% |
| dlrm | 256 | 497,230 | 596,274 | 660,523 | +19.92% | +10.78% | +32.84% |
| deepfm | 256 | 258,894 | 291,798 | 341,301 | +12.71% | +16.96% | +31.83% |
| dffm | 96 | 98,542 | 100,442 | 113,814 | +1.93% | +13.31% | +15.50% |
| dssm | 530 | 771,227 | 901,989 | 978,102 | +16.96% | +8.44% | +26.82% |
| **五模型算术平均** | — | — | — | — | **+10.93%** | **+14.06%** | **+26.32%** |

**结论**：相对 XLA 基线，embedding 融合使五模型平均提升 10.93%，矩阵乘优化再提升 14.06%，两项同时使能**五模型平均提升 26.32%**，达到并超过 20% 性能提升目标。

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

| 版本名称                    | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --------------------------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC7 | 31         | 成功         | 0            |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*
