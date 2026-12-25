![avatar](../../images/openEuler.png)

版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/09 | v1.0 | 初稿，基于 openEuler 24.03 LTS-SP5 环境实测结果填写 | 许春晓 |

关键词： UVB over UB Message、CIS CALL、CIS表动态扩展、内核驱动

摘要：本文档为 UVB over UB Message（CIS CALL 回调与下发）特性 & qemu支持UVB通道信息上报的测试报告，记录该特性在 openEuler 24.03 LTS-SP5（内核 6.6.0-184.0.0.166）环境下的测试组网、测试执行、测试结论及问题分析。本轮共计执行 17 个测试用例，17/17 通过，通过率 100%，无遗留问题。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| UVB | Unified Virtual Bus | 统一虚拟总线 |
| CIS | Call Information Structure | 调用信息表 |
| ODF | ODF Format | CIS 扩展表上报报文格式 |
| IR | Initial Requirement | 初始需求 |
| SR | System Requirement | 系统需求 |
| DT | Development Test | 开发测试 |
| VM | Virtual Machine | 虚拟机 |

# 1     特性概述

UVB 驱动基于 UBIOS 构建的虚拟总线框架，本特性补齐 NPU drv 基于UVB over UB message的 RX/TX 双向通信能力并支持 CIS 表动态扩展，打通 NPU 驱动从保留内存带内获取拓扑信息 / UB memory 信息并接收变更通知的通路，消除管控面逐次带外中继交互（智算 PC16 场景 1213 CPU 90% 高负载动因），实现 UVB 驱动框架与业务解耦（新增业务 CALL ID 无需固件/QEMU/驱动配套升级）。


该特性提供的基本能力：

1. CIS CALL 下发（TX）：`cis_call_by_uvb()` 按 CIS 表 usage 路由，`CIS_USAGE_UB` 经 `cis_call_ub()` → `ubase_cmd_send_inout()` 同步请求-响应，支持 960B/帧分帧，超限返回 `-EOVERFLOW`；
2. CIS CALL 回调（RX）：`uvb_handle_cmdq_event()` 处理 Call ID（flag=0x3）请求-响应分发与 Notify ID（flag=0x1）单向通知，按 `message_id + receiver_id` 精确匹配，响应经 `ubase_cmd_send_in()` 返回；
3. CIS 表动态扩展：拦截 Notify ID `UBIOS_NOTIFY_ID_CIS_TABLE`（0x40000001），解析 ODF 格式 CIS 扩展表并按 owner 规则入 `group_list` 链表（同 owner 覆盖、不同 owner 追加、空报文删除、上限 64，失败保留原数据）。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler 24.03 LTS-SP5（内核 6.6.0-184.0.0.166.oe2403sp5.aarch64） | 2026-12-05 11:05 | 2026-12-09 11:15 |

## 2.1 测试组网

被测对象 `cis.ko`（含 UB Message TX/RX 路径）与测试模块 `test_cis.ko` 加载于测试 openEuler 内核环境，与在网模块栈共存（ubus ← ubase ← odf ← cis），测试用例在 `test_cis.ko` insmod 时自动执行，经 `ubase_ops` mock 间接层注入可控响应，验证 CIS 框架逻辑；并通过 mock 辅助设备验证 `uvb_probe`/`uvb_remove` 注册注销路径。

```
测试机（openEuler 24.03 SP5, aarch64 VM）
├── 在网模块栈：ubus/ubcore/ubase + odf.ko + cis.ko
├── 被测对象  ：openEuler 树源码构建的 odf.ko + cis.ko（测试期间成对换装）
└── 测试驱动  ：test_cis.ko（17 用例，insmod 自动执行，rmmod 清理）
```

## 2.2 硬件环境

