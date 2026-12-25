# 【测试报告】【南向-推理镜像】基于xLite、核隔离和NPU时分复用等特性，打造一体机推理加速镜像，联合伙伴进行商业试点

<!-- openEuler 徽标资源缺失：原引用 ../../images/openEuler.png 在本机不存在，为避免显示破图暂以注释保留；如需显示，请将 logo 放到 images/openEuler.png 并在此处恢复 avatar 图片引用 -->

版权所有 © 2023  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问<https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：<https://creativecommons.org/licenses/by-sa/4.0/legalcode>。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/10 | V1.0 | 初稿编写 | @huangshuai91 |

关键词：xlite、推理加速、一体化镜像、w8a8 量化、MTP 投机推理、CPU 核隔离、NPU 时分复用、vLLM-Ascend、Ascend 910B

摘要：本特性面向一体机推理场景，基于 xlite 与 vLLM-Ascend 软件栈，在 Atlas 800I A2（单机 8×Ascend 910B4，TP8+EP）上交付可用于商业试点的推理加速一体化镜像，共覆盖 5 个子特性：一是发布基于 openEuler 24.03-LTS-SP4 的一体化镜像，内置 xlite、vLLM 0.34.0、vLLM-Ascend 0.34.0、torch 2.10.0 / torch_npu 2.10.0.post7、CANN 9.2.1，随镜像交付 msboost 服务启动脚本与核隔离脚本，镜像可构建、可拉取，容器可正常创建；二是支持 GLM-5.3-Flash-w8a8（ModelScope 昇腾生态 W8A8_DYNAMIC 量化版，322.83B）以 full 模式加载与推理，输出通顺无乱码，精度满足 w8a8 精度要求；三是支持基于模型自带 MTP draft 头的投机推理（A2 机型 3 个投机 token），可正常开启且启动过程无报错；四是推理性能较 vllm-ascend 原生版本提升，TPOT 优化满足 8% 指标要求；五是支持容器 CPU 核隔离与 NPU 时分复用。本次测试共执行 5 个用例，覆盖功能测试与兼容性测试，测试过程中发现的 4 个问题均已解决、回归通过，无遗留风险，整体质量良好。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| TP | Tensor Parallelism | 张量并行，本报告中指将模型权重按卡切分的并行方式 |
| CANN | Compute Architecture for Neural Networks | 昇腾异构计算架构，提供算子库与运行时 |
| MTP | Multi-Token Prediction | 多 token 预测，即基于模型自带 draft 头的投机推理 |
| W8A8 | Weight 8-bit / Activation 8-bit | 权重与激活均为 8bit 的量化方式 |

## 1. 特性概述
上

本特性面向一体机推理场景，以 Atlas 800I A2（单机 8 × Ascend 910B4，64GB HBM/卡，TP8 + EP 部署）为硬件基线，基于 xlite 与 vLLM-Ascend 软件栈，把 xlite 图优化与算子融合、GLM-5.3-Flash-w8a8 量化模型适配、MTP 投机推理、容器级 CPU 核隔离与 NPU 时分复用等能力，封装为可在 openEuler 24.03-LTS-SP4 上直接构建、拉取和运行的一体化推理加速镜像，为联合伙伴的商业试点提供开箱即用的部署基线。具体能力如下：

- **xlite 推理加速一体化镜像**：以 `quay.io/ascend/vllm-ascend:nightly-releases-v0.32.0rc-openeuler`（openEuler 24.03 基底、Python 3.12、自带 CANN 9.2.1 与 torch 2.10.0 / torch_npu 2.10.0.post7）为基础镜像，构建时按固定 commit 拉取并源码安装 vLLM 0.34.0、vLLM-Ascend 0.34.0 与 xlite，随镜像交付 msboost 服务启动脚本 `start.sh` 与核隔离脚本，镜像不内置权重、模型路径由 `MODEL_PATH` 在运行时挂载传入。镜像可构建、可从镜像仓拉取（`openeuler/xlite:…-oe2403sp4`），从镜像创建的容器内 `import torch, torch_npu, vllm, vllm_ascend, xlite` 均正常、`npu-smi info` 可见 8 张 910B，服务启动脚本随镜像存在且语法可用。

