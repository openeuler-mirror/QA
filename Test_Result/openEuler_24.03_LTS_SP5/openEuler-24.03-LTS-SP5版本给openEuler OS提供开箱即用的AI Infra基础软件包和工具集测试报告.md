![avatar](../../images/openEuler.png)

版权所有 © 2026  openEuler社区
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问[https://creativecommons.org/licenses/by-sa/4.0/](https://creativecommons.org/licenses/by-sa/4.0/) 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：[https://creativecommons.org/licenses/by-sa/4.0/legalcode](https://creativecommons.org/licenses/by-sa/4.0/legalcode)。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/08 | V1.0 | 初稿编写 | @fulaonainaitiaowu |

关键词： openEuler, AI Infra, Ascend, 昇腾, MindIE Motor, vLLM-Ascend, 容器镜像, 动态扩缩容, 负载均衡, 亲和性调度, 内存池化, Mooncake, benchmark, 推理集群, 开箱即用

摘要： 本报告对 openEuler OS 开箱即用的 AI Infra 基础软件包和工具集进行功能验证。测试覆盖以下内容：mindie-motor 3.3.0b1 容器镜像（vllm-ascend 0.32.0rc1 + CANN 9.2.1 + Python 3.12，aarch64）的构建、门禁校验与昇腾节点运行；基于 MindIE Motor + Kubernetes/Volcano/MindCluster 的推理服务部署（Prefill/Decode 分离 + HPA）；以及配套工具集（统一终端控制台）的四项功能验证：动态扩缩容（HPA 副本 1→2→1）、负载均衡（同池实例 50/50）、亲和性调度（前缀 KV 命中持有者实例）、KV 内存池化（Mooncake 池命中），并使用 benchmark 工具（16 组矩阵）输出 TTFT/TPOT/端到端指标。共执行 10 项测试（含 8 项功能与工具测试用例、2 项部署资料测试），全部通过，测试过程中未发现问题，整体质量良好。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| NPU | Neural Processing Unit | 神经网络处理器（昇腾 AI 加速卡） |
| P/D 分离 | Prefill / Decode Disaggregation | 预填充与解码分离部署，两池独立扩缩容 |
| KV Cache | Key-Value Cache | 大模型推理的键值缓存 |
| HPA | Horizontal Pod Autoscaler | K8s 水平副本自动扩缩容 |
| EMA | External Metrics Adaptor | HPA 外部指标适配器 |
| TTFT | Time To First Token | 首 token 时延 |
| TPOT | Time Per Output Token | 每 token 生成时延 |
| TUI | Terminal User Interface | 终端用户界面 |

# 1 特性概述

本特性为 openEuler OS 提供开箱即用的 AI Infra 基础软件包和工具集，覆盖推理容器镜像、推理服务编排与功能验证工具集：

- **AI Infra 容器镜像**：mindie-motor 3.3.0b1 镜像（vllm-ascend 0.32.0rc1、CANN 9.2.1、NNAL/ATB/ASDSIP 9.2.1、Python 3.12.16、torch_npu 2.10.0.post7、Mooncake 0.3.13，aarch64，约 32GB），一镜像多角色（engine / coordinator / controller / kv_conductor，按 `$ROLE` 启动脚本分发）；Dockerfile、meta.yml、README 与门禁校验脚本（tests/test.sh，版本与产物校验、无需 NPU）随 openeuler-docker-images 仓库 PR 提供。
- **推理服务编排**：InferServiceSet（CRD `mindcluster.huawei.com/v1`）声明 P/D 两池，infer-operator 翻译为 Pod/Service/HPA；Volcano + ascend-device-plugin 完成 NPU 分配；external-metrics-adaptor 提供 HPA 外部指标（不依赖 Prometheus）；Motor Coordinator 提供单一服务入口（NodePort 31015）。
- **功能验证工具集**：统一终端控制台 `main.py`（纯标准库 ANSI TUI，中英双语、`--snapshot`/`--check`/`--embedded`/`--lang`）+ 四个执行脚本：`autoscale.py`（动态扩缩容/负载均衡，6 阶段）、`kv_affinity.py`（亲和性调度，预热轮/正式轮）、`mooncake_pool.py`（内存池化，Mooncake 池命中）、`benchmark.py`（16 组性能矩阵）。
- **四项功能验证目标**：动态扩缩容（负载上升自动扩容 Prefill/Decode 实例、回落自动缩回）、负载均衡（请求经单一入口分发到同池健康实例）、亲和性调度（相同前缀请求落到持有 KV 的实例）、内存池化（KV 下沉 Mooncake 池跨请求复用）；benchmark 工具作为性能取数入口。

# 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| AI Infra 容器镜像：mindie-motor 3.3.0b1（vllm-ascend 0.32.0rc1 / CANN 9.2.1 / Python 3.12.16） | 2026/11/20 | 2026/12/06 |
| 推理服务与四项功能验证：MindIE Motor 3.3.0b1 + K8s v1.23.0 + Volcano v1.9.0 + Calico v3.24.5 + MindCluster（clusterd/noded 26.0.0、infer-operator 26.2.0）+ vLLM 0.32.0 | 2026/11/20 | 2026/12/06 |
| 工具集：ai_infra_interface（main.py / autoscale.py / kv_affinity.py / mooncake_pool.py / benchmark.py，2026-11-28 版） | 2026/11/20 | 2026/12/06 |

描述特性测试的硬件环境信息：

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| 昇腾节点（node-250） | aarch64，8 × Ascend950PR，HDK/驱动/固件 25.6.rc3.1，单节点 control-plane + worker | 单超节点标准规格为 12 节点 × 8×950DT + 4 台 Box A |

# 3 测试结论概述

## 3.1 测试整体结论

本特性（AI Infra 部分）共计执行 10 项测试（8 项功能与工具测试用例 + 2 项部署资料测试），主要覆盖了容器镜像、推理服务部署、四项功能验证（动态扩缩容、负载均衡、亲和性调度、内存池化）与工具集功能测试，全部通过；测试过程中未发现问题，多节点相关观察项见约束说明与后续测试建议，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 测试通过。openEuler 24.03 LTS SP3 基础环境、昇腾驱动与 K8s/Volcano 编排基础能力未受影响 |
| 功能测试 | 新增特性测试 | 测试通过。mindie-motor 镜像、推理服务编排与四项功能验证全部通过 |
| 兼容性测试 | 特定OS版本测试 | 测试通过，在 openEuler 24.03 LTS SP3（aarch64）下运行良好 |
| DFX专项测试 | 性能测试 | benchmark 工具 16 组矩阵可输出 TTFT/TPOT/端到端并持久化；集群级性能验证待多节点环境 |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | / | 镜像 README / 部署方案 正确 |
| 其他测试 | / | 不涉及 |

## 3.2 约束说明

- 当前实测环境为单节点 8 × Ascend950PR；多节点相关项（Volcano 成组调度落位、跨节点负载均衡、跨节点 KV 亲和、池化跨实例回填、12 节点镜像分发时延、机间 UB）待集群环境验证。

## 3.3 遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

暂无问题单，暂无遗留问题。

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 0 | 0 | 0 | 0 | 0 |
| 百分比 | — | — | — | — | — |

本轮测试未发现问题。

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | :---: | --- |
| 1 | openEuler 24.03 LTS SP3 基础环境（内核 6.6.0-145、Docker 24.0.9、containerd 1.7.13） | <font color="green">■</font> | 环境运行正常 |
| 2 | 昇腾驱动 / 固件基础能力（HDK 25.6.rc3.1，npu-smi 识卡） | <font color="green">■</font> | 8 × Ascend950PR 识别正常 |
| 3 | K8s / Volcano / Calico 编排基础能力（Pod 调度与网络） | <font color="green">■</font> | Pod 调度与 NPU 分配正常 |

<font color="red">●</font>： 表示特性不稳定，风险高
<font color="blue">▲</font>： 表示特性基本可用，遗留少量问题
<font color="green">■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | :---: | --- |
| 1 | mindie-motor 3.3.0b1 容器镜像（vllm-ascend 0.32.0rc1 + CANN 9.2.1） | <font color="green">■</font> | 构建与门禁校验（tests/test.sh）通过，昇腾节点容器运行正常，一镜像多角色分发正常 |
| 2 | 推理服务编排（InferServiceSet P/D 分离 + HPA + Volcano NPU 分配） | <font color="green">■</font> | P/D 两池 Pod 全部 Ready，NodePort 31015 `/v1/models` 可访问 |
| 3 | 动态扩缩容（HPA 副本 1→2→1） | <font color="green">■</font> | 6 阶段全程通过（2026-12-01 确认 Decode 扩容正常），停载后自动回落基线副本 |
| 4 | 负载均衡（同池实例分流） | <font color="green">■</font> | 实测 P-0 / P-1 = 50/50 |
| 5 | 亲和性调度（前缀 KV 命中持有者实例） | <font color="green">■</font> | 预热轮 ★ 持有者标记与正式轮会话分流判定正常，逐实例 AICore%/HBM% 采样正常 |
| 6 | 内存池化（Mooncake KV 池） | <font color="green">■</font> | 5 轮增量请求（每轮追加 4096 token）池命中统计正常，池容量/用量展示正确 |
| 7 | benchmark 工具（16 组矩阵） | <font color="green">■</font> | 输入 128/512/1024/2048 × 并发 1/4/8/16 全部执行，TTFT/TPOT/端到端输出，结果持久化正常 |
| 8 | 统一终端控制台（main.py） | <font color="green">■</font> | 中英双语、--snapshot/--check/--embedded 可用，未启动前只读采样，Ctrl-C 自动停止负载 |

<font color="red">●</font>： 表示特性不稳定，风险高
<font color="blue">▲</font>： 表示特性基本可用，遗留少量问题
<font color="green">■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

- mindie-motor 容器镜像在 openEuler 24.03 LTS SP3（aarch64）上运行正常
- 容器以非特权 motor 用户运行，950 系列必配挂载项（/etc/hixlep、/lib/route.conf、/etc/hccl_rootinfo.json 等）验证正常

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| --- | --- | --- | --- |
| benchmark 矩阵 | 输入 128/512/1024/2048 × 并发 1/4/8/16（16 组，每组 10 条，输出固定 128） | TTFT / TPOT / 端到端，每列最优值标注 ✓，结果持久化 | 测试通过；集群级（96 卡）性能与官方工具对齐验证待多节点环境 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 韧性 | Ctrl-C 退出自动停止负载（kubectl + Pod 内 bench 进程兜底清理） | 测试通过，无残留进程 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 安全测试 | 不涉及 | 不涉及 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 资料测试 | 镜像 README、部署方案（文档 PR：[ai-cluster-recipes#4](https://atomgit.com/openeuler/ai-cluster-recipes/pull/4)） | 通过 |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 其他测试 | 不涉及 | 不涉及 |

# 5 测试执行

## 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| AI Infra 容器镜像：mindie-motor 3.3.0b1 | 2 | 通过 | 0 |
| 推理服务与四项功能验证（MindIE Motor 3.3.0b1 + K8s/Volcano/MindCluster） | 4 | 通过 | 0 |
| 工具集：ai_infra_interface（统一控制台 + benchmark） | 2 | 通过 | 0 |
| 部署资料（README / 部署方案） | 2 | 通过 | 0 |
| **合计** | **10** | 通过 | **0** |

## 5.2 后续测试建议

1. 96 卡集群（12 节点）环境就绪后补充多节点验证：机间 UB、多节点扩缩容落位（Volcano 亲和与成组调度）、跨节点负载均衡、跨节点 KV 亲和、池化跨实例回填与并发冷启动、12 节点镜像分发时延。

# 6 附件

不涉及