本特性为内核驱动层控制面消息通道，无特殊硬件依赖。测试在鲲鹏宿主机上的 KVM 虚拟机（aarch64 架构）内进行：处理器为 Kunpeng-920 aarch64 @ 2.0GHz，内存 6 GB，硬盘为 virtio 虚拟盘 vda 140 GB，网卡为 virtio_net 虚拟网卡 eth0。被测对象为 openEuler 内核树源码构建的内核模块（cis.ko/odf.ko），测试通过内核态 mock 间接层注入可控响应完成，不依赖真实 NPU/UB 硬件。硬件配置明细如下：

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| 鲲鹏宿主机 | 处理器：Kunpeng| 鲲鹏宿主机虚拟机 |
| | 内存：6 GB | |
| | 硬盘：vda| |
| | 网卡：eth0| |

## 2.3 软件环境

| 类型 | 软件名称 | 软件版本 | 开源/闭源 | 仓库地址 |
| ---- | -------- | -------- | --------- | -------- |
| OS | openEuler | 24.03 LTS-SP5 | 开源 | https://repo.openeuler.org/openEuler-24.03-LTS-SP5/ |
| 内核 | Linux Kernel | 6.6.0-184.0.0.166.oe2403sp5.aarch64 | 开源 | openEuler kernel 仓 |
| 被测驱动 | uvb（cis/odf） | openEuler 源码树 drivers/firmware/uvb | 开源 | /root/kernel（openEuler 源码） |
| 底座驱动 | ubase/ubus/ubcore | 现网内核随版本 | 开源 | 随 OS 发布 |
| 编译环境 | kernel-devel | 6.6.0-184.0.0.166（/usr/src/kernels） | 开源 | openEuler repo |

## 2.4 测试工具

| 类型 | 描述 | 下载地址 |
| ---- | ---- | -------- |
| 测试模块 | test_cis.ko：UVB/CIS 接口测试模块，17 个用例覆盖 TX/RX/扩表/probe 路径，insmod 自动执行并输出 [UVB_TEST] 级用例结果 | huawei-UVB-CIS-driver-interface-test-module.patch |

# 3     测试结论概述

## 3.1   测试整体结论

UVB over UB Message（CIS CALL 回调与下发）特性在 openEuler 24.03 LTS-SP5（6.6.0-184.0.0.166）环境实测，共计执行 17 个测试用例，覆盖 CIS CALL 下发（单帧/多帧/溢出/对端错误/发送失败）、CIS 表扩展（增/覆盖/删/非存在删/配额上限）、RX 回调分发（Notify 增删、Call 有/无输出缓冲）、信息查询接口（命中/未命中）与 probe/remove 注册注销，17/17 通过，通过率 100%，测试后模块栈完整恢复、与测前一致；本轮测试未发现问题，无遗留风险，整体质量良好。

特性交付内容（验收场景）：

- 功能：AR_0001 CIS CALL 下发、AR_0002 CIS CALL 回调、AR_0003 CIS 表动态扩展。
- 兼容性：被测 cis.ko/odf.ko 与ubase/ubus 底座及 NPU 业务模块栈共存换装验证通过。

代码覆盖情况：特性代码位于 openEuler 内核仓 `drivers/firmware/uvb/`（cis/odf/include 共 4128 行，不含测试模块），此前已按严格 gcov+ASAN 口径（用户态移植执行）完成覆盖率测量：新增行覆盖率 93.1%（335/360），对未覆盖代码已分析并指定消减措施，覆盖率分析结论为异常难构造分支，因此无法覆盖，检视无风险；本轮 openeuler环境实机测试为执行验证。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 不涉及 |
| 功能测试 | 新增特性测试 | 17 个用例全部通过（TC-01~TC-17，含 TX 下发、RX 回调、CIS 表扩展、信息查询、probe/remove），通过率 100% |
| 兼容性测试 | | 3 项全部通过（与现网底座/在网业务栈共存、内核版本兼容） |
| DFX专项测试 | 性能测试 | 不涉及（本特性为控制面消息通道，无性能指标要求） |
| DFX专项测试 | 可靠性/韧性测试 | 3 项全部通过（模块换装恢复、测试模块清理、失败路径健壮性） |
| DFX专项测试 | 安全测试 | 3 项全部通过（入参校验、缓冲区边界、配额防护） |
| 资料测试 | | 通过（设计说明书与实现一致性核对） |
| 其他测试 | | 不涉及 |

## 3.2   约束说明

