![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称"CC BY-SA 4.0")的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
|2026-9-10|openEuler-24.03-LTS-SP4-Next| 超节点故障定界工具定界能力增强和性能优化需求测试报告|顾梦辰|

关键词： 部署运维、故障定界、性能优化

摘要：本测试报告描述了openEuler-24.03-LTS-SP4-Next 版本超节点故障定界工具定界能力增强和性能优化需求的测试结果，该特性提供了四个核心功能模块：资产库管理、KVCache时延故障监控、KVCache通断故障监控、AI故障诊断助手，提供了友好的可视化和操作界面，有效提升了故障定界效率。

# 1     特性概述

该工具以超节点KVCache（包含KVCache和URMA的日志打印信息）的日志为输入，通过时延和通断故障进行诊断定界，提供诊断界面给运维人员交互使用。witty-ub通过精准感知、聚合定界、智能诊断三层功能实现故障定界。
1、精准感知：基于分段时延异常检测和多源故障事件日志提取技术，从海量异构日志文本中解析时延和通断故障事件，包含故障时间、容器、故障模式等结构化信息。

2、聚合定界：在时间、空间（容器）维度聚合故障事件，回答故障什么时候发生、在哪里发生；关联请求上下文日志，层层溯源故障根因。

3、智能诊断：将精准感知和聚合定界接口自动转化为MCP服务，智能诊断Agent可以和用户进行自然语言交互，实现基于服务和历史知识自主收集故障证据、编排推理过程，生成诊断报告。

4、解析性能：witty-ub 在 Kunpeng 高性能服务器配置下解析10G日志量时间<5min。其中，10G指的是日志数据完全解压后的大小，多个数据集验证时使用总时间/总大小得到总体解析性能。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
|     openEuler-24.03-LTS-SP4-Next 版本    |       9.1       |    9.14          |
|  witty-ub-1.0.4-7.oe2403next.aarch64  |  |   |
|   witty-ub-manager-1.0.4-7.oe2403next.aarch64       |              |              |
|witty-ub-backend-1.0.4-7.oe2403next.aarch64| | |
| witty-ub-web-1.0.4-7.oe2403next.aarch64 | | |
|

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
|    Kunpeng 高性能服务器      |       内存487G       |      |
|          |              |      |

# 3     测试结论概述

## 3.1   测试整体结论

本轮测试共执行38个用例，主要覆盖了场景测试、接口测试、功能点测试、特性耦合测试、可靠可用性测试、性能测试、安全隐私测试和资料测试，发现问题已解决，回归通过，无遗留风险。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试  | 接口测试|  通过|
| 功能测试 | 新增特性测试 |  通过    |
| DFX专项测试 | 性能测试 |   通过   |
| DFX专项测试 | 可靠性/韧性测试 | 通过 |
| DFX专项测试 | 安全测试 |   通过   |
| 资料测试 |         |     通过    |
| 其他测试 |   场景测试、特性耦合测试      |   通过      |

## 3.2   约束说明

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | ------- | ------ | ------- | ------- | ------- | ---------- | 


### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 | 
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   |       38   |   4   |   28  |    6  |        |
| 百分比 |    100%      |  10.5%    |   73.7%   |    15.8%  |        |
|

### 3.3.3 问题详情

