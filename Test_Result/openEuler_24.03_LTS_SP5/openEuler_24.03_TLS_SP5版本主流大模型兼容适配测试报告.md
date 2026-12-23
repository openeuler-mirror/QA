# 【测试报告】大模型适配：结合大模型发布情况，完成主流大模型（暂定 Kimi/Minimax，具体以实际情况为准）0 day 兼容适配发布

![avatar](../../images/openEuler.png)

版权所有 © 2023  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问<https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：<https://creativecommons.org/licenses/by-sa/4.0/legalcode>。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/15 | V1.0 | 初稿编写 | @zhouweitong3 |

关键词：openEuler、大模型推理、0day 兼容适配、RoCE、NPU、OEPKGS

摘要：本报告针对主流大模型 0day 兼容适配特性，在 Atlas 800I A3 8 卡 NPU 节点上完成三项子特性测试：依据微信公众号指导，在 2 台 RoCE 互联节点上通过 vllm 推理服务完成 Kimi-K3.1-Pro 模型推理；在 1 台节点上以 Prefill/Decode 分离方式完成 openPangu-2.0-Flash 模型推理；以及 openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像，镜像容器内 OS 为 openEuler 24.03 LTS SP4，vllm/vllm-ascend 版本与原始镜像一致。测试主要覆盖功能测试和兼容性测试，共计执行 3 个用例，全部通过，未发现问题，无遗留风险。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| RoCE | RDMA over Converged Ethernet | 基于融合以太网的远程直接内存访问 |
| NPU | Neural Processing Unit | 神经网络处理器 |
| OEPKGS | Open External Packages Service | 开放软件包服务（openEuler 第三方软件包与容器镜像仓库） |

## 1. 特性概述

本特性结合主流大模型发布情况，依托 openEuler 与 vllm/vllm-ascend 推理技术栈，在昇腾 NPU 服务器上完成主流大模型 0day 兼容适配与推理验证。所有推理环境镜像的容器内 OS 均为 openEuler 24.03 LTS SP4。本特性主要提供以下基本能力：

- **根据微信公众号指导，成功在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型**：Kimi-K3.1-Pro（W4A8 量化权重，--quantization ascend）可在 openEuler 环境的 2 台 RoCE 互联 Atlas 800I A3 节点上，通过配套容器镜像 quay.io/ascend/vllm-ascend:kimi-k3.1-pro-a3-openeuler 完成推理；支持双机 EP+PP（专家并行 + 流水线并行）部署，两节点协同对外提供 vllm serve 推理服务。
- **根据微信公众号指导，成功在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型**：openPangu-2.0-Flash-Int8 可在 openEuler 环境的单台 Atlas 800I A3 节点上，通过内置 vllm / omni-npu 推理栈的 omniinfer 容器镜像（swr.cn-east-4.myhuaweicloud.com/omni-ci/omniinfer-a3-arm:release_1.2.1.post1-202607241407-vllm）完成推理；支持单机 Prefill/Decode（P/D）分离部署，P/D 实例错开 NPU 卡运行，KV Cache 经 LLMDataDistConnector 由机内 PCIe 传输，并启用 MC2 通信算子与 MTP 自投机解码加速推理；omni-proxy 作为统一对外入口提供推理服务，响应中同时包含思考过程（reasoning_content）与最终回答（content）。
- **openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像**：Kimi-K3.1-Pro 推理环境镜像已在 OEPKGS 上发布（openeuler/vllm-ascend:0.30.0-torch_npu2.10.0.post7-cann9.2.1-python3.12-kimi-k3.1-pro-a3-openeuler-oe2403sp4），与上游镜像 quay.io/ascend/vllm-ascend:kimi-k3.1-pro-a3-openeuler 等价，亦可使用仓库提供的 Dockerfile 自行构建；镜像容器内 OS 为 openEuler 24.03 LTS SP4，内置 vllm 0.30.0（Commit ced6857af）、vllm-ascend 0.30.0（Commit 33fbf138）、torch_npu 2.10.0.post7、CANN 9.2.1（面向 Atlas A3 / ascend910_9391 编译定制算子）及 flash-linear-attention-npu-a3、Mooncake 传输引擎、memfabric/memcache 等推理依赖，容器内 vllm / vllm-ascend 版本与上游镜像一致，可在 openEuler 24.03 LTS SP4 环境下直接拉取运行并加载 Kimi-K3.1-Pro-w4a8 权重提供推理服务。