1. UVB通道默认不支持重传，如需重传需要用户多次调用；
2. usage=CIS_USAGE_UB的下发只支持同步模式；
3. 回调处理函数中禁止直接调用`cis_call_by_uvb()`同步请求（单通道死锁）；
4. 通信依赖ubase使能，ubase未使能或辅助设备未创建时UVB over UB Message无法工作（返回`-ENODEV`）。

## 3.3   问题分析
### 3.3.1 问题统计

开发阶段（联调）共发现问题 4 个，测试阶段发现问题 0 个（本轮实测）。联调发现的问题大多是方案变更类问题以及适配问题，均为单点问题，已全部修改完毕并验证通过。

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 4 | 0 | 2 | 2 | 0 |
| 百分比 | 100% | 0 | 50% | 50% | 0 |

| 问题描述 | 问题类型 | 问题进展 | 举一反三 |
| -------- | -------- | -------- | -------- |
| UVB驱动NOTITY ID未使用,方案对齐理解存在差异,导致消息发送失败 UVB | 方案设计问题 | 已修改完毕,验证通过 | 单点问题不涉及 |
| BIOS使用的usage与uvb预期不符 | 方案设计问题 | 已修改完毕,验证通过 | 单点问题不涉及 |
| UVB驱动与host存在差异，查找UBRT表需要适配dtb路径 | 场景适配问题 | 已修改完毕,验证通过 | 单点问题不涉及 |
| uvb与BIOS就表的结构没有对齐，导致踩内存 | 历史逻辑问题 | 已修改完毕,验证通过 | 单点问题不涉及 |


### 3.3.2 遗留问题影响以及规避措施

本轮测试无遗留问题。

| 问题单号 | 问题描述 | 问题级别 | 问题影响和规避措施 | 当前状态 |
| -------- | -------- | -------- | ------------------ | -------- |
| — | 无遗留问题 | — | — | — |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

不涉及（本特性测试均为新增功能，无继承特性测试项）。

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| — | 不涉及 | — | 本特性均为新增功能 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | UVB over UB Message（CIS CALL 回调与下发：CIS CALL 下发、CIS CALL 回调、CIS 表动态扩展） | <font color=green>■</font> | 17 个用例全部通过，通过率 100%，无遗留风险 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

功能测试用例明细（共 17 条，全部 pass）：

| 序号 | 功能点描述 | 测试结果 | 质量评估 |
| --- | --------- | -------- | :------: |
| 1 | TC-01 CIS CALL 下发·单帧：cis_call_ub 单帧请求-响应，输出 64B，1 次调用，数据 memcmp 一致 | pass | ■ |
| 2 | TC-02 CIS CALL 下发·多帧：1920B 响应自动分帧（2 帧 × 960B）拼接对上层透明（ret=0, out_size=1920, frames=2） | pass | ■ |
| 3 | TC-03 CIS CALL 下发·缓冲溢出：响应总量超调用方 output 容量返回 -EOVERFLOW 且回写实际所需大小（ret=-75, out_size=2048） | pass | ■ |
| 4 | TC-04 CIS CALL 下发·对端错误：对端 returned_status 非 0 场景调用正常闭合 | pass | ■ |
| 5 | TC-05 CIS CALL 下发·发送失败：ubase_cmd_send_inout 返回 -ETIMEDOUT 透传（ret=-110） | pass | ■ |
| 6 | TC-06 CIS 表扩展·动态新增：ODF 扩展表上报后新增 group（group_count 2→3，cis_count=2） | pass | ■ |
| 7 | TC-07 CIS 表扩展·同 owner 覆盖：同 owner 先删后加强制覆盖（count 3→4→4，cis_count/index 正确） | pass | ■ |
| 8 | TC-08 CIS 表扩展·删除：按 owner 删除 group 节点 | pass | ■ |
| 9 | TC-09 CIS 表扩展·删除非存在 owner：返回 -ENOENT（ret=-2） | pass | ■ |
| 10 | TC-10 RX 回调·CIS_TABLE Notify 新增：uvb_handle_cmdq_event 处理 Notify ID 0x40000001 上报扩展表（group_count 4→5） | pass | ■ |
| 11 | TC-11 RX 回调·CIS_TABLE Notify 删除：空报文通知删除该 owner 全部节点（group_count 5→4） | pass | ■ |
| 12 | TC-12 RX 回调·Call 分发（无输出缓冲）：output_buffer_size=NULL 场景 handler 正确调用并响应（handler=1, send_in=1） | pass | ■ |
| 13 | TC-13 RX 回调·Call 分发（带输出缓冲）：请求-响应完整闭环（handler=1, send_in=1） | pass | ■ |
| 14 | TC-14 信息查询·命中：get_cis_group_info 命中返回 usage/index/forwarder（usage=2, index=0） | pass | ■ |
| 15 | TC-15 信息查询·未命中：返回 -EOPNOTSUPP（ret=-95） | pass | ■ |
| 16 | TC-16 probe/remove：uvb_probe 注册 CRQ 事件成功、uvb_remove 注销（probe ret=0，register uvb crq events success） | pass | ■ |
| 17 | TC-17 CIS 表扩展·配额上限：扩展至 64 group 后返回 -ENOSPC（ret=-28, group_count=64/64） | pass | ■ |