|    issue链接    | 问题描述 | 状态 |
| ------ | -------- | ---- |
|   https://atomgit.com/openeuler/witty-ub/issues/20   |  【安装】安装rpm包必要依赖项会安装失败，导致后续manager后端服务启动不了    |    已验收    |
|   https://atomgit.com/openeuler/witty-ub/issues/21   |   【安装】/var/witty-ub/latency目录下缺少必要文件bucket   |     已验收   |
|     https://atomgit.com/openeuler/witty-ub/issues/22 |  【上传日志】在web端点击上传kvcache的zip文件会报错413 Request Entity Too Large，但是在服务器后端用curl命令上传同样的zip文件显示200 success，web端也同步成功上传了该文件    |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/23    |   【资产库管理】创建相同name，相同描述的资产库会成功   |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/24    |  【日志解析】上传日志解析失败后会循环再解析->失败->解析->失败，不会停止    |   已验收     |
| https://atomgit.com/openeuler/witty-ub/issues/25     |  【日志解析】在web端通过输入目录路径或者服务器后端通过curl命令上传zip会显示解析失败，但是在pc端点击上传zip文件可以解析成功    |    已验收    |
|    https://atomgit.com/openeuler/witty-ub/issues/26  |  【日志解析】上传brpc的zip文件后解析成功，但是接口监控显示为空无内容    |      已验收  |
|    https://atomgit.com/openeuler/witty-ub/issues/27  |  【解析配置】创建kvcache的资产库，为资产库设置日志解析配置会报错请求失败405    |     已验收   |
|   https://atomgit.com/openeuler/witty-ub/issues/28   |   【时延故障监控】选择聚合事件列表下某一条具体的trace，点击详情按钮，页面显示的异常trace信息中没法获取完整的Trace ID   |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/29    | 【时延计算】选择某条trace打开聚合事件详情，故障Trace时序分解中的时延单位错误     |    已验收    |
|    https://atomgit.com/openeuler/witty-ub/issues/30  |  【kv_cache时延指标趋势】关键时延指标趋势图中曲线选择显示只有四条总时延、SDK处理、Worker Access、Local Worker，但是图中实际多了一条URMA+UDMA+交换机+OS处理的曲线    |     已验收   |
|https://atomgit.com/openeuler/witty-ub/issues/31     |   【opencode】使用本地opencode模型生成故障报告的时候，会在思考到一半时报错：Model not found: GLM-5.2   |   已验收     |
|   https://atomgit.com/openeuler/witty-ub/issues/32    |   【数据图】趋势图和时序分步图的时间尺度选择与实际图片显示不一致   |    已验收    |
|   https://atomgit.com/openeuler/witty-ub/issues/33   |   【诊断配置接口】在后端查询不存在的资产库的配置信息有返回   |    已验收    |
|   https://atomgit.com/openeuler/witty-ub/issues/34   |   【参数校验】后端使用diagnosis_config接口设置配置参数的时候，将urma_link_p99_threshold_ms的值设置为负数能设置成功   |    已验收    |
|   https://atomgit.com/openeuler/witty-ub/issues/35   |  【接口调用】调用diagnosis_config接口更新kv-cache日志的配置信息，将brpc相关的设置删除，命令返回200但是返回的配置信息中仍然有brpc的配置项信息    |    已验收    |
|   https://atomgit.com/openeuler/witty-ub/issues/36   |  【通断故障】解析/root/press_0_1_zhaopai_log日志，使用log_failure_event_result/list_time_aggregated_failure_events接口按时间窗口聚合故障码，返回的结果中故障码除了1001还有all    |   已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/38    |    【查询资产库】通过创建时间范围查询资产库会返回请求失败500  |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/39    |  【故障诊断】同一个资产库中上传多个日志文件解析，删除其中一个日志文件后对应的故障诊断的信息没有同步被删除    |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/40    |  【ubsocket通断故障】UBSocket 公共API故障时序分布图切换时间尺度的时候图片要加载很久才能出来    |    已验收    |
| https://atomgit.com/openeuler/witty-ub/issues/41     |  【ubsocket通断故障】ubsocket通断故障监控的聚合事件列表和异常thread列表只显示当前资产库最新上传的日志解析结果    |    已验收    |
| https://atomgit.com/openeuler/witty-ub/issues/42     |  【时间筛选】在web端左列按时间筛选故障信息时，UBSocket 公共API故障时序分布图底部时间轴的时间是在范围内的，但是接口监控的几个分布图的时间轴在选取范围外    |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/43    |  【AI故障助手】切换不同的资产库，使用ai助手的会话不会隔离开    |   已验收     |
|  https://atomgit.com/openeuler/witty-ub/issues/44    |   【ubsocket接口监控】ubsocket日志解析成功后，接口监控的3张数据图有概率加载失败，通断故障监控数据图以及聚合事件列表加载正常   |   已验收     |
| https://atomgit.com/openeuler/witty-ub/issues/45     |  【磁盘满】注入磁盘占满的故障后，数据库服务panic，导致web前端断连    |     已验收   |
| https://atomgit.com/openeuler/witty-ub/issues/46     |   【重启续传】上传一个较大日志解析的过程中，同时kill -9  witty-ub-latency.service服务，服务重启后日志解析无法继续，刷新也无效   |       已验收| 
|   https://atomgit.com/openeuler/witty-ub/issues/47     |  【故障注入：CPU高压】构造持续CPU高压，创建解析任务，日志解析到80%的时候，使用log_file/{log_file_id}接口已经能查询到时延异常数和通断异常数等故障信息    |   已验收     |
|     https://atomgit.com/openeuler/witty-ub/issues/48   |  【并发】后端并发创建10个资产库并且并发上传日志进行解析，日志解析时间无限延长，并且web端界面会出现请求失败504报错    |   已验收     |
|    https://atomgit.com/openeuler/witty-ub/issues/49  | 【资产库管理】删除某个资产库后，使用log_file/list接口查看该资产库的日志列表，还能返回200     |     已验收   |
|  https://atomgit.com/openeuler/witty-ub/issues/50    |   【性能】上传9.7G大小的日志文件press_70_3_zhaopai_log进行解析，解析时间最小为5min50s最高为6min57s，不符合10G<5min性能指标   |  已验收      |
|  https://atomgit.com/openeuler/witty-ub/issues/51    |   【接口测试】大量接口存在对空ID、特殊字符、空json字段不校验的情况   |      已验收  |
|  https://atomgit.com/openeuler/witty-ub/issues/52    |  【ubsocket日志解析】brpc日志解析后，选择聚合事件列表中任意一个事件点开详情，不显示运行日志    |   已验收     |
|  https://atomgit.com/openeuler/witty-ub/issues/53   |   【安装】安装witty-ub后部署manager服务，会告警前端页面未就绪，导致后续前端界面打不开   |   已验收     |
|  https://atomgit.com/openeuler/witty-ub/issues/55    |  【页面显示】通断故障监控中点击聚合事件列表下任一条事件详情，异常trace的显示页面右边有一大片空白，将表格隔断了    |   已验收     |
|   https://atomgit.com/openeuler/witty-ub/issues/57   |  【资料】使用指南中没有体现日志解析时间的计算方式，建议补充    |     已验收   |
| https://atomgit.com/openeuler/witty-ub/issues/58     |  【内存占用】前端解析6G大小的日志的过程中，后端free -h采样内存占用情况，发现整个解析过程内存占用约200G    |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/59    |  【内存泄漏】解析54.79G大容量日志press_0_5_jingpai，环境240G内存被占满，删除解析任务后环境内存无法恢复    |    已验收    |
|  https://atomgit.com/openeuler/witty-ub/issues/60    |   【安装】安装完witty-ub后部署witty-ub manager服务会报错ValueError: 文件 spec /run/witty-ub-web(/.*)? 与等效规则 '/run /var/run' 冲突；请尝试添加 '/var/run/witty-ub-web(/.*)?'   |   已验收     |


# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 接口测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1|资产库管理接口（/log_kb 创建/更新/删除） | <font color=green>■</font> |   |
|2 |日志文件管理接口（/log_file 上传/查询/列出/删除） | <font color=green>■</font>  |   |
| 3|诊断配置接口（/diagnosis_config 获取/更新/重置）| <font color=green>■</font>  | |
| 4|时延分析接口（/log_parse_result 列表/详情/指标曲线/过滤选项）| <font color=green>■</font> | |
| 5|时延聚合事件接口（/aggregated_event 时间窗口/IP聚合/详情）| <font color=green>■</font> | |
|6 |通断故障分析接口（/log_failure_event_result 故障Trace/日志事件/时间/Pod/IP聚合/故障码时序）| <font color=green>■</font> | |
| 7|故障模式知识接口（/failure_mode 详情/状态码解释）| <font color=green>■</font> | |
|8 |诊断案例接口（/diagnosis_case 创建/搜索/详情/标记命中）|<font color=green>■</font> | |
| | | | |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1 |资产库管理功能（新建/查找/编辑/删除/解析配置）生效效果 | <font color=green>■</font> |   |
|2 |日志文件上传与解析任务创建/删除功能生效效果 | <font color=green>■</font> |   |
|3 |KVCache时延故障监控功能（指标趋势图/Top1000/聚合事件/异常Trace）生效效果 | <font color=green>■</font>| |
|4 |KVCache通断故障监控功能（故障码时序/聚合事件/异常Trace/故障模式详情）生效效果 |<font color=green>■</font> | |
|5 |验证AI故障诊断助手功能（大模型连接/交互式诊断/诊断报告/追问）生效效果|<font color=green>■</font> | |
| | | | |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论
 NA

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
|   故障定界时间      |    10G日志量 < 5min     |    10G = 3.85min    |    通过     |
|   故障定界时间      |    6G日志量 < 3min     |    6G = 2.31min    |    通过     |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|    可靠性     |     验证解析任务异常输入（日志格式变化/超大日志/损坏日志）下工具健壮性    |     通过       |
|   可靠性      |     验证服务进程信号处理与重启后资产库/任务/结果状态保持 |   通过    |
|    可靠性     |     验证满盘下服务感知异常合理报错 |   通过     |
|   可靠性      |     验证资源压力（CPU/内存/磁盘IO/网络高压）下解析稳定性 |   通过      |
|   可靠性      |     验证日志解析异常输入（指标日志/运行日志模板变化、超大、损坏、混合异常）下工具健壮性| 通过    |
| | | |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   安全测试      |   验证参数配置与前端信息合法性校验生效      |    通过        |
| | | |

## 4.4 资料测试结论
*建议附加资料PR链接*
| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|    资料测试     |    https://atomgit.com/openeuler/witty-ub/blob/master/docs/usage/01-platform-guide.md#%E7%9B%B8%E5%85%B3%E6%96%87%E6%A1%A3     |    通过        |
| | | |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   场景测试      |     验证离线故障定界端到端主流程通畅    |       通过   |
|  场景测试 |  验证多资产库隔离管理（配置/任务/结果互不影响） |    通过  |
|  场景测试 |   验证删除资产库级联清理任务与异常结果且不可恢复  |   通过    |
| 耦合测试 | 验证资产库↔解析任务↔解析结果↔监控展示数据链一致性 | 通过 |
| 耦合测试 |  验证时延监控↔通断监控时间范围联动与同源数据一致 |  通过 |
|  耦合测试|  验证监控页面↔AI诊断Agent上下文一致与诊断报告证据可追溯 | 通过 |
|耦合测试|验证文件类型隔离与切换一致| 通过|
| | | |

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
|    openEuler-24.03-LTS-SP4-Next 版本       |   38         |     通过         |        38      |
|

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*