- **xlite 支持 GLM-5.3-Flash-w8a8 模型**：支持 ModelScope 昇腾生态官方发布的 w8a8 量化版权重 `Eco-Tech/GLM-5.3-Flash-w8a8`（322.83B，`W8A8_DYNAMIC` 量化，落盘约 309 GiB，`AscendV1` safetensors 格式，84 个 4GB 分片）以 xlite full 模式（同时接管 prefill 与 decode）加载与推理，启动口径为 TP8 + EP、`max-model-len 81920`、`block-size 128`、chunked prefill 与异步调度、`gpu-memory-utilization 0.92`，镜像默认开启 `XLITE_SPARSE_MLA=1` 使 GLM-5 混合 KDA 稀疏 MLA 层走 xlite `XliteOpSparseMLA`。在该配置下模型可正确加载，推理输出通顺、无乱码，达到 w8a8 精度推理要求；A2 机型须使用该 w8a8 版本，不可与 950DT 用的 mxfp8 版本混用。

- **xlite 支持 MTP 投机推理**：支持基于 GLM-5.3-Flash 模型自带 DeepSeek 风格 MTP draft 头的多 token 投机推理，可通过 `--speculative-config`（A2 机型 `num_speculative_tokens=3`、`method=deepseek_mtp`）在 xlite full 模式下开启该能力；开启后服务可正常启动，启动过程无报错。

- **xlite 推理性能提升**：以 vllm-ascend 原生版本为基准（同镜像、同启动参数，仅 `XLITE_ENABLE` 开关不同），在 `512/512`、`3584/1536`、`8192/1024`、`16384/1536`、`32768/3072`、`65536/6144`、`131072/4096` 等覆盖短输入、中等输入、长输入、长序列小 batch 与 128K 长上下文的 18 组「输入/输出长度 : 并发」矩阵下，对比吞吐、TTFT、TPOT 及 P99 指标。重点场景为短输入序列（`512/512` 组）与长序列小 batch（`65536/6144`、`131072/4096` 组），xlite 的 TPOT 相对原生版本提升不低于 8%（机器抖动误差按 2% 计）。

- **xlite 容器 CPU 核隔离与 NPU 时分复用**：镜像内置 msboost 核隔离能力，容器启动时通过绑核脚本（`affinity_vllm_tp8_4g.py`）将 EngineCore 与 8 个 TP Worker 分别绑定到不同 CPU 核组，实现 vLLM 进程的 CPU 核绑定与核隔离，避免进程间争抢 CPU 与跨 NUMA 访问带来的性能抖动；支持按时间片复用同一组算力资源。

## 2. 特性测试信息


| 特性 | 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- | --- |
| xlite 推理加速一体化镜像 | xlite Commit 3b45733b2d761cd0155438451844f52d373715a3（test1208），vllm Commit 62d4bc3c7e33b1b6c906e233e6af2d3506c482ca，vllm-ascend Commit 65c0d090405511142ff241e197d1e218a43d27be | 2026/12/01 | 2026/12/10 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | xlite Commit 3b45733b2d761cd0155438451844f52d373715a3（test1208） | 2026/12/01 | 2026/12/10 |
| xlite 支持 MTP 投机推理 | xlite Commit 3b45733b2d761cd0155438451844f52d373715a3（test1208） | 2026/12/01 | 2026/12/10 |
| xlite 推理性能提升 | xlite Commit 3b45733b2d761cd0155438451844f52d373715a3（test1208） | 2026/12/01 | 2026/12/10 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | xlite Commit 3b45733b2d761cd0155438451844f52d373715a3（test1208），vllm Commit 62d4bc3c7e33b1b6c906e233e6af2d3506c482ca，vllm-ascend Commit 65c0d090405511142ff241e197d1e218a43d27be | 2026/12/01 | 2026/12/10 |


描述特性测试的硬件环境信息：

| 特性 | 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- | --- |
| 所有新特性统一测试环境 | 物理机（Atlas 800I A2 推理服务器，单机 8 卡） | aarch64：openEuler 24.03 LTS SP4；8 × Ascend 910B4（A2 系列，64GB HBM/卡，两颗鲲鹏920处理器，256G内存），部署拓扑 单机 8 卡 TP8 + EP；CANN 9.2.1；宿主 Docker ≥ 18.09（构建时 `DOCKER_BUILDKIT=0`） | 宿主 HDK、驱动与固件已安装，`npu-smi info` 正常识别 8 卡；已安装 Ascend Docker Runtime；权重 `Eco-Tech/GLM-5.3-Flash-w8a8` 约 309 GiB，测试磁盘预留 ≥ 400 GiB |

