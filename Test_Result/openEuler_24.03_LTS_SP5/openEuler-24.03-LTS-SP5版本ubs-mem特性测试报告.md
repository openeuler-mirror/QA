![avatar](../../images/openEuler.png)

版权所有 © 2026  openEuler社区
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问<https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：<https://creativecommons.org/licenses/by-sa/4.0/legalcode。>

修订记录

| 日期         | 修订版本 | 修改描述          | 作者  |
| ---------- | ---- | ------------- | --- |
| 2026/12/25 | v1.0 | ubs-mem特性测试报告 | 朱林皓 |

关键词：UBS Memory、共享内存、内存借用、内存共享、内存缓存、跨机内存池、fork

摘要：本期在 openEuler-24.03-LTS-SP5 版本交付 ubs-mem 1.1.1 的跨机内存池与 fork 支持能力，新增多节点共享内存池创建、映射、删除及交织映射接口，并新增 fork 三阶段接口支持父子进程恢复。

缩略语清单：

| 缩略语     | 英文全名                            | 中文解释                  |
| ------- | ------------------------------- | --------------------- |
| UBS     | Unified Bus Service             | 统一总线服务                |
| ubs-mem | Unified Bus Service Core Memory | 超节点内存高阶服务（内存借用、共享、缓存） |

# 1     特性概述

UBS Memory（ubs-mem）在鲲鹏超节点上基于 UB 硬件能力提供内存高阶服务能力，实现超节点上的内存借用、共享、缓存等能力。本期在 openEuler-24.03-LTS-SP5 版本交付以下两个特性：

1. **支持鲲鹏超节点建立跨机内存池能力**：将多个 provider 节点容量组成逻辑内存池，支持等分或按节点指定容量，并提供顺序映射与交织映射；支持权限校验、缓存属性适配及 64 字节对象名称。当前仅支持整池映射/解除，不支持扩缩容、部分映射及非零偏移。
2. **UBS Mem 支持 fork 下正常运行**：提供 prepare / parent / child 接口，父进程保留原会话与资源，子进程建立独立会话且不继承父进程映射与资源，旧指针失效需重新映射；支持失败恢复、取消准备及连续/多代 fork。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称                    | 测试起始时间     | 测试结束时间     |
| ----------------------- | ---------- | ---------- |
| openEuler-24.03-LTS-SP5 | 2026/11/17 | 2026/12/17 |

描述特性测试的硬件环境信息

| 硬件型号              | 硬件配置信息 | 备注     |
| ----------------- | ------ | ------ |
| Kunpeng 950 7592C | CPU    | <br /> |

软件配置：

| 软件名称          | 软件版本                                        |
| ------------- | ------------------------------------------- |
| ubs-mem       | ubs-mem-1.1.1-2.oe2403sp5.aarch64.rpm       |
| ubs-mem-shmem | ubs-mem-shmem-1.1.1-2.oe2403sp5.aarch64.rpm |

OS版本：

| OS版本名称                  | 内核版本                                       | 测试起始时间     | 测试结束时间     |
| ----------------------- | ------------------------------------------ | ---------- | ---------- |
| openEuler-24.03-LTS-SP5 | kernel-6.6.0-184.0.0.166.oe2403sp5.aarch64 | 2026/11/17 | 2026/12/17 |

# 3     测试结论概述

## 3.1   测试整体结论

ubs-mem 特性共计执行 87 个用例，主要覆盖了功能测试、接口测试、可靠性/韧性测试、安全测试及资料测试，发现问题 0 个，遗留问题 0 个，整体质量良好。

| 测试活动    | 测试子项     | 活动评价     |
| ------- | -------- | -------- |
| 功能测试    | 继承特性测试   | 质量良好     |
| 功能测试    | 新增特性测试   | 质量良好     |
| 接口测试    | 新增特性测试   | 质量良好     |
| 兼容性测试   | <br />   | 不涉及      |
| DFX专项测试 | 性能测试     | 不涉及      |
| DFX专项测试 | 可靠性/韧性测试 | 质量良好     |
| DFX专项测试 | 安全测试     | 接口权限符合预期 |
| 资料测试    | <br />   | 质量良好     |
| 其他测试    | <br />   | 不涉及      |

## 3.2   约束说明

1. 跨机内存池：提供节点 2～256 个且不可重复，池基础名 1～60 字节，节点容量按 4 MiB 对齐；仅支持整池映射/解除，不支持扩缩容、部分映射及非零偏移。
2. fork：仅支持 aarch64 下 HCOM UDS 直连本机 ubsmd，须按 prepare / parent / child 流程调用并同步其他线程对映射内存的访问；子进程不继承映射、fd、lease、锁及回调，旧指针失效需重新映射。
3. 版本配套：UBSE 须支持 64 字节对象名称及 MMI 元数据格式；升级前停止业务并释放映射，升级后重新创建或映射。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

无遗留问题

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| -- | ---- | ---- | ---- | ---- | ---- | ------ |
| -  | -    | -    | -    | -    | -    | -      |

### 3.3.2 问题统计

