![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称"CC BY-SA 4.0"）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# x264 0.164-38（openEuler-24.03-LTS-SP5分支）测试报告

## 修订记录

| 日期 | 修订版本 | 修改章节 | 修改描述 |
|------|----------|----------|----------|
| 2026-12-04 | V1.0 | 全部 | 完成RISC-V适配构建及checkasm、编码功能用例测试，形成首版报告 |

**关键词**：x264；openEuler；RISC-V；RVV；VLEN=128；checkasm；编码一致性；性能测试

**摘要**：本报告记录x264 0.164-38.20231001git31e19f92_bootstrap在openEuler 24.03 LTS-SP2、QEMU riscv64环境中的适配验证结果。40个分支补丁全部按spec顺序应用成功，原生构建及make checkasm成功；随后执行checkasm汇编单元验证（8-bit程序52项、10-bit程序1项全部通过，RVV与RVV128分派组均覆盖），3个H.264编码命令行用例（3/3退出码为0，输出码流经ffmpeg无错解码），并以--disable-asm C参考构建完成编码输出解码帧md5一致性对照（md5一致）及编码速度对照。本轮无阻塞问题。

## 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| SAD | Sum of Absolute Differences | 绝对差之和 |
| SATD | Sum of Absolute Transformed Differences | 绝对变换差之和 |
| CABAC | Context-based Adaptive Binary Arithmetic Coding | 基于上下文的自适应二进制算术编码 |
| MC | Motion Compensation | 运动补偿 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

---

# 1 概述

本报告用于评价openEuler-24.03-LTS-SP5分支x264源码在指定RISC-V服务器上的适配构建、汇编单元验证和编码命令行用例执行情况。被测对象为x264 0.164-38.20231001git31e19f92_bootstrap，包含上游0.164.3108快照源码及社区分支中的40个补丁（3个通用补丁、37个RISC-V RVV/Zbb优化及构建修复补丁）。

本轮测试内容包括：

- 源码版本、分支归档标识、包摘要和补丁清单核对；
- 按x264.spec顺序应用全部补丁；
- configure、make和make checkasm构建；
- 运行checkasm8与checkasm10汇编单元验证（覆盖RVV、RVV128全部分派组）；
- 独立执行3个H.264编码命令行用例（832x480 medium全量编码、832x480 fast编码、1080p ultrafast编码），并对全部输出码流做无错解码验证；
- 以--disable-asm C参考构建进行编码输出解码帧md5一致性对照及编码速度对照；
- 汇总构建警告和环境限制。

本轮不包括上游完整test-suite、10-bit完整编码路径、API/ABI、升级、南北向兼容、安全、模糊、长稳及物理硬件性能测试。

# 2 测试版本说明

## 2.1 被测版本与测试轮次

| 项目 | 内容 |
|------|------|
| 软件名称 | x264 |
| 软件版本/发布号 | 0.164-38.20231001git31e19f92_bootstrap |
| 源码分支 | openEuler-24.03-LTS-SP5 |
| 源码地址 | <https://atomgit.com/src-openeuler/x264/tree/openEuler-24.03-LTS-SP5> |
| 分支归档提交标识 | 73835edf07d8efbd4b1bbf45f2569ab80327ac21 |
| 上游源码包 | x264-0.164-20231001git31e19f92.tar.bz2 |
| 已获取源码包SHA-256 | ad5e1c79cb19f2f989bec1ed924122cd43783a5c515f017b558976202affe5f7 |
| 测试轮次 | 第1轮 |
| 测试日期 | 2026-12-04 |

|                     版本名称                      | 测试起始时间 | 测试结束时间 |
| ------------------------------------------------ | ----------- | ----------- |
| x264 0.164-38（openEuler-24.03-LTS-SP5分支源码） | 2026-12-04  | 2026-12-04  |


## 2.2 测试环境

| 硬件型号 | 硬件配置信息 | 备注 |
|----------|--------------|------|
| QEMU riscv-virtio虚拟机 | riscv64；32 vCPU；单路32核、每核1线程；15 GiB内存；38 GiB根文件系统 | 非物理RISC-V服务器 |
| 处理器扩展 | /proc/cpuinfo的isa字段包含rv64imafdcvh…zbb…zvbb_zvbc等扩展；csrr vlenb探针输出vlenb=16字节，即VLEN_BITS=128 | 满足本次RVV VLEN=128环境条件 |

|       软件类别       |                版本/配置                 |         备注         |
| ------------------- | --------------------------------------- | -------------------- |
| 操作系统             | openEuler 24.03 (LTS-SP2)               | 实际运行环境，不是SP5 |
| 内核                 | Linux 6.10.3 #7 SMP，riscv64            | 原生编译运行          |
| GCC                 | 12.3.1（openEuler 12.3.1-93.oe2403sp2） | 编译器               |
| GNU Make            | 4.4.1                                   | 并行度-j32           |
| 测试工具             | x264源码自带checkasm8/checkasm10及x264命令行；ffmpeg 6.1.7用于样例生成与无错解码验证 | 无外部性能压测工具 |

## 2.3 适配补丁

以下补丁已按x264.spec中的声明顺序应用，命令均成功，未出现补丁拒绝：

| 顺序 | 补丁 | 主要目的 | 应用结果 |
|------|------|----------|----------|
| Patch0 | x264-nover.patch | 不在构建时重跑version.sh | 成功 |
| Patch1 | x264-10b.patch | 10-bit高比特深构建支持 | 成功 |
| Patch11 | x264-opencl.patch | OpenCL接入 | 成功 |
| Patch2 | x264-backport-riscv64-add-compile-support.patch | RISC-V编译支持 | 成功 |
| Patch3～Patch10 | 0002～0009-riscv64-*.patch | MC/pixel_avg/mc_luma/get_ref、MC weight/mc_copy/plane_copy、色度重排、frame_init_lowres、mc_chroma、hpel_filter的RVV优化 | 成功 |
| Patch12～Patch19 | 0010～0017-riscv64-*.patch | nal_escape、SAD（含aligned/x3/x4）、SSD、VAR/VAR2、VSAD/ASD8、SATD的RVV优化 | 成功 |
| Patch20～Patch26 | 0018～0024-riscv64-*.patch | SSD_NV12/SA8D/Hadamard_AC、8x8c/8x8/8x16c/16x16帧内预测及比较的RVV优化 | 成功 |
| Patch27～Patch29 | 0025～0027-riscv64-*.patch | deblock_strength、deblock_v_luma、deblock_v_chroma的RVV优化 | 成功 |
| Patch30～Patch34 | 0028～0032-riscv64-*.patch | sub_dct、add_idct、zigzag_scan、量化、反量化的RVV优化 | 成功 |
| Patch35～Patch36 | 0033～0034-riscv64-*.patch | coeff_last、decimate_score的RVV优化 | 成功 |
| Patch37 | 0035-riscv64-add-Zbb-optimized-CABAC-encode-functions.patch | Zbb优化的CABAC编码函数 | 成功 |
| Patch38 | 0036-riscv64-add-RVV128-optimized-pixel-and-mc-functions.patch | VLEN=128专用pixel/mc优化 | 成功 |
| Patch39 | 0037-riscv64-build-cpu-a.S-as-a-single-non-bitdepth-objec.patch | cpu-a.S按非位深对象构建 | 成功 |

# 3 版本概要测试结论

在本报告所述实际环境和限定测试范围内，x264 0.164-38适配验证**通过**：

- 40/40适配补丁应用成功；
- configure、make及make checkasm执行成功，构建错误为0；
- checkasm汇编单元验证全部通过：8-bit程序52项（覆盖RVV与RVV128分派组，含pixel sad/ssd/satd/sa8d、mc luma/chroma、intra pred、deblock、quant/dequant、cabac、hpel filter、nal escape等）全部[OK]，10-bit程序1项（nal escape）通过，汇总"All tests passed"；
- 3/3编码命令行用例独立运行正常，退出码均为0；全部输出码流经ffmpeg以`-v error`无错解码；
- RVV构建与--disable-asm C参考构建对相同输入编码，输出码流解码后帧md5完全一致（832x480 medium与1080p ultrafast两个场景），且两者码率统计一致（1211.41 kb/s、13940.35 kb/s）；
- 未发现阻塞构建或导致指定用例异常退出的问题。

实测832x480 medium编码7.14 fps（C参考构建16.07 fps），1080p ultrafast编码12.04 fps（C参考构建16.63 fps）。

本轮有42条非致命编译警告（34条-Wdangling-pointer来自encoder/rdo.c，8条-Wunused-function来自common/riscv64/mc-c.c），以及1项QEMU性能观察项（RVV构建编码帧率低于C参考构建）。两者均列入附件观察项，不在缺少实机复测的情况下直接判定为openEuler适配缺陷。

**结论边界**：本结论不等同于openEuler 24.03 LTS-SP5实机适配认证、x264全功能质量结论或性能指标达标结论。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 继承特性评价

| 序号 | 特性名称 | 特性质量评估 | 备注 |
|------|----------|--------------|------|
| 1 | 上游x264 0.164.3108构建体系 | <font color=green>○</font> | 完成配置和编译（8-bit CLI与10-bit库同树构建）；有非致命警告（上游代码风格类） |
| 2 | H.264 8-bit 4:2:0编码（High/Constrained Baseline profile） | <font color=green>○</font> | 3个编码用例退出码均为0，输出可无错解码，与C参考构建解码输出一致 |
| 3 | 其他profile/分辨率/位深组合 | 未评价 | 完整上游test-suite不在本轮范围内 |

<font color=green>○</font>：表示在本次限定测试范围内结果正常。

### 4.1.2 新需求评价

| 序号 | 特性名称 | 约束依赖说明 | 遗留问题单 | 特性质量评估 | 备注 |
|------|----------|--------------|------------|--------------|------|
| 1 | RISC-V编译支持（Patch2） | RISC-V构建环境 | 无 | <font color=green>○</font> | configure识别RISCV64平台，构建及链接成功 |
| 2 | MC/像素统计/帧内预测/去块/变换量化RVV优化（Patch3～Patch36） | RVV环境 | 无 | <font color=green>○</font> | checkasm8对应分派项全部通过 |
| 3 | Zbb CABAC优化（Patch37） | Zbb扩展 | 无 | <font color=green>○</font> | 目标机含Zbb；checkasm通过 |
| 4 | RVV128 pixel/mc优化（Patch38） | VLEN=128 | 无 | <font color=green>○</font> | csrr vlenb探针确认VLEN=128；checkasm RVV128分派组11项全部通过 |
| 5 | 构建调整（Patch37/38/39中的构建修复） | 8-bit/10-bit链接 | 无 | <font color=green>○</font> | checkasm8/checkasm10均正常生成并运行 |

<font color=green>○</font>仅表示指定构建和用例范围质量结果正常；checkasm和命令行用例不能替代补丁级完整正确性、边界和异常输入测试。

## 4.2 兼容性测试结论

### 4.2.1 升级兼容性

本轮不涉及x264旧版本升级、回退、RPM替换或ABI保持验证，不输出升级兼容性结论。

### 4.2.2 南向兼容性

| 项目 | 验证结果 | 结论边界 |
|------|----------|----------|
| openEuler 24.03 LTS-SP2 / Linux 6.10.3 / riscv64 | 构建及指定用例通过 | 实际验证环境 |
| QEMU riscv-virtio，32 vCPU | 运行正常 | 不代表物理硬件结果 |
| RVV VLEN=128，CPU含V/Zbb/Zvbb/Zvbc扩展 | 环境条件确认 | 未覆盖其他VLEN、无RVV或其他RISC-V SoC |
| openEuler 24.03 LTS-SP5运行环境 | 未验证 | 源码分支为SP5，但实际OS为SP2 |

### 4.2.3 北向兼容性

本轮未开展libx264 API/ABI、下游应用链接（x264.h与.so）、语言绑定或业务软件集成测试，不输出北向兼容性结论。

## 4.3 专项测试结论

### 4.3.1 构建专项

| 阶段 | 命令/活动 | 结果 |
|------|-----------|------|
| 补丁应用 | 按spec顺序执行patch -p1 | 40/40成功，无.rej |
| 配置 | ./configure --enable-shared --system-libx264 --enable-pic | 成功；platform=RISCV64，asm=yes，bit depth=all |
| 编译 | make -j32 | 成功；0错误，42条非致命警告 |
| checkasm构建 | make -j32 checkasm | 成功，生成checkasm8/checkasm10 |
| C参考构建 | ./configure --disable-asm + make -j16 | 成功，用于一致性与性能对照 |

### 4.3.2 汇编单元验证专项（checkasm）

**通过判定**：checkasm以独立进程运行，对比RVV/RVV128汇编实现与C参考实现的输出一致性。

| 项目 | 结果 |
|------|------|
| 运行命令 | ./checkasm8（随机种子349980226）；./checkasm10（随机种子352272235） |
| 覆盖分派组 | 8-bit：RVV、RVV128；10-bit：RVV、RVV128 |
| 8-bit用例数 | 52（全部[OK]） |
| 10-bit用例数 | 1（[OK]） |
| 失败 | 0 |
| 退出码 | 0（两套程序均"All tests passed Yeah :)"） |

checkasm 8-bit覆盖的主要分派项（RVV组）：pixel sad/sad_aligned/ssd/satd/sa8d/sad_x3/sad_x4/var/var2/hadamard_ac/vsad/asd、intra satd_x3/sad_x3、ssd_nv12、ssim、sub_dct4/sub_dct8、add_idct4/add_idct8、dct4x4dc/idct4x4dc、zigzag_frame、mc luma/chroma/wpredb/weight、hpel filter、lowres init、intra pred、deblock、quant、dequant、decimate_score、coeff_last、nal escape等；RVV128组：pixel sad/ssd/satd/sa8d/sad_x3/sad_x4/var/var2/hadamard_ac/vsad/plane_copy。checkasm完整输出见附件6.2.3。

### 4.3.3 功能与性能专项

**通过判定**：指定编码用例独立执行退出码为0、无异常终止、输出码流可被ffmpeg以`-v error`无错解码。性能值仅作当前QEMU环境单次结果记录，不设数值达标阈值。样例媒体由ffmpeg lavfi在本地生成（无网络依赖）：832x480@30fps与1920x1080@24fps的testsrc2合成视频，YUV420P原始格式。

| 序号 | 测试用例 | 命令要点 | 关键输出 | 退出码 | 无错解码 | 结果 |
|------|----------|----------|----------|--------|----------|------|
| 1 | 832x480 medium全量编码 | --preset medium --crf 23 | 600帧全部编码，7.14 fps，1211.41 kb/s，High profile | 0 | 通过 | 通过 |
| 2 | 832x480 fast编码 | --preset fast --crf 28 --frames 100 | 100帧编码，6.45 fps，664.52 kb/s | 0 | 通过 | 通过 |
| 3 | 1080p ultrafast编码 | --preset ultrafast --frames 60 | 60帧编码，12.04 fps，13940.35 kb/s，Constrained Baseline | 0 | 通过 | 通过 |

### 4.3.4 编码一致性对照

x264编码含率控反馈，asm与C实现产生的码流位级内容可能不同，故一致性采用"输出码流解码后帧md5"口径；同时两构建报告的码率统计一致，表明率控行为一致。

| 对照项 | RVV构建（原生汇编） | C参考构建（--disable-asm） | 一致性 |
|--------|--------------------|---------------------------|--------|
| 832x480 medium编码输出解码帧md5（rawvideo） | 52e0530a8a2c66d21791de05141d138c | 52e0530a8a2c66d21791de05141d138c | 一致 |
| 1080p ultrafast编码输出解码帧md5（rawvideo） | 391aa10ff0f072c8c22656f37b849e9d | 391aa10ff0f072c8c22656f37b849e9d | 一致 |
| 832x480 medium报告码率 | 1211.41 kb/s | 1211.41 kb/s | 一致 |
| 1080p ultrafast报告码率 | 13940.35 kb/s | 13940.35 kb/s | 一致 |

结论：在受测编码路径上，RVV汇编分派不改变编码输出内容。

### 4.3.5 性能对照

| 指标 | RVV构建 | C参考构建 | 差异 |
|------|---------|-----------|------|
| 832x480 medium编码帧率 | 7.14 fps | 16.07 fps | -55.6% |
| 832x480 medium编码耗时（600帧） | 84.6 s | 37.3 s | +127% |
| 1080p ultrafast编码帧率 | 12.04 fps | 16.63 fps | -27.6% |

说明：

1. 上述结果与预期方向相反（RVV汇编构建慢于纯C构建），记录为P-01观察项。可能原因包括：QEMU对RVV指令翻译开销显著高于标量指令、测试环境VLEN=128下RVV128路径收益有限、部分RVV函数在QEMU解释执行下不占优。该现象需在物理RISC-V硬件上复测后再判断是否为优化缺陷。
2. 全部性能数据为QEMU环境单次结果，不代表物理实机性能。

# 5 问题单统计

本轮执行1次，不开展多轮趋势分析。统计如下：

| 类别 | 数量 | 说明 |
|------|------|------|
| 严重/主要/次要/不重要已确认功能缺陷 | 0 | 未发现导致构建失败或指定用例异常退出的缺陷 |
| 编码命令行用例失败 | 0 | 3/3退出码为0且输出无错解码 |
| checkasm失败 | 0 | 8-bit 52项、10-bit 1项全部通过 |
| 构建错误 | 0 | make及make checkasm成功 |
| 构建警告 | 42条，归为1个观察项W-01 | 34条-Wdangling-pointer、8条-Wunused-function |
| 性能观察项 | 1项P-01 | QEMU下RVV构建编码帧率低于C参考构建 |

42条构建警告明细（按类型汇总）：

| 类型 | 数量 | 位置 | 本轮影响 |
|------|------|------|----------|
| -Wdangling-pointer | 34 | encoder/rdo.c | 编译成功；上游既有代码，建议由代码维护人员关注 |
| -Wunused-function | 8 | common/riscv64/mc-c.c、common/mc.h | 编译成功；与RISC-V补丁相关，建议上游审查函数声明与分派宏的匹配 |

# 6 附件

## 6.1 附件1：遗留问题及观察项列表

### W-01：构建警告观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | W-01；未提交码云issue |
| 问题简述 | 构建过程中出现42条非致命编译警告 |
| 问题描述 | 34条-Wdangling-pointer位于encoder/rdo.c（上游既有代码）；8条-Wunused-function位于common/riscv64/mc-c.c及common/mc.h（与RISC-V汇编分派声明相关）。完整原文保存在build.log |
| 问题级别 | 观察项，未确认为功能缺陷 |
| 问题分析与对策 | rdo.c警告属上游既有代码风格问题；mc-c.c的unused-function警告与补丁分派方式相关，建议向上游/补丁作者反馈审查 |
| 规避措施 | 本轮不修改被测源码，不以屏蔽警告方式消除输出；保留完整日志供后续分析 |
| 状态 | 开放，非本轮阻塞项 |

### P-01：QEMU下RVV构建编码性能观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | P-01；未提交码云issue |
| 问题简述 | RVV构建编码帧率低于--disable-asm C参考构建 |
| 问题描述 | 832x480 medium：7.14 fps vs 16.07 fps；1080p ultrafast：12.04 fps vs 16.63 fps。两构建输出解码帧md5一致、码率一致，正确性无差异。测试平台为QEMU riscv-virtio，单次运行 |
| 问题级别 | 性能观察项，未确认为产品缺陷 |
| 问题分析与对策 | QEMU对RVV向量化指令的翻译开销通常显著高于标量指令，虚拟环境下向量路径反而可能变慢；该结果不能外推至物理硬件。建议在目标物理RISC-V硬件上进行多轮对照测试 |
| 规避措施 | 不依据本次QEMU绝对性能作实机选型或性能达标决策 |
| 状态 | 开放，待实机复测 |

## 6.2 附件2：测试记录

### 6.2.1 独立执行的测试用例

```text
x264/checkasm8                              rc=0（52项全部OK）
x264/checkasm10                             rc=0（1项OK）
x264/x264（832x480 medium全量编码）          rc=0
x264/x264（832x480 fast编码）                rc=0
x264/x264（1080p ultrafast编码）             rc=0
ffmpeg（3个输出码流无错解码验证）            rc=0
```

### 6.2.2 原始日志索引

| 测试用例 | 目标服务器日志文件 |
|----------|--------------------|
| checkasm8/checkasm10 | /home/x264-validation/test-logs/checkasm_full.log |
| 832x480 medium编码 | /home/x264-validation/test-logs/enc_832x480_medium.log |
| 832x480 fast编码 | /home/x264-validation/test-logs/enc_832x480_fast.log |
| 1080p ultrafast编码 | /home/x264-validation/test-logs/enc_1080p_ultrafast.log |
| 输出码流无错解码验证 | /home/x264-validation/test-logs/decode_verify.log |
| C参考构建编码对照 | /home/x264-validation/test-logs/enc_cref.log |
| 编码一致性md5对照 | /home/x264-validation/test-logs/consistency_md5.log |
| 补丁应用 | /home/x264-validation/logs/patch.log |
| 构建 | /home/x264-validation/logs/build.log |
| 样例生成 | /home/x264-validation/logs/gen-sample.log |

### 6.2.3 checkasm原始输出（节选）

```text
### checkasm8 (8-bit) ###
x264: using random seed 349980226
x264: RVV
 - pixel sad :           [OK]
 - pixel sad_aligned :   [OK]
 - pixel ssd :           [OK]
 - pixel satd :          [OK]
 - pixel sa8d :          [OK]
 - pixel sad_x3 :        [OK]
 - pixel sad_x4 :        [OK]
 - pixel var :           [OK]
 - pixel var2 :          [OK]
 - pixel hadamard_ac :   [OK]
 - pixel vsad :          [OK]
 - pixel asd :           [OK]
 - intra satd_x3 :       [OK]
 - intra sad_x3 :        [OK]
 - ssd_nv12 :            [OK]
 - ssim :                [OK]
 - sub_dct4 :            [OK]
 - sub_dct8 :            [OK]
 - add_idct4 :           [OK]
 - add_idct8 :           [OK]
 - dct4x4dc :            [OK]
 - idct4x4dc :           [OK]
 - zigzag_frame :        [OK]
 - mc luma :             [OK]
 - mc chroma :           [OK]
 - mc wpredb :           [OK]
 - mc weight :           [OK]
（中略，其余分派项均[OK]）
 - hpel filter :         [OK]
 - lowres init :         [OK]
 - intra pred :          [OK]
 - deblock :             [OK]
 - quant :               [OK]
 - dequant :             [OK]
 - decimate_score :      [OK]
 - coeff_last :          [OK]
 - nal escape:           [OK]
x264: RVV128
 - pixel sad :           [OK]
 - pixel ssd :           [OK]
 - pixel satd :          [OK]
 - pixel sa8d :          [OK]
 - pixel sad_x3 :        [OK]
 - pixel sad_x4 :        [OK]
 - pixel var :           [OK]
 - pixel var2 :          [OK]
 - pixel hadamard_ac :   [OK]
 - pixel vsad :          [OK]
 - plane_copy :          [OK]
x264: All tests passed Yeah :)
CHECKASM8_EXIT=0
### checkasm10 (10-bit) ###
x264: using random seed 352272235
x264: RVV
 - nal escape:           [OK]
x264: RVV128
x264: All tests passed Yeah :)
CHECKASM10_EXIT=0
```

### 6.2.4 一致性与性能原始输出

```text
# 编码一致性（同输入，输出码流解码后帧md5）
832x480 medium  RVV构建:    52e0530a8a2c66d21791de05141d138c
832x480 medium  C参考构建:  52e0530a8a2c66d21791de05141d138c   -> 一致
1080p ultrafast RVV构建:    391aa10ff0f072c8c22656f37b849e9d
1080p ultrafast C参考构建:  391aa10ff0f072c8c22656f37b849e9d   -> 一致

# 输出码流无错解码验证（ffmpeg -v error）
out_480p.mkv        DECODE_EXIT=0
out_480p_fast.mkv   DECODE_EXIT=0
out_1080p.mkv       DECODE_EXIT=0

# 性能（单次，QEMU riscv-virtio 32 vCPU）
832x480 medium   RVV构建:   600帧, 7.14 fps, 1211.41 kb/s, real 84.613s
832x480 medium   C参考构建: 600帧, 16.07 fps, 1211.41 kb/s
832x480 fast     RVV构建:   100帧, 6.45 fps, 664.52 kb/s, real 15.969s
1080p ultrafast  RVV构建:   60帧, 12.04 fps, 13940.35 kb/s, real 5.965s
1080p ultrafast  C参考构建: 60帧, 16.63 fps, 13940.35 kb/s
```

### 6.2.5 样例媒体信息

```text
test_832x480.yuv:  20s, 832x480@30fps testsrc2合成视频, YUV420P, 600帧
test_1080p.yuv:    5s, 1920x1080@24fps testsrc2合成视频, YUV420P, 120帧
生成命令见测试策略附件6.2；样例由ffmpeg lavfi本地生成，无网络依赖
```