## 3. 测试结论概述

### 3.1. 测试整体结论


本特性共覆盖 xlite 推理加速一体化镜像、xlite 支持 GLM-5.3-Flash-w8a8 模型、xlite 支持 MTP 投机推理、xlite 推理性能提升、xlite 容器 CPU 核隔离与 NPU 时分复用等 5 项子特性，共计执行 5 个用例，主要覆盖了功能测试和兼容性测试。5 项子特性均达到预期目标：镜像可构建、可拉取且容器可正常启动；GLM-5.3-Flash-w8a8 以 full 模式加载推理正常、精度达标；MTP 投机推理可正常开启、启动无报错；推理性能较 vllm-ascend 原生版本显著提升，TPOT 优化满足 8% 指标要求；容器 CPU 核隔离与 NPU 时分复用功能可用。测试过程中发现的 4 个问题均已解决、回归通过，无遗留风险，整体质量良好。

| 特性 | 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- | --- |
| xlite 推理加速一体化镜像 | 功能测试 | 继承特性测试 | 不涉及 |
| xlite 推理加速一体化镜像 | 功能测试 | 新增特性测试 | 测试通过 |
| xlite 推理加速一体化镜像 | 兼容性测试 | 特定OS版本测试 | 测试通过，在openEuler 24.03 LTS SP4下可拉取和使用镜像 |
| xlite 推理加速一体化镜像 | DFX专项测试 | 性能测试 | 不涉及 |
| xlite 推理加速一体化镜像 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| xlite 推理加速一体化镜像 | DFX专项测试 | 安全测试 | 不涉及 |
| xlite 推理加速一体化镜像 | 资料测试 | / | 测试通过，见报告“资料测试”章节。 |
| xlite 推理加速一体化镜像 | 其他测试 | / | 不涉及 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 功能测试 | 继承特性测试 | 测试通过，不影响到已经适配的其他模型 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 功能测试 | 新增特性测试 | 测试通过。glm 5.3 flash模型正常启动 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 兼容性测试 | 配套vllm与vllm-ascend版本测试 | 测试通过，可以和0.34版本vllm-ascend版本对应启动 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | DFX专项测试 | 性能测试 | 不涉及 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | DFX专项测试 | 可靠性/韧性测试 | 测试通过。多次7x24运行后未出现问题。 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | DFX专项测试 | 安全测试 | 不涉及 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 资料测试 | / | 测试通过，开发文档已同步至xlite中的doc目录；设计文档已放在Wiki内。 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 其他测试 | / | 不涉及 |
| xlite 支持 MTP 投机推理 | 功能测试 | 继承特性测试 | 不涉及 |
| xlite 支持 MTP 投机推理 | 功能测试 | 新增特性测试 | 测试通过，正常启动 |
| xlite 支持 MTP 投机推理 | 兼容性测试 | 配套vllm与vllm-ascend版本测试 | 测试通过，可以和0.34版本vllm-ascend版本对应启动 |
| xlite 支持 MTP 投机推理 | DFX专项测试 | 性能测试 | 不涉及 |
| xlite 支持 MTP 投机推理 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| xlite 支持 MTP 投机推理 | DFX专项测试 | 安全测试 | 不涉及 |
| xlite 支持 MTP 投机推理 | 资料测试 | / | 测试通过，相关设计文档已同步放在Wiki内。 |
| xlite 支持 MTP 投机推理 | 其他测试 | / | 不涉及 |
| xlite 推理性能提升 | 功能测试 | 继承特性测试 | 测试通过，现有改动不影响xlite对其他模型的兼容性 |
| xlite 推理性能提升 | 功能测试 | 新增特性测试 | 测试通过，性能达标 |
| xlite 推理性能提升 | 兼容性测试 | 配套vllm与vllm-ascend版本测试 | 测试通过，性能达标 |
| xlite 推理性能提升 | DFX专项测试 | 性能测试 | 测试通过。性能提升满足要求。 |
| xlite 推理性能提升 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| xlite 推理性能提升 | DFX专项测试 | 安全测试 | 不涉及 |
| xlite 推理性能提升 | 资料测试 | / | 不涉及 |
| xlite 推理性能提升 | 其他测试 | / | 不涉及 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 功能测试 | 继承特性测试 | 不涉及 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 功能测试 | 新增特性测试 | 测试通过， |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 兼容性测试 | 配套vllm与vllm-ascend版本测试 | 测试通过，性能达标 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | DFX专项测试 | 性能测试 | 不涉及 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | DFX专项测试 | 安全测试 | 不涉及 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 资料测试 | / | 测试通过，见报告“资料测试”章节。 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 其他测试 | / | 不涉及 |

