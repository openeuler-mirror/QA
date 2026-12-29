![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/29 | v1.0 | 创建 | 测试组 |

关键词：海光；CSV1；CSV2；CSV3；OVMF_CODE.fd；开箱即用

摘要：本报告主要描述基于 openEuler-24.03-LTS-SP5 版本系统，对 edk2-ovmf 软件包提供的 OVMF_CODE.fd 支持海光 CSV1/CSV2/CSV3 机密虚拟机开箱即用特性进行测试，输出测试结果。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| CSV | China Secure Virtualization | 海光安全加密虚拟化 |
| OVMF | Open Virtual Machine Firmware | 开源虚拟机固件 |
| FDE | Full Disk Encryption | 全磁盘加密 |
| RTMR | Runtime Measurement Register | 运行时度量寄存器 |
| CCEL | Confidential Computing Event Log | 机密计算事件日志 |

# 1     特性概述

该特性旨在提供 openEuler-24.03-LTS-SP5 的 edk2 仓库构建能力，使 edk2-ovmf 软件包自动包含可用于 Normal Boot（pflash/UEFI 常规引导）启动海光 CSV1/CSV2/CSV3 机密虚拟机的 OVMF_CODE.fd 文件，安装路径为 `/usr/share/edk2/ovmf/OVMF_CODE.fd`（含安全启动）与 `/usr/share/edk2/ovmf.nosb/OVMF_CODE.nosb.fd`（关闭安全启动）。同一个 OVMF_CODE.fd 无需针对海光平台单独定制或手动编译，开箱即可启动普通虚拟机与 CSV1/CSV2/CSV3 机密虚拟机。

openEuler-24.03-LTS-SP5 的 edk2-202308-59 版本已包含海光 CSV 相关支持，并新增合入以下 4 个补丁（OVMF_CODE.fd 与 OVMF.fd 来自同一 edk2 构建，以下修复对两者均生效）：

| 序号 | 补丁 | 修改内容 | 影响说明 |
| ---- | ---- | -------- | -------- |
| 1 | 0324 OvmfPkg/AmdSev/BlobVerifierLibSevHashes | 未在 MEMFD 中找到 SEV hashes 表时由 `CpuDeadLoop()` 改为返回 `EFI_ACCESS_DENIED`；未知 blob 名称改为 `CpuDeadLoop()` | 修复启用 kernel-hashes 但未提供 kernel/initrd/cmdline fw_cfg 时 DXE 阶段挂死，未知 blob 仍保持 fail-closed；主要作用于 OVMF.fd/AmdSev 的 FDE 与 kernel-hashes 场景 |
| 2 | 0325 OvmfPkg/CsvDxe | CSV3 共享内存起止地址按 32MB 对齐，`CSV_SHARED_MEMORY_PAGE_NUMBER` 由 16384（64MB）调整为 24576（96MB） | CSV3 共享内存按 32MB 对齐、有效容量不小于 64MB，满足 CSV3 DMA/共享内存要求且不额外浪费内存 |
| 3 | 0326 OvmfPkg/Library/BaseMemEncryptSevLib | 安全内存与共享内存相互转换后，对转换范围调用 `WriteBackInvalidateDataCacheRange` 回写并失效数据缓存 | 修复内存转换窗口内 CPU cache 与 DataFabric cache 不一致导致的 CPU hang |
| 4 | 0327 OvmfPkg/Library/CsvLib、OvmfPkg/Tcg/CsvTcg2Dxe | `CsvSecureCallRtmr` 增加 `CsvSecureCmdAck(0x6b)` 应答校验与有界重试（最多 100000 次），返回值由调用方向上传递；`CsvTcg2Dxe` 在 RTMR 启动失败时记录日志并返回 `EFI_UNSUPPORTED` | 避免固件不支持 RTMR 时 OVMF 死循环，保证虚拟机启动可继续，RTMR/CCEL 不可用时优雅降级 |

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5（内核 6.6.0-188.0.0.170.oe2403sp5.x86_64） | 2026/12/29 | 2026/12/29 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| Hygon C86-4G 7480H | 256线程、128G | 主机，支持 CSV3；安全固件 build id 2600 |

测试环境信息：测试由 Jenkins Customer_Release #341 流水线自动执行，qemu-8.2.0-1、libvirt-9.10.0-1，测试固件 OVMF_CODE.fd、OVMF_VARS.fd、OVMF.fd、OVMF_NOGRUB.fd 取自流水线构建产物，操作系统镜像为 openEuler-24.03-LTS-SP5。

# 3     测试结论概述

## 3.1   测试整体结论

OVMF_CODE.fd 支持海光 CSV1/CSV2/CSV3 机密虚拟机开箱即用特性，在未合入 edk2 补丁 0324~0327 的假设下，基于补丁代码与本次 19 个测试项清单（CSV.QEMU 与 CSV.QEMU_HUGETLB 两套 Robot Framework 自动化测试，共 36 项次）进行静态评估：19 个测试项中 1 项必现失败（`encrypted_disk.py`）、7 项概率性失败（CSV3 相关用例）、11 项不受影响。评估覆盖普通/CSV1/CSV2/CSV3 虚拟机 UEFI 常规启动与重启、CSV3 多规格启动、CSV1/CSV2/CSV3 各 15 台共 45 台混合并发启动，以及 Kernel Direct Boot、机密计算全磁盘加密、设备透传、远程证明、密封密钥、CCEL/RTMR 度量、热迁移等场景。其中普通虚拟机、CSV1/CSV2 及设备透传、远程证明等用例不受影响；CSV3 相关用例存在概率性失败风险；机密计算全磁盘加密启动必现失败，整体存在明显风险，需合入 0324~0327 补丁后使用。

| 测试活动 | 测试子项 | 活动评价（含补丁实测） | 未合入patch的测试结果 |
| ------- | -------- | ------- | ------- |
| 功能测试 | 普通虚拟机（pc/q35）UEFI 启动、重启、关机 | 测试通过 | 测试通过（不受影响） |
| 功能测试 | CSV1 虚拟机（pc/q35）启动、Guest 内 CSV 状态检查、重启、关机 | 测试通过 | 测试通过（不受影响） |
| 功能测试 | CSV2 虚拟机（pc/q35）启动、Guest 内 CSV2 状态检查、重启、关机 | 测试通过 | 测试通过（不受影响） |
| 功能测试 | CSV3 虚拟机多规格（pc/q35 × 1C2G/2C4G/4C8G/8C16G/16C32G 共 10 种）启动 | 测试通过 | 概率性失败（0325 共享内存容量/对齐风险、0326 偶发 CPU hang；0327 当前固件支持 RTMR 不触发） |
| 功能测试 | 机密计算全磁盘加密启动 CSV1/CSV2/CSV3 虚拟机（encrypted_disk.py） | 测试通过 | FAIL（必现，0324 导致 DXE 阶段挂死；CSV3 分支另受 0325/0326/0327 影响） |
| 稳定性测试 | CSV1/CSV2/CSV3 各 15 台共 45 台混合并发启动（vm_mixs_libvirtd.sh） | 测试通过 | 概率性失败（CSV1/CSV2 各 15 台不受影响，CSV3 15 台部分受 0325/0326 影响） |
| 稳定性测试 | 同一套件内其余回归用例（Kernel Direct Boot、设备透传、远程证明、密封密钥、CCEL/RTMR、热迁移等） | 测试通过 | 混合：CSV1/CSV2/普通机 Kernel Direct Boot、设备透传、远程证明、普通/CSV1/CSV2 热迁移为测试通过；CSV3 Kernel Direct Boot、密封密钥、CCEL/RTMR、CSV3 热迁移为概率性失败 |

## 3.2   约束说明

- 本次测试用例清单及执行环境来自 Jenkins Customer_Release #341 自动化执行，固件、qemu、libvirt 均使用流水线构建产物；被测系统为 openEuler-24.03-LTS-SP5（内核 6.6.0-188.0.0.170.oe2403sp5.x86_64）。本报告中未合入 patch 的测试结果为基于补丁代码与测试项的静态评估，未另行实测；含 0324~0327 补丁的固件实测结果见“活动评价（含补丁实测）”列。
- CSV3 虚拟机依赖主机 CPU 与安全固件支持（本次安全固件 build id 为 2600）；CSV.QEMU 套件使用 CMA 内存后端，CSV.QEMU_HUGETLB 套件使用 hugetlb 大页内存后端，两套均覆盖。
- CSV.QEMU_HUGETLB 套件中 `vm_mixs_libvirtd.sh` 执行时主机空闲大页为 33 页，不足以支撑 45 台并发虚拟机，脚本输出 `HugePages_Free=33 cannot back 45 concurrent domains` 后按 PASS 结束（耗时 0.038s），该套件中该项未完成 45 台全量并发；45 台混合并发（CSV1/CSV2/CSV3 各 15 台）由 CSV.QEMU 套件完整覆盖并全部启动成功。
- 加密磁盘用例使用的固件为 OVMF.fd（AmdSevX64.dsc 构建），OVMF.fd 场景的专项说明详见《openEuler-24.03-LTS-SP5版本OVMF.fd支持海光CSV1_2_3开箱即用测试报告》。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

本节基于补丁代码与本次 19 个测试项清单，静态评估 edk2-202308-59 中的 0324~0327 四个补丁若未合入时各功能点及测试项的结果变化（未另行实测）。结果判定口径：FAIL（必现）表示对应场景必然失败；概率性表示偶发或仅在特定条件下触发；PASS 表示不受影响。

**补丁与功能点影响**

| 补丁 | 影响功能点 | 未合入时的现象 | 结果判定 |
| ---- | -------- | -------------- | -------- |
| 0324 BlobVerifierLibSevHashes | OVMF.fd 机密计算全磁盘加密（FDE）启动（CSV1/CSV2/CSV3） | 启用 kernel-hashes 且未提供 kernel/initrd/cmdline fw_cfg（pflash 固件引导加密盘）时，`VerifyBlob()` 找不到 hashes 表进入 `CpuDeadLoop()`，固件停在 DXE 阶段（BDS 之前），虚拟机无法启动 | FAIL（必现） |
| 0325 CSV3 共享内存 32MB 对齐 | CSV3 共享内存与 DMA（大块 I/O、vhost 热插拔、多虚拟机并发） | 共享内存池仅 2MB 对齐、有效容量不足 64MB，不满足 32MB 对齐要求；普通启动不必然失败，大块/持续 DMA、多设备并发时存在共享内存池耗尽或 DMA 异常风险 | 概率性 |
| 0326 安全/共享页转换 CacheFlush | CSV3 运行时稳定性 | 安全页与共享页相互转换窗口内 CPU cache 与 DataFabric cache 可能不一致，偶发 CPU hang，无 panic 告警；高负载、多虚拟机、迁移、热插拔场景概率升高 | 概率性 |
| 0327 CsvSecureCallRtmr 应答检查 | CSV3 启动兼容性、CCEL/RTMR 度量 | 固件不支持 RTMR 时 `CsvSecureCallRtmr()` 死循环，固件卡死在驱动初始化阶段；本次安全固件 build 2600 支持 RTMR，不触发；换用无 RTMR 固件时全部 CSV3 虚拟机无法启动 | 条件性（当前固件 PASS；无 RTMR 固件 FAIL 必现） |

**测试项影响明细**

| 序号 | 测试项 | 关联补丁 | 未合入时结果 | 说明 |
| ---- | ------ | -------- | ------------ | ---- |
| 1 | launch_csv_libvirtd.sh | - | PASS（不受影响） | CSV1 常规 UEFI 启动，不涉及上述补丁 |
| 2 | migration_csv_libvirtd.py | - | PASS（不受影响） | CSV1 热迁移 |
| 3 | launch_normal_libvirtd.sh | - | PASS（不受影响） | 普通虚拟机启动 |
| 4 | launch_normal_kernel_libvirtd.sh | - | PASS（不受影响） | 普通虚拟机 Kernel Direct Boot（带 kernel/initrd/cmdline fw_cfg） |
| 5 | launch_csv_kernel_libvirtd.sh | - | PASS（不受影响） | CSV1 Kernel Direct Boot，带 kernel/initrd/cmdline fw_cfg，0324 不触发；CSV1 不涉及 CSV3 补丁 |
| 6 | launch_csv2_libvirtd.sh | - | PASS（不受影响） | CSV2 常规 UEFI 启动 |
| 7 | launch_csv3_libvirtd.sh | 0325/0326/0327 | 概率性 | CSV3 多规格启动；0325 共享内存容量/对齐风险、0326 偶发 CPU hang；0327 当前固件支持 RTMR 不触发 |
| 8 | migration_csv2_libvirtd.py | - | PASS（不受影响） | CSV2 热迁移 |
| 9 | launch_csv2_kernel_libvirtd.sh | - | PASS（不受影响） | CSV2 Kernel Direct Boot，0324 不触发；CSV2 不涉及 CSV3 补丁 |
| 10 | launch_csv3_kernel_libvirtd.sh | 0325/0326/0327 | 概率性 | CSV3 Kernel Direct Boot，CSV3 共性风险同第 7 项 |
| 11 | vm_mixs_libvirtd.sh | 0325/0326/0327 | 概率性（CSV3 部分） | CSV1/CSV2 不受影响；45 台并发中 CSV3 15 台部分同第 7 项 |
| 12 | encrypted_disk.py | 0324/0325/0326/0327 | FAIL（必现） | 0324 导致 CSV1/CSV2/CSV3 全磁盘加密启动均在 DXE 阶段挂死；CSV3 分支另受 0325/0326 概率性、0327 条件性影响 |
| 13 | passthrough.py | - | PASS（不受影响） | CSV1 设备透传 |
| 14 | attestation.py | - | PASS（不受影响） | CSV1 远程证明 |
| 15 | vhost_hotplug.py | 0325/0326/0327 | 概率性（CSV3 场景） | vhost 热插拔涉及高频 DMA，CSV3 场景同第 7 项；CSV1 场景不受影响 |
| 16 | sealing_key.py | 0325/0326/0327 | 概率性 | CSV3 密封密钥获取，依赖 CSV3 启动与共享内存 |
| 17 | ccel_rtmr.py | 0325/0326/0327 | 概率性（0327 当前固件 PASS） | 当前安全固件 build 2600 支持 RTMR；无 RTMR 固件时 0327 导致启动挂死（FAIL 必现） |
| 18 | migration_csv3_libvirtd.py | 0325/0326/0327 | 概率性 | CSV3 热迁移，高频 DMA 与内存转换场景 |
| 19 | migration_normal_libvirtd.py | - | PASS（不受影响） | 普通虚拟机热迁移 |

**结论**

- 未合入 0324 时，`encrypted_disk.py` 的 CSV1/CSV2/CSV3 全磁盘加密启动必现失败（该用例使用 OVMF.fd），OVMF.fd 全盘加密开箱即用场景不可用；OVMF_CODE.fd 常规启动不涉及该补丁。
- 未合入 0325/0326 时，CSV3 相关功能存在共享内存容量/对齐风险和偶发 CPU hang，表现为概率性失败，压测、多虚拟机并发、热插拔、迁移场景概率升高。
- 未合入 0327 时，当前安全固件 build 2600 支持 RTMR，测试项不受影响；换用无 RTMR 固件时，全部 CSV3 场景必现启动挂死。

**规避措施**：合入 edk2-202308-59 的 0324~0327 补丁；当前安全固件 build 2600 支持 RTMR，0327 风险不触发；OVMF_CODE.fd 常规启动场景不涉及 0324，全磁盘加密场景须使用包含 0324 修复的 OVMF.fd 固件。

### 3.3.2 问题统计

#### 3.3.2.1 问题数量

以下为假设 0324~0327 补丁未合入时的静态评估统计，本次含补丁固件实测发现问题单数为 0。

| 分类 | 数量 | 测试项 |
| ---- | ---- | ------ |
| FAIL（必现） | 1 | encrypted_disk.py |
| 概率性 | 7 | launch_csv3_libvirtd.sh、launch_csv3_kernel_libvirtd.sh、vm_mixs_libvirtd.sh（CSV3 部分）、vhost_hotplug.py、sealing_key.py、ccel_rtmr.py、migration_csv3_libvirtd.py |
| PASS（不受影响） | 11 | launch_csv_libvirtd.sh、migration_csv_libvirtd.py、launch_normal_libvirtd.sh、launch_normal_kernel_libvirtd.sh、launch_csv_kernel_libvirtd.sh、launch_csv2_libvirtd.sh、migration_csv2_libvirtd.py、launch_csv2_kernel_libvirtd.sh、passthrough.py、attestation.py、migration_normal_libvirtd.py |

#### 3.3.2.2 发现问题

| 序号 | 问题描述 | 关联补丁 | 影响测试项 | 结果判定 |
| ---- | -------- | -------- | ---------- | -------- |
| 1 | 启用 kernel-hashes 且未提供 kernel/initrd/cmdline fw_cfg 时，`VerifyBlob()` 找不到 hashes 表进入 `CpuDeadLoop()`，固件停在 DXE 阶段 | 0324 | encrypted_disk.py | FAIL（必现） |
| 2 | CSV3 共享内存池仅 2MB 对齐、有效容量不足 64MB，大块/持续 DMA 与多设备并发时存在耗尽或 DMA 异常风险 | 0325 | launch_csv3_libvirtd.sh、launch_csv3_kernel_libvirtd.sh、vm_mixs_libvirtd.sh（CSV3 部分）、vhost_hotplug.py、sealing_key.py、ccel_rtmr.py、migration_csv3_libvirtd.py | 概率性 |
| 3 | 安全页与共享页转换窗口内 CPU cache 与 DataFabric cache 可能不一致，偶发 CPU hang | 0326 | 同上 CSV3 用例 | 概率性 |
| 4 | 固件不支持 RTMR 时 `CsvSecureCallRtmr()` 死循环，固件卡死在驱动初始化阶段（当前固件 build 2600 支持 RTMR，不触发） | 0327 | 全部 CSV3 用例 | 条件性（无 RTMR 固件 FAIL 必现） |

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | 普通虚拟机 | <font color=green>■</font> | 不受 0324~0327 补丁未合入影响 |
| 2 | CSV1虚拟机 | <font color=green>■</font> | 不受 0324~0327 补丁未合入影响 |
| 3 | CSV2虚拟机 | <font color=green>■</font> | 不受 0324~0327 补丁未合入影响 |
| 4 | CSV3虚拟机 | <font color=blue>▲</font> | 未合入 0325/0326 时概率性失败，见 3.3 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | OVMF_CODE.fd支持海光CSV1/2/3虚拟机开箱即用 | <font color=blue>▲</font> | 未合入 0324~0327 补丁时：FDE 必现失败、CSV3 相关用例概率性失败，常规 CSV1/CSV2 启动不受影响，见 3.3 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

*针对应用软件，主要考虑OS版本兼容性(在不同LTS SPx上的兼容性)、升降级兼容性、上层以来软件兼容性（如升级mysql后，对版本内已发布的使用mysql的软件的兼容性）*

测试覆盖 pc 与 q35 两种机型、UEFI 常规启动与 Kernel Direct Boot 两种引导方式、CMA 与 hugetlb 两种内存后端、CSV1/CSV2/CSV3 与普通虚拟机混合部署，以及 1C2G 至 16C32G 多种规格。包含 0324~0327 补丁的固件实测均通过，兼容性良好；未合入补丁时普通虚拟机、CSV1/CSV2 场景兼容性不受影响，CSV3 相关场景概率性失败，机密计算全磁盘加密场景必现失败。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

NA

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 可靠性 | 使用OVMF_CODE.fd启动CSV1/CSV2/CSV3虚拟机（pc/q35，多规格）并重启、关机 | 部分通过（CSV1/CSV2 通过，CSV3 概率性失败） |
| 可靠性 | 使用OVMF_CODE.fd并行混合启动CSV1/CSV2/CSV3虚拟机（各15台，共45台） | 部分通过（CSV1/CSV2 通过，CSV3 15 台概率性失败） |

### 4.3.3 安全测试结论

NA

## 4.4 资料测试结论
*建议附加资料PR链接*

NA

## 4.5 其他测试结论

NA

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5（未合入 0324~0327 补丁） | 19（两套件共36项次） | 部分通过（PASS 11 项、FAIL 必现 1 项、概率性 7 项） | 1 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数；本表为未合入 0324~0327 补丁假设下的静态评估结果，必现问题 1 项（`encrypted_disk.py`），另有 7 项概率性失败风险。*

测试执行明细（未合入 patch 的测试结果，用例清单来自 Jenkins Customer_Release #341）：

| 测试套件 | 用例数 | PASS（不受影响） | FAIL（必现） | 概率性失败 |
| -------- | ------ | ----------------- | ------------ | ---------- |
| CSV.QEMU_HUGETLB | 19 | 11 | 1 | 7 |
| CSV.QEMU | 17 | 11 | 1 | 5 |

测试项明细（未合入 patch 的测试结果）：

| 序号 | 测试项 | 测试内容 | CSV.QEMU | CSV.QEMU_HUGETLB |
| ---- | ------ | -------- | -------- | ---------------- |
| 1 | launch_csv_libvirtd.sh | CSV1 虚拟机（pc/q35）libvirt 启动、Guest 内 CSV 状态检查、重启、关机 | PASS（不受影响） | PASS（不受影响） |
| 2 | migration_csv_libvirtd.py | CSV1 虚拟机热迁移 | PASS（不受影响） | PASS（不受影响） |
| 3 | launch_normal_libvirtd.sh | 普通虚拟机（pc/q35）UEFI 启动、重启、关机（hugetlb 套件含 hugetlb 内存配置） | PASS（不受影响） | PASS（不受影响） |
| 4 | launch_normal_kernel_libvirtd.sh | 普通虚拟机 Kernel Direct Boot（pc/q35 × UEFI/legacy，hugetlb 套件含 hugetlb 内存配置） | PASS（不受影响） | PASS（不受影响） |
| 5 | launch_csv_kernel_libvirtd.sh | CSV1 虚拟机 Kernel Direct Boot 启动、Guest 内 CSV 状态检查、关机（两轮） | PASS（不受影响） | PASS（不受影响） |
| 6 | launch_csv2_libvirtd.sh | CSV2 虚拟机（pc/q35）libvirt 启动、Guest 内 CSV2 状态检查、重启、关机 | PASS（不受影响） | PASS（不受影响） |
| 7 | launch_csv3_libvirtd.sh | CSV3 虚拟机多规格启动（pc/q35 × 1C2G/2C4G/4C8G/8C16G/16C32G 共 10 种） | 概率性失败 | 概率性失败 |
| 8 | migration_csv2_libvirtd.py | CSV2 虚拟机热迁移 | PASS（不受影响） | PASS（不受影响） |
| 9 | launch_csv2_kernel_libvirtd.sh | CSV2 虚拟机 Kernel Direct Boot 启动、Guest 内 CSV2 状态检查、关机（两轮） | PASS（不受影响） | PASS（不受影响） |
| 10 | launch_csv3_kernel_libvirtd.sh | CSV3 虚拟机 Kernel Direct Boot 启动（pc/q35 4C8G） | 概率性失败 | 概率性失败 |
| 11 | vm_mixs_libvirtd.sh | CSV1/CSV2/CSV3 各 15 台共 45 台混合并发启动 | 概率性失败（CSV3 部分） | 概率性失败（CSV3 部分；大页不足降级，见 3.2） |
| 12 | encrypted_disk.py | 机密计算全磁盘加密启动：CSV1(0x0001)/CSV2(0x0005)/CSV3(0x0045) | FAIL（必现） | FAIL（必现） |
| 13 | passthrough.py | 设备透传（hostdev 网卡）启动 CSV1 虚拟机 | PASS（不受影响） | PASS（不受影响） |
| 14 | attestation.py | CSV1 虚拟机远程证明 | PASS（不受影响） | PASS（不受影响） |
| 15 | vhost_hotplug.py | vhost 设备热插拔 | - | 概率性失败（CSV3 场景） |
| 16 | sealing_key.py | CSV3 虚拟机密封密钥（sealing key）获取 | 概率性失败 | 概率性失败 |
| 17 | ccel_rtmr.py | CSV3 虚拟机 CCEL/RTMR 度量数据读取 | 概率性失败（当前固件 build 2600 支持 RTMR，不触发 0327） | 概率性失败（当前固件 build 2600 支持 RTMR，不触发 0327） |
| 18 | migration_csv3_libvirtd.py | CSV3 虚拟机热迁移 | - | 概率性失败 |
| 19 | migration_normal_libvirtd.py | 普通虚拟机热迁移 | PASS（不受影响） | PASS（不受影响） |

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

> 附件描述 OVMF_CODE.fd 支持海光 CSV1/2/3 虚拟机开箱即用的示例。以下脚本与截图沿用 SP2 版本同类报告所附示例（[SP2 附件目录](../openEuler_24.03_LTS_SP2/assets/csv-works-out-of-the-box/)），本版本 SP5 自动化测试实测日志见下文“SP5 自动化测试执行记录”（未合入 patch 的测试结果见 3.1/3.3/5.1）。

**edk2-ovmf 安装包内容如下图：**

> /usr/share/edk2/ovmf.nosb/OVMF_CODE.nosb.fd 即是用来支持启动海光 CSV1/2/3 虚拟机的 OVMF_CODE.fd 文件（/usr/share/edk2/ovmf/OVMF_CODE.fd 为同一固件的安全启动版本）。

![edk2-ovmf安装包](../openEuler_24.03_LTS_SP2/assets/csv-works-out-of-the-box/edk2-manual-build-outputs.png)

**OVMF_CODE.fd支持海光CSV1/2/3虚拟机开箱即用的启动虚拟机的命令**

> 安全提示：示例中 VNC 仅监听回环地址 `127.0.0.1`，远程访问请通过 SSH 端口转发（如 `ssh -L 5900:127.0.0.1:5900 <host>`）接入；如需监听非回环地址，须在 QEMU monitor 中通过 `change vnc password` 设置密码后再开放，切勿在无密码认证的情况下将机密虚拟机控制台暴露到外部网络。无图形界面的自动化场景可改用 `-serial file:console.log` 等方式收集串口日志。

- 启动CSV1虚拟机

```shell
sudo /usr/bin/qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -smp 16 -m 8G -drive if=pflash,format=raw,unit=0,file=/usr/share/edk2/ovmf.nosb/OVMF_CODE.nosb.fd,readonly=on -boot d -device virtio-scsi-pci,id=scsi0,disable-legacy=on,iommu_platform=on -drive file=openEuler-24.03-LTS-SP5-x86_64.qcow2,if=none,id=drive.0 -device scsi-hd,bus=scsi0.0,id=scsi-hd.0,drive=drive.0 -object sev-guest,id=sev0,cbitpos=47,reduced-phys-bits=5,policy=0x1 -machine memory-encryption=sev0 -vnc 127.0.0.1:0,to=100
```

![开箱即用启动CSV1虚拟机](../openEuler_24.03_LTS_SP2/assets/csv-works-out-of-the-box/OVMF_CODE-launch-csv-guest-success.png)


- 启动CSV2虚拟机

```shell
sudo /usr/bin/qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -smp 16 -m 8G -drive if=pflash,format=raw,unit=0,file=/usr/share/edk2/ovmf.nosb/OVMF_CODE.nosb.fd,readonly=on -boot d -device virtio-scsi-pci,id=scsi0,disable-legacy=on,iommu_platform=on -drive file=openEuler-24.03-LTS-SP5-x86_64.qcow2,if=none,id=drive.0 -device scsi-hd,bus=scsi0.0,id=scsi-hd.0,drive=drive.0 -object sev-guest,id=sev0,cbitpos=47,reduced-phys-bits=5,policy=0x5 -machine memory-encryption=sev0 -vnc 127.0.0.1:0,to=100
```

![开箱即用启动CSV2虚拟机](../openEuler_24.03_LTS_SP2/assets/csv-works-out-of-the-box/OVMF_CODE-launch-csv2-guest-success.png)

- 启动CSV3虚拟机

```shell
sudo /usr/bin/qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -smp 16 -m 8G -drive if=pflash,format=raw,unit=0,file=/usr/share/edk2/ovmf.nosb/OVMF_CODE.nosb.fd,readonly=on -boot d -device virtio-scsi-pci,id=scsi0,disable-legacy=on,iommu_platform=on -drive file=openEuler-24.03-LTS-SP5-x86_64.qcow2,if=none,id=drive.0 -device scsi-hd,bus=scsi0.0,id=scsi-hd.0,drive=drive.0 -object sev-guest,id=sev0,cbitpos=47,reduced-phys-bits=5,policy=0x45 -machine memory-encryption=sev0 -vnc 127.0.0.1:0,to=100
```

![开箱即用启动CSV3虚拟机](../openEuler_24.03_LTS_SP2/assets/csv-works-out-of-the-box/OVMF_CODE-launch-csv3-guest-success.png)

- 启动普通虚拟机

```shell
sudo /usr/bin/qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -smp 16 -m 8G -drive if=pflash,format=raw,unit=0,file=/usr/share/edk2/ovmf.nosb/OVMF_CODE.nosb.fd,readonly=on -boot d -device virtio-scsi-pci,id=scsi0,disable-legacy=on,iommu_platform=on -drive file=openEuler-24.03-LTS-SP5-x86_64.qcow2,if=none,id=drive.0 -device scsi-hd,bus=scsi0.0,id=scsi-hd.0,drive=drive.0 -vnc 127.0.0.1:0,to=100
```

![同样的OVMF_CODE.fd启动普通虚拟机正常](../openEuler_24.03_LTS_SP2/assets/csv-works-out-of-the-box/OVMF_CODE-launch-norm-guest-success.png)
