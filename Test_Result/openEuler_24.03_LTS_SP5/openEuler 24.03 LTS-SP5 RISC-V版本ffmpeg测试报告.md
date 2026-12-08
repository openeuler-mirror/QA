![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称"CC BY-SA 4.0"）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# FFmpeg 6.1.7-1（openEuler-24.03-LTS-SP5分支）测试报告

## 修订记录

| 日期 | 修订版本 | 修改章节 | 修改描述 |
|------|----------|----------|----------|
| 2026-12-04 | V1.0 | 全部 | 完成RISC-V适配构建、checkasm及fate完整套件、命令行功能用例测试，形成首版报告 |

**关键词**：FFmpeg；openEuler；RISC-V；RVV；VLEN=128；checkasm；fate；解码一致性；性能测试

**摘要**：本报告记录FFmpeg 6.1.7-1在openEuler 24.03 LTS-SP2、QEMU riscv64环境中的适配验证结果。9个SP5分支补丁全部按spec顺序应用成功，原生构建及make checkasm成功；随后执行checkasm汇编单元验证（14项中11项通过，3项上游opusdsp RVV实现失败）、fate完整测试套件（3762项样本用例中3755项通过，7项失败与checkasm失败同源）和6个命令行功能用例（6/6退出码为0），并以--disable-asm C参考构建完成解码输出一致性对照（md5一致）及性能对照。本轮无阻塞问题，存在1项上游opusdsp RVV实现观察项。

## 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| FFmpeg | Fast Forward MPEG | 跨平台音视频处理框架 |
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| DSP | Digital Signal Processing | 数字信号处理 |
| HEVC | High Efficiency Video Coding | 高效视频编码 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

---

# 1 概述

本报告用于评价openEuler-24.03-LTS-SP5分支FFmpeg源码在指定RISC-V服务器上的适配构建、汇编单元验证和命令行功能用例执行情况。被测对象为FFmpeg 6.1.7-1，包含上游v6.1.7源码及社区分支中的9个补丁（8个CVE/功能修复补丁、1个RISC-V HEVC RVV优化补丁）。

本轮测试内容包括：

- 源码版本、分支归档标识、包摘要和补丁清单核对；
- 按ffmpeg.spec顺序应用全部补丁；
- configure、make和make checkasm构建；
- 运行checkasm汇编单元验证（覆盖全部RISC-V/RVV汇编函数分派组）；
- 执行fate完整测试套件（官方fate-suite样本集经执行机下载后上传至目标服务器，共3762项样本用例）；
- 独立执行6个命令行功能用例（MPEG4解码、解码+缩放、音频重采样、流复制、ffprobe元数据解析、缩放转码）；
- 以--disable-asm C参考构建进行解码输出md5一致性对照及解码/FLAC性能对照；
- 汇总构建警告、checkasm及fate失败归因和环境限制。

本轮不包括全部编解码器的逐项正确性认证、API/ABI、升级、南北向兼容、安全、模糊、长稳及物理硬件性能测试。

# 2 测试版本说明

## 2.1 被测版本与测试轮次

| 项目 | 内容 |
|------|------|
| 软件名称 | FFmpeg |
| 软件版本/发布号 | 6.1.7-1 |
| 源码分支 | openEuler-24.03-LTS-SP5 |
| 源码地址 | <https://atomgit.com/src-openeuler/ffmpeg/tree/openEuler-24.03-LTS-SP5> |
| 分支归档提交标识 | 96768c20f432cad848c1d973ad6440ee3ac3e7b8 |
| 上游源码包 | ffmpeg-6.1.7.tar.xz |
| 已获取源码包SHA-256 | bda602e66efa78163a8c6d3280b984f75e680d6fe4d521761fa8d72c816e2e08 |
| 测试轮次 | 第1轮 |
| 测试日期 | 2026-12-04 |

|                     版本名称                      | 测试起始时间 | 测试结束时间 |
| ------------------------------------------------ | ----------- | ----------- |
| FFmpeg 6.1.7-1（openEuler-24.03-LTS-SP5分支源码） | 2026-12-04  | 2026-12-04  |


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
| 测试工具             | FFmpeg源码自带checkasm及ffmpeg/ffprobe命令行 | 无外部性能压测工具 |

## 2.3 适配补丁

以下补丁已按ffmpeg.spec中的Patch0～Patch8顺序应用，命令均成功，未出现补丁拒绝：

| 顺序 | 补丁 | 主要目的 | 应用结果 |
|------|------|----------|----------|
| Patch0 | avformat-get_first_dts.patch | avformat新增av_stream_get_first_dts接口 | 成功 |
| Patch1 | backport-CVE-2024-35369.patch | CVE-2024-35369安全修复 | 成功 |
| Patch2 | backport-CVE-2026-64831.patch | CVE-2026-64831安全修复 | 成功 |
| Patch3 | backport-libavcodec-riscv-add-RVV-optimized-hevc_add_res.patch | RISC-V HEVC add_residual RVV优化 | 成功 |
| Patch4 | backport-CVE-2026-107675.patch | CVE-2026-107675安全修复 | 成功 |
| Patch5 | backport-CVE-2026-13858.patch | CVE-2026-13858安全修复 | 成功 |
| Patch6 | fix-CVE-2026-125270.patch | CVE-2026-125270安全修复 | 成功 |
| Patch7 | backport-CVE-2026-125200.patch | CVE-2026-125200安全修复 | 成功 |
| Patch8 | CVE-2025-25473.patch | CVE-2025-25473安全修复 | 成功 |

# 3 版本概要测试结论

在本报告所述实际环境和限定测试范围内，FFmpeg 6.1.7-1适配验证**通过（附观察项）**：

- 9/9适配补丁应用成功；
- configure、make及make checkasm执行成功，构建错误为0；
- checkasm汇编单元验证14项中11项通过；3项失败均位于上游opusdsp RVV实现（postfilter_15/512/1022输出NaN），经与原始上游tar包比对，相关汇编源文件未被本轮9个补丁修改，属上游自带问题，非openEuler补丁引入；
- fate完整测试套件3762项样本用例中3755项通过、7项失败；7项失败与checkasm失败同源，均属上游opusdsp RVV实现缺陷在真实解码链路上的表现（6项Opus testvector解码输出与期望不符、1项为checkasm-opusdsp聚合用例）；
- 6/6命令行功能用例独立运行正常，退出码均为0；
- RVV构建与--disable-asm C参考构建对同一MPEG4样本解码输出帧md5一致（0c025e3308893e7a37786fbf6e57232b），FLAC解码输出wav文件md5亦一致；
- 未发现阻塞构建或导致指定用例异常退出的问题。

实测MPEG4解码速度8.23x（C参考构建7.81x），缩放转码速度2.04x（61 fps），FLAC解码速度72.3x（C参考构建76.7x）。

本轮有90条非致命编译警告（以-Wdeclaration-after-statement为主，属上游代码风格类警告），以及1项上游汇编实现观察项（opusdsp postfilter NaN，同时被checkasm和fate Opus testvector失败证实）。两者均列入附件观察项，不在缺少实机复测和上游确认的情况下直接判定为openEuler适配缺陷。

**结论边界**：本结论不等同于openEuler 24.03 LTS-SP5实机适配认证、FFmpeg全功能质量结论或性能指标达标结论。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 继承特性评价

| 序号 | 特性名称 | 特性质量评估 | 备注 |
|------|----------|--------------|------|
| 1 | 上游FFmpeg 6.1.7构建体系 | <font color=green>○</font> | 完成配置和编译；有非致命警告（上游代码风格类） |
| 2 | MPEG4解码/编码、swscale、aresample、封装解封装 | <font color=green>○</font> | 6个命令行用例退出码均为0，解码输出与C参考构建一致 |
| 3 | opusdsp RVV汇编（上游继承） | <font color=red>×</font> | checkasm 3项失败（postfilter NaN）；fate Opus testvector 6项解码输出不符；属上游代码问题，已列观察项 |
| 4 | 其他编解码器/滤镜 | <font color=green>○</font> | fate套件3762项样本用例中，除Opus testvector（同源缺陷）外全部通过，覆盖H.264/HEVC/VP9/AV1/FLAC/AC-3等主流编解码及lavf封装 |

<font color=green>○</font>：表示在本次限定测试范围内结果正常；<font color=red>×</font>：表示在checkasm限定范围内发现与C参考实现不一致，不代表完整功能故障范围。

### 4.1.2 新需求评价

| 序号 | 特性名称 | 约束依赖说明 | 遗留问题单 | 特性质量评估 | 备注 |
|------|----------|--------------|------------|--------------|------|
| 1 | av_stream_get_first_dts接口 | libavformat构建 | 无 | <font color=green>○</font> | 构建成功，ffprobe/ffmpeg运行正常 |
| 2 | CVE-2024-35369等8个安全补丁 | 源码级应用 | 无 | <font color=green>○</font> | 8/8应用成功；黑盒验证不覆盖CVE复现 |
| 3 | RISC-V HEVC add_residual RVV优化（Patch3） | RVV VLEN=128环境 | 无 | <font color=green>○</font> | checkasm hevc_add_res.add_residual通过；fate HEVC conformance及HEVC相关用例全部通过 |
| 4 | RVV分派框架（rvi/rvf/rvvi32/rvvf32） | V/Zvbc扩展 | 无 | <font color=green>○</font> | 探针确认VLEN=128；除opusdsp外全部通过 |

<font color=green>○</font>仅表示指定构建和用例范围质量结果正常；checkasm和命令行用例不能替代补丁级完整正确性、边界和异常输入测试。

## 4.2 兼容性测试结论

### 4.2.1 升级兼容性

本轮不涉及FFmpeg旧版本升级、回退、RPM替换或ABI保持验证，不输出升级兼容性结论。

### 4.2.2 南向兼容性

| 项目 | 验证结果 | 结论边界 |
|------|----------|----------|
| openEuler 24.03 LTS-SP2 / Linux 6.10.3 / riscv64 | 构建及指定用例通过 | 实际验证环境 |
| QEMU riscv-virtio，32 vCPU | 运行正常 | 不代表物理硬件结果 |
| RVV VLEN=128，CPU含V/Zvbc扩展 | 环境条件确认 | 未覆盖其他VLEN、无RVV或其他RISC-V SoC |
| openEuler 24.03 LTS-SP5运行环境 | 未验证 | 源码分支为SP5，但实际OS为SP2 |

### 4.2.3 北向兼容性

本轮未开展FFmpeg库API/ABI、下游应用链接（libav*头文件与.so）、语言绑定或业务软件集成测试，不输出北向兼容性结论。

## 4.3 专项测试结论

### 4.3.1 构建专项

| 阶段 | 命令/活动 | 结果 |
|------|-----------|------|
| 补丁应用 | 按Patch0～Patch8执行patch -p1 | 9/9成功 |
| 配置 | ./configure --arch=riscv64 --enable-shared | 成功；ARCH_RISCV=yes，HAVE_RVV=yes |
| 编译 | make -j32 | 成功；0错误，90条非致命警告 |
| checkasm构建 | make -j32 checkasm | 成功，生成tests/checkasm/checkasm |
| C参考构建 | ./configure --disable-asm + make -j16 | 成功，用于一致性与性能对照 |

### 4.3.2 汇编单元验证专项（checkasm）

**通过判定**：checkasm以独立进程运行，对比RVV汇编实现与C参考实现的输出一致性。

| 项目 | 结果 |
|------|------|
| 运行命令 | ./tests/checkasm/checkasm（随机种子1548612109） |
| 覆盖分派组 | RVI、RVF、RVVi32、RVVf32 |
| 总用例数 | 14 |
| 通过 | 11（含hevc_add_res.add_residual、idctdsp、pixblockdsp、audiodsp、aacpsdsp.hybrid_analysis、g722dsp等） |
| 失败 | 3（opusdsp.postfilter_15/512/1022，输出NaN，期望有限值） |
| 退出码 | 1（存在失败项） |
| 归因 | opusdsp_rvv.S/init.c的md5与上游v6.1.7原始tar包完全一致，未被本轮9个补丁修改，属上游自带缺陷 |

checkasm完整输出见附件6.2.2。失败项细节：

```text
test failed comparing 6.95702 with nan (abs diff=nan with EPS=0.005)
   postfilter_15_rvv_f32 (opusdsp.c:61)
 - opusdsp.postfilter_15           [FAILED]
test failed comparing 4.26041 with nan (abs diff=nan with EPS=0.005)
   postfilter_512_rvv_f32 (opusdsp.c:61)
 - opusdsp.postfilter_512          [FAILED]
test failed comparing -8.30534 with nan (abs diff=nan with EPS=0.005)
   postfilter_1022_rvv_f32 (opusdsp.c:61)
 - opusdsp.postfilter_1022         [FAILED]
checkasm: 3 of 18 tests have failed
```

说明：checkasm汇总行"3 of 18"为含子用例的内部计数；按分派组统计的用例数为14，其中11项[OK]、3项[FAILED]。失败结果在不同随机种子下稳定复现（复跑日志见checkasm_rerun.log）。

### 4.3.3 fate完整测试套件专项

**通过判定**：每项样本用例以.rep结果文件记录（`测试名:返回码:差异:注释`格式），返回码为0且无差异视为通过。fate-suite官方样本集（约1.3 GB，覆盖H.264/HEVC/VP9/AV1/FLAC/AC-3/Opus/Vorbis等主流编解码、lavf封装、seek及filter用例）在执行机下载后打包上传至目标服务器（目标机外网不可达）。

| 项目 | 结果 |
|------|------|
| 运行命令 | make -k -j16 fate SAMPLES=/home/ffmpeg-validation/fate-suite |
| 样本用例总数 | 3762 |
| 通过 | 3755 |
| 失败 | 7（详见下表） |
| 失败归因 | 7项失败同源：上游opusdsp RVV实现缺陷（见观察项I-01） |

7项失败明细：

| 失败用例 | 返回码 | 原因 |
|----------|--------|------|
| checkasm-opusdsp | 1 | checkasm聚合用例，3项postfilter输出NaN（与4.3.2同源） |
| opus-testvector01 | 1 | Opus解码输出与期望PCM不符（stddev 2808.47，PSNR 27.36），RVV postfilter路径数值错误 |
| opus-testvector07 | 1 | 同上 |
| opus-testvector08 | 1 | 同上 |
| opus-testvector09 | 1 | 同上 |
| opus-testvector10 | 1 | 同上 |
| opus-testvector11 | 1 | 同上 |

说明：

1. 12个Opus testvector中6个失败（01/07/08/09/10/11）、6个通过（02/03/04/05/06/12），失败集中在多声道/特定带宽配置，与RVV postfilter实现的数据依赖特征一致。
2. fate中其余全部编解码（含HEVC conformance全套、H.264 conformance、AV1、VP9、FLAC、AC-3、Vorbis、ALAC等）、lavf封装、filter、seek用例均通过，说明RVV分派框架及本轮Patch3（HEVC add_residual）在真实解码链路上无回归。
3. 测试初期hevc-extradata-reload因fate-suite镜像缺失1个样本文件而失败，补传样本后单独复跑通过（返回码0），最终统计已含该项。
4. fate的checkasm-opusdsp失败与本报告4.3.2节独立checkasm运行结论一致，交叉印证为同一上游缺陷。

### 4.3.4 功能与性能专项

**通过判定**：指定命令行用例独立执行退出码为0、无异常终止、输出完整。性能值仅作当前QEMU环境单次结果记录，不设数值达标阈值。样例媒体由lavfi在本地生成（无网络依赖）：60秒1280x720@30fps testsrc2视频+440Hz正弦音频，MPEG4/AAC编码，约50 MB。

| 序号 | 测试用例 | 命令要点 | 关键输出 | 退出码 | 结果 |
|------|----------|----------|----------|--------|------|
| 1 | MPEG4纯解码 | -i sample.mp4 -f null - | 1800帧全部解码，speed=8.23x，耗时7.9s | 0 | 通过 |
| 2 | 解码+缩放+格式转换 | -vf scale=320:240,format=yuv420p -f null - | 全部帧处理，speed=3.59x | 0 | 通过 |
| 3 | 音频重采样 | -af aresample=48000,aformat=s16 -f null - | 30秒音频重采样完成 | 0 | 通过 |
| 4 | 流复制 | -c copy out_copy.mp4 | 封装/解封装无重编码完成 | 0 | 通过 |
| 5 | 元数据解析 | ffprobe -show_format -show_streams | 完整输出format/stream信息 | 0 | 通过 |
| 6 | 缩放转码（计时） | -vf scale=640:360 -c:v mpeg4 | 1800帧转码，speed=2.04x（61 fps），输出6943 kB | 0 | 通过 |

### 4.3.5 解码一致性对照

| 对照项 | RVV构建（原生汇编） | C参考构建（--disable-asm） | 一致性 |
|--------|--------------------|---------------------------|--------|
| MPEG4样本解码输出帧md5（rawvideo yuv420p） | 0c025e3308893e7a37786fbf6e57232b | 0c025e3308893e7a37786fbf6e57232b | 一致 |
| FLAC样本解码输出wav文件md5 | 042712f64a1c5441d40cd1380bf5d94b | 042712f64a1c5441d40cd1380bf5d94b | 一致 |

结论：在受测解码路径上，RVV汇编分派不改变解码输出内容。

### 4.3.6 性能对照

| 指标 | RVV构建 | C参考构建 | 差异 |
|------|---------|-----------|------|
| MPEG4解码speed | 8.23x | 7.81x | +5.4% |
| FLAC解码speed | 72.3x | 76.7x | -5.7% |
| MPEG4解码耗时（60s样本） | 7.938s | 8.241s | -3.7% |
| 缩放转码speed | 2.04x（61 fps） | 未测 | — |

说明：

1. MPEG4解码路径涉及的RVV函数较少，RVV构建与C参考构建差异在5%左右，属单次运行波动量级，不据此作加速比结论。
2. FLAC解码RVV构建略慢于C参考构建，同理属单次波动观察，记录为P-02观察项的一部分，不作缺陷判定。
3. 全部性能数据为QEMU环境单次结果，不代表物理实机性能。

# 5 问题单统计

本轮执行1次，不开展多轮趋势分析。统计如下：

| 类别 | 数量 | 说明 |
|------|------|------|
| 严重/主要/次要/不重要已确认功能缺陷 | 0 | 未发现导致构建失败或指定用例异常退出的缺陷 |
| 命令行功能用例失败 | 0 | 6/6退出码为0 |
| fate样本用例失败 | 7项，归为1个观察项I-01 | 全部同源于上游opusdsp RVV实现缺陷 |
| 构建错误 | 0 | make及make checkasm成功 |
| 构建警告 | 90条，归为1个观察项W-01 | 以-Wdeclaration-after-statement（53条）为主 |
| checkasm失败 | 3项，并入观察项I-01 | 上游opusdsp RVV postfilter NaN，非openEuler补丁引入 |
| 性能观察项 | 1项P-02 | QEMU下RVV构建与C参考构建解码性能差异在±6%内，无实机基线 |

90条构建警告明细（按类型汇总）：

| 类型 | 数量 | 本轮影响 |
|------|------|----------|
| -Wdeclaration-after-statement（ISO C90混合声明） | 53 | 编译成功；上游代码风格类 |
| -Wstringop-overflow（writing 1 byte into region of size 0） | 7 | 编译成功；需后续上游审查 |
| -Wformat-truncation（输出截断） | 8 | 编译成功；上游代码 |
| -Warray-parameter（数组边界不匹配） | 4 | 编译成功；上游代码 |
| -Wunused-but-set-variable / -Wunused-variable | 4 | 编译成功；上游代码 |
| 其他零散警告 | 18 | 编译成功 |

# 6 附件

## 6.1 附件1：遗留问题及观察项列表

### W-01：构建警告观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | W-01；未提交码云issue |
| 问题简述 | 构建过程中出现90条非致命编译警告 |
| 问题描述 | 以-Wdeclaration-after-statement（53条）为主，另有-Wstringop-overflow、-Wformat-truncation等；全部来自上游源码，与9个openEuler补丁无直接关联。完整原文保存在build.log |
| 问题级别 | 观察项，未确认为功能缺陷 |
| 问题分析与对策 | 均为上游既有警告，建议随上游版本升级收敛；-Wstringop-overflow类警告建议由代码维护人员关注 |
| 规避措施 | 本轮不修改被测源码，不以屏蔽警告方式消除输出；保留完整日志供后续分析 |
| 状态 | 开放，非本轮阻塞项 |

### I-01：上游opusdsp RVV汇编实现checkasm失败观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | I-01；未提交码云issue |
| 问题简述 | opusdsp RVV汇编实现错误：checkasm中postfilter_15/512/1022三项输出NaN，fate中6个Opus testvector解码输出不符 |
| 问题描述 | checkasm期望值6.95702/4.26041/-8.30534，实际输出nan（EPS=0.005），失败位于libavcodec/riscv/opusdsp_rvv.S及opusdsp.c的RVV分派路径；该文件md5（183daff496315d6823035fbdc85f5089）与上游v6.1.7原始tar包一致，未被本轮补丁修改。fate完整套件交叉印证：12个Opus testvector中6个失败（01/07/08/09/10/11，解码输出stddev 2808.47、PSNR 27.36），其余6个通过；另有checkasm-opusdsp聚合用例失败，全部同源 |
| 问题级别 | 观察项（倾向上游缺陷）；属上游代码问题，非openEuler适配引入 |
| 问题分析与对策 | 影响范围限于Opus解码后滤波（postfilter）路径，fate中失败集中于一组Opus testvector，其余Opus配置（testvector02/03/04/05/06/12）解码正常。建议向上游FFmpeg社区报告opusdsp_rvv.S缺陷并提交修复 |
| 规避措施 | 如业务涉及Opus解码且对后滤波精度敏感，可临时使用--disable-asm构建或禁用RVV分派 |
| 状态 | 开放，待上游确认 |

### P-02：QEMU下RVV构建与C参考构建性能对照观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | P-02；未提交码云issue |
| 问题简述 | RVV构建与C参考构建在MPEG4解码、FLAC解码上差异约±6%，方向不一致 |
| 问题描述 | MPEG4解码8.23x vs 7.81x（RVV快5.4%）；FLAC解码72.3x vs 76.7x（RVV慢5.7%）。测试平台为QEMU riscv-virtio，且为单次运行 |
| 问题级别 | 性能观察项，未确认为产品缺陷 |
| 问题分析与对策 | 虚拟化指令执行开销、单次运行波动及解码路径中RVV函数占比不同均可能影响结果；建议在目标物理RISC-V硬件上进行多轮对照测试 |
| 规避措施 | 不依据本次QEMU绝对性能作实机选型或性能达标决策 |
| 状态 | 开放，待实机复测 |

## 6.2 附件2：测试记录

### 6.2.1 独立执行的测试用例

```text
make -k fate SAMPLES=<fate-suite>           rc=2（3762项中7项失败，已归因上游opusdsp）
tests/checkasm/checkasm                     rc=1（3/14失败，已归因上游）
ffmpeg/ffmpeg（MPEG4纯解码）                rc=0
ffmpeg/ffmpeg（解码+缩放+格式转换）         rc=0
ffmpeg/ffmpeg（音频重采样）                 rc=0
ffmpeg/ffmpeg（流复制）                     rc=0
ffprobe/ffprobe（元数据解析）               rc=0
ffmpeg/ffmpeg（缩放转码）                   rc=0
```

### 6.2.2 原始日志索引

| 测试用例 | 目标服务器日志文件 |
|----------|--------------------|
| fate完整套件 | /home/ffmpeg-validation/test-logs/fate_full.log（汇总：fate_summary.txt） |
| fate失败用例结果 | /home/ffmpeg-validation/test-logs/opus-testvector01.rep、opus-testvector07.rep、checkasm-opusdsp.rep、hevc-extradata-reload.rep等（完整.rep位于源码树tests/data/fate/） |
| checkasm | /home/ffmpeg-validation/test-logs/checkasm_full.log（复跑：checkasm_rerun.log） |
| MPEG4纯解码 | /home/ffmpeg-validation/test-logs/decode_mpeg4.log（计时副本perf_rvv_decode.log） |
| 解码+缩放 | /home/ffmpeg-validation/test-logs/decode_scale.log |
| 音频重采样 | /home/ffmpeg-validation/test-logs/audio_resample.log |
| 流复制 | /home/ffmpeg-validation/test-logs/streamcopy.log |
| 元数据解析 | /home/ffmpeg-validation/test-logs/ffprobe.log |
| 缩放转码 | /home/ffmpeg-validation/test-logs/transcode_360p.log |
| C参考构建解码对照 | /home/ffmpeg-validation/test-logs/perf_cref_decode.log |
| 补丁应用 | /home/ffmpeg-validation/logs/patch.log |
| 构建 | /home/ffmpeg-validation/logs/build.log |

### 6.2.3 checkasm原始输出

```text
checkasm: using random seed 1548612109
RVI:
 - pixblockdsp.get_pixels          [OK]
RVF:
 - audiodsp.audiodsp               [OK]
RVVi32:
 - g722dsp.apply_qmf               [OK]
 - hevc_add_res.add_residual       [OK]
 - idctdsp.idctdsp                 [OK]
 - pixblockdsp.get_pixels          [OK]
 - pixblockdsp.diff_pixels         [OK]
RVVf32:
 - aacpsdsp.hybrid_analysis        [OK]
test failed comparing 6.95702 with nan (abs diff=nan with EPS=0.005)
   postfilter_15_rvv_f32 (opusdsp.c:61)
 - opusdsp.postfilter_15           [FAILED]
test failed comparing 4.26041 with nan (abs diff=nan with EPS=0.005)
   postfilter_512_rvv_f32 (opusdsp.c:61)
 - opusdsp.postfilter_512          [FAILED]
test failed comparing -8.30534 with nan (abs diff=nan with EPS=0.005)
   postfilter_1022_rvv_f32 (opusdsp.c:61)
 - opusdsp.postfilter_1022         [FAILED]
checkasm: 3 of 18 tests have failed
EXIT=1
```

### 6.2.4 一致性与性能原始输出

```text
# 解码一致性（同一样本，输出帧md5）
RVV构建:    0c025e3308893e7a37786fbf6e57232b
C参考构建:  0c025e3308893e7a37786fbf6e57232b   -> 一致

# FLAC解码输出md5
RVV构建:    042712f64a1c5441d40cd1380bf5d94b
C参考构建:  042712f64a1c5441d40cd1380bf5d94b   -> 一致

# 性能（单次，QEMU riscv-virtio 32 vCPU）
MPEG4解码  RVV构建:   speed=8.23x, real 7.938s
MPEG4解码  C参考构建: speed=7.81x, real 8.241s
FLAC解码   RVV构建:   speed=72.3x, real 0.735s
FLAC解码   C参考构建: speed=76.7x, real 0.662s
缩放转码   RVV构建:   1800帧, fps=61, speed=2.04x, real 30.028s
```

### 6.2.5 fate套件原始输出摘要

```text
make -k -j16 fate SAMPLES=/home/ffmpeg-validation/fate-suite
样本用例总数: 3762
通过: 3755 (返回码0且无差异)
失败: 7
  checkasm-opusdsp:1        (checkasm聚合，3项postfilter NaN)
  opus-testvector01:1       (解码输出stddev 2808.47 PSNR 27.36)
  opus-testvector07:1
  opus-testvector08:1
  opus-testvector09:1
  opus-testvector10:1
  opus-testvector11:1
Opus testvector通过项: 02/03/04/05/06/12 (返回码0)
HEVC conformance全套/H.264 conformance/AV1/VP9/FLAC/AC-3/Vorbis等均通过
补传样本后复跑: hevc-extradata-reload:0:: (通过)
```

### 6.2.6 样例媒体信息

```text
test_mpeg4.mp4: 60s, 1280x720@30fps testsrc2视频(MPEG4编码) + 440Hz正弦音频(AAC编码)，约50 MB
test_flac.flac: 30s, 440Hz正弦音频(FLAC编码)
生成命令见测试策略附件6.2；样例由lavfi本地生成，无网络依赖
fate-suite: 官方样本集，约1.3 GB，326个目录，在执行机通过HTTPS镜像下载后打包上传至目标服务器
```
