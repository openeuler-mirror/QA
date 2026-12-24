![avatar](../../images/openEuler.png)
版权所有 © 2026 openEuler社区 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录
<table data-type="luckysheet_copy_action_table"><colgroup width="100px"></colgroup><colgroup width="80px"></colgroup><colgroup width="300px"></colgroup><colgroup width="72px"></colgroup><tr><td  style="height:19px;font-weight: bold;">日期</td><td  style="font-weight: bold;">修订版本</td><td  style="font-weight: bold;">修改描述</td><td  style="font-weight: bold;">作者</td></tr><tr><td  style="height:30px;">2026-12-22</td><td>v1</td><td>openEuler 24.03-LTS-SP5 远程证明服务&RBS服务支持k8s容器化集群部署测试报告</td><td>阮瑞</td></tr></table>

关键词：远程证明；RBS；Kubernetes；容器化部署

摘要：本报告覆盖 openEuler-24.03-LTS-SP5 版本中远程证明服务（GTA）与资源分发服务（RBS）由RPM部署形态扩展至k8s容器化集群部署形态的特性测试，包含功能、资料测试的结论与问题统计。

缩略语清单：
| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
|RA|Remote Attestation Service|远程证明服务|
|RBS|Resource Broker Service|资源分发服务|
|k8s|Kubernetes|容器编排平台|

# 1. 特性概述

远程证明服务可实现分布式系统之间的硬件验证信任。它通过加密证明验证远程节点（例如，云实例）的完整性，确保它们在可信状态下运行真实软件。

Server：远程证明的验证方，验证证据、策略，主要用于持续验证部署了代理的机器，确保其完整性和可信性。

CLI：面向管理员的管理工具，管理策略、证书，主要用于管理服务所需的输入/输出文件或策略信息。

Agent：远程证明的证明方，采集证据，部署在需要验证的机器上，收集证据，与服务建立可信关系。

RBS：远程证明的下游消费者，验证通过后分发资源。

Key\_Manager：使用第三方密钥管理工具存储和提供服务在验证过程中所需的加密密钥。

远程证明服务支持k8s容器化集群部署：Attestation Service、key manager以容器镜像交付，通过Deployment/Service编排运行，证书经Secret注入，SQLite/OpenBao数据经PVC持久化，健康状态由/livez、/readyz探针检查，集群外agent经NodePort接入。

RBS服务支持k8s容器化集群部署：RBS以容器化工作负载运行，资源导入导出、安全存储、基准值绑定及与GTA的证明联动能力在容器化形态下保持一致。

部署形态变化：部署入口由RPM+裸机配置转为“镜像构建->镜像导入->证书生成->namespace/Secret/PVC/Deployment顺序编排->探针验证->agent接入”，新增HTTPS mTLS（默认）与HTTP明文（仅限封闭演示/可信内网）两种协议路径。

# 2. 特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。
- 测试周期

<table data-type="luckysheet_copy_action_table"><colgroup width="170px"></colgroup><colgroup width="100px"></colgroup><colgroup width="100px"></colgroup><tr><td  style="height:19px;font-weight: bold;">名称</td><td  style="font-weight: bold;">起始时间</td><td  style="font-weight: bold;">结束时间</td></tr><tr><td  style="height:19px;">openEuler-24.03-LTS-SP5</td><td>2026-11-16</td><td>2026-12-05</td></tr></table>

- 测试硬件环境信息

|||
|---|---|
|机型  |Kunpeng 920|
|OS|openEuler-24.03-LTS-SP5|  


# 3. 测试结论概述

## 3.1. 测试整体结论

该版本主要验证远程证明服务与RBS服务在k8s容器化集群部署形态下的功能、安全合规性与资料可用性。

* **测试活动覆盖度**：测试活动主要覆盖了功能、资料测试，所有测试活动均完成且充分开展。
* **测试用例覆盖度**：共涉及用例398个，用例执行率100%，用例通过率100%，测试执行充分，版本交付范围无遗留问题单。
* **问题发现情况**：版本内共发现问题单1个，1个问题均已闭环
* **总体结论：**

综上，远程证明在测试阶段完成了功能测试、资料测试， 测试认为该版本在各阶段测试活动开展充分，版本交付范围内无新增遗留问题
<table data-type="luckysheet_copy_action_table"><colgroup width="100px"></colgroup><colgroup width="150px"></colgroup><colgroup width="85px"></colgroup><tr><td  style="height:30.5px;font-weight: bold;">测试活动</td><td  style="font-weight: bold;">测试子项</td><td  style="font-weight: bold;">活动评价</td></tr><tr><td  style="height:30.5px;">功能测试</td><td>新增特性测试</td><td>PASS</td></tr><tr><td style="height:31.5px;">资料测试</td><td></td><td>PASS</td></tr></table>


## 3.2.约束说明

1. 节点具备容器运行时（containerd），且能导入本地构建的同名镜像

## 3.3.遗留问题分析

远程证明当前版本不涉及遗留问题