用户依据 openEuler 微信公众号《操作指南》系列文章的指导，即可在上述 Atlas 800I A3 环境上完成 Kimi-K3.1-Pro 与 openPangu-2.0-Flash 模型的推理部署与验证。

## 2. 特性测试信息

| 特性 | 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | vllm 0.30.0（Commit ced6857af），vllm-ascend（Commit 33fbf138），torch_npu 2.10.0.post7，CANN 9.2.1，Python 3.12.16，openEuler 24.03 LTS SP4 | 2026/12/01 | 2026/12/15 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | vllm 0.14.0（Commit b17039bcc），omni-npu 0.2.0（vllm 的 NPU 平台适配插件，Commit 64633ae5b），omni_inference_ascendc_custom_ops 1.2.1.post1，torch_npu 2.9.0.post3.dev20260522，CANN 9.1.0-beta.1，Python 3.11.12，openEuler 24.03 LTS SP4 | 2026/12/01 | 2026/12/10 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | vllm Commit ced6857af，vllm-ascend Commit 33fbf138，torch_npu 2.10.0.post7，CANN 9.2.1，Python 3.12.16，openEuler 24.03 LTS SP4 | 2026/12/01 | 2026/12/15 |

描述特性测试的硬件环境信息：

| 特性 | 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- | --- |
| 所有新特性统一测试环境 | 物理机 + 容器 | 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点；Kunpeng 920 CPU，aarch64架构；所有宿主机 OS 均为 openEuler 24.03 LTS SP4；所有容器内 OS 均为 openEuler 24.03 LTS SP4 | / |

说明：

1. 各项测试均使用 Docker 容器作为推理环境，对宿主机 OS 版本无特定要求。经检查，本次测试涉及的所有宿主机均运行 openEuler 24.03 LTS SP4。
2. 考虑到目前 openEuler 24.03 LTS SP4 的客户用量较大，且 vllm-ascend 官方 Docker 容器也基于稳定版 openEuler LTS 基础镜像构建，因此本次测试所用 Docker 容器统一以 openEuler 24.03 LTS SP4 作为 OS。

## 3. 测试结论概述

### 3.1. 测试整体结论

本特性共覆盖在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型、在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型、openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 3 项子特性，共计执行 3 个用例，主要覆盖了功能测试和兼容性测试，测试过程中未发现问题，无遗留风险，整体质量良好。

| 特性 | 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 功能测试 | 继承特性测试 | 不涉及 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 功能测试 | 新增特性测试 | 测试通过。按指导文章可在双机正常拉取镜像并创建容器，两节点容器内 vllm serve 服务正常启动并加载 Kimi-K3.1-Pro-w4a8 权重，API 请求可正常返回模型回复 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 兼容性测试 | 配套vllm与vllm-ascend版本测试 | 测试通过，镜像内 vllm 0.30.0 与 vllm-ascend 0.30.0 版本配套正常，与指导文章所用版本一致，推理功能正常 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | DFX专项测试 | 性能测试 | 不涉及 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | DFX专项测试 | 安全测试 | 不涉及 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 资料测试 | / | 测试通过，见报告“资料测试”章节。 |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 其他测试 | / | 不涉及 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 功能测试 | 继承特性测试 | 不涉及 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 功能测试 | 新增特性测试 | 测试通过。Prefill、Decode、Proxy 三个容器实例均正常启动，健康检查均返回 200，通过 Proxy 端口发送对话请求可正常返回回复（含思考过程与最终回答） |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 兼容性测试 | 配套vllm与omni-npu版本测试 | 测试通过，镜像内置 vllm 0.14.0 与其 NPU 平台适配插件 omni-npu 0.2.0 版本配套正常，与指导文章所用镜像版本一致，推理功能正常 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | DFX专项测试 | 性能测试 | 不涉及 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | DFX专项测试 | 安全测试 | 不涉及 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 资料测试 | / | 测试通过，见报告“资料测试”章节。 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 其他测试 | / | 不涉及 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 功能测试 | 继承特性测试 | 不涉及 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 功能测试 | 新增特性测试 | 测试通过。可在 openEuler 环境下正常拉取（或通过 Dockerfile 构建）镜像并创建容器，容器内 vllm / vllm-ascend 版本与原始镜像一致，vllm 推理服务功能正常 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 兼容性测试 | 特定OS版本测试 | 测试通过，在openEuler 24.03 LTS SP4下可拉取和使用镜像 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | DFX专项测试 | 性能测试 | 不涉及 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | DFX专项测试 | 安全测试 | 不涉及 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 资料测试 | / | 测试通过，见报告“资料测试”章节。 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 其他测试 | / | 不涉及 |