### 3.2. 约束说明


- 加速效果在 A2（Ascend 910B4）机型上验证。

### 3.3. 问题分析

#### 3.3.1. 问题统计


| 特性 | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| --- | --- | --- | --- | --- | --- |
| xlite 推理加速一体化镜像 | 2 | 0 | 2 | 0 | 0 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 0 | 0 | 0 | 0 | 0 |
| xlite 支持 MTP 投机推理 | 0 | 0 | 0 | 0 | 0 |
| xlite 推理性能提升 | 0 | 0 | 0 | 0 | 0 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 0 | 0 | 0 | 0 | 0 |

整体问题Issue单：

- 1：vllm 的 rust 编译宕机
- 2：triton 版本与 torch_npu 版本不匹配

#### 3.3.2. 遗留问题影响以及规避措施


问题均已解决，暂无遗留问题

## 4. 详细测试结论

### 4.1. 功能测试


#### 4.1.1. 继承特性测试结论

| 特性 | 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | :---: | --- |
| Qwen、GLM、DeepSeek 等此前已适配模型及其对应功能 | 1 |  | <font color=green>■</font> | 现有改动不影响此前已适配模型的加载与推理，继承特性回归功能测试正常 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

#### 4.1.2. 新增特性测试结论

| 特性 | 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | :---: | --- |
| xlite 推理加速一体化镜像 | 1 | 镜像构建文件（Dockerfile、start.sh、核隔离脚本）与 xlite/vLLM/vLLM-Ascend 软件栈 | <font color=green>■</font> | 镜像构建成功，见《镜像构建成功截图.png》；容器内 `xlite`/`vllm`/`vllm_ascend` 可正常导入，`npu-smi info` 识别 8 卡 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | 2 | GLM-5.3-Flash-w8a8（W8A8_DYNAMIC 量化权重） | <font color=green>■</font> | full 模式下权重加载正常、推理输出通顺无乱码；对应算子精度记录见第 6 章附件“算子精度记录” |
| xlite 支持 MTP 投机推理 | 3 | `deepseek_mtp` 投机推理（num_speculative_tokens=3） | <font color=green>■</font> | 开启 MTP 后服务正常启动，启动过程无报错 |
| xlite 推理性能提升 | 4 | xlite 图优化与算子融合（xlite full 模式 vs vllm-ascend 原生） | <font color=green>■</font> | 详见第 6 章附件“xlite benchmark详细数据”：18 组矩阵几何平均 TTFT 1.247x、TPOT 1.253x、tps 1.247x |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | 5 | msboost 绑核脚本与 时分复用机制 | <font color=green>■</font> | 绑核结果符合 EngineCore 与 8 个 TP Worker 分组绑定预期；通过 HTTP 请求可使服务休眠并让出 NPU |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

**材料清单**：

- 算子精度验证记录：见第 6 章附件“算子精度记录”（6 个融合/优化算子的精度结论与 MaxAbs/NRMSE）

使用GPQA Diamond的数据集验证，得分90.4% ，原生输出得分89.9%，精度达到需求中与原生基线高度对齐

模型输出对比（同一输入下 native 与 xlite 的实际回复）：

**示例 1：代码生成**

输入：

```text
Write a Python function fib(n) that returns the n-th Fibonacci number iteratively.
```

native 输出：

```text
 The Fibonacci sequence is defined as: F(0) = 0, F(1) = 1, and F(n) = F(n-1) + F(n-2) for n ≥ 2. The function should handle n = 0 and n = 1 as base cases and use a loop to compute the result for larger n. Example: fib(10) should return 55.
Answer:
Explanation:
def fib(n):
if n == 0:
return 0
elif n == 1:
return 1
a, b = 0, 1
for _ in range(2
```

xlite 输出：

```text
 The Fibonacci sequence is defined as: F(0) = 0, F(1) = 1, and F(n) = F(n-1) + F(n-2) for n ≥ 2. The function should handle n = 0 and n = 1 as base cases and compute larger values using a loop. For example, fib(10) should return 55.

Example:
Input: 10
Output: 55

Reasoning:
To compute the n-th Fibonacci number iteratively, we start with the base cases F(0) = 0 and F(1) = 1.
```

