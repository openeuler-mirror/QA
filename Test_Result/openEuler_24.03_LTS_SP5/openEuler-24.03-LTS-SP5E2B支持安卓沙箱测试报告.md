![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订   版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026-12-21     |      openEuler 24.03 LTS SP5       |     初版     |  雷杰    |

关键词： E2B StratoVirt Android沙箱

摘要：本报告描述了E2B支持Android沙箱生命周期管理（创建、暂停、恢复、销毁）、命令执行等能力，覆盖Android 14/15/16 镜像。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |

# 1     特性概述

E2B（Cloud Runtime for AI Agents）作为专为 AI Agent 设计的云运行时平台，通过 Firecracker 微虚拟机提供硬件级隔离的沙箱执行环境，已被广泛应用于代码执行、数据分析和自动化测试等场景。然而，E2B 的沙箱环境主要面向通用Linux 场景，缺乏对 Android 运行环境的支持。目前业界实现 Android 虚拟化的主流方案是 Google 开源的 Cuttlefish，它基于CrosVM 虚拟机管理器运行，依赖 KVM 硬件虚拟化能力。 但该方案与 E2B 架构不兼容、缺乏统一的沙箱管理语义，本特性旨在将 Cuttlefish 的 Android 镜像能力、StratoVirt的轻量虚拟化能力与 E2B 的沙箱编排能力三者融合，构建一套完整的云端Android 沙箱解决方案。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
|   openEuler 24.03 LTS SP5       |   2026.11.23           |       2026.12.03      |


描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
|  昇腾设备     |    aarch64          |      |

# 3     测试结论概述

## 3.1   测试整体结论

本轮测试共执行 54 个用例，主要覆盖了接口测试、功能点测试、安全测试、可靠性测试，未发现问题，回归通过，无遗留风险。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 接口测试 |  通过    |
| 功能测试 | 新增特性测试 | 通过     |
| DFX专项测试 | 可靠性/韧性测试 |通过  |
| DFX专项测试 | 安全测试 | 通过      |

## 3.2   约束说明

硬件环境：昇腾设备

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

NA

### 3.3.2 问题统计

#### 3.3.2.1 问题数量

NA

#### 3.3.2.2 发现问题

NA

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 接口测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1 |from_image_raw 接口参数测试 | <font color=green>■</font> |   |
|2 |Template.build 接口参数测试 | <font color=green>■</font> |   |
|3 |Sandbox.create 接口参数测试 | <font color=green>■</font> |   |
|4 |sbx.commands.run 接口参数测试 | <font color=green>■</font> |   |
|4 |环境变量配置测试 | <font color=green>■</font> |   |

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1 |Template.build 构建模板功能测试 | <font color=green>■</font> |   |
|2 |Sandbox.create 创建沙箱功能测试 | <font color=green>■</font> |   |
|3 |Sandbox.pause 快照功能测试 | <font color=green>■</font> |   |
|4 |Sandbox.connect 连接/恢复快照沙箱功能测试 | <font color=green>■</font> |   |
|5 |Sandbox.kill 结束沙箱功能测试 | <font color=green>■</font> |   |
|6 |沙箱网络检查 | <font color=green>■</font> |   |
|7 |沙箱磁盘检查 | <font color=green>■</font> |   |
|8 |沙箱服务检查 | <font color=green>■</font> |   |
|9 |沙箱ADB双向通信功能 | <font color=green>■</font> |   |
|10 |沙箱commands.run命令执行 | <font color=green>■</font> |   |

## 4.2 兼容性测试结论

NA

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

NA

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|  可靠性测试     | StratoVirt 进程退出策略检查        |   通过       |
|  可靠性测试     | StratoVirt 进程D状态后策略检查        |   通过       |
|  可靠性测试     | 拉取镜像磁盘满检查        |   通过       |
|  可靠性测试     | create 沙箱磁盘满检查        |   通过       |
|  可靠性测试     | pause 沙箱磁盘满检查        |   通过       |
|  可靠性测试     | 沙箱三个服务自愈功能检查        |   通过       |
|  可用性测试     | 沙箱生命周期完整日志打印检查        |   通过       |
|  可用性测试     | 沙箱长稳运行资源泄露检查        |   通过       |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|  安全测试       | AllowSandboxInternet 沙箱网络访问控制测试        |   通过       |
|  安全测试       | 沙箱Vsock通信CID路由隔离性检查    |   通过       |

## 4.4 资料测试结论

NA

## 4.5 其他测试结论

NA

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
|  openEuler 24.03 LTS SP5  round 6       |   54        |   54 success        |    0        |