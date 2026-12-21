![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

## 修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/10 | V1.0 | 完成 | 毛林涛 |

**关键词**：KASandbox CLI，openEuler 24.03 LTS-SP5，离线部署，在线部署，DSH 控制面插件，Firecracker，Kubernetes，DSH，TUI，aarch64，x86_64

**摘要**：KASandbox CLI（`kas` 0.1.0）是面向 openEuler 24.03 LTS-SP5 环境的 KASandbox/E2B 私有化部署控制面工具，支持在线/离线双模式部署及 DSH Web 控制面插件管理，涵盖离线包校验、只读预检与计划、在线/离线冷装与断点续跑、DSH 模板独立构建验收、运行观测与日志脱敏、中英双语 TUI 工作台以及可复现发布归档与 Runner 快照校验等核心能力。

**缩略语清单**：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| CLI | Command-Line Interface | 命令行接口 |
| TUI | Text-based User Interface | 终端交互文本界面 |
| K8s | Kubernetes | 容器编排平台 |
| KVM | Kernel-based Virtual Machine | Linux 内核虚拟机 |
| DSH | DeepSeek Harness | 沙箱内嵌 Web 交互工作台 |
| TOFU | Trust On First Use | 首次使用即信任机制 |
| SSE | Server-Sent Events | 服务端推送事件 |

# 1 特性概述

(1) **离线包校验与环境预检**：`kas bundle inspect/verify` 按节点角色核对元数据锚点、全量 SHA-256 等，拒绝旧格式或篡改包；`kas preflight` 与 `kas plan`、`kas install --dry-run` 复用同一状态机提供 `local`/`static`/`full` 三档只读体检与阶段缓存计划，支持 `--online` 只读预检与下载来源端点预览，且不下载、不写入目标节点。

(2) **在线与离线冷装及断点续跑**：`kas install` 支持默认离线冷装及显式 `--online [--online-source upstream|china]` 在线冷装，依次编排主机基线、全量预检、按需可回滚 DNS 接管、K8s 集群部署、Harbor 仓库与镜像推送、Ingress 与 E2B 控制面部署、Firecracker 编排器配置、CoreDNS 通配路由及端到端沙箱验收；基于输入/实现指纹判定阶段复用，通过 `flock` 独占锁与中断恢复机制支持各阶段失败续跑，且与离线模式完全兼容。

(3) **DSH 模板构建与独立验收**：`kas template build/status/cleanup` 基于 openEuler 纯 DSH 镜像运行构建与验收流程，校验 API 回读 `cpu/mem/buildStatus`、沙箱内 `401 → 303 → 200` 令牌会话链路及清理后 Worker 无 `/tmp/fc-*.sock` 残留，构建记录持久化至 `artifacts/templates.json`。

(4) **DSH Web 控制面插件**：`dsh-plugin-kasandbox` 采用零运行时第三方依赖的插件包交付方式，支持标准插件安装与注册，通过本地或 SSH 通道与结构化控制流（`KAS_CONTROL_STREAM=1`）统一驱动 `kas` CLI；在 DSH 右侧边栏提供概览、预检、安装、模板、演示、日志与清单编辑全生命周期可视化界面及 HTTP/SSE 实时推送，并向智能体（Agent）提供只读查询与表单预填工具（变更与凭据输入均需人工在界面确认）。

(5) **运行观测、脱敏与 TUI 交互**：提供 `kas status` 多段健康汇总、`kas logs` 统一过滤与 `token=REDACTED` 脱敏、`kas tui` 中英双语及多终端尺寸自适应工作台，以及 `kas demo` 部署后沙箱、Worker 与 DSH 链路实机验证和资源回收。

# 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| KASandbox CLI 0.1.0（openEuler 24.03 LTS-SP5） | 2026-12-02 | 2026-12-07 |

硬件环境信息如下：

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| aarch64 虚拟机（Master 节点） | 8 vCPU / 32 GiB 内存 / 146 GiB 根盘 | openEuler 24.03 LTS-SP5；部署 `kas` CLI、K8s 控制面、Harbor(:30443)、E2B API(:3000)/Edge(:3002)、Ingress(:80) |
| aarch64 服务器（Worker 节点） | 128 vCPU / 250 GiB 内存 / 69 GiB 根盘 | openEuler 24.03 LTS-SP5；启用 `/dev/kvm` 与 Firecracker microVM，运行 `kubelet` 与 `e2b-orchestrator` |
| x86_64 服务器（Worker 节点） | 32 vCPU / 128 GiB 内存 / 200 GiB 根盘 | openEuler 24.03 LTS-SP5；启用 `/dev/kvm` 与 Firecracker microVM，运行 `kubelet` 与 `e2b-orchestrator` |

# 3 测试结论概述

## 3.1 测试整体结论

KASandbox CLI 特性测试共计执行 677 项用例与实机验收场景（自动化回归用例 631 条 + 实机验收场景 46 项），覆盖离线包校验、环境预检、在线/离线冷装与离线回归、DNS/代理处理、断点续跑、DSH 模板构建、DSH 控制面插件、TUI/国际化、性能对比与安全脱敏等维度，全部通过；测试发现问题 6 项，已全部修复并回归通过，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 不涉及 |
| 功能测试 | 新增特性测试 | 质量良好 |
| 兼容性测试 | 多架构节点、在线/离线模式、域名端口及网络形态兼容 | 质量良好 |
| DFX专项测试 | 性能测试 | 质量良好 |
| DFX专项测试 | 可靠性/韧性测试 | 质量良好 |
| DFX专项测试 | 安全测试 | 质量良好 |
| 资料测试 | 文档有效性 | 质量良好 |
| 其他测试 | 国际化与终端适配 | 质量良好 |

## 3.2 约束说明

1. 平台与运行环境约束：当前版本面向 openEuler 24.03 LTS-SP5（`aarch64` / `x86_64`）在线及离线部署环境，Worker 节点需支持硬件虚拟化（`/dev/kvm`）以运行 Firecracker microVM；在线模式仅需 Master 节点可访问对应上游或国内镜像源，Worker 节点保持内网隔离。
2. 客户端访问约束：客户端浏览器访问沙箱通配域名（*.DOMAIN）需由环境负责人配置客户端侧通配域名解析及浏览器代理例外。
3. 开源依赖自闭环说明：CLI 本体仅依赖 openEuler 24.03 LTS-SP5 基础系统自带的 Bash（≥ 4.4）、Python 3（≥ 3.8，无第三方库）、coreutils、`flock`、`setsid`、`timeout`、`rpm` 与 `openssh-clients`；部署阶段所需的节点 RPM 闭包（`dnsmasq`、`conntrack-tools`、`ipvsadm`、`ebtables`、`socat`、`ipset`、`chrony`、`jq`、`KASandbox`、`mooncake`、`spdiag`、`umdk-urma-lib` 等）、Python wheels（`e2b==2.20.0`、`e2b_code_interpreter==2.4.1`、`requests` 及传递依赖）、KubeKey/K8s（v1.32.5）、Harbor、Containerd、Firecracker 与基础镜像均由离线部署包按节点角色携带并在安装前完成校验，在线模式所拉取的公开上游/镜像制品均锁定版本与 SHA-256 摘要并在现场校验构建，DSH 控制面插件（`dsh-plugin-kasandbox@0.1.0`）零运行时第三方依赖且支持标准插件安装注册，所有依赖均为开源软件且公开可获得。

## 3.3 问题分析

### 3.3.1 问题统计

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| --- | --- | --- | --- |
| KAS-01 | DNS 接管过程中收到 `SIGTERM` 时 Bash EXIT trap 读取 `$?=0` 跳过回滚，导致节点残留 `pending` 解析状态 | 主要 | 已验收 |
| KAS-02 | `kas status` 阶段汇总未先解析 inventory 指定离线包，导致已通过的 `8/8 cached` 被误报为 `0/8 cached` | 次要 | 已验收 |
| KAS-03 | DSH 沙箱以 `commands.run(..., background=True, timeout=60)` 启动，运行 60 s 后被 envd 终止导致 Web 请求报 HTTP 502 | 主要 | 已验收 |
| KAS-04 | 离线冷装阶段 kubeadm v1.32.5 尝试向公网拉取 `pause:3.10` 触发两次 30 s 超时（CLI 预载离线 `pause:3.10` 后重试归零） | 次要 | 已验收 |
| KAS-05 | 模板构建监控未传入 `KAS_INSTALL_RUNNER_PID` 导致误报失败，且 `templates.json` 记录遗漏 `requested.base_tag` | 次要 | 已验收 |
| KAS-06 | DSH 插件取消远端任务未按进程组终止且将退出码 143 误报为失败 | 次要 | 已验收 |

问题统计汇总如下：

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 6 | 0 | 2 | 4 | 0 |
| 百分比 | 100% | 0% | 33.3% | 66.7% | 0% |

### 3.3.2 遗留问题影响以及规避措施

无遗留问题。

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

不涉及（本版本为 openEuler 24.03 LTS-SP5 首次交付，特性均为新增）。

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | 离线包管理与依赖闭包校验 | <font color=green>■</font> | `inspect`/`verify` 角色校验、`repodata` 索引与 RPM/wheel 闭包验证、TOFU 锁与 `bundle-receipt` 复用通过；旧格式与架构不匹配退出码 4 |
| 2 | 环境预检与部署计划（`preflight`/`plan`） | <font color=green>■</font> | `local`/`static`/`full` 三档只读体检与 `--json` 输出一致；错误凭据预检阻断（退出码 3）且不写入目标节点；`plan` 与 `install` 判定一致 |
| 3 | 离线冷装流水线与断点续跑 | <font color=green>■</font> | openEuler 24.03 LTS-SP5 离线冷装全流程阶段门禁通过；预载 `pause:3.10` 消除拉取超时；同输入重跑全阶段 `Cached`，`kill -9`/`SIGINT` 后可断点续跑 |
| 4 | DNS 按需接管与代理旁路 | <font color=green>■</font> | 已有通配 DNS 零写入复用；缺失解析时本地 `dnsmasq` 两阶段接管，异常注入可完整回滚；`127.0.0.1:9` 死代理下内部端点直连通过 |
| 5 | DSH 模板构建与独立验收 | <font color=green>■</font> | `dsh-base` 模板构建、API `cpu/mem/buildStatus` 回读、DSH Web `401 → 303 → 200` 令牌三态及清理后 Worker 无 `/tmp/fc-*.sock` 残留全部通过 |
| 6 | 运行观测、脱敏、TUI 与发布校验 | <font color=green>■</font> | `status` 健康汇总、`logs` 脱敏（`token=REDACTED`）、`tui` 中英切换与 `demo` 链路通过；`make dist` 可复现归档与 94 文件 Runner 快照校验通过 |
| 7 | 在线冷装、来源切换与离线回归 | <font color=green>■</font> | `--online` 与 `--online-source`（`upstream` / `china`）显式切换通过（不静默回退，与 `--bundle` 冲突前置报错）；空机工具引导、摘要校验、现场构建与 Worker 内网分发冷装全流程通过；离线冷装模式回归通过，无新增公网依赖 |
| 8 | DSH Web 控制面插件（`dsh-plugin-kasandbox@0.1.0`） | <font color=green>■</font> | 零运行时依赖插件包标准安装与注册通过；右侧边栏概览/预检/安装/模板/演示/日志/清单全视图及全动作链路执行通过；只读查询与 CLI/TUI 对照一致；Agent 工具仅限只读与表单预填，变更均经人工确认 |

<font color=red>●</font>： 表示特性不稳定，风险高　<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题　<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

| 测试类型 | 测试组合/条件 | 测试结论 |
| --- | --- | --- |
| 多架构节点兼容 | openEuler 24.03 LTS-SP5 环境下，aarch64 Master 协同 aarch64 / x86_64 Worker 完成冷装与独立 DSH 模板构建 | 通过 |
| 域名与端口兼容 | 自定义域名（`custom-dns`）+ 非默认端口（30444 / 13000 / 13002） | 通过 |
| 在线/离线部署与网络形态兼容 | 在线模式（上游直连 / 国内镜像源，仅 Master 联网 + Worker 内网隔离）与离线隔离模式双路径兼容，原有配置文件通用；按需本地 `dnsmasq` 接管/复用预置 DNS 及死代理旁路通过；异常架构、旧格式或篡改包阻断 | 通过 |
| DSH 插件传输与形态兼容 | 支持本地子进程（`local`）与 SSH 远端（`ssh`）双传输模式，右侧边栏面板状态及日志与 CLI/TUI 一致 | 通过 |

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

冷装性能数据采自离线实机对比测试，每轮测试前重置环境状态，取基线 3 轮与优化后 6 轮中位数；单沙箱时延与插件推送数据采自实机观测日志。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| --- | --- | --- | --- |
| 冷装总耗时 | 平台冷装全流程墙钟（基线 3 轮 vs 优化 6 轮中位数） | 1234 s → 1039.5 s（970–1066 s，缩短 15.8%） | 通过 |
| 分阶段耗时 | K8s 集群创建中位数与 `pause:3.10` 拉取重试次数 | 410 s → 237.5 s；重试 2 次 → 0 次 | 通过 |
| 分阶段耗时 | 独立 DSH 模板构建与验收中位数 | 125 s → 119.5 s | 通过 |
| 增量续跑性能 | 同版本同输入幂等重跑（全阶段 `Cached`） | 8 s（优化前全量校验为 32 s） | 通过 |
| 单沙箱启动时延 | 普通沙箱创建 / envd 就绪；DSH 沙箱创建 / envd / Web 就绪 | 0.19 s / 1.50 s；0.19 s / 0.42 s / 8.4 s | 通过 |
| 插件实时推送 | DSH 插件 HTTP/SSE 状态合并推送与心跳开销 | 15 s 心跳保活，模板构建 20 s 采样均值 9.4 KB/s | 通过 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 多轮冷装稳定性 | 干净重置后连续执行 9 轮（基线 3 轮 + 优化 6 轮）离线冷装与 DSH 模板构建全部成功 | 测试通过（9/9） |
| 进程中断、独占锁与续跑 | 运行中注入 `kill -9`/`SIGINT` 后重跑可复用已通过阶段；`flock` 并发重入返回退出码 5；阶段变更精确失效下游及损坏状态容错 | 测试通过 |
| DNS 异常事务回滚 | DNS 接管中注入 `SIGTERM`、`kill -9` 及假探针校验失败，`/etc/resolv.conf` 与 `e2b-wildcard.conf` 字节级还原 | 测试通过 |
| 长稳保活与清理 | DSH 启动后连续保活采样 3 分钟（`http3080=401`）；验收及 `demo cleanup` 后 `/sandboxes` 与 Worker `/tmp/fc-*.sock` 无残留 | 测试通过 |
| 在线部署中断与续跑 | 在下载、构建、分发及部署阶段注入中断，重跑仅复用大小与摘要仍匹配的已校验缓存；切换来源或目标时自动重新校验且不破坏既有离线部署记录 | 测试通过 |
| DSH 插件断线对账与远端取消 | SSE 断线 5 s 自动轮询对账，刷新页面不丢失执行中任务进度；取消操作按远端进程组终止并校验启动时间防 PID 复用，状态准确回写 interrupted | 测试通过 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 离线包与 Runner 防篡改 | 离线包元数据/资产/`repodata`/信任锁篡改以退出码 4 拒绝；Runner 快照内容、路径或权限位篡改均在预检与校验阶段阻断 | 测试通过 |
| 凭据保护与日志脱敏 | 0600 secrets 文件支持 Shell 特殊字符不落日志；DSH 令牌仅向交互 TTY 输出一次，运行日志与证据统一脱敏为 `token=REDACTED` | 测试通过 |
| DSH 接入鉴权 | 验证无 token 返回 401、一次性 token 跳转 303 并签发 Cookie、携带 Cookie 返回 200 的完整鉴权三态 | 测试通过 |
| 权限隔离与错误阻断 | 错误凭据在预检阶段（退出码 3）阻断且无目标目录副作用；Runner 通过 `env -i` 白名单隔离环境变量；发布归档排除敏感清单与内部文件 | 测试通过 |
| 在线输入摘要锁定与脱敏 | 在线输入全量锁定版本与 SHA-256 摘要，校验失败隔离不发布；端点失败诊断自动脱敏凭据与签名参数 | 测试通过 |
| DSH 插件鉴权与凭据隔离 | HTTP/SSE 接口强制同源与会话校验（非授权返回 403 且 `Cache-Control: no-store`）；Agent 工具不接触凭据；上游 API Key 经 0600 临时文件传递并在结束后自动清理；一次性链接按当次运行隔离且仅驻留内存不落盘 | 测试通过 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 文档有效性 | 核对 README、架构说明、冷部署手册、开发指南与发行说明中的命令参数、在线部署参数（`--online`/`--online-source` 与失败恢复说明）、DSH 插件部署与操作指引、退出码及能力边界与代码和 `--help` 黄金快照一致；从 `kas-0.1.0.tar.gz` 按手册实机复现冷装与模板构建通过；中英文 locale 键位一致 | 测试通过 |

公开资料链接如下：

| 资料名称 | 内容说明 | 文档链接 |
| --- | --- | --- |
| DSH 插件主页与文档总览 | 控制面插件安装、配置与在线/离线冷部署速览 | [https://www.npmjs.com/package/dsh-plugin-kasandbox](https://www.npmjs.com/package/dsh-plugin-kasandbox) |
| 插件包内嵌 `docs/` 目录 | 在线浏览包内完整文档文件（`README.md` 与 `docs/*.md`） | [https://www.npmjs.com/package/dsh-plugin-kasandbox?activeTab=code](https://www.npmjs.com/package/dsh-plugin-kasandbox?activeTab=code) |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 国际化与输出协议 | `--lang en/zh-CN/zh` 与 `KAS_LANG` 优先级解析正常，非法语言退出码 2；`--json` 输出合法单文档 JSON 且无控制符，`NO_COLOR`/非 TTY 正确禁用 ANSI 颜色 | 测试通过 |
| TUI 多尺寸终端适配 | `144×36`、`220×48`、`80×24` 及窄终端 `40×12` 下核心视图布局及按键导航（方向键/Tab/Esc/R/L/Q）通过 | 测试通过 |

# 5 测试执行

## 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| openEuler 24.03 LTS-SP5 | 677 | PASS | 6 |

*数据项说明：测试用例数（677）由自动化回归测试集 631 条（pytest 490 + runner 79 + bats 26 + DSH 插件单测 36，含静态检查与 94 文件 Runner 快照校验）及实机验收场景 46 项（离线冷装及核心能力 28 项 + 在线部署冷装与离线回归 6 项 + DSH 插件联调对照 10 项）合并统计；发现问题单数（6）为本测试活动期间发现并完成闭环验收的全部问题单总数。*

## 5.2 后续测试建议

NA

# 6 附件