| <br /> | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | ---- | -- | -- | -- | --- |
| 数目     | 0    | 0  | 0  | 0  | 0   |
| 百分比    | 0%   | 0% | 0% | 0% | 0%  |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称  |           特性质量评估           | 备注   |
| -- | -------- | :------------------------: | ---- |
| 1  | 内存借用内存共享 | <font color=green>■</font> | pass |

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称                                                                                                                                                  |           特性质量评估           | 备注   |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------: | ---- |
| 1  | 跨机内存池创建（ubsmem\_shmem\_allocate\_with\_multi\_provider）                                                                                                  | <font color=green>■</font> | pass |
| 2  | 跨机内存池映射（ubsmem\_shmem\_map\_with\_multi\_provider / ubsmem\_shmem\_map\_interleaved）                                                                     | <font color=green>■</font> | pass |
| 3  | 跨机内存池删除（ubsmem\_shmem\_deallocate\_with\_multi\_provider）                                                                                                | <font color=green>■</font> | pass |
| 4  | 跨机内存池参数校验（ubsmem\_shmem\_allocate\_with\_multi\_provider / ubsmem\_shmem\_map\_with\_multi\_provider / ubsmem\_shmem\_deallocate\_with\_multi\_provider） | <font color=green>■</font> | pass |
| 5  | fork 准备（ubsmem\_fork\_prepare）                                                                                                                           | <font color=green>■</font> | pass |
| 6  | fork 父进程恢复（ubsmem\_fork\_parent）                                                                                                                         | <font color=green>■</font> | pass |
| 7  | fork 子进程恢复（ubsmem\_fork\_child）                                                                                                                          | <font color=green>■</font> | pass |
| 8  | fork 可靠性与异常场景（ubsmem\_fork\_prepare / ubsmem\_fork\_parent / ubsmem\_fork\_child）                                                                        | <font color=green>■</font> | pass |

<font color=red>●</font>： 表示特性不稳定，风险高 <font color=blue>▲</font>： 表示特性基本可用，遗留少量问题 <font color=green>■</font>： 表示特性质量良好

### 4.1.3 接口测试结论

| 序号 | 接口名称                                             | 测试内容               | 测试结论 |
| -- | ------------------------------------------------ | ------------------ | ---- |
| 1  | ubsmem\_shmem\_allocate\_with\_multi\_provider   | 参数校验、返回值、权限及异常场景   | pass |
| 2  | ubsmem\_shmem\_map\_with\_multi\_provider        | 参数校验、返回值、权限及映射约束   | pass |
| 3  | ubsmem\_shmem\_map\_interleaved                  | 参数校验、返回值、交织粒度及映射约束 | pass |
| 4  | ubsmem\_shmem\_deallocate\_with\_multi\_provider | 参数校验、返回值、权限及异常场景   | pass |
| 5  | ubsmem\_fork\_prepare                            | 调用时序、返回值、错误码及异常场景  | pass |
| 6  | ubsmem\_fork\_parent                             | 调用时序、返回值、错误码及异常场景  | pass |
| 7  | ubsmem\_fork\_child                              | 调用时序、返回值、错误码及异常场景  | pass |

## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

不涉及

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ---- | ---- | --- | ---- |
| -    | -    | -   | -    |

### 4.3.2 可靠性/韧性测试结论

| 测试类型  | 测试内容                     | 测试结论                           |
| ----- | ------------------------ | ------------------------------ |
| 并发测试  | 多进程并发测试                  | 多进程并发调用接口功能正常                  |
| 可靠性测试 | 父、子进程故障，ubse、ubsmd进程故障恢复 | 父子进程故障互不影响，ubse、ubsmd进程故障恢复无影响 |
| 长稳测试  | 7\*24小时长稳，内存无泄漏          | 长稳功能正常，内存无泄漏                   |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容     | 测试结论 |
| ---- | -------- | ---- |
| 权限测试 | 新增接口权限校验 | pass |

## 4.4 资料测试结论

*建议附加资料PR链接*

| 测试类型 | 测试内容                                                                                                                                    | 测试结论 |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| 资料测试 | 接口文档：[ubsm\_api\_description.md](https://gitcode.com/openeuler/ubs-mem/blob/master/docs/zh/ubsm_api_description.md)                     | pass |
| 资料测试 | 版本说明：[release\_notes.md](https://gitcode.com/openeuler/ubs-mem/blob/master/docs/zh/release_notes.md)                                    | pass |
| 资料测试 | 配置说明：[ubsm\_configuration\_description.md](https://gitcode.com/openeuler/ubs-mem/blob/master/docs/zh/ubsm_configuration_description.md) | pass |
| 资料测试 | 安装部署：[ubsm\_installation\_deployment.md](https://gitcode.com/openeuler/ubs-mem/blob/master/docs/zh/ubsm_installation_deployment.md)     | pass |

## 4.5 其他测试结论

不涉及。

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称                    | 测试用例数 | 用例执行结果                                          | 发现问题单数 |
| ----------------------- | ----- | ----------------------------------------------- | ------ |
| openEuler-24.03-LTS-SP5 | 87    | Passed:87, Failed:0, Blocked:0（执行率100%，通过率100%） | 0      |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

无

# 6     附件

无
