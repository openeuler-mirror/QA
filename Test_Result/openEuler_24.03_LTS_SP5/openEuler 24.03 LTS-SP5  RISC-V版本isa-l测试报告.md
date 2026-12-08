![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称“CC BY-SA 4.0”）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# ISA-L 2.30.0-8（openEuler-24.03-LTS-SP5分支）测试报告

## 修订记录

| 日期 | 修订版本 | 修改章节 | 修改描述 |
|------|----------|----------|----------|
| 2026-12-04 | V1.0 | 全部 | 完成RISC-V适配构建及adler32、CRC指定性能用例测试，形成首版报告 |

**关键词**：ISA-L；openEuler；RISC-V；RVV；VLEN=128；adler32；CRC；性能测试

**摘要**：本报告记录ISA-L 2.30.0-8在openEuler 24.03 LTS-SP2、QEMU riscv64环境中的适配验证结果。6个RISC-V补丁全部应用成功，原生构建及make perf成功；随后独立执行1个adler32和7个CRC相关性能测试程序，8/8退出码为0，共获得14项吞吐记录。本轮无阻塞问题。

## 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| ISA-L | Intelligent Storage Acceleration Library | 智能存储加速库 |
| CRC | Cyclic Redundancy Check | 循环冗余校验 |
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

---

# 1 概述

本报告用于评价openEuler-24.03-LTS-SP5分支ISA-L源码在指定RISC-V服务器上的适配构建和adler32、CRC性能用例执行情况。被测对象为ISA-L 2.30.0-8，包含上游v2.30.0源码及社区分支中的6个RISC-V适配补丁。

本轮测试内容包括：

- 源码版本、分支归档标识、包摘要和补丁清单核对；
- 按isa-l.spec顺序应用全部适配补丁；
- autogen、configure、make和make perf构建；
- 独立运行adler32及CRC相关8个性能测试程序；
- 汇总14项cold性能输出、退出状态、构建警告和环境限制。

本轮不包括完整功能、API/ABI、升级、南北向兼容、安全、模糊、长稳及物理硬件性能测试。make perf目标在本版本中会自动联动执行其他组件测试，本报告仅评价随后单独执行的8个指定程序，其他联动输出不纳入结论。

# 2 测试版本说明

## 2.1 被测版本与测试轮次

| 项目 | 内容 |
|------|------|
| 软件名称 | ISA-L |
| 软件版本/发布号 | 2.30.0-8 |
| 源码分支 | openEuler-24.03-LTS-SP5 |
| 源码地址 | <https://atomgit.com/src-openeuler/isa-l/tree/openEuler-24.03-LTS-SP5> |
| 分支归档提交标识 | 39bf841b1a1a1e252dae8091ebe44979bc11a58b |
| 上游源码包 | v2.30.0.tar.gz |
| 已获取ZIP包SHA-256 | 8449fb836752b1e9c34fc874bc61d1a249b7cfc4d40e309a9550efd9542728fd |
| 测试轮次 | 第1轮 |
| 测试日期 | 2026-12-04 |

|                     版本名称                      | 测试起始时间 | 测试结束时间 |
| ------------------------------------------------ | ----------- | ----------- |
| ISA-L 2.30.0-8（openEuler-24.03-LTS-SP5分支源码） | 2026-12-04  | 2026-12-04  |


## 2.2 测试环境

| 硬件型号 | 硬件配置信息 | 备注 |
|----------|--------------|------|
| QEMU riscv-virtio虚拟机 | riscv64；32 vCPU；单路32核、每核1线程；15 GiB内存；38 GiB根文件系统 | 非物理RISC-V服务器 |
| 处理器扩展 | /proc/cpuinfo包含V、Zvbc、Zbc等扩展；独立vsetvli探针输出RVV_VLEN_BITS=128 | 满足本次RVV VLEN=128环境条件 |

|       软件类别       |                版本/配置                 |         备注         |
| ------------------- | --------------------------------------- | -------------------- |
| 操作系统             | openEuler 24.03 (LTS-SP2)               | 实际运行环境，不是SP5 |
| 内核                 | Linux 6.10.3 #7 SMP，riscv64            | 原生编译运行          |
| GCC                 | 12.3.1（openEuler 12.3.1-93.oe2403sp2） | 编译器               |
| GNU Make            | 4.4.1                                   | 并行度-j32           |
| Autoconf / Automake | 2.71 / 1.16.5                           | 构建系统生成          |
| Libtool / Yasm      | 2.4.7 / 1.3.0                           | 构建辅助工具          |
| 测试工具             | ISA-L源码自带*_perf程序                  | 无外部性能压测工具    |


## 2.3 适配补丁

以下补丁已按isa-l.spec中的Patch1～Patch6顺序应用，命令均成功，未出现补丁拒绝：

| 顺序 | 补丁 | 主要目的 | 应用结果 |
|------|------|----------|----------|
| Patch1 | Feature-Add-Basic-RISC-V-And-CRC-Vector-support.patch | 基础RISC-V与CRC向量支持 | 成功 |
| Patch2 | Feature-Optimize-CRC-calculation-for-the-RISC-V.patch | 优化RISC-V CRC计算 | 成功 |
| Patch3 | Fix-the-processing-flow-of-RISC-V-iSCSI-checksum.patch | 修复RISC-V iSCSI校验处理流程 | 成功 |
| Patch4 | 0001-add-riscv64-adler32-support.patch | 增加riscv64 adler32支持 | 成功 |
| Patch5 | 0002-Add-adler32_rvv-optimization-for-VLEN-128.patch | 增加VLEN=128 adler32 RVV优化 | 成功 |
| Patch6 | 0003-optimize-adler32_rvv-for-VLEN-128.patch | 进一步优化VLEN=128 adler32路径 | 成功 |

# 3 版本概要测试结论

在本报告所述实际环境和限定测试范围内，ISA-L 2.30.0-8适配验证**通过**：

- 6/6适配补丁应用成功；
- autogen、configure、make及make perf执行成功，构建错误为0；
- adler32及CRC相关8/8指定性能测试程序独立运行正常，退出码均为0；
- 共记录14项性能输出，所有程序均生成吞吐数据，CRC程序均输出finish校验值；
- 未发现阻塞构建或导致指定用例异常退出的问题。

实测adler32_cold吞吐为105.82 MB/s。CRC各项cold吞吐为49.88～59.87 MB/s；crc32_gzip_refl自带base路径为132.67 MB/s。

本轮有6条非致命构建警告，并观察到QEMU环境下crc32_gzip_refl优化路径吞吐低于base路径。两者均列入附件观察项，不在缺少实机复测和正确性专项证据的情况下直接判定为产品缺陷。

**结论边界**：本结论不等同于openEuler 24.03 LTS-SP5实机适配认证、ISA-L全功能质量结论或性能指标达标结论。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 继承特性评价

| 序号 | 特性名称 | 特性质量评估 | 备注 |
|------|----------|--------------|------|
| 1 | 上游ISA-L 2.30.0构建体系 | <font color=green>○</font> | 在RISC-V补丁应用后完成autotools生成、配置和编译；有非致命警告 |
| 2 | CRC32 gzip base对照路径 | <font color=green>○</font> | crc32_gzip_refl_base_cold正常输出，finish与优化路径一致 |
| 3 | 其他继承组件 | 未评价 | erasure_code、raid、mem及igzip其他功能不在本轮范围内 |

<font color=green>○</font>：表示在本次限定测试范围内结果正常，不代表完整功能质量认证。

### 4.1.2 新需求评价

| 序号 | 特性名称 | 约束依赖说明 | 遗留问题单 | 特性质量评估 | 备注 |
|------|----------|--------------|------------|--------------|------|
| 1 | 基础RISC-V及CRC向量支持 | RISC-V构建环境；V/Zvbc等扩展 | 无阻塞问题 | <font color=green>○</font> | 相关汇编与C代码编译成功，CRC perf运行正常 |
| 2 | RISC-V CRC计算优化 | QEMU VLEN=128环境 | P-01性能观察项 | <font color=green>○</font> | 指定CRC用例均退出0；QEMU吞吐不作实机结论 |
| 3 | RISC-V iSCSI校验流程修复 | crc32_iscsi_perf覆盖 | 无 | <font color=green>○</font> | 退出0，59.77 MB/s，finish 0x691ac64d |
| 4 | riscv64 adler32支持 | igzip/riscv64构建与分派 | 无 | <font color=green>○</font> | adler32_perf退出0并输出吞吐 |
| 5 | adler32 VLEN=128 RVV优化及后续优化 | RVV VLEN=128 | 无 | <font color=green>○</font> | 探针确认VLEN=128；实测105.82 MB/s |
| 6 | CRC16 t10dif streaming insert perf | 测试源码含“可能未初始化”编译警告 | W-01构建警告观察项 | <font color=green>○</font> | 程序退出0；警告需后续代码审查 |

<font color=green>○</font>仅表示指定构建和perf范围质量结果正常；perf用例不能替代补丁级完整正确性、边界和异常输入测试。

## 4.2 兼容性测试结论

### 4.2.1 升级兼容性

本轮不涉及ISA-L旧版本升级、回退、RPM替换或ABI保持验证，不输出升级兼容性结论。

### 4.2.2 南向兼容性

| 项目 | 验证结果 | 结论边界 |
|------|----------|----------|
| openEuler 24.03 LTS-SP2 / Linux 6.10.3 / riscv64 | 构建及指定用例通过 | 实际验证环境 |
| QEMU riscv-virtio，32 vCPU | 运行正常 | 不代表物理硬件结果 |
| RVV VLEN=128，CPU含V/Zvbc扩展 | 环境条件确认 | 未覆盖其他VLEN、无RVV或其他RISC-V SoC |
| openEuler 24.03 LTS-SP5运行环境 | 未验证 | 源码分支为SP5，但实际OS为SP2 |

### 4.2.3 北向兼容性

本轮未开展ISA-L对外API/ABI、下游应用链接、语言绑定或业务软件集成测试，不输出北向兼容性结论。

## 4.3 专项测试结论

### 4.3.1 构建专项

| 阶段 | 命令/活动 | 结果 |
|------|-----------|------|
| 补丁应用 | 按Patch1～Patch6执行patch -p1 | 6/6成功 |
| 构建系统生成 | ./autogen.sh --no-oshmem | 成功；3条Autoconf弃用宏警告 |
| 配置 | ./configure | 成功；host_cpu=riscv64，host_os=linux-gnu |
| 编译 | make -j32 | 成功；0错误，另有3条编译器警告 |
| 性能程序构建目标 | make -j32 perf | 成功，生成目标*_perf程序 |

### 4.3.2 性能专项

**通过判定**：指定程序独立执行退出码为0、无异常终止、输出完整。吞吐值仅作当前QEMU环境单次cold结果记录，不设数值达标阈值。

| 序号 | 测试程序/项目 | 数据量（程序输出） | 运行时间（s） | 吞吐（MB/s） | finish | 退出码 | 结果 |
|------|---------------|--------------------|---------------|--------------|--------|--------|------|
| 1 | adler32_cold | 335 MB | 3.1709 | 105.82 | — | 0 | 通过 |
| 2 | crc16_t10dif_copy_cold | 201 MB | 3.9087 | 51.51 | 0x46b7 | 0 | 通过 |
| 3 | crc16_t10pi_op_copy_insert_cold | 201 MB | 4.0364 | 49.88 | 0xcb7d | 0 | 通过 |
| 4 | crc16_t10dif_cold | 201 MB | 3.7847 | 53.19 | 0x46b7 | 0 | 通过 |
| 5 | crc32_gzip_refl_cold | 201 MB | 3.3674 | 59.79 | 0xf07cba5 | 0 | 通过 |
| 6 | crc32_gzip_refl_base_cold | 402 MB | 3.0350 | 132.67 | 0xf07cba5 | 0 | 通过 |
| 7 | crc32_ieee_cold | 201 MB | 3.7874 | 53.16 | 0xbc017fd3 | 0 | 通过 |
| 8 | crc32_iscsi_cold | 201 MB | 3.3685 | 59.77 | 0x691ac64d | 0 | 通过 |
| 9 | crc64_ecma_norm_cold | 201 MB | 3.7945 | 53.06 | 0x6bac2e5a5346c501 | 0（聚合） | 通过 |
| 10 | crc64_ecma_refl_cold | 201 MB | 3.3963 | 59.28 | 0xfeb9c09ceddc7709 | 0（聚合） | 通过 |
| 11 | crc64_iso_norm_cold | 201 MB | 3.7910 | 53.11 | 0xd5dbbf54178b9d50 | 0（聚合） | 通过 |
| 12 | crc64_iso_refl_cold | 201 MB | 3.5356 | 56.94 | 0x8a6a68173aca1af9 | 0（聚合） | 通过 |
| 13 | crc64_jones_norm_cold | 201 MB | 3.7823 | 53.23 | 0x58ddb74159a96536 | 0（聚合） | 通过 |
| 14 | crc64_jones_refl_cold | 201 MB | 3.3628 | 59.87 | 0x70895f1709d0773a | 0（聚合） | 通过 |

说明：

1. 第1～8项分别来自7个独立程序；第9～14项均由crc64_funcs_perf聚合执行，因此独立测试程序总数为8个，性能结果条目为14项。
2. 第5项与第6项的finish均为0xf07cba5，本次输出一致；但两者数据量不同，吞吐比较仅沿用程序自身报告，不将其视为严格受控基准实验。
3. crc32_gzip_refl优化路径59.79 MB/s，约为base路径132.67 MB/s的45.1%（低约54.9%）。鉴于平台为QEMU且仅单次cold运行，该现象记录为P-01观察项，需实机、多轮、同条件复测后再判断是否为优化缺陷。
4. 其余算法未提供同次base对照或历史阈值，因此不计算提升率，也不作“性能提升”结论。

# 5 问题单统计

本轮执行1次，不开展多轮趋势分析。统计如下：

| 类别 | 数量 | 说明 |
|------|------|------|
| 严重/主要/次要/不重要已确认功能缺陷 | 0 | 未发现导致构建失败或指定用例异常退出的缺陷 |
| 指定性能测试程序失败 | 0 | 8/8退出码为0 |
| 构建错误 | 0 | make及make perf成功 |
| 构建警告 | 6条，归为1个观察项W-01 | 3条Autoconf弃用宏警告、3条编译器“可能未初始化”警告 |
| 性能观察项 | 1项P-01 | QEMU下crc32_gzip_refl优化路径低于base路径 |

6条构建警告明细：

| 编号 | 位置 | 警告内容 | 本轮影响 |
|------|------|----------|----------|
| 1 | configure.ac:49 | AC_PROG_CC_STDC宏已弃用 | 未阻断autogen/configure |
| 2 | configure.ac:50 | AC_PROG_LD宏已弃用 | 未阻断autogen/configure |
| 3 | configure.ac:153 | AC_TRY_COMPILE宏已弃用 | 未阻断autogen/configure |
| 4 | igzip/igzip.c:1688 | avail_in可能未初始化（-Wmaybe-uninitialized） | 编译成功；本轮未评价isal_deflate功能 |
| 5 | crc/crc16_t10dif_op_perf.c:109 | blkp可能未初始化（-Wmaybe-uninitialized） | 编译成功；对应perf退出0 |
| 6 | crc/crc16_t10dif_op_perf.c:109 | blkp_ext可能未初始化（-Wmaybe-uninitialized） | 编译成功；对应perf退出0 |

# 6 附件

## 6.1 附件1：遗留问题及观察项列表

### W-01：构建警告观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | W-01；未提交码云issue |
| 问题简述 | 构建过程中出现6条非致命警告 |
| 问题描述 | 3条为Autoconf弃用宏；1条位于igzip.c；2条位于crc16_t10dif_op_perf.c。完整原文保存在build.log |
| 问题级别 | 观察项，未确认为功能缺陷 |
| 问题分析与对策 | 弃用宏建议随上游构建系统升级清理；“可能未初始化”警告建议由代码维护人员审查变量初始化及资源分配路径，避免掩盖真实问题 |
| 规避措施 | 本轮不修改被测源码，不以屏蔽警告方式消除输出；保留完整日志供后续分析 |
| 状态 | 开放，非本轮阻塞项 |

### P-01：QEMU下CRC32 gzip优化路径吞吐观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | P-01；未提交码云issue |
| 问题简述 | crc32_gzip_refl优化路径吞吐低于同程序base路径 |
| 问题描述 | 优化路径59.79 MB/s，base路径132.67 MB/s；两者finish均为0xf07cba5。测试平台为QEMU riscv-virtio，且程序输出的数据量分别为201 MB和402 MB |
| 问题级别 | 性能观察项，未确认为产品缺陷 |
| 问题分析与对策 | 虚拟化指令执行开销、运行条件差异及单次cold波动均可能影响结果；建议在目标物理RISC-V硬件上统一数据量并进行多轮对照测试 |
| 规避措施 | 不依据本次QEMU绝对吞吐作实机选型或性能达标决策 |
| 状态 | 开放，待实机复测 |

## 6.2 附件2：性能专项测试记录

### 6.2.1 独立执行的测试程序

```text
igzip/adler32_perf                         rc=0
crc/crc16_t10dif_copy_perf                 rc=0
crc/crc16_t10dif_op_perf                   rc=0
crc/crc16_t10dif_perf                      rc=0
crc/crc32_gzip_refl_perf                   rc=0
crc/crc32_ieee_perf                        rc=0
crc/crc32_iscsi_perf                       rc=0
crc/crc64_funcs_perf                       rc=0
```

### 6.2.2 原始日志索引

| 测试程序 | 目标服务器日志文件 |
|----------|--------------------|
| adler32_perf | /home/isa-l-validation/test-logs/igzip_adler32_perf.log |
| crc16_t10dif_copy_perf | /home/isa-l-validation/test-logs/crc_crc16_t10dif_copy_perf.log |
| crc16_t10dif_op_perf | /home/isa-l-validation/test-logs/crc_crc16_t10dif_op_perf.log |
| crc16_t10dif_perf | /home/isa-l-validation/test-logs/crc_crc16_t10dif_perf.log |
| crc32_gzip_refl_perf | /home/isa-l-validation/test-logs/crc_crc32_gzip_refl_perf.log |
| crc32_ieee_perf | /home/isa-l-validation/test-logs/crc_crc32_ieee_perf.log |
| crc32_iscsi_perf | /home/isa-l-validation/test-logs/crc_crc32_iscsi_perf.log |
| crc64_funcs_perf | /home/isa-l-validation/test-logs/crc_crc64_funcs_perf.log |

### 6.2.3 adler32原始输出

```text
adler32_perf:
adler32_cold: runtime =    3170852 usecs, bandwidth 335 MB in 3.1709 sec = 105.82 MB/s
```

### 6.2.4 CRC16原始输出

```text
crc16_t10dif_copy_perf:
Start timed tests
crc16_t10dif_copy_cold: runtime =    3908713 usecs, bandwidth 201 MB in 3.9087 sec = 51.51 MB/s
finish 0x46b7

crc16_t10dif_streaming_insert_perf:
 size blk: 512, blk_ext: 520, blk data: 512, stream: 67108864
Start timed tests
crc16_t10pi_op_copy_insert_cold: runtime =    4036358 usecs, bandwidth 201 MB in 4.0364 sec = 49.88 MB/s
finish 0xcb7d

crc16_t10dif_perf:
Start timed tests
crc16_t10dif_cold: runtime =    3784748 usecs, bandwidth 201 MB in 3.7847 sec = 53.19 MB/s
finish 0x46b7
```

### 6.2.5 CRC32原始输出

```text
crc32_gzip_refl_perf:
Start timed tests
crc32_gzip_refl_cold: runtime =    3367360 usecs, bandwidth 201 MB in 3.3674 sec = 59.79 MB/s
finish 0xf07cba5
crc32_gzip_refl_base_perf:
Start timed tests
crc32_gzip_refl_base_cold: runtime =    3035016 usecs, bandwidth 402 MB in 3.0350 sec = 132.67 MB/s
finish 0xf07cba5

crc32_ieee_perf:
Start timed tests
crc32_ieee_cold: runtime =    3787426 usecs, bandwidth 201 MB in 3.7874 sec = 53.16 MB/s
finish 0xbc017fd3

crc32_iscsi_perf:
Start timed tests
crc32_iscsi_cold: runtime =    3368538 usecs, bandwidth 201 MB in 3.3685 sec = 59.77 MB/s
finish 0x691ac64d
```

### 6.2.6 CRC64原始输出

```text
crc64_ecma_norm_perf:
Start timed tests
crc64_ecma_norm_cold: runtime =    3794458 usecs, bandwidth 201 MB in 3.7945 sec = 53.06 MB/s
finish 0x6bac2e5a5346c501
crc64_ecma_refl_perf:
Start timed tests
crc64_ecma_refl_cold: runtime =    3396258 usecs, bandwidth 201 MB in 3.3963 sec = 59.28 MB/s
finish 0xfeb9c09ceddc7709
crc64_iso_norm_perf:
Start timed tests
crc64_iso_norm_cold: runtime =    3790987 usecs, bandwidth 201 MB in 3.7910 sec = 53.11 MB/s
finish 0xd5dbbf54178b9d50
crc64_iso_refl_perf:
Start timed tests
crc64_iso_refl_cold: runtime =    3535557 usecs, bandwidth 201 MB in 3.5356 sec = 56.94 MB/s
finish 0x8a6a68173aca1af9
crc64_jones_norm_perf:
Start timed tests
crc64_jones_norm_cold: runtime =    3782273 usecs, bandwidth 201 MB in 3.7823 sec = 53.23 MB/s
finish 0x58ddb74159a96536
crc64_jones_refl_perf:
Start timed tests
crc64_jones_refl_cold: runtime =    3362767 usecs, bandwidth 201 MB in 3.3628 sec = 59.87 MB/s
finish 0x70895f1709d0773a
```