### 3.2. 约束说明

- **硬件与驱动约束**：Kimi-K3.1-Pro 推理镜像仅支持昇腾 Atlas A3 系列（Ascend 910C / ascend910_9391，如 Atlas 800I A3），不支持 A2 系列与 950PR；双机部署要求 2 台节点间具备 RoCE 网络互联；宿主机需安装 Ascend HDK 26.1.1 驱动并安装 Docker（可通过 npu-smi info 确认驱动状态）。
- **模型权重约束**：Kimi-K3.1-Pro 需使用 W4A8 量化权重（Kimi-K3.1-Pro-w4a8）并以 --quantization ascend 方式启动；openPangu-2.0-Flash 需使用 Int8 量化权重（openPangu-2.0-Flash-Int8，约 104 GB）；镜像内不预置权重，用户需自行从 ModelScope 下载并挂载进容器。
- **推理环境约束**：推理依赖（vllm / vllm-ascend / torch_npu / CANN 等）均封装于配套容器镜像内，需按指导文章拉取指定镜像并以容器方式运行；所有宿主机均安装 openEuler 24.03 LTS SP4 操作系统；所有容器内 OS 均为 openEuler 24.03 LTS SP4。
- **部署配置约束**：需严格按照指导文章配置服务启动参数与环境变量，包括双机部署的 MASTER_ADDR / NODE_RANK / MASTER_PORT、HCCL 相关超时与通信参数，以及 P/D 分离架构下 PYTORCH_NPU_ALLOC_CONF 必须为 expandable_segments:False（HCCL 机内 PCIe IPC 要求 KV Cache 2MB 对齐）等。

### 3.3. 问题分析

#### 3.3.1. 问题统计

> 本节内容根据测试过程中发现的问题进行系统性的分析和总结

| 特性 | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| --- | --- | --- | --- | --- | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 0 | 0 | 0 | 0 | 0 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 0 | 0 | 0 | 0 | 0 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 0 | 0 | 0 | 0 | 0 |

#### 3.3.2. 遗留问题影响以及规避措施

> 本节对版本遗留问题进行分析

问题均已解决，暂无遗留问题

## 4. 详细测试结论

### 4.1. 功能测试

#### 4.1.1. 继承特性测试结论

不涉及

#### 4.1.2. 新增特性测试结论

| 特性 | 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | :---: | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 1 | 通过 vllm-ascend 容器镜像在 2 台 RoCE 互联的 Atlas 800I A3 节点上部署 Kimi-K3.1-Pro（W4A8）双机推理服务 | <font color=green>■</font> | 按指导文章拉取 quay.io/ascend/vllm-ascend:kimi-k3.1-pro-a3-openeuler 镜像并创建容器，以双机 EP+PP 方式启动 vllm serve（--quantization ascend），通过主节点 vllm API 发送会话请求，模型推理正常 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 2 | 通过 omniinfer 容器镜像在单台 Atlas 800I A3 节点上以 Prefill/Decode 分离架构部署 openPangu-2.0-Flash-Int8 推理服务 | <font color=green>■</font> | 按指导文章启动 Prefill、Decode、Proxy 三个容器实例，健康检查均返回 200，通过 Proxy 的 9200 端口发送对话请求，响应中同时包含思考过程（reasoning_content）与最终回答（content） |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 3 | OEPKGS 上的 Kimi-K3.1-Pro 推理环境镜像可在 openEuler 环境下拉取、运行，并提供与上游镜像一致的推理能力 | <font color=green>■</font> | 拉取（或通过 Dockerfile 构建）openeuler/vllm-ascend:0.30.0-torch_npu2.10.0.post7-cann9.2.1-python3.12-kimi-k3.1-pro-a3-openeuler-oe2403sp4 镜像并创建容器，容器内 vllm / vllm-ascend 版本与上游镜像一致，加载 Kimi-K3.1-Pro-w4a8 权重后 vllm 推理服务正常 |

