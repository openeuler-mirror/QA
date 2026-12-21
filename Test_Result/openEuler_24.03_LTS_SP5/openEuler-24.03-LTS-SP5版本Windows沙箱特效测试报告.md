![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/15 | openEuler-24.03-LTS-SP5 | Windows异构沙箱特性测试报告 | 顾梦辰 |


关键词： Windows沙箱、快照启动、stratovirt

摘要：本次测试对Windows异构沙箱特性进行了全面验证。共执行38个测试用例，覆盖接口、功能、性能、可靠性、安全及资料等维度，累计发现并修复6个有效缺陷，目前无遗留风险。测试结果表明，该特性在功能完整性、系统稳定性及安全性方面表现良好，热启动性能实测达0.58s，优于预期指标，整体质量符合交付标准。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
|        |          |          |
|        |          |          |

# 1     特性概述

Windows 沙箱基于 Raw 格式磁盘镜像和 StratoVirt 虚拟化平台实现 Windows 虚拟机环境。通过 KASandbox 统一管理沙箱的全生命周期，包括创建、启动、暂停、恢复、快照和销毁等操作。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
|  openEuler-24.03-LTS-SP5        |        11.23.2026      |       12.8.2026         |
|          |              |              |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
|   Kunpeng高性能服务器      |      内存487G     |      |
|          |              |      |

# 3     测试结论概述

## 3.1   测试整体结论

Windows异构沙箱特性，共计执行了38个用例，主要验证了windows模板热启动全链路的端到端业务流程、快照保存恢复后状态一致性的端到端贯通等功能点，覆盖了接口测试、功能点测试、特性耦合测试、可靠可用性测试、性能测试、安全测试和资料测试，发现的所有问题都已解决，回归通过，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 接口测试 |   通过   |
| 功能测试 | 新增特性测试 |   通过   |
| DFX专项测试 | 性能测试 |  通过    |
| DFX专项测试 | 可靠性/韧性测试 |通过 |
| DFX专项测试 | 安全测试 |   通过   |
| 资料测试 |         |     通过    |
| 其他测试 |   特性耦合测试    |    通过     |
|



## 3.2   约束说明

1. 虚拟化后端：Windows沙箱必须使用StratoVirt后端，不支持Firecracker
2. 引导方式：必须通过UEFI pflash引导，固件文件为QEMU_EFI-pflash.raw
3. 磁盘格式：使用raw格式磁盘，不做OCI文件系统转换
4. 操作系统类型：Windows场景os_type必须为windows（默认linux，空值默认为linux）
5. 卷挂载：不支持Volume Mounts，创建请求被拒绝返回前置条件失败错误
6. 架构：现只支持arm架构

## 3.3   遗留问题分析

### 3.3.1 问题统计

*本节内容根据测试过程中发现的问题进行系统性的分析和总结*

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   |      6    |  2    |  4    |      |        |
| 百分比 |          |   33.3%   |    66.7%  |      |        |
|           

### 3.3.2 问题列表
| 问题序号 | Issue链接| 问题描述 | 问题优先级 | 当前状态 |
| -------- | -------- | -------- | ------------------ | -------- |
|     1     |     https://gitcode.com/openeuler/KASandbox/issues/17     |     【windows沙箱】一些SDK接口的行为不符合预期     |     主要               |      已验收        |
|   2       |    https://gitcode.com/openeuler/KASandbox/issues/18      |   【windows沙箱】 Windows 模板下端口转发功能未生效：guest 内 169.254.0.21 无任何 envd 转发监听，E2B_FORWARD_DISABLED 开关不可验证       |          主要       |     已验收         |
|   3      |    https://gitcode.com/openeuler/KASandbox/issues/19      |   【windows沙箱】日建构中KASandbox-1.0.25-3.android.oe2403sp5.aarch64版本安装后，生成的api二进制无法接受windows沙箱模板构建的接口参数       |     主要               |      已验收        |
|   4       |     https://gitcode.com/openeuler/KASandbox/issues/22     |   【windows沙箱】Sandbox.create从快照创建沙箱，uffd按需加载启动时间超过1s，不满足性能要求       |        严重            |    已验收      |
|   5       |      https://gitcode.com/openeuler/KASandbox/issues/23    |    【windows沙箱】orchestrator 启动期对 READY_CHECK_TIMEOUT和ENVD_TIMEOUT 缺少值校验，有部分异常值未按预期拦截      |         主要           |      已验收        |
|   6       |      https://gitcode.com/openeuler/KASandbox/issues/27    |     【windows沙箱】48路并发创建沙箱后，对沙箱执行envd命令大概率超时导致失败     |      严重              |    已验收      |
|       |          |          |                    |          |

### 3.3.3 遗留问题影响以及规避措施

NA

| 问题单号 | 问题描述 | 问题级别 | 问题影响和规避措施 | 当前状态 |
| -------- | -------- | -------- | ------------------ | -------- |
|          |          |          |                    |          |




# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 接口测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1 | 验证SDK Sandbox.create和Template.build参数边界及十六进制拦截| <font color=green>■</font> |   |
|2 |验证SDK commands.run接口PowerShell命令及timeout参数校验 | <font color=green>■</font>|   |
|3 | 验证SDK files操作接口路径合法性与异常输入处理| <font color=green>■</font>| |
|4 |验证SDK辅助接口Sandbox.list/connect/set_timeout/delete_snapshot参数校验| <font color=green>■</font>| |
|5 | 验证READY_CHECK_TIMEOUT和ENVD_TIMEOUT配置项边界值及异常配置文件处理 | <font color=green>■</font>| |
|

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1 |验证热启动全链路端到端业务贯通 | <font color=green>■</font> |   |
| 2|验证快照保存恢复后状态一致性端到端贯通 |<font color=green>■</font>|   |
|3| 验证Pause/Resume暂停恢复功能QMP stop正确执行|<font color=green>■</font> | |
|4 |验证进程操作run background/list/kill/connect/disconnect/wait功能正确性|<font color=green>■</font> | |
| 5|验证VNC图形桌面virtio-gpu 1280x720 TCP 5902访问功能 |<font color=green>■</font> | |
| 6|验证端口转发DefaultPortForwardBindIP 默认开启与禁用功能 |<font color=green>■</font> | |
| 7|验证MMDS元数据注入SandboxID/TemplateID等不误添加eth1 |<font color=green>■</font> | |
|8 |验证Egress代理启动与CA注入Windows信任库及HTTPS/HTTP出向访问贯通 |<font color=green>■</font> | |
| 9| 验证销毁后残留检查进程/网络/TAP/mount/NBD/uffd/Cgroup/临时文件/VNC|<font color=green>■</font> | |
| 10|验证全生命周期状态流转create→running→paused→snapshot→resumed→killed|<font color=green>■</font> | |
| 11|验证异构Linux沙箱生命周期管理功能： create→running→paused→snapshot→resumed→killed | <font color=green>■</font>| |
| 12|验证异构安卓沙箱生命周期管理测试： create→running→paused→snapshot→resumed→killed | <font color=green>■</font>| |
|

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

NA

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 |指标值 |实测值| 测试结论 |
| ------- | ------- | ------ | ------- |
|   单实例沙箱拉起时间（从快照恢复）<1s      |     1s    |   0.45s     |     通过    |
| 单实例沙箱拉起时间（从模板创建）<1s | 1s  |  0.58s | 通过|
|

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   可靠性      |   验证进程级故障注入kill StratoVirt/envd/uffd后不panic且恢复      |      通过    |
| 可靠性  | 验证磁盘级故障注入raw下载失败/NBD失败/磁盘不足/空文件后容错 |通过 |
| 可靠性| 验证网络级故障注入TAP异常/netns残留VNC冲突/网络中断后容错 | 通过| 
|可靠性 | 验证系统级故障注入二进制缺失/uffd未就绪/D状态/OOM后不panic |通过 |
| 可靠性|验证并发创建/pause/resume/snapshot/kill/命令执行状态一致无竞争 | 通过| 
| 可靠性|验证全链路反复create/kill/pause/resume/snapshot/delete无竞争和资源残留 |通过 |
| 可靠性|验证状态机异常未就绪时下发命令/已销毁时恢复/已暂停时再暂停时系统无异常 | 通过|
|

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|    安全测试     |  验证StratoVirt进程cap/VNC端口/mount/Cgroup/netns隔离权限最小化       |      通过    |
|安全测试 | 验证VNC无加密无认证安全风险与非root用户操作权限拒绝 |通过 |
| 安全测试| 验证SELinux enforcing/permissive/disabled三模式行为可预测 |通过 |
|

## 4.4 资料测试结论
*建议附加资料PR链接*
| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   资料测试      |   https://gitcode.com/openeuler/KASandbox/blob/android/docs/zh/e2b_windows_user_guide.md      |   通过       |
|

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   特性耦合测试      |     验证快照tar包结构与内存导出脏页追踪准确性    |     通过     |
|特性耦合测试  | 验证QMP命令响应正确性与递进停止策略生效 |通过 |
|
# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
|    openEuler-24.03-LTS-SP5      |      38      |      通过        |         6     |
|          |            |              |              |



*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*

 



 

 