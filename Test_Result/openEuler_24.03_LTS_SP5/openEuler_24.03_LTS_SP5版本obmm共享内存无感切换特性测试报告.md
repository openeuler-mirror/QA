![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称"CC BY-SA 4.0")的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/06 | v1.0 | OBMM共享内存无感切换特性测试报告 | 冯垚 |


关键词：OBMM、共享内存、无感切换、在线迁移

摘要：本特性为 OBMM（Ownership Based Memory Management，基于归属的内存管理）框架引入共享内存无感切换，支持在不销毁设备的前提下在正常节点发起按照特定粒度进行多轮迁移


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| obmm | Ownership Based Memory Management | 基于所有权的内存管理 |


# 1     特性概述

OBMM共享内存无感切换特性支持在不销毁设备的前提下，对OBMM共享内存设备整体切换后端，配合切换间隙的双后端映射能力实现内存数据在线迁移。某节点发生OS Panic故障或软重启（reboot）时，针对该节点上的共享内存，支持在正常节点发起按照特定粒度进行多轮迁移。迁移过程对业务透明，业务不中断，迁移后VA保持不变，业务无需重新mmap。

需求列表/特性清单：

| 序号 | IR/SR编号 | 需求描述 |
| ---- | --------- | -------- |
| 1 | IR20260916001195 | OBMM共享内存设备支持在不销毁设备的前提下整体切换后端，配合切换间隙的双后端映射能力实现内存数据在线迁移 |

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5 | 2026/11/17 | 2026/12/07 |

描述特性测试的硬件环境信息

| 硬件型号       | 硬件配置信息 | 备注  |
| ---------- | ------ | --- |
| MatrixServer服务器	2 节点| 物理机 |
|  产品名称	|TaiShan 500 (Model 2280)	
|CPU * 2|	鲲鹏	
|内存 * 4|	65536 MB  |        |     |

测试组网说明：

- 硬件互联：两台鲲鹏950服务器通过UB总线（UniBoard bus）直连。
- UB总线拓扑：每台机器有2个UB bus controller（controller0、controller1），对应2个socket，通过port1互联。

软件配置：

| 软件名称 | 软件版本 |
| -------- | --------  |
| obmm | obmm-1.1.0-1.oe2403sp5.aarch64 |
| obmm-accel | obmm-accel-1.2.0-1.oe2403sp5.aarch64 |

OS版本：

| OS版本名称 | 内核版本 | 测试起始时间 | 测试结束时间 |
| ---------- | -------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5 | kernel-6.6.0-184.0.0.166.oe2403sp5.aarch64 | 2026/11/17 | 2026/12/07 |

# 3     测试结论概述

## 3.1   测试整体结论

OBMM共享内存无感切换特性，共计执行40个用例，主要覆盖了接口测试、功能测试、性能测试、可靠性测试、安全测试及资料测试，未发现问题，整体质量良好。


| 测试活动    | 测试子项     | 活动评价     |
| ------- | -------- | -------- |
| 功能测试    | 继承特性测试   | 不涉及      |
| 功能测试    | 新增特性测试   | 质量良好     |
| 接口测试    | 新增特性测试   | 质量良好     |
| 兼容性测试   |          | 不涉及      |
| DFX专项测试 | 性能测试     |    性能达标      |
| DFX专项测试 | 可靠性/韧性测试 | 质量良好     |
| DFX专项测试 | 安全测试     | 接口权限符合预期 |
| 资料测试    |          | 质量良好      |
| 其他测试    |          | 不涉及      |

## 3.2   约束说明

1. 使用切换接口需要 CAP_SYS_ADMIN 权限；
2. 同一内存设备的 begin/end 序列必须由单一用户态控制器串行驱动。切换 ABI 出于体积考虑不携带代数(generation)编号，内核无法识别"迟到的旧 end"——若两个控制器交叉发起切换，旧控制器的 end 可能错误地终结新控制器的间隙；
3. export 目标的 tokenid/uba 不得在 end(success = 1)之前分发给远端使用方；

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

无遗留问题。

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | ------- | ------ | ------- | ------- | ------- | ---------- |
| - | - | - | - | - | - | - |

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 0 | 0 | 0 | 0 | 0 |
| 百分比 | 0% | 0% | 0% | 0% | 0% |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