### 3.4.遗留问题影响以及规避措施
不涉及遗留问题

### 3.5.问题统计

#### 问题数量

||问题总数|严重|主要|次要|不重要|
|---|---|---|---|---|---|
|数目|1|0|1|0|0|
|百分比|100%|0%|100%|0%|0%|

#### 发现问题

<table data-type="luckysheet_copy_action_table"><colgroup width="60px"></colgroup><colgroup width="68px"></colgroup><colgroup width="350px"></colgroup><colgroup width="150px"></colgroup><tr><td  style="height:19px;font-weight: bold;">序号</td><td  style="font-weight: bold;">优先级</td><td  style="font-weight: bold;">问题简述</td><td  style="font-weight: bold;">当前状态</td></tr><tr><td  style="height:30.5px;">1</td><td>次要</td><td>	k8s部署文档中，部分命令模糊不清及相关解释错误</td><td>关闭</td></tr></table>

## 4 详细测试结论

## 4.1.功能测试

### 4.1.1.继承特性测试结论

<table data-type="luckysheet_copy_action_table"><colgroup width="56px"></colgroup><colgroup width="135px"></colgroup><colgroup width="169px"></colgroup><colgroup width="72px"></colgroup><tr><td  style="height:19px;">序号</td><td>组件/特性名称</td><td>特性质量评估</td><td>备注</td></tr><tr><td  style="height:19px;">1</td><td>支持TPM/vTPM的远程证明服务组件</td><td>■</td><td></td></tr><tr><td  style="height:19px;">2</td><td>支持VirtCCA的远程证明服务组件</td><td>■</td><td></tr></table>

●： 表示特性不稳定，风险高 ▲： 表示特性基本可用，遗留少量问题 ■： 表示特性质量良好

### 4.1.2.新增特性测试结论

<table data-type="luckysheet_copy_action_table"><colgroup width="56px"></colgroup><colgroup width="135px"></colgroup><colgroup width="169px"></colgroup><colgroup width="72px"></colgroup><tr><td  style="height:19px;">序号</td><td>组件/特性名称</td><td>特性质量评估</td><td>备注</td></tr><tr><td  style="height:19px;">1</td><td>远程证明服务支持k8s容器化集群部署</td><td>■</td><td></td><tr><td  style="height:19px;">2</td><td>RBS服务支持k8s容器化集群部署</td><td>■</td><td></td></tr></tr></table>

●： 表示特性不稳定，风险高 ▲： 表示特性基本可用，遗留少量问题 ■： 表示特性质量良好

## 4.2.兼容性测试结论

不涉及


## 4.3.DFX专项测试结论

### 4.3.1.性能测试结论

不涉及

### 4.3.2.可靠性/韧性测试结论

不涉及

### 4.3.3.安全测试结论

<table data-type="luckysheet_copy_action_table"><colgroup width="45px"></colgroup><colgroup width="175px"></colgroup><colgroup width="345px"></colgroup><tr><td  style="height:19px;font-weight: bold;">序号</td><td  style="font-weight: bold;">安全性测试活动</td><td  style="font-weight: bold;">结果</td></tr><tr><td  style="height:19px;">2</td><td>软件包安全扫描</td><td>PASS</td></tr><tr><td  style="height:19px;">3</td><td>敏感信息扫描</td><td>PASS</td></tr><tr><td  style="height:19px;">4</td><td>开放端口检查</td><td>PASS</td></tr><tr><td  style="height:19px;">5</td><td>安全编码</td><td>PASS</td></tr></table>

## 4.3.4.资料测试结论

经测试。测试结论为PASS，文档路径：

[https://atomgit.com/openeuler/global-trust-authority/tree/master/docs](https://atomgit.com/openeuler/global-trust-authority/tree/master/docs)

<table data-type="luckysheet_copy_action_table"><colgroup width="175px"></colgroup><colgroup width="345px"></colgroup><colgroup width="169px"></colgroup><tr><td  style="height:19px;font-weight: bold;">领域</td><td  style="font-weight: bold;">手册名称</td><td  style="font-weight: bold;">测试结果</td></tr><tr><td rowspan="9" colspan="1" style="height:19px;">远程证明</td><td>K8s deployment_guide.md</td><td>PASS</td></tr></table>

## 4.4 其他测试结论

无其他测试任务

# 5.测试执行

## 测试执行统计数据
<table data-type="luckysheet_copy_action_table"><colgroup width="175px"></colgroup><colgroup width="121px"></colgroup><colgroup width="169px"></colgroup><colgroup width="72px"></colgroup><tr><td  style="height:19px;font-weight: bold;">版本名称</td><td  style="font-weight: bold;">测试用例数</td><td  style="font-weight: bold;">用例执行结果</td><td  style="font-weight: bold;">发现缺陷数</td></tr><tr><td  style="height:19px;">openEuler-24.03-LTS-SP5</td><td>398</td><td>PASS</td><td>1</td></tr></table>

# 后续测试建议

暂无

# 附件

暂无