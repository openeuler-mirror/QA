![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/9/20 | openEuler-24.03-LTS-SP4 | Conch沙箱管理引擎和Stratovirt虚拟化运行时特性测试报告 | 顾梦辰 |
|


关键词： Conch沙箱运行时、Stratovirt

摘要：本测试报告描述了沙箱管理引擎和Stratovirt虚拟化运行时特性的测试结果，该特性提供了五个核心功能模块：Conch镜像管理、数据卷挂载、网络管控、沙箱生命周期管理和安全隔离，该特性在功能完整性、系统稳定性及安全性方面表现良好，整体质量符合交付标准。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
|        |          |          |
|        |          |          |

# 1     特性概述

Conch 是一个基于 Go 开发的容器沙箱引擎，能够适用于 Agent 对沙箱的高启动性能、高弹性、高 I/O 性能和高密度部署的诉求。

一、Conch 镜像管理
Conch 将镜像内容和可启动模板划分为两个对象：

 ● Image 表示普通 OCI 镜像，作为 Template Create 的 rootfs 输入。
 
 ● Template 表示可启动 Sandbox 模板，其 ID 就是不可变 Boot Index digest。
Boot Index 复用 OCI Image Index 组织启动组件。冷启动 Boot Index 包含 rootfs 和 sandbox 组件，sandbox 组件承载 kernel 与 initrd；恢复启动 Boot Index 还包含 mem-snapshot 组件。


二、数据卷挂载

挂载卷用于在不修改镜像内容的情况下，将 Host 工作目录、数据集或缓存注入 Guest。用户在创建 Sandbox 时声明 host-path Volume，Conch 校验参数并通过 virtiofs 提供可写或只读目录。

三、网络池化

网络池化在 conchd 启动后预先准备可分配给沙箱的网络环境。每个网络槽位包含独立的网络命名空间、CNI 创建的 veth 对及其外部网络接口、CNI 分配的 IP 地址、tap0、转发规则，以及虚拟机内网络与 CNI 网络之间的 SNAT/DNAT 规则。创建沙箱时直接分配已经准备好的槽位。

四、沙箱生命周期管理

沙箱生命周期管理覆盖创建、查询、暂停、恢复、更新网络访问规则、生成检查点和删除。conchd 接收 API 请求，并协调虚拟机监控器（VMM）、虚拟机内代理（conch-init）、模板、网络、数据卷和状态存储。

五、安全隔离

本特性底层采用Stratovirt作为虚拟化运行时，为Agent任务提供轻量级且高安全性的隔离边界。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
|     openEuler 24.03 LTS SP4    |      2026.8.20      |      2026.8.31        |
|


描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
|  普通物理机     |  arm64       |      |
|

# 3     测试结论概述

## 3.1   测试整体结论

本轮测试共执行 47 个用例，主要覆盖了接口测试、功能点测试、安全测试、可靠性测试、性能测试，发现问题已解决，回归通过，无遗留风险。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 |接口测试 | 通过     |
| 功能测试 | 新增特性测试 |  通过    |
| 兼容性测试 |          |   NA    |
| DFX专项测试 | 性能测试 |   通过   |
| DFX专项测试 | 可靠性/韧性测试 |通过 |
| DFX专项测试 | 安全测试 | 通过    |
| 资料测试 |         |     通过    |
|

## 3.2   约束说明
1. EROFS内核模块必须已加载，否则EROFS根文件系统无法挂载
2. CNI插件必须已安装且配置正确，否则网络slot预填充失败
3. virtiofsd可执行文件必须可用，否则卷Prepare失败
4. root分区磁盘空间必须充足，否则EROFS构建、Checkpoint写入失败
5. conchd必须以root权限运行，否则Unix socket和VMM操作失败
6. kernel/initrd文件必须存在且可读，否则沙箱启动失败
7. vsock内核模块必须已加载，否则conchd与guest conch-init通信失败
8. Template引用的rootfs/kernel/initrd digest必须一致，否则Boot Index校验失败

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施
NA


### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   |    9     |      |     9 |      |        |
| 百分比 |   100%       |      |  100%    |      |        |
|

### 3.3.3 问题详情

|序号|    issue链接    | 问题描述 | 状态 |
| ------ | -------- | ---- |---- |
|1| https://github.com/ConchSandbox/Conch/issues/203   |  【sandbox】模拟内存耗尽后创建沙箱，报错信息只有创建超时，无法判断根因是什么  |    已验收    |
|2|  https://github.com/ConchSandbox/Conch/issues/202 | 【cni】模拟cni插件不可用，执行delete沙箱操作，vmm进程被杀但是沙箱仍残留 |     已验收   |
|3|  https://github.com/ConchSandbox/Conch/issues/198|  【network】测试config配置文件中各参数项的时候，用例会反复重启、kill conchd进程，会偶现进程杀不掉的情况    |    已验收    |
|4|  https://github.com/ConchSandbox/Conch/issues/196    |   【network】使用http api方式创建沙箱，命令中使用不存在的lease_id，显示沙箱创建成功   |    已验收    |
|5 |https://github.com/ConchSandbox/Conch/issues/194  |  【template】template rm命令删除不存在的模板会返回200成功   |   已验收     |
|6| https://github.com/ConchSandbox/Conch/issues/193 |  【错误码】客户端传入不存在的路径或非法的镜像格式，应该返回 400 Bad Request 或 404 Not Found，但是返回了 500 Internal Server Error  |    已验收    |
|7 | https://github.com/ConchSandbox/Conch/issues/184 |  【sandbox】沙箱删除后，还能查询到该沙箱的信息  |      已验收  |
| 8 |  https://github.com/ConchSandbox/Conch/issues/180 |  【conch-init】创建沙箱后，kill -9 conch-init进程不会杀死沙箱一号进程，沙箱状态仍然返回ok，但是kill -15会导致沙箱不可达  |     已验收   |
| 9 |https://github.com/ConchSandbox/Conch/issues/179 |   【health check】在python sdk环境中创建沙箱后删除再对该删除的沙箱进行health_check，命令长时间无返回  |    已验收    |
|

# 4 详细测试结论

### 4.1.1 接口测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1|Template CLI接口参数测试 | <font color=green>■</font> |   |
|2 |Image CLI接口参数测试 | <font color=green>■</font>  |   |
| 3|Sandbox CLI接口参数测试| <font color=green>■</font>  | |
| 4|HTTP API接口参数测试| <font color=green>■</font> | |
| 5|Python SDK接口参数测试| <font color=green>■</font> | |
|6 |config.yaml配置项测试| <font color=green>■</font> | |
| 7|环境变量与配置优先级测试| <font color=green>■</font> | |
|



### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1 |Template Create构建流程测试 | <font color=green>■</font> |   |
|2 |Image Pull与Template Unpack流程测试| <font color=green>■</font> |   |
|3 |Sandbox Create完整链路测试 | <font color=green>■</font> |  |
|4 | Sandbox Suspend与Resume测试| <font color=green>■</font> |   |
|5 | Sandbox Checkpoint测试|<font color=green>■</font>  |  |
|6 |Agent健康检查测试 |<font color=green>■</font> | |
|7 |Agent命令执行测试|<font color=green>■</font> | |
|8 |Agent文件读写测试|<font color=green>■</font> | |
|9 |Sandbox Delete资源清理测试 |<font color=green>■</font> | |
|10 |Volume多路径挂载测试 |<font color=green>■</font> | |
|11 |数据卷与Checkpoint限制测试| <font color=green>■</font>| |
|12 |调试快照诊断功能测试| <font color=green>■</font>| |
|13|Template Push到Registry测试| <font color=green>■</font>| |
|14|Python SDK完整生命周期流程测试| <font color=green>■</font>| |
|

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

NA

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
|   Volume挂载上限与网络规则容量测试   |      | 10个挂载卷    |   10|
|

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|可靠性测试 | conchd SIGKILL后自动重启与资源恢复测试|通过  |
|可靠性测试 |日志空间满测试|通过  |
|可靠性测试 |内存耗尽测试|通过  |
|可靠性测试 |Template Create失败清理测试|通过  |
|可靠性测试 |Sandbox Create失败清理栈测试| 通过 |
| 可靠性测试|Volume Prepare失败回滚测试|通过  | 
|可靠性测试 |网络规则更新回滚测试|通过  |
|可靠性测试 |Checkpoint失败恢复测试|通过  |
|可靠性测试 |Volume磁盘满写入失败测试| 通过 |
|可靠性测试 |并发操作冲突测试|通过  |
|可靠性测试 |conchd各生命周期阶段崩溃自动恢复测试| 通过 |
|可靠性测试 |关键进程异常的诱发式故障测试 |通过  |
|

### 4.3.3 安全测试结论
| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   安全测试      |     文件权限安全测试    |    通过      |
|  安全测试  |Volume路径安全测试| 通过|
| 安全测试|网络安全与vsock边界测试 | 通过|
|安全测试|Registry认证信息保护测试| 通过|
|安全测试|Fuzz稳定性测试 |  通过|
|

## 4.4 资料测试结论
*建议附加资料PR链接*
| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   资料测试      |   https://atomgit.com/openeuler/Conch/blob/dev/docs/user/python-sdk.md      |   通过       |
|   资料测试      |   https://atomgit.com/openeuler/Conch/blob/dev/docs/user/template.md   |   通过       |
|

## 4.5 其他测试结论

NA

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
|    openEuler 24.03 LTS SP4 |    47      |         通过  |       9    |
|

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*

 



 

 