**测试过程**：

- openPangu-2.0-Flash-Int8 3个容器的启动日志：见附件压缩包内 openPangu日志/ 中 D_log.txt、P_log.txt 与 Proxy_log.txt
- Kimi-K3.1-Pro-w4a8 2个容器的启动日志：见附件压缩包内 Kimi-K3.1-Pro日志/ 中 kimi-k31-pro_master.txt 与 kimi-k31-pro_master.txt
- OEPKGS容器镜像 DockerHub截图：见附件压缩包内 容器镜像截图.png

### 4.2. 兼容性测试结论

| 特性 | 序号 | 测试子项 | 特性质量评估 | 备注 |
| --- | --- | --- | :---: | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 1 | 配套 vllm 与 vllm-ascend 版本测试 | <font color=green>■</font> | 镜像内 vllm 0.30.0（Commit ced6857af）与 vllm-ascend 0.30.0（Commit 33fbf138）版本配套正常，与指导文章所用版本一致，推理功能正常 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 2 | 配套 vllm 与 omni-npu 版本测试 | <font color=green>■</font> | 镜像内置 vllm 0.14.0（Commit b17039bcc）与其 NPU 平台适配插件 omni-npu 0.2.0（Commit 64633ae5b）版本配套正常，与指导文章所用镜像版本一致，推理功能正常 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | 3 | 特定 OS 版本测试 | <font color=green>■</font> | Kimi-K3.1-Pro 推理环境镜像在 openEuler 24.03 LTS SP4 上通过 OEPKGS 拉取和运行正常，容器内 vllm / vllm-ascend 版本与上游镜像一致 |

### 4.3. DFX专项测试结论

#### 4.3.1. 性能测试结论

不涉及

#### 4.3.2. 可靠性/韧性测试结论

不涉及

#### 4.3.3. 安全测试结论

不涉及

### 4.4. 资料测试结论

| 特性 | 资料名称 | 资料链接 | 测试情况 | 备注 |
| --- | --- | --- | --- | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | 推理 Kimi-K3.1-Pro 模型 微信公众号文章（操作指南） | <https://mp.weixin.qq.com/s/43sI0j4DAnT6hCRItEttzA> | 测试通过 | 依据该文章指导可完成双机镜像拉取、容器创建与 vllm serve 服务启动，操作步骤可复现 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | 推理 openPangu-2.0-Flash 模型 微信公众号文章（操作指南） | <https://mp.weixin.qq.com/s/DLPKu5kXcNS3VeJu0aiucw> | 测试通过 | 依据该文章指导可完成 Prefill、Decode、Proxy 三个容器部署及健康检查，操作步骤可复现 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | Kimi-K3.1-Pro 推理环境镜像 使用文档 | <https://hub.docker.com/r/openeuler/vllm-ascend> | 测试通过 | 依据该文档可正常拉取（或通过 Dockerfile 构建）镜像并创建容器运行，文档描述与实际行为一致 |

### 4.5. 其他测试结论

不涉及

## 5. 测试执行

### 5.1. 测试执行统计数据

| 特性 | 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- | --- |
| 在 2 台 RoCE 互联的 Atlas 800I A3 8 卡节点上推理 Kimi-K3.1-Pro 模型 | openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |
| 在 1 台 Atlas 800I A3 8 卡节点上推理 openPangu-2.0-Flash 模型 | openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |
| openEuler 通过 OEPKGS 拉取并运行 Kimi-K3.1-Pro 推理环境镜像 | openEuler 24.03 LTS SP4 | 1 | 通过 | 0 |

### 5.2. 后续测试建议

暂无

## 6. 附件
