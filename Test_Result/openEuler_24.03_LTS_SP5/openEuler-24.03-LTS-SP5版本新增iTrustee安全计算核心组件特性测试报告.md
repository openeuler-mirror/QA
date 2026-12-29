![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
|2026.12.28|1.0|itrustee安全计算核心组件|@lh-11


关键词： iTrustee 机密计算  安全计算

摘要：在ARM64硬件架构下，满足多租户虚拟化环境及物理环境对机密计算能力的标准化部署与隔离要求，提供iTustee_client、iTustee_tzdriver、vtz_proxy、vtzdriver组件对应rpm包，依赖rpm包可快速完成iTustee依赖环境部署，支撑各场景下机密应用使能

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
|   TEE  | Trusted Execution Environment |  可信执行环境  |
|  CA  |  Client Application  | 客户端应用  |
|  TA  |  Trusted Application  | 安全模式的可信应用  |


# 1     特性概述

iTrustee基于TrustZone技术实现了整套安全解决方案，包含正常模式的客户端应用（Client Application，CA  ）、安全模式的可信应用（Trusted Application，TA  ）、安全模式下的可信操作系统。在openEuler-24.03-LTS-SP5版本中提供配套iTustee_client、iTustee_tzdriver、vtz_proxy、vtzdriver 核心组件rpm包，支持在host主机、虚拟机、容器、虚拟机容器内部署CA应用完成与TA应用的正常交互功能

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
|  openEuler_24.03_LTS_SP5     |  2026.12.3  |2026.12.24 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
|    鲲鹏950     |  无特殊配置  |
|    鲲鹏920 7270Z        |  无特殊配置  |

# 3     测试结论概述

## 3.1   测试整体结论

在鲲鹏950、鲲鹏920 7270Z机器进行host、虚拟机、容器、虚机容器场景下CA/TA应用基本功能、可靠性，共执行681个测试用例。主要涵盖了多场景下CA/TA正常任务执行、可靠性、兼容性，发现问题已解决，回归通过，无遗留风险，整体质量良好；
| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 新增特性测试 | 通过 |
| 兼容性测试 | 鲲鹏950/鲲鹏 7270Z | 通过 | 
| DFX专项测试 | 可靠性/长稳 |  通过  | 


## 3.2   约束说明

测试机器需安装TEE License 、 ccos固件

## 3.3   遗留问题分析

无

# 4 详细测试结论

## 4.1 功能测试


### 4.1.1 继承特性测试结论

不涉及继承特性

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
|1   | iTustee_client | <font color=green>■</font> | 提供teecd、依赖库，host场景使用  |
|2   | iTustee_tzdriver | <font color=green>■</font> | 提供tzdriver.ko驱动， 将CA的的请求转发至TEE侧 |
|3   | vtz_proxy | <font color=green>■</font> | 运行在host侧，接收虚机内部CA请求，转发给tzdriver |
|4   | vtzdriver | <font color=green>■</font> | 运行在虚机内部，接收虚机内部的请求，转发给host侧的vtzproxy |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

在 鲲鹏950 、鲲鹏 7270Z 分别验证不同部署场景CA/TA的功能可用性

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

不涉及性能

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
|   压测  |  host侧多CA/TA并发 |   通过    |
|   压测| 多容器并发执行 | 通过 |
|   压测| 多虚机并发执行 | 通过 |
|   压测| 混合场景并发 | 通过 |
|   压测| 混合场景虚机、容器任意销毁| 通过 |
|   长稳|  混合场景7*24h运行  | 通过 |


# 5     测试执行

## 5.1   测试执行统计数据


| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
|    openEuler_24.03_LTS_SP5      |     681       |       PASS       |       0       |
|          |            |              |              |


## 5.2   后续测试建议