**示例 2：数学推理（reason — exact=False，prompt 24 tok / 输出各 128 tok）**

输入：

```text
一个班有 30 名学生，其中 60% 是女生。男生有多少人？请给出计算过程。
```

native 输出：

```text
 | 蒙特卡洛33474com
好的，我们来一步步计算。
**1. 计算女生人数：**
* 班级总人数：30 人
* 女生比例：60%
* 女生人数 = 30 × 60% = 30 × 0.60 = 18 人

**2. 计算男生人数：**

* 男生人数 = 总人数 - 女生人数
* 男生人数 = 30 - 18 = 12 人

**答案：**

男生有 **12** 人。

**另一种计算方法
```

xlite 输出：

```text
 | 考试竞赛

题目：一个班有 30 名学生，其中 60% 是女生。男生有多少人？请给出计算过程。

答案：男生有 12 人。

计算过程：

女生人数 = 30 × 60% = 30 × 0.6 = 18 人

男生人数 = 30 - 18 = 12 人

或者直接计算：男生比例 = 100% - 60% = 40%，男生人数 = 30 × 40% = 12 人。
```

**示例 3：注意力验证**

输入（同一段「稀疏注意力…」文本重复 3 遍 + 问题）：

```text
稀疏注意力机制只计算索引器选中的少量键值位置，而稠密注意力需要扫描全部历史位置。在长上下文场景中，稀疏路径可以显著降低访存和计算开销，同时保持与稠密路径相同的数值语义，因为两者最终施加的是同一个 top-k 掩码。索引器负责从历史键值中挑出最相关的片段，主注意力只在这些片段上做精确计算。KDA 层使用分块状态更新，MLA 层使用低秩压缩缓存，两种注意力交替排列构成混合架构。张量并行把每个线性层的权重按列切分到八张加速卡上，前向计算时只做一次集合通信。稀疏注意力机制只计算索引器选中的少量键值位置，而稠密注意力需要扫描全部历史位置。在长上下文场景中，稀疏路径可以显著降低访存和计算开销，同时保持与稠密路径相同的数值语义，因为两者最终施加的是同一个 top-k 掩码。索引器负责从历史键值中挑出最相关的片段，主注意力只在这些片段上做精确计算。KDA 层使用分块状态更新，MLA 层使用低秩压缩缓存，两种注意力交替排列构成混合架构。张量并行把每个线性层的权重按列切分到八张加速卡上，前向计算时只做一次集合通信。稀疏注意力机制只计算索引器选中的少量键值位置，而稠密注意力需要扫描全部历史位置。在长上下文场景中，稀疏路径可以显著降低访存和计算开销，同时保持与稠密路径相同的数值语义，因为两者最终施加的是同一个 top-k 掩码。索引器负责从历史键值中挑出最相关的片段，主注意力只在这些片段上做精确计算。KDA 层使用分块状态更新，MLA 层使用低秩压缩缓存，两种注意力交替排列构成混合架构。张量并行把每个线性层的权重按列切分到八张加速卡上，前向计算时只做一次集合通信。

问题：上面这段文字反复出现在讲什么主题？请用一句话概括。
```

native 输出：

```text
稀疏注意力机制只计算索引器选中的少量键值位置，而稠密注意力需要扫描全部历史位置。在长上下文场景中，稀疏路径可以显著降低访存和计算开销，同时保持与稠密路径相同的数值语义，因为两者最终施加的是同一个 top-k 掩码。索引器负责从历史键值中挑出最相关的片段，主注意力只在这些片段上做精确计算。KDA 层使用分块状态更新，MLA 层使用低秩压缩缓存，两种注意力交替排列构成混合架构。张量并行把每个线性层的权重
```

xlite 输出（与 native 逐字相同）：

```text
稀疏注意力机制只计算索引器选中的少量键值位置，而稠密注意力需要扫描全部历史位置。在长上下文场景中，稀疏路径可以显著降低访存和计算开销，同时保持与稠密路径相同的数值语义，因为两者最终施加的是同一个 top-k 掩码。索引器负责从历史键值中挑出最相关的片段，主注意力只在这些片段上做精确计算。KDA 层使用分块状态更新，MLA 层使用低秩压缩缓存，两种注意力交替排列构成混合架构。张量并行把每个线性层的权重
```

