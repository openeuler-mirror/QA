![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称"CC BY-SA 4.0"）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# Snappy 1.1.10-10（openEuler-24.03-LTS-SP5分支）测试报告

## 修订记录

| 日期 | 修订版本 | 修改章节 | 修改描述 |
|------|----------|----------|----------|
| 2026-12-04 | V1.0 | 全部 | 完成RISC-V适配构建及unittest、roundtrip、性能对照测试，形成首版报告 |

**关键词**：Snappy；openEuler；RISC-V；RVV；VLEN=128；压缩解压缩；roundtrip；性能测试

**摘要**：本报告记录Snappy 1.1.10-10在openEuler 24.03 LTS-SP2、QEMU riscv64环境中的适配验证结果。12个分支补丁全部按spec顺序应用成功，cmake配置及make编译成功；随后独立执行snappy_unittest（21/21用例PASSED）和基于C API的压缩/解压缩roundtrip功能用例（2个数据集，解压输出逐字节一致），并以无补丁的上游v1.1.10参考构建完成3轮压缩/解压缩性能对照。本轮无阻塞问题。

## 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| CMOV | Conditional Move | 条件传送指令 |
| AVX | Advanced Vector Extensions | 高级向量扩展 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

---

# 1 概述

本报告用于评价openEuler-24.03-LTS-SP5分支Snappy源码在指定RISC-V服务器上的适配构建、单元测试和roundtrip功能用例执行情况。被测对象为Snappy 1.1.10-10，包含上游v1.1.10源码及社区分支中的12个补丁（4个RISC-V优化补丁、4个Hygon平台优化补丁、4个构建/警告修复补丁）。

本轮测试内容包括：

- 源码版本、分支归档标识、包摘要和补丁清单核对；
- 按snappy.spec声明顺序应用全部补丁；
- cmake配置、make编译（含snappy_unittest）；
- 独立运行snappy_unittest单元测试；
- 基于snappy C API（snappy-c.h）执行压缩→解压缩→逐字节比对的roundtrip功能用例（混合数据集202 MB及压缩包数据集，多分块大小）；
- 以无补丁的上游v1.1.10参考构建进行同数据集各3轮的压缩/解压缩性能对照；
- 汇总构建警告、性能对照差异和环境限制。

本轮不包括framing format全部接口、API/ABI、升级、南北向兼容、安全、模糊、长稳及物理硬件性能测试。

# 2 测试版本说明

## 2.1 被测版本与测试轮次

| 项目 | 内容 |
|------|------|
| 软件名称 | Snappy |
| 软件版本/发布号 | 1.1.10-10 |
| 源码分支 | openEuler-24.03-LTS-SP5 |
| 源码地址 | <https://atomgit.com/src-openeuler/snappy/tree/openEuler-24.03-LTS-SP5> |
| 分支归档提交标识 | 1e76690ed6deadd074881936dd700e0f6de60163 |
| 上游源码包 | snappy-1.1.10.tar.gz |
| 已获取源码包SHA-256 | 49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90 |
| 测试轮次 | 第1轮 |
| 测试日期 | 2026-12-04 |

|                     版本名称                      | 测试起始时间 | 测试结束时间 |
| ------------------------------------------------ | ----------- | ----------- |
| Snappy 1.1.10-10（openEuler-24.03-LTS-SP5分支源码） | 2026-12-04  | 2026-12-04  |


## 2.2 测试环境

| 硬件型号 | 硬件配置信息 | 备注 |
|----------|--------------|------|
| QEMU riscv-virtio虚拟机 | riscv64；32 vCPU；单路32核、每核1线程；15 GiB内存；38 GiB根文件系统 | 非物理RISC-V服务器 |
| 处理器扩展 | /proc/cpuinfo的isa字段包含rv64imafdcvh…zbb…zvbb_zvbc等扩展；csrr vlenb探针输出vlenb=16字节，即VLEN_BITS=128 | 满足本次RVV VLEN=128环境条件 |

|       软件类别       |                版本/配置                 |         备注         |
| ------------------- | --------------------------------------- | -------------------- |
| 操作系统             | openEuler 24.03 (LTS-SP2)               | 实际运行环境，不是SP5 |
| 内核                 | Linux 6.10.3 #7 SMP，riscv64            | 原生编译运行          |
| GCC / G++           | 12.3.1（openEuler 12.3.1-93.oe2403sp2） | 编译器               |
| GNU Make            | 4.4.1                                   | 并行度-j32           |
| CMake               | 3.27.9                                  | 构建系统             |
| 测试工具             | Snappy源码自带snappy_unittest及自建C API roundtrip测试程序 | 无外部性能压测工具 |

## 2.3 适配补丁

以下补丁已按snappy.spec中的声明顺序应用，命令均成功，未出现补丁拒绝：

| 顺序 | 补丁 | 主要目的 | 应用结果 |
|------|------|----------|----------|
| Patch0 | remove-dependency-on-google-benchmark-and-gmock.patch | 解除benchmark/gmock第三方依赖 | 成功 |
| Patch2 | add-option-to-enable-rtti-set-default-to-current-ben.patch | RTTI开关选项 | 成功 |
| Patch3 | optimized-RV-FindMatchLength-improving-compress-speed--upstream-accepted.patch | RISC-V压缩路径FindMatchLength优化 | 成功 |
| Patch4 | fix-Wsign-compare-warning.patch | 修复-Wsign-compare警告 | 成功 |
| Patch5 | backport-riscv-add-rvv-support-for-MemCopy64.patch | MemCopy64 RVV优化（上游已接受） | 成功 |
| Patch6 | backport-gate-__builtin_ctzll-behind-Zbb-to-avoid-10.patch | __builtin_ctzll仅在Zbb时启用 | 成功 |
| Patch7 | refactor-Align-RISC-V-implementation-with-AArch64-branchless-mask-extraction.patch | RISC-V与AArch64 branchless掩码提取对齐 | 成功 |
| Patch8 | RISC-V-Optimize-decompression-with-branchless-AdvanceToNextTagRVOptimized.patch | RISC-V branchless解压优化 | 成功 |
| Patch9 | Vendor-check-and-CMOV-opt-in-EmitCopy-for-Hygon.patch | Hygon平台CMOV优化 | 成功 |
| Patch10 | CMOV-opt-in-AdvanceToNextTag-for-Hygon.patch | Hygon平台CMOV优化 | 成功 |
| Patch11 | AVX-wildcopy-in-decompress-for-Hygon.patch | Hygon平台AVX优化 | 成功 |
| Patch12 | Change-hash-func-for-Hygon.patch | Hygon平台哈希函数调整 | 成功 |

# 3 版本概要测试结论

在本报告所述实际环境和限定测试范围内，Snappy 1.1.10-10适配验证**通过**：

- 12/12适配补丁应用成功；
- cmake配置及make编译执行成功，构建错误为0，生成libsnappy.so.1.1.10及snappy_unittest；
- snappy_unittest单元测试21/21用例全部PASSED，退出码为0；
- 基于C API的roundtrip功能用例2/2通过：混合数据集（202 MB，26个8 MB分块）及压缩包数据集（0.6 MB）压缩→解压缩输出与原始输入逐字节一致；
- 3轮性能对照中，补丁构建压缩吞吐157.4～160.1 MB/s，较上游无补丁参考构建（134.4～136.5 MB/s）稳定提升约17%；解压吞吐62.9～63.7 MB/s，与参考构建基本持平；
- 未发现阻塞构建或导致指定用例异常退出的问题。

本轮有3条非致命构建/编译警告，列入附件观察项，不在缺少上游确认的情况下直接判定为产品缺陷。

**结论边界**：本结论不等同于openEuler 24.03 LTS-SP5实机适配认证、Snappy全功能质量结论或性能指标达标结论。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 继承特性评价

| 序号 | 特性名称 | 特性质量评估 | 备注 |
|------|----------|--------------|------|
| 1 | 上游Snappy 1.1.10构建体系 | <font color=green>○</font> | 补丁应用后完成cmake配置和编译；有非致命警告（上游既有） |
| 2 | C API压缩/解压缩主路径 | <font color=green>○</font> | unittest 21/21通过；roundtrip逐字节一致 |
| 3 | framing format全部接口 | 未评价 | unittest部分覆盖；完整框架格式专项不在本轮范围内 |

<font color=green>○</font>：表示在本次限定测试范围内结果正常，不代表完整功能质量认证。

### 4.1.2 新需求评价

| 序号 | 特性名称 | 约束依赖说明 | 遗留问题单 | 特性质量评估 | 备注 |
|------|----------|--------------|------------|--------------|------|
| 1 | RISC-V压缩路径FindMatchLength优化（Patch3） | RISC-V构建环境 | 无 | <font color=green>○</font> | 构建及unittest通过；压缩吞吐较参考构建提升约17% |
| 2 | MemCopy64 RVV优化（Patch5） | RVV环境 | 无 | <font color=green>○</font> | csrr vlenb探针确认VLEN=128；roundtrip通过 |
| 3 | Zbb存在性检查（Patch6） | Zbb扩展 | 无 | <font color=green>○</font> | 目标机含Zbb；构建及unittest通过 |
| 4 | branchless掩码提取对齐及branchless解压优化（Patch7/Patch8） | RISC-V解压路径 | 无 | <font color=green>○</font> | unittest及roundtrip通过；解压吞吐与参考构建持平 |
| 5 | Hygon平台优化补丁（Patch9～Patch12） | x86平台专属 | 无 | <font color=green>○</font> | RISC-V上不生效；构建通过，无平台相关报错 |
| 6 | 构建依赖解除与RTTI开关（Patch0/Patch2） | cmake构建 | 无 | <font color=green>○</font> | 无third_party子模块即完成配置 |

<font color=green>○</font>仅表示指定构建和用例范围质量结果正常；unittest和roundtrip不能替代补丁级完整正确性、边界和异常输入测试。

## 4.2 兼容性测试结论

### 4.2.1 升级兼容性

本轮不涉及Snappy旧版本升级、回退、RPM替换或ABI保持验证，不输出升级兼容性结论。

### 4.2.2 南向兼容性

| 项目 | 验证结果 | 结论边界 |
|------|----------|----------|
| openEuler 24.03 LTS-SP2 / Linux 6.10.3 / riscv64 | 构建及指定用例通过 | 实际验证环境 |
| QEMU riscv-virtio，32 vCPU | 运行正常 | 不代表物理硬件结果 |
| RVV VLEN=128，CPU含V/Zbb扩展 | 环境条件确认 | 未覆盖其他VLEN、无RVV或其他RISC-V SoC |
| openEuler 24.03 LTS-SP5运行环境 | 未验证 | 源码分支为SP5，但实际OS为SP2 |

### 4.2.3 北向兼容性

本轮仅验证snappy-c.h C API主路径，未开展下游应用链接、语言绑定或业务软件集成测试，不输出完整北向兼容性结论。

## 4.3 专项测试结论

### 4.3.1 构建专项

| 阶段 | 命令/活动 | 结果 |
|------|-----------|------|
| 补丁应用 | 按spec声明顺序执行patch -p1 | 12/12成功，无.rej |
| 配置 | cmake -DCMAKE_BUILD_TYPE=Release -DSNAPPY_ENABLE_RTTI=ON -DCMAKE_CXX_STANDARD=14 -DBUILD_SHARED_LIBS=ON | 成功 |
| 编译 | make -j32 | 成功；0错误，3条非致命警告 |
| 参考构建 | 上游pristine v1.1.10（-DSNAPPY_BUILD_TESTS=OFF -DSNAPPY_BUILD_BENCHMARKS=OFF）+ make snappy | 成功，用于性能对照 |

### 4.3.2 单元测试专项

**通过判定**：snappy_unittest以独立进程运行，退出码为0且全部用例PASSED。

| 项目 | 结果 |
|------|------|
| 运行命令 | ./snappy_unittest |
| 用例统计 | 21 tests from 3 test suites ran (345658 ms total) |
| 通过 | 21（[ PASSED ] 21 tests） |
| 失败 | 0 |
| 退出码 | 0 |

### 4.3.3 roundtrip功能专项

**通过判定**：对指定数据集按固定分块执行snappy_compress→snappy_uncompressed_length→snappy_uncompress，解压输出与原始输入逐字节memcmp一致，程序退出码为0。

| 序号 | 测试用例 | 数据量 | 分块 | 比对结果 | 退出码 | 结果 |
|------|----------|--------|------|----------|--------|------|
| 1 | silesia.tar混合数据集（文本/二进制混合） | 202.1 MB | 8 MB×26 | 逐字节一致（roundtrip: OK） | 0 | 通过 |
| 2 | isa-l分支ZIP包 | 0.6 MB | 1 MB×1 | 逐字节一致（roundtrip: OK） | 0 | 通过 |

### 4.3.4 性能对照

同一数据集（silesia.tar，202.1 MB，8 MB分块），补丁构建与上游无补丁参考构建各运行3轮：

| 轮次 | 补丁构建压缩 | 参考构建压缩 | 补丁构建解压 | 参考构建解压 |
|------|-------------|-------------|-------------|-------------|
| 1 | 157.36 MB/s | 136.20 MB/s | 63.25 MB/s | 63.08 MB/s |
| 2 | 160.14 MB/s | 136.53 MB/s | 63.68 MB/s | 63.09 MB/s |
| 3 | 160.06 MB/s | 134.35 MB/s | 63.71 MB/s | 62.87 MB/s |
| 范围 | 157.4～160.1 MB/s | 134.4～136.5 MB/s | 63.3～63.7 MB/s | 62.9～63.1 MB/s |

说明：

1. 压缩方向：RISC-V优化补丁构建较上游无补丁构建稳定提升约17%（单数据集、3轮，QEMU环境记录值）。
2. 解压方向：两者差异在±1.5%内，基本持平；本轮数据不支撑"解压优化生效"或"解压无收益"的结论。
3. 全部性能数据为QEMU环境记录值，不代表物理实机性能，不据此作实机选型或性能达标决策。

# 5 问题单统计

本轮执行1次，不开展多轮趋势分析。统计如下：

| 类别 | 数量 | 说明 |
|------|------|------|
| 严重/主要/次要/不重要已确认功能缺陷 | 0 | 未发现导致构建失败或指定用例异常退出的缺陷 |
| unittest失败 | 0 | 21/21 PASSED |
| roundtrip用例失败 | 0 | 2/2逐字节一致 |
| 构建错误 | 0 | cmake及make成功 |
| 构建警告 | 3条，归为1个观察项W-01 | 1条cmake开发者警告、1条-Wsign-compare、1条-Wmaybe-uninitialized |

3条构建警告明细：

| 编号 | 位置 | 警告内容 | 本轮影响 |
|------|------|----------|----------|
| 1 | CMake配置 | CMP0100类开发者策略警告（-Wno-dev可屏蔽） | 未阻断配置和编译 |
| 2 | snappy.cc:2134 | 整数符号比较（-Wsign-compare） | 编译成功；与Patch4修复同类，建议随上游收敛 |
| 3 | snappy-test.cc:469 | dummyin可能未初始化（-Wmaybe-uninitialized） | 编译成功；位于测试代码 |

# 6 附件

## 6.1 附件1：遗留问题及观察项列表

### W-01：构建警告观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | W-01；未提交码云issue |
| 问题简述 | 构建过程中出现3条非致命警告 |
| 问题描述 | 1条cmake开发者策略警告；1条-Wsign-compare位于snappy.cc:2134；1条-Wmaybe-uninitialized位于snappy-test.cc:469。完整原文保存在build.log |
| 问题级别 | 观察项，未确认为功能缺陷 |
| 问题分析与对策 | cmake策略警告属构建配置问题；snappy.cc警告与Patch4修复的警告类型相同，建议向上游反馈一并清理；snappy-test.cc警告位于测试代码，建议随上游更新收敛 |
| 规避措施 | 本轮不修改被测源码，不以屏蔽警告方式消除输出；保留完整日志供后续分析 |
| 状态 | 开放，非本轮阻塞项 |

## 6.2 附件2：测试记录

### 6.2.1 独立执行的测试用例

```text
snappy/snappy_unittest                      rc=0（21/21 PASSED）
snappy/snappy_bench（silesia.tar 202 MB）    rc=0（roundtrip OK）
snappy/snappy_bench（isa-l zip 0.6 MB）      rc=0（roundtrip OK）
snappy/snappy_bench_cref（参考构建对照）      rc=0（roundtrip OK）
```

### 6.2.2 原始日志索引

| 测试用例 | 目标服务器日志文件 |
|----------|--------------------|
| snappy_unittest | /home/snappy-validation/test-logs/snappy_unittest.log |
| roundtrip与性能（补丁构建） | /home/snappy-validation/test-logs/roundtrip_bench.log |
| 3轮性能对照 | /home/snappy-validation/test-logs/bench_3runs.log |
| 参考构建对照 | /home/snappy-validation/test-logs/roundtrip_bench_cref.log |
| 补丁应用 | /home/snappy-validation/logs/patch.log |
| 构建 | /home/snappy-validation/logs/build.log |
| 参考构建 | /home/snappy-validation/logs/build-cref.log |

### 6.2.3 snappy_unittest原始输出（节选）

```text
[==========] Running 21 tests from 3 test suites.
（中略）
[----------] 3 tests from SnappyCorruption (1 ms total)
[----------] Global test environment tear-down
[==========] 21 tests from 3 test suites ran. (345658 ms total)
[  PASSED  ] 21 tests.
UNITTEST_EXIT=0
```

### 6.2.4 roundtrip与性能原始输出

```text
# roundtrip功能（补丁构建，压缩→解压→memcmp逐字节比对）
### silesia.tar（混合文本/二进制，202.1 MB，8 MB分块×26） ###
file=/home/zzy/silesia.tar total=202.1 MB chunks=26
compress: 1.276 s, 158.35 MB/s
uncompress: 3.184 s, 63.48 MB/s
roundtrip: OK
EXIT=0

### isa-l分支ZIP包（0.6 MB，1 MB分块×1） ###
file=/home/isa-l-openEuler-24.03-LTS-SP5.zip total=0.6 MB chunks=1
compress: 0.014 s, 45.29 MB/s
uncompress: 0.009 s, 66.42 MB/s
roundtrip: OK
EXIT=0

# 3轮性能对照（silesia.tar 202.1 MB，8 MB分块）
run 1 补丁构建:  compress 157.36 MB/s, uncompress 63.25 MB/s, roundtrip OK
run 1 参考构建:  compress 136.20 MB/s, uncompress 63.08 MB/s, roundtrip OK
run 2 补丁构建:  compress 160.14 MB/s, uncompress 63.68 MB/s, roundtrip OK
run 2 参考构建:  compress 136.53 MB/s, uncompress 63.09 MB/s, roundtrip OK
run 3 补丁构建:  compress 160.06 MB/s, uncompress 63.71 MB/s, roundtrip OK
run 3 参考构建:  compress 134.35 MB/s, uncompress 62.87 MB/s, roundtrip OK
```

### 6.2.5 测试数据信息

```text
/home/zzy/silesia.tar: 202 MB混合数据集（Silesia压缩语料，文本/二进制/表格混合）
/home/isa-l-openEuler-24.03-LTS-SP5.zip: 0.6 MB二进制压缩包
roundtrip测试程序：snappy_bench（基于snappy-c.h C API，chunk分块压缩+解压+memcmp）
```
