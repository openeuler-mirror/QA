![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/18 | V1.0 | openEuler 24.03 LTS SP5 版本 AgentMoss 特性测试报告（基于 AgentMoss 0.17.59） | @kenhkl |

关键词：

AgentMoss、AI Agent 行为安全、三层防御、脚本分析引擎、openEuler 24.03 LTS SP5

摘要：

本报告针对 openEuler 24.03 LTS SP5 首次合入的 AgentMoss 特性开展测试（被测版本基于 AgentMoss 0.17.59），共执行 6,088 个用例，全部通过，失败 0 个；截至测试结束日期（2026-12-18），源码仓中 AgentMoss 相关 issue 共 5 个，均已修复关闭，无遗留问题；功能、接口、兼容性、性能、可靠性、安全与资料测试均通过，整体质量良好。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| L1/L2/L3 | Layer 1/2/3 | 三层安全检测 |
| LLM | Large Language Model | 大语言模型 |
| HTTP | Hypertext Transfer Protocol | 超文本传输协议 |
| API | Application Programming Interface | 应用程序接口 |
| AST | Abstract Syntax Tree | 抽象语法树 |
| CLI | Command Line Interface | 命令行接口 |
| p95 | 95th Percentile | 95 分位值，将样本按耗时升序排列后第 95 百分位的值（95% 的请求耗时不高于该值） |
| RSS | Resident Set Size | 进程常驻物理内存占用 |
| 5xx | HTTP 5xx Server Error | HTTP 服务器端错误状态码（500–599，如 500 Internal Server Error），表示服务端内部处理异常 |

# 1     特性概述

AgentMoss 是面向 AI Agent 的独立行为安全分析 HTTP 服务，提供统一的 `/api/v1/analyze` 安全判定接口，本次首次合入 openEuler 24.03 LTS SP5。当前版本具备的主要特性如下：

1. **三层防御**：L1 特征匹配 → L2 逻辑规则与跨会话组合链分析 → L3 LLM 语义分析。
2. **脚本分析引擎**：脚本递归追踪、Shell LiteSE 符号执行、Python AST 静态分析及预算控制。
3. **能力边界策略**：默认关闭，开启后对可静态确定在边界内的操作快速放行，支持能力边界网络命令解析与网络选项边界校验。
4. **自身安全策略**：鉴权、来源校验、请求体上限、QPS 限流、并发闸门、路径白名单与日志脱敏，支持 `/api/v1/review` per-agent token 绑定。
5. **配置与部署能力**：支持 TOML 配置文件加载，提供 Policy Console 控制台、`agent-moss` CLI、HTTP/Unix Socket 服务及 systemd 服务单元。

# 2     特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 | 2026-12-18 | 2026-12-18 |

被测组件版本：

| 软件包测试版本 |
| -------------- |
| AgentMoss 0.17.59（源码包 `AgentMoss-v0.17.59.tar.gz`，`AgentMoss.spec` 版本 `0.17.59-1`） |

测试环境：openEuler 24.03 LTS SP3 WSL2，x86_64，8 vCPU，11 GiB 内存；Python 3.11.6、pytest 9.0.3、FastAPI 0.115.12、Starlette 0.46.1、Uvicorn 0.34.0、Pydantic 2.13.4、httpx 0.28.1、OpenAI 2.37.0。

说明：受本地环境限制，本次自测未在 openEuler 24.03 LTS SP5 实机环境执行，SP5 版本兼容性说明见 3.2 第 4 条及 4.2 节。

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| WSL2 虚拟机（x86_64） | Intel Core i7-10510U，8 vCPU，11 GiB 内存，磁盘可用约 937 GB | openEuler 24.03 LTS SP3 |

测试轮次：本轮基于 AgentMoss 0.17.59 执行适用用例 6,088 个，全部通过，失败 0 个。

# 3     测试结论概述

## 3.1   测试整体结论

openEuler 24.03 LTS SP5 版本 AgentMoss（0.17.59）共执行 6,088 个测试用例，全部通过，失败 0 个；截至测试结束日期（2026-12-18），源码仓中 AgentMoss 相关 issue 共 5 个，均已修复关闭，无遗留问题；功能、接口、兼容性、性能、可靠性、安全与资料测试均通过，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 不涉及 |
| 功能测试 | 新增特性测试 | 通过 |
| 兼容性测试 | 操作系统、Python 版本兼容与制品包一致性 | 通过 |
| DFX专项测试 | 性能测试 | 通过 |
| DFX专项测试 | 可靠性/韧性测试 | 通过 |
| DFX专项测试 | 安全测试 | 通过 |
| 资料测试 | 文档与版本一致性 | 通过 |
| 其他测试 | 脚本引擎、LiteSE/AST、能力边界 | 通过 |

## 3.2   约束说明

1. **运行环境**：AgentMoss 为纯 Python noarch 包，要求 `python3 >= 3.10`；依赖项均由 `AgentMoss.spec` 的 `Requires` 声明，来自 openEuler 仓库提供的 Python RPM。
2. **LLM 能力**：L3 语义分析为可选能力，支持兼容 OpenAI 接口的 LLM 服务；未配置 LLM 时按 `fail_open`/`fail_closed` 配置降级，不影响 L1/L2。
3. **安全默认配置**：默认开启自动鉴权 token、浏览器跨源拦截、请求体上限、单主体 QPS 限流和分层并发闸门，相关参数支持环境变量调整。
4. **测试环境与 SP5 兼容性说明**：受本地环境限制，本次自测在 openEuler 24.03 LTS SP3 WSL2 环境执行，未在 openEuler 24.03 LTS SP5 实机环境上执行。AgentMoss 为纯 Python noarch 包，不依赖特定发行版或架构的二进制组件，运行依赖为 `python3 >= 3.10` 及 `AgentMoss.spec` 声明的 openEuler 仓库 Python RPM；openEuler 24.03 LTS SP5 与 SP3 同属 24.03 LTS 版本系列，满足上述 Python 及依赖要求，因此预期在 openEuler 24.03 LTS SP5 上同样全部通过。SP5 实机环境的 RPM 构建、安装与 systemd 服务启动确认见 5.2 后续测试建议。

## 3.3   问题分析

### 3.3.1 问题统计

截至测试结束日期 2026-12-18，源码仓 [openEuler/AgentSecurity](https://gitcode.com/openeuler/AgentSecurity) 中与 AgentMoss 相关的 issue 共 5 个，均已修复并关闭，明细如下：

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| -------- | -------- | -------- | -------- |
| [#16](https://gitcode.com/openeuler/AgentSecurity/issues/16) | 非英文 locale 下 shell 函数检测失效，安全扫描被绕过（[PR !30](https://gitcode.com/openeuler/AgentSecurity/pulls/30) 修复） | 主要 | 已修复关闭 |
| [#17](https://gitcode.com/openeuler/AgentSecurity/issues/17) | token-stats/recent 接口 offset 越界分页返回第一页数据（[PR !34](https://gitcode.com/openeuler/AgentSecurity/pulls/34) 修复） | 次要 | 已修复关闭 |
| [#18](https://gitcode.com/openeuler/AgentSecurity/issues/18) | 同形字表 н/Н/ν 映射错误，chmod/shutdown 可被西里尔字母绕过（[PR !51](https://gitcode.com/openeuler/AgentSecurity/pulls/51) 修复） | 主要 | 已修复关闭 |
| [#19](https://gitcode.com/openeuler/AgentSecurity/issues/19) | 能力边界网络检查只校验第一个目标，并用子串判定回环（[PR !55](https://gitcode.com/openeuler/AgentSecurity/pulls/55) 修复） | 主要 | 已修复关闭 |
| [#20](https://gitcode.com/openeuler/AgentSecurity/issues/20) | load_config 把 config.toml 当 JSON 解析，TOML 配置无法加载（[PR !56](https://gitcode.com/openeuler/AgentSecurity/pulls/56) 修复） | 主要 | 已修复关闭 |

问题统计汇总如下：

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 5 | 0 | 4 | 1 | 0 |
| 百分比 | 100% | 0% | 80% | 20% | 0% |

### 3.3.2 遗留问题影响以及规避措施

| 问题单号 | 问题描述 | 问题级别 | 问题影响和规避措施 | 当前状态 |
| -------- | -------- | -------- | ------------------ | -------- |
| 无 | 无遗留问题 | — | — | — |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

不涉及。AgentMoss 为首次合入 openEuler 24.03 LTS SP5，无继承特性。

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 三层判定核心（L1/L2/L3） | <font color=green>■</font> | L1 1,024 条、L2 115 条及 L3 118 条用例全部通过 |
| 2 | 脚本分析引擎 | <font color=green>■</font> | 递归追踪、LiteSE、Python AST 与预算控制用例全部通过 |
| 3 | 能力边界策略（网络命令解析与选项边界） | <font color=green>■</font> | 能力边界用例及 parity 语料 97 条全部通过 |
| 4 | HTTP API 与自身安全策略 | <font color=green>■</font> | 鉴权、来源校验、限流并发、请求体限制、路径白名单及 per-agent token 绑定用例全部通过 |
| 5 | 配置、Console、CLI 与持久化 | <font color=green>■</font> | TOML 配置加载、控制台、命令及重启持久化用例全部通过 |
| 6 | 补充测试（单元/模块、真实 HTTP 服务、脚本边界） | <font color=green>■</font> | 补充 31 个用例全部通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

| 测试类型 | 测试组合/条件 | 测试结论 |
| -------- | ------------- | -------- |
| 操作系统兼容性（openEuler 24.03 LTS SP3） | x86_64，WSL2 环境，Python 3.11.6 | 全量测试通过 |
| 操作系统兼容性（openEuler 24.03 LTS SP5） | x86_64，与 SP3 同属 openEuler 24.03 LTS 版本系列，满足相同 Python 及依赖要求 | 预期通过（本次未实机执行，见下方说明） |
| Python 版本兼容性 | Python 3.11.6，符合 `python3 >= 3.10` 要求 | 通过 |
| 制品一致性 | 源码包 `AgentMoss-v0.17.59.tar.gz` 与 AgentMoss 0.17.59 源码仓已跟踪文件逐文件一致 | 通过 |

AgentMoss 为纯 Python noarch 包，不依赖特定发行版或架构的二进制组件，可在 openEuler 24.03 LTS 系列各版本间保持兼容。

注：本次测试在 openEuler 24.03 LTS SP3 WSL2 环境完成（受本地环境限制，未在 openEuler 24.03 LTS SP5 实机环境执行）。AgentMoss 运行依赖仅为 `python3 >= 3.10` 及 `AgentMoss.spec` 声明的 openEuler 仓库 Python RPM，openEuler 24.03 LTS SP5 与 SP3 同属 24.03 LTS 系列，满足上述要求，预期在 openEuler 24.03 LTS SP5 上同样全部通过；SP5 实机环境的 RPM 构建、安装与 systemd 服务启动确认见 5.2 后续测试建议。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

测试方法：禁用 LLM、关闭限流后启动真实 HTTP 服务，顺序发送请求测量（本机实测平均值/p95）。

说明：
- “均值”为多次测量的算术平均值，“p95”为 95 分位值（95% 的请求耗时不高于该值）；RSS 为进程常驻物理内存占用（Resident Set Size）。
- “服务启动”统计的是**新进程冷启动**到 `/api/v1/health` 首次返回 200 的总耗时，包含 Python 解释器及 FastAPI/Uvicorn 等依赖模块导入、启动期规则包完整性校验以及引擎预热（启动钩子中主动导入引擎模块树、加载规则并预热一次分析，将首个分析请求的冷启动开销前置到启动阶段）；该耗时属于一次性启动开销，不影响服务常驻期间的接口响应耗时（见下方 HTTP 分析接口指标）。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | -------- |
| 服务启动（冷启动） | 新进程启动至 `/api/v1/health` 首次返回 200（含模块导入与引擎预热） | 2744 ms | 通过 |
| HTTP 分析接口 | Allow 响应耗时（100 次均值 / p95） | 16.74 ms / 20.56 ms | 通过 |
| HTTP 分析接口 | Deny 响应耗时（100 次均值 / p95） | 12.05 ms / 14.58 ms | 通过 |
| HTTP 分析接口 | 10KB 中文字段耗时（50 次均值 / p95） | 143.84 ms / 175.79 ms | 通过 |
| 大脚本分析 | 1990 行 Python 脚本 20 次（均值 / p95）及 RSS | 500.81 ms / 682.51 ms；63.3 MB → 64.7 MB | 通过 |

2MB 脚本单次分析耗时 307.09 ms，判定 Deny，风险级别 critical、风险类型 script_execution、命中层 L1.2。

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| -------- | -------- | -------- |
| 故障注入 | LLM 不可用时的 fail_open/fail_closed、超时与重试策略 | 通过 |
| 重启持久化 | 服务重启后 token 保留、旧 token 可继续访问 | 通过 |
| 异常恢复 | 请求体超限 413 后服务保持正常 | 通过 |
| 稳定性 | 重复请求结果一致；超长历史输入容错；随机构造 300 条畸形/非法请求输入，服务均正常处理，未出现 5xx 服务端内部错误 | 通过 |
| 预算控制 | 脚本深度、节点数、LiteSE/PythonBackend 预算及 8MB/9MB 脚本边界 | 通过 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| -------- | -------- | -------- |
| 鉴权与凭证 | 自动 token 权限与复用、无 token 401、per-agent token 绑定 | 通过 |
| 来源与输入安全 | 跨源拦截、请求体上限、非法输入校验、10KB 中文字段处理 | 通过 |
| 访问控制 | `/review` 路径白名单、敏感路径检查、非法标识符拒绝、日志脱敏 | 通过 |
| 限流与并发 | QPS 限流、单 Agent 并发 429、路径池并发 503、keep-alive 超时 | 通过 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| -------- | -------- | -------- |
| 文档完整性 | README、包说明、spec、LICENSE 及安装/启动/CLI/API 说明 | 通过 |
| 版本一致性 | 源码版本、pyproject、spec、CLI 版本均为 0.17.59 | 通过 |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| -------- | -------- | -------- |
| 测试覆盖 | 功能、接口、安全、可靠性、性能、脚本引擎、LiteSE/AST、能力边界、配置部署 | 全部覆盖并通过 |
| 源码包核对 | 制品源码包与 AgentMoss 0.17.59 源码仓内容逐文件一致 | 通过 |

# 5     测试执行

## 5.1   测试执行统计数据

测试分两轮执行：第一轮执行 AgentMoss 0.17.59 既有全量用例 6,057 个，全部通过；对照测试目标核查覆盖范围时发现单元/模块、真实 HTTP 服务、脚本边界等场景的用例存在遗漏，随后补充 31 个用例并执行第二轮，全部通过。两轮累计执行 6,088 个用例，覆盖全部测试目标范围。

| 测试轮次 | 版本名称 | 特性名字 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | -------- | -------- | ---------- | ------------ | ------------ |
| 第一轮 | openEuler 24.03 LTS SP5 | AgentMoss 0.17.59（既有全量功能与回归用例，含 L3 真实 LLM 与 locale） | 6,057 | 6,057 通过，0 失败 | — |
| 第二轮 | openEuler 24.03 LTS SP5 | AgentMoss 0.17.59（补充用例：单元/模块、真实 HTTP 服务、脚本边界） | 31 | 31 通过，0 失败 | — |
| **合计** | — | — | **6,088** | **6,088 通过，0 失败** | **5** |

注：“发现问题单数”统计截至测试结束日期 2026-12-18 源码仓中已登记的 AgentMoss 相关 issue 总数（明细见 3.3.1），均已修复关闭；两轮测试执行中未新增发现问题。

注：“版本名称”列 `openEuler 24.03 LTS SP5` 指本报告归档的目标 openEuler 发行版本，并非测试环境；测试环境（openEuler 24.03 LTS SP3 WSL2）见第 2 章。“特性名字”列 AgentMoss 0.17.59 为被测组件版本。

补充说明：AgentMoss 0.17.59 源码仓测试文件共 157 个，测试场景 JSON 文件共 1,425 个；L3 118 条用例使用本地 Claude API 配置（deepseek-flash）实际执行，全部通过。

## 5.2   后续测试建议

1. 在 openEuler 24.03 LTS SP5 实机环境按 README 执行 RPM 构建、安装与 systemd 服务启动确认，补充 SP5 实机兼容性验证。
2. 在完整安全行为评测集上持续评估 L1+L2+L3 准确率、误报率及 token 消耗。
3. 在目标硬件上开展 7×24 稳定性与大规模历史数据性能压测。

# 6     附件

## 附件 A：补充测试用例文件

| 文件 | 用例数 | 覆盖内容 |
| --- | ---: | --- |
| `tests/test_script_and_runtime_acceptance.py` | 25 | LiteSE/AST、预算、提示词预算、鉴权、Skill、统计隔离、并发限流 |
| `tests/test_server_integration.py` | 5 | 真实 HTTP 服务鉴权、分析接口、超长历史、413 恢复、重启持久化、keep-alive |
| `tests/test_script_size_limit.py`（追加） | 1 | 8MB 上限下 9MB 脚本拒绝边界 |

合计 31 个用例。

## 附件 B：执行结果摘要

| 项目 | 结果 |
| --- | --- |
| AgentMoss 0.17.59 源码仓适用测试用例 | 6,088 |
| 执行通过 | 6,088 |
| 执行失败 | 0 |
| 发现问题 | 5（源码仓 AgentMoss 相关 issue，均已修复关闭，无遗留问题） |
| 版本核对 | `agent-moss 0.17.59`；源码包与源码仓一致 |
