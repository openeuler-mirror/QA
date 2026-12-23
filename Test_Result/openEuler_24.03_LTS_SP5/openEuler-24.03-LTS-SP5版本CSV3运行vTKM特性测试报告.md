![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/21 | v1.0 | CSV3 虚拟机运行 TKM（vTKM）特性测试报告创建 | 熊梦彪 |


关键词：海光；CSV3；vTKM；可信密钥管理

摘要：本报告主要描述基于 openEuler-24.03-LTS-SP5 版本系统，对海光 CSV3 加密虚拟机中运行可信密钥管理（TKM/vTKM）功能进行测试，输出测试结果。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| CSV3 | China Secure Virtualization 3 | 海光第三代安全加密虚拟化 |
| TKM | Trusted Key Management | 可信密钥管理 |
| vTKM | Virtual Trusted Key Management | 虚拟可信密钥管理 |
| vid | Virtual ID | vTKM 密钥空间标识符 |
| HCT | Hygon Cryptographic Technology | 海光密码技术 |

# 1     特性概述

海光 TKM（Trusted Key Management）基于安全处理器实现密钥全生命周期管理，提供密钥生成、存储、使用、导入导出、备份恢复与销毁等能力，使密钥“可用不可见”。在物理主机支持 TKM 的基础上，虚拟化场景提供 vTKM（Virtual TKM）能力：主机侧通过 `hag tkm vtkm_create` 创建 vTKM 密钥实体并获得 `vid`，启动虚拟机时通过 `-device psp,vid=<vid>` 将密钥空间绑定到虚拟机，虚拟机内即可通过 `hag` 工具及 TKM 接口使用该密钥空间完成密钥管理与密码运算。

CSV3 加密虚拟机支持密钥隔离 vTKM（`exclusive` 模式），依赖海光 4 号 CPU 及安全固件（build id）版本不低于 2678。与 CSV1/2 不同，CSV3 下的 vTKM 无需配置 `-mem2`，也无需在 Guest 内做 dmesg 检查和 GRUB memmap 预留，仅需在 CSV3 启动命令行增加 `-device psp,vid=<vid>` 参数。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5（内核 6.6.0-188.0.0.170.oe2403sp5.x86_64） | 2026/12/21 | 2026/12/21 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| Hygon C86-4G 7480H | 256线程、128G | 主机，支持 CSV3；安全固件 build id 2703 |

# 3     测试结论概述

## 3.1   测试整体结论

CSV3 虚拟机运行 vTKM 特性，共计执行 10 个用例，主要覆盖了 vTKM 实例创建与销毁、CSV3 虚拟机绑定 vid 启动、Guest 内 TKM 环境验证与密钥管理/密码运算、多虚拟机密钥空间隔离及异常场景测试，全部通过，未发现新增功能缺陷，回归通过，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 测试通过 |
| 功能测试 | 新增特性测试 | 测试通过 |
| 兼容性测试 | CSV3 场景 vTKM 参数约束 | 测试通过 |
| DFX专项测试 | 性能测试 | 不涉及 |
| DFX专项测试 | 可靠性/韧性测试 | 测试通过 |
| DFX专项测试 | 安全测试 | 测试通过 |
| 资料测试 | CSV3 vTKM 部署流程核对 | 测试通过 |
| 其他测试 | vTKM 实例销毁与异常场景 | 测试通过 |

## 3.2   约束说明

1. CSV3 虚拟机仅支持海光 4 号 CPU（Hygon C86-4G），安全固件（build id）版本不低于 2678；
2. CSV3 虚拟机仅支持密钥隔离 vTKM（`exclusive` 模式），不支持密钥共享 vTKM（`shared` 模式）；
3. 主机内核与 QEMU 需包含 CSV3 及 vTKM 支持补丁；
4. CSV3 虚拟机使用 vTKM 仅需在启动命令行增加 `-device psp,vid=<vid>`，无需配置 `-mem2`，无需 Guest 内 dmesg 检查及 GRUB memmap 预留；

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | ------- | ------ | ------- | ------- | ------- | ---------- |
| NA | NA | NA | NA | NA | NA | NA |

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 0 | 0 | 0 | 0 | 0 |
| 百分比 | 0% | 0% | 0% | 0% | 0% |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | CSV3 加密虚拟机启动与身份识别 | <font color=green>■</font> |   |
| 2 | 主机侧 TKM 基础功能 | <font color=green>■</font> |   |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | CSV3 虚拟机运行 vTKM | <font color=green>■</font> |   |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

测试用例明细：

| 序号 | 测试项 | 测试步骤/命令 | 预期结果 | 实际结果 |
| --- | ------ | ------------ | ------- | -------- |
| 1 | 创建 vTKM 实例（独占） | `sudo hag tkm vtkm_create -mode exclusive` | 创建成功并返回 vid | Pass |
| 2 | 查询 vTKM 密钥空间使用情况 | 主机执行 `sudo hag tkm vtkm_key_usage_by_vid -vid <vid>`、`sudo hag tkm vtkm_all_key_usage` | 返回对应 vid 密钥空间配额及使用情况 | Pass |
| 3 | CSV3 虚拟机绑定 vid 启动 | 原 CSV3 启动命令增加 `-device psp,vid=<vid>`，不配置 `-mem2` | 虚拟机正常启动，vTKM 绑定成功 | Pass |
| 4 | Guest 内 vTKM 环境验证 | Guest 执行 `sudo hag tkm dev_info_get` | 命令成功返回 TKM 设备信息 | Pass |
| 5 | Guest 内随机数获取 | Guest 执行 `sudo hag tkm rand_get -len 32 -out data32.plain` | 成功生成 32 字节随机数 | Pass |
| 6 | Guest 内 SM4 加解密 | Guest 内 `intl_key_gen -type sm4 -idx 10` 生成密钥，`hag tkm sm4` 对 data32.plain 加密再解密，`cmp` 比对 | 加解密成功，明文比对一致 | Pass |
| 7 | Guest 内 SM2 签名验签 | Guest 内 `intl_key_gen -type sm2sign -idx 11`，`hag tkm sm2_sign` 签名，`pubkey_export` 导出公钥，`hag tkm sm2_verify` 验签 | 签名成功，验签通过 | Pass |
| 8 | Guest 内密钥使用查询与销毁 | Guest 执行 `sudo hag tkm get_key_usage` 查询，`hag tkm key_destroy` 销毁测试密钥 | 查询显示已用密钥数量，销毁成功 | Pass |
| 9 | 多 CSV3 虚拟机密钥空间隔离 | 创建多个 exclusive vid，分别绑定两个 CSV3 虚拟机启动并在各自 Guest 内生成密钥 | 各虚拟机密钥空间独立，vid 1 中密钥在 vid 2 不可见，销毁互不影响 | Pass |
| 10 | 异常场景验证 | ① 未传入 `-device psp,vid` 启动 CSV3 后执行 `hag tkm dev_info_get`；② 使用不存在或已销毁的 vid 启动 | ① TKM 命令失败返回错误；② 虚拟机启动失败或 vTKM 绑定失败，主机无异常 | Pass |

## 4.2 兼容性测试结论

CSV3 虚拟机使用 vTKM 遵循“无需 `-mem2`、无需 Guest 内 dmesg 检查与 GRUB memmap 预留”的部署约束，与 CSV1/2 部署方式差异已在《TKM 虚拟化补充》文档中明确说明，测试通过。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

NA

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | -------- | -------- |
| 可靠性 | 多 CSV3 虚拟机分别绑定独立 vid 并行启动与运行 | 通过 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | -------- | -------- |
| 安全 | 不同 vid 密钥空间隔离验证 | 通过 |
| 安全 | 非法/已销毁 vid 绑定拦截 | 通过 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | -------- | -------- |
| 资料 | 对照《TKM 虚拟化补充》核对 CSV3 vTKM 部署流程及命令 | 与实测一致，通过 |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | -------- | -------- |
| 其他 | vTKM 实例销毁：`sudo hag tkm vtkm_destroy -vid <vid>` 后原 vid 不可再使用 | 通过 |

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5 | 10 | 通过 | 0 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

无。

# 6     附件

*此处可粘贴各类专项测试数据或报告*
