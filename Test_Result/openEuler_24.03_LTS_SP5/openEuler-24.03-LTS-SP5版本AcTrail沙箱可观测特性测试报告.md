![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026-12-22 | V1.0 | 初稿 | 张晓枫 |


关键词：AcTrail、Agent沙箱可观测、OpenTelemetry、容器/Kata沙箱

摘要：本报告针对 openEuler 24.03 sp5 版本 AcTrail 沙箱可观测特性进行测试。该特性面向容器与 Kata 虚机沙箱场景下的 Agent 可观测：沙箱内 Agent 任务经 actrailctl launch 启动后，系统侧旁路采集任务/动作/资源/文件/网络等记录，经 OTLP 外送至宿主机 Collector 并落盘 actrail.sqlite，通过 actrailviewer/actrailweb Web API 及 Prometheus 等运维系统查询展示，支持 Docker/Podman 容器与 Kata Containers 虚机沙箱，覆盖 aarch64/x86_64。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| OTLP | OpenTelemetry Protocol | OpenTelemetry 标准数据传输协议 |
| Span | Span | 观测记录中的单个操作单元 |
| Trace | Trace | 一次任务的完整观测记录链 |

# 1     特性概述

AcTrail 沙箱可观测特性面向 AI Agent 沙箱运行场景的可观测性。其基本能力包括：

1. **沙箱场景旁路采集与持久化**：容器与 Kata 虚机沙箱下 Agent 任务（OpenCode等，均为开源 AI 编码 Agent 框架）经 `actrailctl launch` 启动后，系统侧旁路采集进程/文件/网络等系统接口的观测记录，经 OTLP 外送至宿主机 Collector 并事务提交持久化至 SQLite。
2. **查询展示**：提供 `actrailviewer` 命令行与 `actrailweb` Web API/UI 两种查询入口，支持命令/文件、网络、模型与工具交互三类查询与火焰图可视化，并与 Prometheus 运维监控链路贯通。
3. **标准导出**：语义动作到 OTLP Span 的映射与离线快照、实时 JSON、OTLP/HTTP 批量三种导出，支持对接普罗等运维系统。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| AcTrail-0.9.2-1.oe2403sp5 / openEuler-24.03-LTS-SP5（aarch64 物理机） | 2026-12-09 | 2026-12-10 |
| AcTrail-0.9.2-1.oe2403sp5 / openEuler-24.03-LTS-SP5（x86_64 虚拟机） | 2026-12-04 | 2026-12-10 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| 920高性能服务器 | 920高性能服务器 | openEuler-24.03-LTS-SP5 |
| 虚拟机 | 4 vCPU / 3.3 GiB 内存 | openEuler-24.03-LTS-SP5 |

# 3     测试结论概述

## 3.1   测试整体结论

AcTrail 沙箱可观测特性本轮共计执行 43 个测试用例（功能 20、接口 15、可靠性 4、安全 3、性能 1），覆盖功能测试（含接口测试）、性能测试、可靠性和安全测试，全部通过，通过率 100%。共发现确认问题 9 个，均已整改并经回归验证确认修复，遗留问题为 0。整体质量良好。

| 测试活动    | 测试子项        | 活动评价 |
| ----------- | --------------- | -------- |
| 功能测试    | 新增特性测试    | 通过：覆盖功能/接口共 35 个用例 |
| 兼容性测试  | 跨架构兼容      | 通过：aarch64 物理机与 x86_64 虚拟机均验证 |
| DFX专项测试 | 性能测试        | 通过：旁路采集端到端耗时增幅 0.20%（容器沙箱）/0.65%（Kata 沙箱），满足 <5% 目标 |
| DFX专项测试 | 可靠性/韧性测试 | 通过：4 个可靠性用例全部通过，24 小时长稳无泄漏 |
| DFX专项测试 | 安全测试        | 通过：3 个安全用例全部通过 |
| 资料测试    | 资料验证        | 通过 |

## 3.2   约束说明

1. **采样/文件观测等能力受观测配置前置控制**：file_observation 等观测配置默认部分关闭，需开启方可生效。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

本轮测试共发现确认问题 9 个，均已由开发侧整改并经回归验证确认修复，**遗留问题为 0**，无待整改问题，无规避措施要求。

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 9        | 0    | 7    | 2    | 0      |
| 百分比 | 100%     | 0%   | 77.8% | 22.2% | 0%     |

9 个确认 issue 及整改情况如下

| 序号 | Issue | 问题简述 | 问题级别 | 整改情况 |
| --- | ------- | ------ | ------- | ------- |
| 1 | [action-tree 按需加载递归展开后节点不可达](https://gitcode.com/src-openeuler/AcTrail/issues/19) | action-tree 按需加载递归展开后 19 节点不可达且 summary 计数与可展开规模不一致 | 主要 | 已整改，按需加载递归展开回归通过 |
| 2 | [actrailweb 无 HOME 环境时启动失败](https://gitcode.com/src-openeuler/AcTrail/issues/18) | actrailweb 无 HOME 环境变量时直接启动失败 | 主要 | 已整改，无 HOME 环境启动回归通过 |
| 3 | [语义动作 kind 缺失 file.read 与 fs.enumerate](https://gitcode.com/src-openeuler/AcTrail/issues/16) | 语义动作 kind 缺失 file.read 与 fs.enumerate（读取/目录访问无对应动作类别） | 主要 | 已整改，动作类别补齐回归通过 |
| 4 | [Web timeline 缺 process.exit/agent.exit 动作](https://gitcode.com/src-openeuler/AcTrail/issues/15) | Web timeline 缺 process.exit/agent.exit 动作，与 Prometheus 出口计数不一致 | 主要 | 已整改，timeline 动作与计数一致性回归通过 |
| 5 | [discovery 目录缺失/相对路径时静默容忍](https://gitcode.com/src-openeuler/AcTrail/issues/13) | discovery 目录缺失/相对路径时静默容忍且零日志，行为不可区分 | 主要 | 已整改，缺失场景日志告警回归通过 |
| 6 | [交付文档缺 9 个 actraild.conf 配置键描述](https://gitcode.com/src-openeuler/AcTrail/issues/12) | 交付文档缺 9 个 actraild.conf 配置键描述 | 次要 | 已整改，文档补齐核对通过 |
| 7 | [export-otel 目标文件已存在时报错退出](https://gitcode.com/src-openeuler/AcTrail/issues/11) | export-otel 目标文件已存在时报错退出，不覆盖 | 次要 | 已整改，覆盖导出回归通过 |
| 8 | [content 按需读取 offset 参数无效](https://gitcode.com/src-openeuler/AcTrail/issues/9) | content 按需读取 offset 参数无效 | 主要 | 已整改，offset 分页读取回归通过 |
| 9 | https://gitcode.com/src-openeuler/AcTrail/issues/20 | 部分虚机配置过低，可能导致actraild start拉起超时 | 主要 | 已整改，start 等完 preflight 才返回，不再 30s 硬杀 |

# 4 详细测试结论

## 4.1 功能测试
### 4.1.1 继承特性测试结论

AcTrail 沙箱可观测特性继承 AcTrail 基础可观测能力（eBPF 旁路采集、查询展示、插件化告警与治理），该部分能力在本轮沙箱特性用例执行中作为底座被全量复用验证，无回归问题。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 核心事实采集与持久化（进程/文件/网络/TLS 明文/LLM 语义 eBPF 旁路采集，SQLite 持久化） | <font color=green>■</font> | 沙箱场景下采集主流程通过，无回归 |
| 2 | actrailctl 控制命令与 actrailviewer/actrailweb 查询展示 | <font color=green>■</font> | 沙箱场景下控制、查询与导出正常 |
| 3 | 插件化告警与治理 | <font color=green>■</font> | 功能正常，无回归 |

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 沙箱场景观测端到端——Docker/Podman 容器与 Kata 虚机沙箱（network/vsock-bridge 外送、本地 SQLite 落盘三形态）下 Agent 任务观测端到端贯通，Trace 与资源查询记录字段正确 | <font color=green>■</font> | 容器链路安装、init、launch 到查询主流程通过 |
| 2 | 进程/文件/网络系统接口旁路观测——Agent 任务后四类行为记录完整，系统调用观测列表挂载完整且 execve/openat 采集生效，身份记录正确 | <font color=green>■</font> | 47 种系统调用探针挂载完整 |
| 3 | Web 查询与火焰图可视化——命令/文件、网络、模型与工具交互三类查询字段与底层 Span 一致；火焰图入口、8 类行为过滤、缩放与分轨展示、duration 展示正确 | <font color=green>■</font> | 查询字段一致性与可视化操作通过 |
| 4 | OTLP 语义映射与导出——语义动作到 OTLP Span 的 traceId/spanId/parentSpanId/events/status 映射正确，离线快照、实时 JSON、OTLP/HTTP 批量三种导出及输出编码/压缩/白名单组合正确 | <font color=green>■</font> | 两次导出一致，导出与本地记录一致 |
| 5 | 运维监控对接——spanmetrics+Prometheus 链路贯通，动作计数与 Web 一致 | <font color=green>■</font> | 运维指标对接通过 |
| 6 | 执行模型与状态往返——多 launch 进程、多插件实例、多 Trace 并发写 SQLite 隔离正确，反复状态往返后进程、socket、文件、端口无残留 | <font color=green>■</font> | 并发隔离与无残留验证通过 |
| 7 | 全链路协同一致性——采集→存储→导出全链路组件协同，导出结果与本地 Trace 记录一致，火焰图与 Web 查询结果一致 | <font color=green>■</font> | 全链路一致性通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

AcTrail 沙箱可观测用例适用产品标注为 arm 与x86，aarch64 物理机与 x86_64 虚拟机均已执行验证。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| 旁路采集开销 | Docker + Kata 沙箱；OpenCode 相同任务描述基线组直启 vs 观测组经 actrailctl launch，交替各 30 次（Kata 20 次）比对平均耗时 | 增幅 <5%；实测容器沙箱 +0.20%，Kata 沙箱 +0.65% | 通过 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 长稳运行 | 宿主机 + Kata Guest 并行负载长稳运行 24 小时，daemon 资源趋势平稳、无泄漏、无内核异常 | 通过 |
| 故障注入 | Guest Agent 停止与恢复——外送容错、Guest 本地采集保护、恢复后补采 | 通过 |
| 异常场景 | 容器/VM 异常终止（docker/podman kill、强杀 VM）时宿主机已收记录完整、无 panic/coredump | 通过 |
| 并发一致性 | Web 面并发查询/导出/双端查询/多实例结果一致且隔离 | 通过 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 权限最小化 | 文件与 socket 权限最小化及非授权访问拒绝 | 通过 |
| Web 暴露面 | 默认回环监听、IPv6 配置与无鉴权/CORS 的暴露面验证 | 通过 |
| TLS 证书校验 | HTTPS 导出证书校验与 127.0.0.1 IP SAN 要求 | 通过 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 资料测试 | 特性使用文档、命令/配置说明、交付资料准确性: https://atomgit.com/openeuler/AcTrail/blob/master/docs/zh/guide/introduce.md | 手动覆盖：CLI 命令、Web API、配置与文档描述一致，资料内容准确 |

## 4.5 其他测试结论

无

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5-round6 | 43 | 通过 30 / 失败 13（执行率 100%，通过率 70%） | 8 |
| openEuler-24.03-LTS-SP5-round8 | 43 | 通过 42 / 失败 1（执行率 100%，通过率 98%） | 1 |
| openEuler-24.03-LTS-SP5-round9 | 43 | 通过 43 / 失败 0（执行率 100%，通过率 100%） | 0 |

本轮 43 个用例全部通过，通过率 100%，无失败用例。测试共发现确认问题 9 个，均已由开发侧整改并经回归验证确认修复，遗留问题为 0。

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*

 



 

 