不涉及
### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | memcpy_nc_mt接口功能测试（CC/NC四种组合、参数校验、边界值、数据完整性、返回值） | <font color=green>■</font> | pass |
| 2 | memcpy_nc_mt跨设备测试（双设备src/dst、4种cacheable组合、本地+远端执行） | <font color=green>■</font> | pass |
| 3 | switch_begin_export参数校验（无效mem_id/flags/大小/权限/重复begin） | <font color=green>■</font> | pass |
| 4 | switch_begin_import参数校验（无效mem_id/flags/PA/SCNA/权限/重复begin） | <font color=green>■</font> | pass |
| 5 | switch_end参数校验（无效mem_id/success值/重复end/权限） | <font color=green>■</font> | pass |
| 6 | switch commit流程（全CC模式commit/abort，原后端功能正常） | <font color=green>■</font> | pass |
| 7 | switch abort流程-EXP侧（begin_import→end(0)放弃切换，KEEP_OLD_ALIVE恢复旧后端） | <font color=green>■</font> | pass |
| 8 | switch abort流程-IMP侧（abort后旧后端恢复，多轮迭代数据无丢失） | <font color=green>■</font> | pass |
| 9 | switch abort流程-跨设备（abort后旧后端恢复，读写一致） | <font color=green>■</font> | pass |
| 10 | switch流程-THP组合（不同透明大页模式switch流程正常，数据无丢失） | <font color=green>■</font> | pass |
| 11| CC模式数据一致性（间隙内SWITCH_OLD/SWITCH_NEW双后端访问，memcpy后数据零丢失） | <font color=green>■</font> | pass |
| 12 | 双节点生命周期（import→begin_export→export→对端begin_import→共享新export） | <font color=green>■</font> | pass |
| 13 | 双节点生命周期（对端begin_export+本端begin_import，switch_end完成生命周期） | <font color=green>■</font> | pass |
| 14 | 分段拷贝（32GB大块内存分块memcpy，数据完整） | <font color=green>■</font> | pass |
| 15 | 间隙API限制（AWAIT_READY间隙内接口行为符合限制矩阵） | <font color=green>■</font> | pass |
| 16 | mmap flag矩阵（IDLE/gap/switch后各状态mmap offset标志组合合法性） | <font color=green>■</font> | pass |
| 17 | pagefault阻塞恢复（间隙内访存阻塞，switch_end后恢复，数据一致） | <font color=green>■</font> | pass |
| 18 | 状态流转观测（sysfs switch_state正确反映IDLE/SWAPPING/AWAIT_READY/FINISHING） | <font color=green>■</font> | pass |
| 19 | STRANDED终态行为（访存触发SIGBUS，sysfs/unimport行为正确） | <font color=green>■</font> | pass |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| switch场景拷贝性能 | NC2NC begin_export侧memcpy吞吐率 | >=8GB/s | 线程数>=8时，拷贝性能达11GB/s以上，Pass |

性能测试详细数据（NC2NC，begin_export侧拷贝，chunk_num=1）：

**不同chunk_size测试（mem_size=128MB, nthreads=32）：**

| chunk_size | chunk_num | throughput (GB/s) |
|-----------|-----------|------------------|
| 4KB       | 32768     | 0.00             |
| 64KB      | 2048      | 0.04             |
| 256KB     | 512       | 0.18             |
| 1MB       | 128       | 0.68             |
| 4MB       | 32        | 2.75             |
| 16MB      | 8         | 8.24             |
| 64MB      | 2         | 11.32            |
| 128MB     | 1         | 11.94            |

**不同mem_size × nthreads测试（chunk_num=1）：**

| mem_size | nthreads | throughput (GB/s) | 达标(≥8GB/s) |
|----------|----------|------------------|------|
| 1GB      | 8        | 9.87             | ✅   |
| 1GB      | 32       | 12.74            | ✅   |
| 1GB      | 64       | 12.74            | ✅   |
| 1GB      | 128      | 12.55            | ✅   |
| 16GB     | 1        | 1.85             | ❌   |
| 16GB     | 8        | 9.98             | ✅   |
| 16GB     | 16       | 12.63            | ✅   |
| 16GB     | 32       | 12.85            | ✅   |
| 16GB     | 64       | 12.81            | ✅   |
| 16GB     | 128      | 12.77            | ✅   |

结论：nthreads>=8 且 chunk_size>=16MB 时吞吐率达标(>=8GB/s)；nthreads>=32 后带宽饱和约12.7GB/s。

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 并发测试 | memcpy_nc_mt接口并发测试（单接口多线程、多接口并发、memcpy+begin并发） | pass |
| 并发测试 | 多设备并发begin_export（两设备同节点并发切换互不干扰，数据零丢失） | pass |
| 并发测试 | 多设备并发begin_import（两设备同节点并发切换互不干扰，数据零丢失） | pass |
| 并发测试 | 单节点并发begin_import（并发不同PA，仅1个成功，原子性保证） | pass |
| 并发测试 | 两设备并发begin_export+各自memcpy提交（互不干扰，数据零丢失） | pass |
| 并发测试 | 多节点并发memcpy（不保证一致性，switch后数据可读） | pass |
| 可靠性测试 | 断链注入(DCAT)可靠性（断链时memcpy触发访存，恢复后memcpy正常，数据校验通过） | pass |
| 长稳测试 | obmm_switch commit/abort循环交替，长稳执行，功能正常，内存无泄漏 | pass |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 权限测试 | 新增接口权限校验 | pass |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 资料准确性检查 | [obmm_switch.md](https://gitcode.com/openeuler/obmm/blob/master/doc/obmm_switch.md) | pass |

## 4.5 其他测试结论

不涉及。

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5 | 40 | Passed:40, Failed:0, Blocked:0（执行率100%，通过率100%） | 0 |


*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

无

# 6     附件

无
