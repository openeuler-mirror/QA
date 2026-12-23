![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称"CC BY-SA 4.0"）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# FFmpeg 6.1.7（openEuler-24.03-LTS-SP5分支）测试策略

## 修订记录

| 日期 | 修订版本 | CR号 | 修改章节 | 修改描述 | 作者 |
|------|----------|------|----------|----------|------|
| 2026-12-04 | V1.0 | 无 | 全部 | 根据指定源码包、RISC-V适配补丁及fate/checkasm测试要求形成首版策略 | AI辅助生成 |

## 目录

1. 概述  
   1.1 版本背景  
   1.2 需求范围
2. 风险
3. 测试分层策略
4. 测试分析设计策略  
   4.1 新增feature测试设计策略  
   4.2 继承feature/组件测试设计策略  
   4.3 专项测试策略
5. 测试执行策略
6. 附件

**Keywords 关键词**：FFmpeg；openEuler；RISC-V；RVV；checkasm；fate；解码一致性

**Abstract 摘要**：本策略面向FFmpeg 6.1.7在openEuler RISC-V环境中的源码适配验证，覆盖源码版本核对、9个适配补丁应用、原生构建、checkasm汇编单元验证，以及命令行功能性用例（解码、转码、重采样、流复制、元数据解析）的执行与结果分析。测试吞吐仅作当前环境实测记录，不替代实机性能基准或全功能认证。

### 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| FFmpeg | Fast Forward MPEG | 跨平台音视频处理框架 |
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| DSP | Digital Signal Processing | 数字信号处理 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |
| HEVC | High Efficiency Video Coding | 高效视频编码 |
| DTS | Decoding Timestamp | 解码时间戳 |

# 1 概述

本策略覆盖以下测试活动：

- 核对FFmpeg源码版本、openEuler分支归档标识、源码包完整性及补丁清单。
- 按ffmpeg.spec声明的Patch0～Patch8顺序应用9个补丁（含CVE修复及RISC-V HEVC RVV优化），检查是否存在冲突或拒绝块。
- 在目标服务器上完成configure、make及make checkasm。
- 运行checkasm汇编单元测试，验证RISC-V/RVV汇编实现与C参考实现的一致性。
- 执行fate完整测试套件：在执行机上获取官方fate-suite样本集并上传至目标服务器，运行全部样本用例（约3762项），收集通过/失败统计及失败项归因。
- 执行命令行功能用例：MPEG4解码、解码+缩放、音频重采样、流复制、ffprobe元数据解析、缩放转码，收集退出码、运行时间、速度和输出一致性数据。
- 以--disable-asm的C参考构建做解码输出对照及性能对照。
- 分析构建警告、fate失败项、运行环境限制及性能观察项，形成测试报告。

本策略不覆盖全部编解码器的逐项正确性认证、API/ABI兼容性测试、升级测试、南北向兼容性认证、安全扫描、模糊测试、长期稳定性测试及实机性能达标认证。

## 1.1 版本背景

FFmpeg是业界最主流的开源多媒体框架，提供音视频的编解码、转码、混流、分流、滤镜处理等能力。本次被测对象来自openEuler社区src-openeuler/ffmpeg仓库的openEuler-24.03-LTS-SP5分支，版本为6.1.7-1，包含8个CVE/功能修复补丁和1个RISC-V HEVC RVV优化补丁。

源码信息如下：

| 项目 | 内容 |
|------|------|
| 上游项目 | <https://ffmpeg.org/releases/> |
| openEuler源码仓库 | <https://atomgit.com/src-openeuler/ffmpeg/tree/openEuler-24.03-LTS-SP5> |
| 软件版本/发布号 | 6.1.7-1 |
| 上游源码包 | ffmpeg-6.1.7.tar.xz |
| 分支归档提交标识 | 96768c20f432cad848c1d973ad6440ee3ac3e7b8 |
| 已获取源码包SHA-256 | bda602e66efa78163a8c6d3280b984f75e680d6fe4d521761fa8d72c816e2e08 |

实际执行环境为openEuler 24.03 LTS-SP2的QEMU RISC-V虚拟机，并非SP5实机环境。因此，本策略将"指定分支源码在当前SP2环境中的适配验证"和"SP5目标环境认证"严格区分。

## 1.2 需求范围

| 序号 | 需求 | 验证内容 | 通过准则 |
|------|------|----------|----------|
| 1 | 版本及源码一致性 | 核对spec、上游tar包、分支归档标识及源码包摘要 | 版本为6.1.7-1，9个补丁齐全，源码可正常解包 |
| 2 | 适配补丁应用 | 按Patch0～Patch8顺序应用 | 所有补丁退出码为0，无.rej拒绝块 |
| 3 | 原生构建 | configure、make、make checkasm | 命令成功，生成ffmpeg/ffprobe/checkasm程序；无构建错误 |
| 4 | 汇编单元验证 | 运行checkasm全部测试 | 记录通过/失败数量；失败项需归因（上游代码或openEuler补丁） |
| 5 | fate完整套件 | 执行fate全部样本用例（fate-suite约3762项） | 记录通过/失败统计；失败项逐项归因（样本缺失、环境限制或代码缺陷） |
| 6 | 命令行功能用例 | 执行6个ffmpeg/ffprobe功能用例 | 退出码为0，输出完整，无崩溃或异常报错 |
| 7 | 解码一致性对照 | RVV构建与--disable-asm C参考构建解码输出帧md5 | 输出一致视为解码正确性通过 |
| 8 | 结果记录 | 记录用例耗时、速度、对照差异及构建警告 | 数据可追溯；无预设基线的性能不作数值达标判定 |

# 2 风险

| 问题类型 | 问题描述 | 问题等级 | 应对措施 | 责任人 | 状态 |
|----------|----------|----------|----------|--------|------|
| 环境版本差异 | 源码来自SP5分支，实际操作系统为SP2，不能直接代表SP5运行环境 | 中 | 报告明确标注实际OS；如需SP5认证，在SP5环境复测 | 适配验证人员 | 已接受，SP5复测待开展 |
| 性能代表性 | 测试平台为QEMU riscv-virtio虚拟机，指令翻译和虚拟化开销可能使向量路径吞吐与实机不同 | 中 | 以退出码和输出一致性作为主要通过依据；性能仅作当前环境记录；实机复测性能 | 适配验证人员 | 已接受 |
| fate样本获取 | fate套件需要网络下载fate样本，目标机外网不可达 | 中 | 在执行机获取官方fate-suite样本并打包上传至目标服务器；个别样本缺失时单独补传并复跑对应用例 | 适配验证人员 | 已缓解 |
| 上游汇编缺陷 | checkasm可能暴露上游RVV汇编实现与C参考实现不一致（如opusdsp postfilter NaN问题） | 中 | 如实记录失败项并归因到上游代码或openEuler补丁，必要时提交上游issue | 软件维护人员 | 观察中 |
| 性能基线缺失 | 除C参考构建对照外，无同环境历史阈值或跨平台基线 | 中 | 不虚构性能指标；以--disable-asm构建做同环境对照说明 | 适配验证人员 | 已接受 |
| 服务器时钟异常 | 目标机初始日期与任务执行日期不一致，可能影响时间戳记录 | 低 | 文档采用任务执行日期；不依据文件时间戳统计测试周期 | 环境维护人员 | 已规避 |
| 构建警告 | 编译器警告可能影响后续维护或掩盖问题 | 低 | 保留警告原文，区分已确认故障与非阻塞观察项，建议后续清理 | 软件维护人员 | 观察中 |

# 3 测试分层策略

| 层级 | 测试内容 | 方法 | 输出 |
|------|----------|------|------|
| L0 源码与物料层 | 版本、归档标识、SHA-256、补丁清单 | 解包核对、摘要计算、spec审查 | 源码与补丁清单 |
| L1 适配构建层 | 补丁应用、配置、原生编译 | patch、configure、make | 补丁日志、构建日志、ffmpeg/ffprobe/checkasm程序 |
| L2 汇编单元层 | checkasm全部RVV/RVVf32/RVVi32测试 | 独立执行checkasm并记录通过/失败 | checkasm日志 |
| L3 fate套件层 | fate全部样本用例（约3762项） | make -k fate（fate-suite样本集） | 每用例.rep结果、fate日志、失败项清单 |
| L4 功能与对照层 | 命令行功能用例、C参考对照、性能记录 | 执行6个功能用例并对照解码输出 | 每用例独立日志和状态记录 |
| L5 结果分析层 | 一致性、性能、警告和环境限制 | 结果表汇总、风险分析 | 测试报告及遗留观察项 |

贡献到社区的补丁遵循"谁开发谁测试"的原则；本轮由适配验证人员执行黑盒构建与指定用例验证，不替代补丁作者提供的单元测试、正确性测试和代码评审。

# 4 测试分析设计策略

## 4.1 新增feature测试设计策略

| 序号 | Feature/补丁 | 重点 | 设计思路 | 备注 |
|------|--------------|------|----------|------|
| 1 | avformat-get_first_dts.patch | avformat新增av_stream_get_first_dts接口 | 构建通过及ffprobe/ffmpeg正常运行即视为覆盖 | Patch0 |
| 2 | backport-CVE-2024-35369.patch | CVE安全修复 | 与其他CVE补丁共同通过构建验证 | Patch1 |
| 3 | backport-CVE-2026-64831.patch | CVE安全修复 | 同上 | Patch2 |
| 4 | backport-libavcodec-riscv-add-RVV-optimized-hevc_add_res.patch | RISC-V HEVC add_residual RVV优化 | checkasm覆盖hevc_add_res.add_residual测试；无HEVC样本时以checkasm为主要验证手段 | Patch3；checkasm验证不替代完整HEVC解码正确性测试 |
| 5 | backport-CVE-2026-107675.patch | CVE安全修复 | 与其他CVE补丁共同通过构建验证 | Patch4 |
| 6 | backport-CVE-2026-13858.patch | CVE安全修复 | 同上 | Patch5 |
| 7 | fix-CVE-2026-125270.patch | CVE安全修复 | 同上 | Patch6 |
| 8 | backport-CVE-2026-125200.patch | CVE安全修复 | 同上 | Patch7 |
| 9 | CVE-2025-25473.patch | CVE安全修复 | 同上 | Patch8 |

## 4.2 继承feature/组件测试设计策略

- 对上游6.1.7继承代码采取"构建验证 + checkasm + 命令行功能用例"，不做完整fate覆盖。
- checkasm同时覆盖上游及补丁引入的全部RISC-V汇编函数（rvi/rvf/rvvi32/rvvf32分派组），失败项需归因到上游代码或openEuler补丁。
- 解码正确性以"RVV构建解码输出帧md5 == --disable-asm C参考构建输出帧md5"作为判定依据，不替代逐像素/逐样本的全量正确性验证。
- 性能以同环境C参考构建为对照，记录速度倍率差异，不预设数值门槛。
- 不开展旧版本升级、ABI/API兼容、应用集成或下游业务回归。

## 4.3 专项测试策略

### 4.3.1 安全测试

本轮不开展漏洞扫描、模糊测试、病毒扫描、权限或安全配置测试。源码包按不可信输入处理，在独立新建目录中解包和构建；不安装到系统目录，不覆盖系统已有FFmpeg库。本轮补丁集中包含8个CVE修复，其安全性验证依赖上游补丁质量审查，不在本轮黑盒测试范围内。

### 4.3.2 可靠性测试

本轮仅检查构建和指定命令行用例的短期运行可靠性：进程正常结束、退出码为0、无段错误/中止/超时、输出完整。不开展长时间压力、故障注入、内存泄漏、并发或异常输入测试。

### 4.3.3 性能测试

| 指标大项 | 指标小项 | 指标值/验收策略 | 说明 |
|----------|----------|-----------------|------|
| 构建质量 | 编译错误与警告 | 构建错误为0；警告逐项披露 | 警告不自动等同于功能故障 |
| 命令行用例 | 6个功能用例退出码 | 全部为0 | 这是本轮主要功能层面的通过准则 |
| 解码性能 | MPEG4解码速度 | 记录实测speed及耗时 | 与C参考构建对照 |
| 转码性能 | 缩放转码速度 | 记录实测speed及耗时 | 记录实际编码帧率 |
| 音频性能 | FLAC解码速度 | 记录实测speed | 与C参考构建对照 |
| 解码一致性 | 输出帧md5 | RVV构建与C参考构建一致 | 正确性对照，非性能指标 |

性能数据为程序单次输出，单位沿用ffmpeg报告的speed（实时倍率），不开展多轮统计、均值/方差分析或跨平台横向比较。

### 4.3.4 兼容性测试

| 兼容性类别 | 覆盖策略 | 结论边界 |
|------------|----------|----------|
| 操作系统兼容 | 在openEuler 24.03 LTS-SP2、Linux 6.10.3、riscv64环境原生构建运行 | 不等同于SP5认证 |
| 处理器扩展 | 核对V、Zvbc等ISA扩展；独立vsetvli探针确认VLEN=128 | 不声称覆盖其他VLEN或无RVV环境 |
| 升级兼容性 | 本轮不涉及 | 不输出升级结论 |
| 南向兼容性 | 仅QEMU riscv-virtio虚拟平台 | 不覆盖物理RISC-V开发板/服务器 |
| 北向兼容性 | 本轮不涉及库API/ABI、下游应用链接或语言绑定测试 | 不输出北向兼容结论 |

### 4.3.5 资料测试

| 手册名称 | 覆盖策略 | 中英文测试策略 |
|----------|----------|----------------|
| ffmpeg.spec | 核对版本、发布号、Source0、Patch0～Patch8及构建步骤 | 英文技术字段与源码包交叉核对 |
| README/INSTALL | 仅核对物料存在性 | 不作为用户交付文档验收 |
| 测试策略与测试报告 | 中文编写，命令、补丁名和程序名保留英文 | 保持版本、结果和限制说明一致 |

# 5 测试执行策略

## 5.1 测试计划

| 阶段 | 测试活动 | 输入 | 输出/完成条件 |
|------|----------|------|---------------|
| 环境检查 | 核对OS、内核、CPU、内存、编译工具及磁盘 | 指定服务器 | 环境记录完整，构建工具可用 |
| 源码准备 | 解包、版本核对、补丁排序 | 已上传源码包 | 独立工作目录及源码树 |
| 适配构建 | 应用9个补丁并执行构建 | 上游tar包和补丁 | patch.log、build.log、ffmpeg/ffprobe程序 |
| 汇编单元验证 | 构建并运行checkasm | 已构建checkasm程序 | checkasm日志及通过/失败统计 |
| fate样本准备 | 在执行机下载官方fate-suite并打包上传 | fate-suite.ffmpeg.org镜像 | 目标服务器上的完整fate-suite目录 |
| fate套件执行 | make -k fate运行全部样本用例 | fate-suite样本集 | 每用例.rep结果、fate日志、失败项清单 |
| 功能用例执行 | 独立运行6个命令行用例 | 已构建ffmpeg/ffprobe及本地样例媒体 | 6份日志、退出码均为0 |
| 对照与性能 | C参考构建对照、性能计时 | C参考构建及样例媒体 | md5对照记录、性能记录 |
| 结果分析 | 汇总退出码、一致性、警告和限制 | 原始日志 | 测试报告、观察项清单 |

## 5.2 测试重点

1. 严格按spec顺序应用补丁，注意CVE补丁与RISC-V补丁的先后依赖。
2. 以独立进程的退出码作为指定用例通过依据，避免仅凭日志中出现正常输出判定通过。
3. checkasm失败项必须归因：上游代码（md5与原始tar包一致）或openEuler补丁引入。
4. fate失败项必须归因：样本缺失（补传复跑）、环境限制或代码缺陷；同一根因的失败合并为一个问题项。
5. 区分构建成功、功能通过和性能达标三个概念；无基线时不作达标承诺。
6. 明确QEMU、SP2实际环境与SP5源码分支之间的结论边界。

## 5.3 入口标准

- 指定服务器可访问，磁盘和内存满足原生构建需求。
- 源码包及9个补丁完整，spec版本和补丁顺序可核对。
- gcc、make、pkg-config及patch/xz工具可用。
- 工作目录为独立新建目录，不覆盖既有源码或系统安装文件。

## 5.4 出口标准

- 9个补丁全部应用成功，无拒绝块。
- configure/make/make checkasm成功，构建错误为0。
- checkasm全部用例执行完成，失败项逐项归因披露。
- fate全部样本用例执行完成（.rep结果齐全），失败项逐项归因披露。
- 6个命令行功能用例均独立执行完成，退出码全部为0，日志完整。
- 解码一致性对照、性能对照、警告及环境信息已汇总。
- 所有构建警告和异常观察均已披露；阻塞问题为0。
- 报告明确未覆盖项，不将本轮结果扩大解释为SP5实机、全功能或性能达标认证。

# 6 附件

## 6.1 指定测试用例清单

```text
tests/checkasm/checkasm                    # 汇编单元验证（含hevc_add_res等全部RVV函数）
make -k fate SAMPLES=<fate-suite目录>      # fate完整套件（约3762项样本用例）
ffmpeg -i test_mpeg4.mp4 -f null -         # 用例1：MPEG4纯解码
ffmpeg -i test_mpeg4.mp4 -vf scale,format -f null -  # 用例2：解码+缩放+像素格式转换
ffmpeg -f lavfi -i sine -af aresample -f null -      # 用例3：音频重采样
ffmpeg -i test_mpeg4.mp4 -c copy out.mp4   # 用例4：流复制（封装/解封装）
ffprobe -show_format -show_streams         # 用例5：元数据解析
ffmpeg -i test_mpeg4.mp4 -vf scale=640:360 -c:v mpeg4  # 用例6：缩放转码（含计时）
```

## 6.2 构建与执行命令基线

```bash
# 在独立目录解包上游tar包，并按ffmpeg.spec顺序应用Patch0～Patch8
./configure --prefix=<install_dir> \
  --disable-doc --disable-ffplay --enable-pic --arch=riscv64 \
  --enable-shared --disable-static --disable-stripping
make -j32
make -j32 checkasm

# 汇编单元验证
export LD_LIBRARY_PATH=<src>/libavutil:<src>/libavcodec:<src>/libavformat:<src>/libswresample:<src>/libswscale:<src>/libavfilter:<src>/libavdevice:<src>/libpostproc
./tests/checkasm/checkasm

# fate完整套件（样本集先在执行机下载并上传至目标机；目标机外网不可达）
# 执行机: wget -r -np -nH -R "index.html*" https://fate-suite.ffmpeg.org/
# 打包上传后解压至 /home/ffmpeg-validation/fate-suite
export LD_LIBRARY_PATH=<src>/libavutil:<src>/libavcodec:<src>/libavformat:<src>/libswresample:<src>/libswscale:<src>/libavfilter:<src>/libavdevice:<src>/libpostproc
make -k -j16 fate SAMPLES=/home/ffmpeg-validation/fate-suite

# 命令行功能用例（样例媒体由lavfi本地生成，无网络依赖）
ffmpeg -f lavfi -i "testsrc2=duration=60:size=1280x720:rate=30" -f lavfi -i "sine=frequency=440:duration=60" -c:v mpeg4 -q:v 5 -c:a aac /tmp/fate-sample/test_mpeg4.mp4
./ffmpeg -y -i /tmp/fate-sample/test_mpeg4.mp4 -f null -
./ffmpeg -y -i /tmp/fate-sample/test_mpeg4.mp4 -vf "scale=320:240,format=yuv420p" -f null -
./ffmpeg -y -f lavfi -i "sine=frequency=440:duration=30" -af "aresample=48000,aformat=sample_fmts=s16" -f null -
./ffmpeg -y -i /tmp/fate-sample/test_mpeg4.mp4 -c copy /tmp/fate-sample/out_copy.mp4
./ffprobe -v quiet -show_format -show_streams /tmp/fate-sample/test_mpeg4.mp4
./ffmpeg -y -i /tmp/fate-sample/test_mpeg4.mp4 -vf scale=640:360 -c:v mpeg4 -q:v 8 -an /tmp/fate-sample/out_360p.mp4

# C参考构建对照（独立源码副本，禁用全部汇编）
./configure --disable-asm ...   # 其余参数同上
```