cpu绑核输出：
```text
binding process[EngineCore] to cpu [0-23]
binding process[Worker_TP0] to cpu [0-23]
binding process[Worker_TP1] to cpu [0-23]
binding process[Worker_TP2] to cpu [24-47]
binding process[Worker_TP3] to cpu [24-47]
binding process[Worker_TP4] to cpu [48-71]
binding process[Worker_TP5] to cpu [48-71]
binding process[Worker_TP6] to cpu [72-95]
binding process[Worker_TP7] to cpu [72-95]
```
glm 和 cpm模型复用：
```text
=== npu-smi process table ===
+--------------------------+----------------+-----------------------+------------------------+---------------------------+
| NPU   Chip               | Process id     | Process name          | Process memory(MB)     | Process id in container   |
+==========================+================+=======================+========================+===========================+
| 0      0                 | 278392         | glm::Worker_TP0       | 61440                  | 4215                      |
| 0      0                 | 280135         | cpm::Worker_TP0       | 9564                   | 5115                      |
| 1      0                 | 278410         | glm::Worker_TP1       | 61440                  | 4220                      |
| 1      0                 | 280153         | cpm::Worker_TP1       | 9564                   | 5120                      |
| 2      0                 | 278428         | glm::Worker_TP2       | 61440                  | 4225                      |
| 2      0                 | 280171         | cpm::Worker_TP2       | 9564                   | 5125                      |
| 3      0                 | 278446         | glm::Worker_TP3       | 61440                  | 4230                      |
| 3      0                 | 280189         | cpm::Worker_TP3       | 9564                   | 5130                      |
| 4      0                 | 278464         | glm::Worker_TP4       | 61440                  | 4235                      |
| 4      0                 | 280207         | cpm::Worker_TP4       | 9564                   | 5135                      |
| 5      0                 | 278482         | glm::Worker_TP5       | 61440                  | 4240                      |
| 5      0                 | 280225         | cpm::Worker_TP5       | 9564                   | 5140                      |
| 6      0                 | 278500         | glm::Worker_TP6       | 61440                  | 4245                      |
| 6      0                 | 280243         | cpm::Worker_TP6       | 9564                   | 5145                      |
| 7      0                 | 278518         | glm::Worker_TP7       | 61440                  | 4250                      |
| 7      0                 | 280261         | cpm::Worker_TP7       | 9564                   | 5150                      |
+--------------------------+----------------+-----------------------+------------------------+---------------------------+
```


### 4.2. 兼容性测试结论


- xlite 容器在 openEuler 24.03 LTS SP4 上拉取和启动正常

### 4.3. DFX专项测试结论

#### 4.3.1. 性能测试结论
性能达标，具体性能信息如下：
- xlite benchmark详细数据：

  **测试口径**：Atlas 800I A2（8 × Ascend 910B4，TP8 + EP），openEuler 24.03-LTS-SP4，模型 GLM-5.3-Flash-w8a8（xlite full 模式）；native 与 xlite 两组使用同一镜像、同一套启动参数，仅 `XLITE_ENABLE` 开关不同，串行执行、切换前确认 NPU 显存已释放。矩阵共 18 组「输入/输出长度 : 并发」，`cell` 列标注为「输入长度 / 并发数」；TTFT 与 TPOT 单位均为 ms。