## 4.2 兼容性测试结论

| 序号 | 测试内容描述 | 测试结果 | 质量评估 |
| --- | ----------- | -------- | :------: |
| 1 | 与现网底座共存：被测 cis.ko 对接现网 ubase/ubus（同一 -184 内核），CRQ 注册/消息收发正常 | pass | ■ |
| 2 | 与在网业务栈共存：sentry_remote_reporter（依赖 cis）随换装卸载、测试后完整恢复加载 | pass | ■ |
| 3 | 内核版本兼容：openEuler 24.03 SP5（6.6.0-184）与既有 24.03 SP4（6.6.0-159）环境测试均通过 | pass | ■ |

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

本特性为控制面消息通道，设计上无性能指标要求，未开展性能专项测试。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| — | 不涉及（控制面消息通道，无性能指标要求） | — | 不涉及 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 模块换装恢复 | 模块成对换装：odf.ko+cis.ko 卸载/加载往返，用例执行后按原路径恢复 RPM 版模块（odf.ko.xz/cis.ko.xz），lsmod 前后逐模块比对完全一致 | pass |
| 资源清理 | 测试模块清理：test_cis.ko rmmod 后无残留节点/内存（TC-06~TC-11 建删节点配对清理） | pass |
| 失败路径健壮性 | TC-03 溢出保护（不越界写）、TC-09/TC-15/TC-17 错误码正确返回、TC-17 超限时保留原表数据（group_count 维持 64 上限内） | pass |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 入参与报文校验 | msgetah.plen 12 位溢出、msg 字段配对、sender/receiver 非零等非法输入返回 -EINVAL（入口 check_msg_vaild/check_pload_valid 路径随 TC-12/TC-13 反向覆盖） | pass |
| 缓冲区边界 | 响应超容量返回 -EOVERFLOW 并回写所需大小，不越界写（TC-03）；扩展表 ODF 自描述头 total_size/remaining_size 边界校验（TC-06/TC-10 数据合法路径） | pass |
| 配额防护 | CIS 扩展表 64 group 上限拒绝（TC-17，-ENOSPC），防资源耗尽 | pass |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 资料一致性 | 《虚拟机场景下UVB driver提供内核与ubios通过UVB通道交互的能力特性设计说明书》：设计意图与实现一致。：https://dbox.huawei.com/detaildocs?oid=VR:wt.doc.WTDocument:101145089675 | pass |

## 4.5 其他测试结论

不涉及。

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| — | 不涉及 | — |

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS-SP5（内核 6.6.0-184.0.0.166） | 17 | 17/17 通过（执行率 100%，通过率 100%，Passed 17 / Failed 0 / Blocked 0） | 0（本轮实测；联调阶段问题 4 个已闭环） |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

暂无特别关注项；建议后续版本在有真实 BIOS 固件使能 UVB 通道的物理机环境下开展回归验证，进一步收敛多链路场景风险。