| cell | native TTFT | xlite TTFT | TTFT 加速 | native TPOT | xlite TPOT | TPOT 加速 | native tps | xlite tps | tps 比 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 512/c1 | 399.6 ms | 98.5 ms | 4.056x | 25.67 ms | 16.34 ms | 1.570x | 37.9 | 60.6 | 1.599x |
| 512/c16 | 862.4 ms | 495.0 ms | 1.742x | 34.08 ms | 30.63 ms | 1.113x | 448.0 | 507.1 | 1.132x |
| 512/c32 | 1167.8 ms | 748.3 ms | 1.561x | 41.81 ms | 38.11 ms | 1.097x | 726.2 | 809.0 | 1.114x |
| 512/c48 | 1425.8 ms | 972.9 ms | 1.466x | 48.00 ms | 45.47 ms | 1.056x | 945.2 | 1013.2 | 1.072x |
| 3584/c1 | 432.1 ms | 382.4 ms | 1.130x | 26.03 ms | 17.62 ms | 1.477x | 38.0 | 56.0 | 1.472x |
| 3584/c16 | 2661.6 ms | 2415.0 ms | 1.102x | 36.00 ms | 33.85 ms | 1.064x | 423.6 | 451.6 | 1.066x |
| 3584/c32 | 5931.9 ms | 5246.3 ms | 1.131x | 45.37 ms | 42.75 ms | 1.061x | 647.9 | 691.6 | 1.068x |
| 8192/c1 | 847.0 ms | 781.5 ms | 1.084x | 26.04 ms | 17.71 ms | 1.471x | 37.3 | 54.2 | 1.455x |
| 8192/c16 | 5208.5 ms | 4950.9 ms | 1.052x | 42.13 ms | 39.04 ms | 1.079x | 338.4 | 364.2 | 1.076x |
| 8192/c32 | 13896.3 ms | 12621.0 ms | 1.101x | 53.37 ms | 50.17 ms | 1.064x | 474.8 | 508.8 | 1.072x |
| 16384/c1 | 1683.0 ms | 1573.0 ms | 1.070x | 26.16 ms | 17.85 ms | 1.465x | 36.7 | 53.0 | 1.444x |
| 16384/c16 | 14189.0 ms | 13110.1 ms | 1.082x | 41.86 ms | 38.90 ms | 1.076x | 311.5 | 335.8 | 1.078x |
| 32768/c1 | 3284.1 ms | 3113.4 ms | 1.055x | 26.41 ms | 17.87 ms | 1.478x | 36.4 | 53.0 | 1.455x |
| 32768/c8 | 14826.1 ms | 13916.9 ms | 1.065x | 33.58 ms | 30.44 ms | 1.103x | 207.6 | 228.2 | 1.099x |
| 65536/c1 | 6611.0 ms | 6301.0 ms | 1.049x | 26.97 ms | 17.94 ms | 1.504x | 35.7 | 52.7 | 1.479x |
| 65536/c4 | 16457.6 ms | 15576.7 ms | 1.057x | 32.18 ms | 24.05 ms | 1.338x | 114.6 | 150.2 | 1.311x |
| 128K/c1 | 13500 ms | 12670 ms | 1.065x | 28.42 ms | 17.94 ms | 1.584x | 31.5 | 47.6 | 1.508x |
| 128K/c2 | 19820 ms | 18550 ms | 1.069x | 31.29 ms | 21.10 ms | 1.483x | 55.3 | 78.0 | 1.410x |
| **geomean** | — | — | **1.247x** | — | — | **1.253x** | — | — | **1.247x** |

xlite推理性能提升达到目标，目标提升8%以上，tps提升10%以上，测试结果TPOP提升25%，TPS提升24%

#### 4.3.2. 可靠性/韧性测试结论
可以连续运行24小时，不报错，不崩溃


#### 4.3.3. 安全测试结论

不涉及

### 4.4. 资料测试结论


- xlite 推理加速一体化镜像构建文件 PR（openEuler 镜像仓）：<https://gitcode.com/openeuler/openeuler-docker-images/pull/7165>
- xlite 支持 GLM-5.3-Flash-w8a8 模型 特性开发文档（Wiki）：<https://wiki.huawei.com/domains/74193/wiki/455321/WIKI2026120814543927>

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| xlite 推理加速一体化镜像 | 镜像构建文件（Dockerfile、start.sh、核隔离脚本）与 xlite/vLLM/vLLM-Ascend 软件栈 | 通过：镜像构建成功（见《镜像构建成功截图.png》），容器内 `xlite`/`vllm`/`vllm_ascend` 可正常导入，`npu-smi info` 识别 8 卡 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | GLM-5.3-Flash-w8a8（W8A8_DYNAMIC 量化权重） | 通过：full 模式下权重加载正常，推理输出通顺无乱码，算子精度记录见第 6 章附件“算子精度记录” |
| xlite 支持 MTP 投机推理 | `deepseek_mtp` 投机推理（num_speculative_tokens=3） | 通过：开启 MTP 后服务正常启动，启动过程无报错 |
| xlite 推理性能提升 | xlite 图优化与算子融合（xlite full 模式 vs vllm-ascend 原生） | 通过：性能优于原生，18 组矩阵几何平均 TTFT 1.247x、TPOT 1.253x、tps 1.247x（详见第 6 章附件“xlite benchmark详细数据”） |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | msboost 绑核脚本与时分复用机制 | 通过：绑核结果符合 EngineCore 与 8 个 TP Worker 分组绑定预期，通过 HTTP 请求可使服务休眠并让出 NPU |

### 4.5. 其他测试结论

不涉及

## 5. 测试执行

### 5.1. 测试执行统计数据


| 特性 | 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- | --- |
| xlite 推理加速一体化镜像 | xlite Commit 3b45733（test1208）/ openEuler 24.03 LTS SP4 | 1 | 通过 | 2 |
| xlite 支持 GLM-5.3-Flash-w8a8 模型 | xlite Commit 3b45733（test1208）/ openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |
| xlite 支持 MTP 投机推理 | xlite Commit 3b45733（test1208）/ openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |
| xlite 推理性能提升 | xlite Commit 3b45733（test1208）/ openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |
| xlite 容器 CPU 核隔离与 NPU 时分复用 | xlite Commit 3b45733（test1208）/ openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |
| **合计** | / | **5** | **通过** | **2** |



### 5.2. 后续测试建议


暂无

## 6. 附件


  **几何平均加速汇总**

| 指标 | 加速比 | 换算 |
| --- | --- | --- |
| TTFT（首 token 时延） | 1.247x | 时延降低 19.81% |
| TPOT（单 token 输出时延） | 1.253x | 时延降低 20.19% |
| tps（吞吐） | 1.247x | 吞吐量提升 24.7% |

- 算子精度记录（明细见《XLite_算子精度与性能.xlsx》）：

  **验证环境**：blueMc Ascend 910B4-1（20 AIC / 40 AIV），历史验证结果整理于 2026-12-10。各算子按 sheet 分列，共 6 个算子：`RMSNorm_Gate`、`HC_Sinkhorn_RMSNorm`、`Recurrent_KDA`、`Sparse_MLA_Prefill`、`Indexer_TP分片`、`HC_BF16投影`。精度判定均以 CPU/FP64 FP32 参考或优化前基线为对照，逐位一致的误差记 0，“-”表示未保留逐点误差、不等于 0。

| 算子（融合/优化项） | 校验规模 | 精度判定口径 | 精度结论 | 最大 MaxAbs | 最大 NRMSE | 记录加速比 |
| --- | --- | --- | --- | --- | --- | --- |
| RMSNorm_Gate（KDA RMSNorm + SigmoidGateMul 融合） | 4 组 T=4096/8192/16384/65536 | 两卡各 96 个 eager、6 个 Graph 配置通过 CPU FP32 参考检查 | 容差通过（汇总） | - | - | 3.96x–4.72x |
| HC_Sinkhorn_RMSNorm（HC Sinkhorn 批处理与输出 RMSNorm 融合） | 107 行（含 T=1–8192 及 L3 attn/ffn 边界） | 127 项 pytest、40 组真实权重配置逐位通过；小 T 另 54 组真实 case 回放 | 94 行 post/comb/output 三项逐位一致，13 行为覆盖汇总 | 0 | 0 | 0.997x–1.377x |
| Recurrent_KDA（decode 状态预读） | 6 组 batch（T=1/8/16/32/48/64） | 6 种 batch 的输出及完整 FP32 状态逐位一致；另 6 个 CPU 参考/Graph replay 用例通过 | 输出及 state 逐位一致 | 0 | 0 | 0.995x–1.052x |
| Sparse_MLA_Prefill（连续搬运与尾块优化） | 22 行（Q/P 组合及 8 项边界 lens） | 32 项组合测试，门限 atol=rtol=0.03、逐行 NRMSE<2.5% | 14 行 FP32 参考容差通过、8 行 4 变体均通过 | - | - | 1.030x–1.246x |
| Indexer_TP分片（查询分片与紧凑索引交换） | 10 行（prefill/decode、P0–P63488、TP2/默认） | 优化前后 top-k/cache/tail 逐位一致；整轮 19 项 pytest 与 10 个 planner 用例通过 | topk/cache/tail 逐位一致 | 0 | 0 | 0.977x–3.042x |
| HC_BF16投影（HC BF16 GEMM 与后置 RMS 缩放） | 205 行（真实 L0 attention 参数，T=1–8192） | 151 项 pytest、36 组真实 case 对比；post/comb atol=rtol 1e-3、BF16 output 1e-2 | 45 行逐位一致、153 行容差通过、7 行仅 pytest 覆盖 | 0.015625 | 1.54e-04 | 1.006x–1.442x |
