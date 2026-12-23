![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称"CC BY-SA 4.0"）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# x264 0.164-38（openEuler-24.03-LTS-SP5分支）测试策略

## 修订记录

| 日期 | 修订版本 | CR号 | 修改章节 | 修改描述 | 作者 |
|------|----------|------|----------|----------|------|
| 2026-12-04 | V1.0 | 无 | 全部 | 根据指定源码包、RISC-V适配补丁及checkasm/编码测试要求形成首版策略 | AI辅助生成 |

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

**Keywords 关键词**：x264；openEuler；RISC-V；RVV；VLEN=128；checkasm；编码一致性；性能测试

**Abstract 摘要**：本策略面向x264 0.164-38在openEuler RISC-V环境中的源码适配验证，覆盖源码版本核对、40个补丁应用、原生构建、checkasm汇编单元验证（8-bit与10-bit双位深），以及3个H.264编码命令行用例的执行与结果分析。测试吞吐仅作当前环境实测记录，不替代实机性能基准或全功能认证。

### 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| SAD | Sum of Absolute Differences | 绝对差之和 |
| SATD | Sum of Absolute Transformed Differences | 绝对变换差之和 |
| CABAC | Context-based Adaptive Binary Arithmetic Coding | 基于上下文的自适应二进制算术编码 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

# 1 概述

本策略覆盖以下测试活动：

- 核对x264源码版本、openEuler分支归档标识、源码包完整性及补丁清单。
- 按x264.spec声明的Patch0、Patch1、Patch11、Patch2～Patch10、Patch12～Patch39顺序应用全部40个补丁（含3个通用补丁和37个RISC-V RVV/Zbb优化补丁），检查是否存在冲突或拒绝块。
- 在目标服务器上完成configure、make及make checkasm。
- 运行checkasm汇编单元测试（8-bit与10-bit两套程序），验证RISC-V/RVV汇编实现与C参考实现的一致性。
- 执行3个编码命令行用例：832x480 medium全量编码、832x480 fast短片段编码、1920x1080 ultrafast编码，收集退出码、帧率、耗时和输出码率数据。
- 以--disable-asm的C参考构建做同输入编码对照，比较编码输出解码后帧md5及编码速度。
- 分析构建警告、checkasm结果、运行环境限制及性能观察项，形成测试报告。

本策略不覆盖完整上游test-suite、全部profile/分辨率组合、API/ABI兼容性测试、升级测试、南北向兼容性认证、安全扫描、模糊测试、长期稳定性测试及实机性能达标认证。测试样例由ffmpeg lavfi本地生成（无网络依赖），仅覆盖H.264 8-bit 4:2:0编码主路径，不扩大结论。

## 1.1 版本背景

x264是最主流的开源H.264/AVC视频编码器。本次被测对象来自openEuler社区src-openeuler/x264仓库的openEuler-24.03-LTS-SP5分支，版本为0.164-38.20231001git31e19f92_bootstrap，包含上游0.164.3108快照源码及社区分支中大量RISC-V RVV/Zbb汇编优化补丁。

源码信息如下：

| 项目 | 内容 |
|------|------|
| 上游项目 | <https://www.videolan.org/developers/x264.html> |
| openEuler源码仓库 | <https://atomgit.com/src-openeuler/x264/tree/openEuler-24.03-LTS-SP5> |
| 软件版本/发布号 | 0.164-38.20231001git31e19f92_bootstrap |
| 上游源码包 | x264-0.164-20231001git31e19f92.tar.bz2 |
| 分支归档提交标识 | 73835edf07d8efbd4b1bbf45f2569ab80327ac21 |
| 已获取源码包SHA-256 | ad5e1c79cb19f2f989bec1ed924122cd43783a5c515f017b558976202affe5f7 |

实际执行环境为openEuler 24.03 LTS-SP2的QEMU RISC-V虚拟机，并非SP5实机环境。因此，本策略将"指定分支源码在当前SP2环境中的适配验证"和"SP5目标环境认证"严格区分。

## 1.2 需求范围

| 序号 | 需求 | 验证内容 | 通过准则 |
|------|------|----------|----------|
| 1 | 版本及源码一致性 | 核对spec、上游tar包、分支归档标识及源码包摘要 | 版本为0.164-38，40个补丁齐全，源码可正常解包 |
| 2 | 适配补丁应用 | 按spec顺序应用Patch0～Patch39 | 所有补丁退出码为0，无.rej拒绝块 |
| 3 | 原生构建 | configure、make、make checkasm | 命令成功，生成x264/libx264.so/checkasm8/checkasm10程序；无构建错误 |
| 4 | 汇编单元验证 | 运行checkasm8与checkasm10全部测试 | 记录通过/失败数量；失败项需归因（上游代码或openEuler补丁） |
| 5 | 编码命令行用例 | 执行3个x264编码用例 | 退出码为0，输出流可被独立解码器无错解码，无崩溃或异常报错 |
| 6 | 编码一致性对照 | RVV构建与--disable-asm C参考构建对同一输入编码，解码输出帧md5 | 输出一致视为编码正确性通过 |
| 7 | 结果记录 | 记录用例耗时、编码帧率、对照差异及构建警告 | 数据可追溯；无预设基线的性能不作数值达标判定 |

# 2 风险

| 问题类型 | 问题描述 | 问题等级 | 应对措施 | 责任人 | 状态 |
|----------|----------|----------|----------|--------|------|
| 环境版本差异 | 源码来自SP5分支，实际操作系统为SP2，不能直接代表SP5运行环境 | 中 | 报告明确标注实际OS；如需SP5认证，在SP5环境复测 | 适配验证人员 | 已接受，SP5复测待开展 |
| 性能代表性 | 测试平台为QEMU riscv-virtio虚拟机，指令翻译和虚拟化开销可能使向量路径吞吐与实机不同 | 中 | 以退出码和输出一致性作为主要通过依据；性能仅作当前环境记录；实机复测性能 | 适配验证人员 | 已接受 |
| 汇编正确性风险 | 本分支包含38个RISC-V汇编优化补丁，checkasm可能暴露汇编实现与C参考实现不一致 | 中 | 如实记录checkasm结果并归因到上游代码或openEuler补丁，必要时提交issue | 软件维护人员 | 观察中 |
| 样例覆盖局限 | 测试样例为lavfi合成视频，不代表真实拍摄素材的编码统计特性 | 中 | 用例覆盖不同分辨率与preset；样例局限性在报告结论边界中说明 | 适配验证人员 | 已接受 |
| 编码一致性口径 | x264编码含率控反馈，asm与C实现位级码流可能不同，不能直接比较容器md5 | 中 | 以"两构建编码输出的解码帧md5"为一致性判定依据；同时记录码流统计差异 | 适配验证人员 | 已接受 |
| 性能基线缺失 | 除C参考构建对照外，无同环境历史阈值或跨平台基线 | 中 | 不虚构性能指标；以--disable-asm构建做同环境对照说明 | 适配验证人员 | 已接受 |
| 服务器时钟异常 | 目标机初始日期与任务执行日期不一致，可能影响时间戳记录 | 低 | 文档采用任务执行日期；不依据文件时间戳统计测试周期 | 环境维护人员 | 已规避 |
| 构建警告 | 编译器警告可能影响后续维护或掩盖问题 | 低 | 保留警告原文，区分已确认故障与非阻塞观察项，建议后续清理 | 软件维护人员 | 观察中 |

# 3 测试分层策略

| 层级 | 测试内容 | 方法 | 输出 |
|------|----------|------|------|
| L0 源码与物料层 | 版本、归档标识、SHA-256、补丁清单 | 解包核对、摘要计算、spec审查 | 源码与补丁清单 |
| L1 适配构建层 | 补丁应用、配置、原生编译 | patch、configure、make | 补丁日志、构建日志、x264/libx264.so/checkasm程序 |
| L2 汇编单元层 | checkasm8/checkasm10全部RVV/RVV128/Zbb测试 | 独立执行checkasm并记录通过/失败 | checkasm日志 |
| L3 功能与对照层 | 编码命令行用例、C参考对照、性能记录 | 执行3个编码用例并对照解码输出md5 | 每用例独立日志和状态记录 |
| L4 结果分析层 | 一致性、性能、警告和环境限制 | 结果表汇总、风险分析 | 测试报告及遗留观察项 |

贡献到社区的补丁遵循"谁开发谁测试"的原则；本轮由适配验证人员执行黑盒构建与指定用例验证，不替代补丁作者提供的单元测试、正确性测试和代码评审。

# 4 测试分析设计策略

## 4.1 新增feature测试设计策略

本分支的RISC-V补丁数量较多（38个），按功能域归组设计验证思路，checkasm作为主要汇编验证手段：

| 序号 | Feature/补丁组 | 重点 | 设计思路 | 备注 |
|------|--------------|------|----------|------|
| 1 | Patch0/1/11（nover、10b、opencl） | 版本号、10-bit构建、OpenCL接入 | 构建验证及checkasm10覆盖 | 通用补丁 |
| 2 | Patch2（riscv64编译支持） | RISC-V构建接入 | 构建通过、x264可执行即覆盖 | 补丁链基础 |
| 3 | Patch3～Patch10（MC/帧初始化/色度/hpel） | 运动补偿类RVV优化 | checkasm8覆盖mc luma/chroma/wpredb/weight/hpel filter/lowres init等分派项 | RVV |
| 4 | Patch12～Patch19（nal_escape/SAD/SSD/VAR/SATD等像素统计） | 像素统计类RVV优化 | checkasm8覆盖pixel sad/ssd/satd/sa8d/sad_x3/x4/var/var2/hadamard_ac/vsad/asd、nal escape | RVV |
| 5 | Patch20～Patch26（intra prediction） | 帧内预测类RVV优化 | checkasm8覆盖intra satd_x3/sad_x3、intra pred分派项 | RVV |
| 6 | Patch27～Patch29（deblock） | 去块滤波RVV优化 | checkasm8覆盖deblock分派项 | RVV |
| 7 | Patch30～Patch36（dct/quant/zigzag/coeff_last/decimate） | 变换量化类RVV优化 | checkasm8覆盖sub_dct4/8、add_idct4/8、dct4x4dc、idct4x4dc、zigzag_frame、quant、dequant、coeff_last、decimate_score | RVV |
| 8 | Patch35（Zbb CABAC） | Zbb位操作CABAC优化 | checkasm8覆盖cabac相关分派；目标机含Zbb扩展 | Zbb |
| 9 | Patch36（RVV128 pixel/mc） | VLEN=128专用pixel/mc优化 | checkasm8覆盖RVV128分派组全部子项；目标机VLEN=128 | RVV128 |
| 10 | Patch37/38/39（构建调整） | cpu-a.S构建方式、x264_get_vlenb重复定义修复 | 构建通过、8-bit/10-bit均正常链接 | 修复类 |

## 4.2 继承feature/组件测试设计策略

- 对上游0.164.3108继承代码采取"构建验证 + checkasm + 编码命令行用例"，不做完整上游test-suite覆盖。
- checkasm同时覆盖上游及补丁引入的全部RISC-V汇编函数（RVV、RVV128分派组，8-bit与10-bit两套），失败项需归因到上游代码或openEuler补丁。
- 编码正确性以"RVV构建编码输出的解码帧md5 == --disable-asm C参考构建输出的解码帧md5"作为判定依据，同时要求输出码流可被第三方解码器（ffmpeg）无错解码；不替代逐像素的全量正确性验证。
- 性能以同环境C参考构建为对照，记录编码帧率差异，不预设数值门槛。
- 不开展旧版本升级、ABI/API兼容、应用集成或下游业务回归。

## 4.3 专项测试策略

### 4.3.1 安全测试

本轮不开展漏洞扫描、模糊测试、病毒扫描、权限或安全配置测试。源码包按不可信输入处理，在独立新建目录中解包和构建；不安装到系统目录，不覆盖系统已有x264库。本轮补丁集中不含CVE修复，汇编补丁的内存安全依赖checkasm和用例的黑盒观察。

### 4.3.2 可靠性测试

本轮仅检查构建和指定编码用例的短期运行可靠性：进程正常结束、退出码为0、无段错误/中止/超时、输出完整。不开展长时间压力、故障注入、内存泄漏、并发或异常输入测试。

### 4.3.3 性能测试

| 指标大项 | 指标小项 | 指标值/验收策略 | 说明 |
|----------|----------|-----------------|------|
| 构建质量 | 编译错误与警告 | 构建错误为0；警告逐项披露 | 警告不自动等同于功能故障 |
| 汇编单元验证 | checkasm8/checkasm10用例通过数 | 记录通过/失败；失败项归因 | 这是本轮汇编层面的主要验证手段 |
| 编码功能 | 3个编码用例退出码 | 全部为0 | 这是本轮主要功能层面的通过准则 |
| 编码性能 | 832x480 medium、1080p ultrafast编码帧率 | 记录实测fps及耗时 | 与C参考构建对照 |
| 编码一致性 | 解码输出帧md5 | RVV构建与C参考构建一致 | 正确性对照，非性能指标 |

性能数据为程序单次输出，单位沿用x264报告的fps，不开展多轮统计、均值/方差分析或跨平台横向比较。

### 4.3.4 兼容性测试

| 兼容性类别 | 覆盖策略 | 结论边界 |
|------------|----------|----------|
| 操作系统兼容 | 在openEuler 24.03 LTS-SP2、Linux 6.10.3、riscv64环境原生构建运行 | 不等同于SP5认证 |
| 处理器扩展 | 核对V、Zbb、Zvbc等ISA扩展；csrr vlenb探针确认VLEN=128 | 不声称覆盖其他VLEN或无RVV环境 |
| 位深覆盖 | 8-bit CLI编码用例 + 8/10-bit checkasm双套验证 | 10-bit完整编码路径未覆盖 |
| 升级兼容性 | 本轮不涉及 | 不输出升级结论 |
| 南向兼容性 | 仅QEMU riscv-virtio虚拟平台 | 不覆盖物理RISC-V开发板/服务器 |
| 北向兼容性 | 本轮不涉及libx264 API/ABI、下游应用链接或语言绑定测试 | 不输出北向兼容结论 |

### 4.3.5 资料测试

| 手册名称 | 覆盖策略 | 中英文测试策略 |
|----------|----------|----------------|
| x264.spec | 核对版本、发布号、Source0、Patch0～Patch39及构建步骤 | 英文技术字段与源码包交叉核对 |
| README/README.en | 仅核对物料存在性 | 不作为用户交付文档验收 |
| 测试策略与测试报告 | 中文编写，命令、补丁名和程序名保留英文 | 保持版本、结果和限制说明一致 |

# 5 测试执行策略

## 5.1 测试计划

| 阶段 | 测试活动 | 输入 | 输出/完成条件 |
|------|----------|------|---------------|
| 环境检查 | 核对OS、内核、CPU、内存、编译工具及磁盘 | 指定服务器 | 环境记录完整，构建工具可用 |
| 源码准备 | 解包、版本核对、补丁排序 | 已上传源码包 | 独立工作目录及源码树 |
| 适配构建 | 应用40个补丁并执行构建 | 上游tar包和补丁 | patch.log、build.log、x264/libx264.so程序 |
| 汇编单元验证 | 构建并运行checkasm8/checkasm10 | 已构建checkasm程序 | checkasm日志及通过/失败统计 |
| 功能用例执行 | 独立运行3个编码用例 | 已构建x264及本地样例YUV | 3份日志、退出码均为0 |
| 对照与性能 | C参考构建对照、编码帧率记录 | C参考构建及样例媒体 | md5对照记录、性能记录 |
| 结果分析 | 汇总退出码、一致性、警告和限制 | 原始日志 | 测试报告、观察项清单 |

## 5.2 测试重点

1. 严格按spec顺序应用补丁，注意通用补丁（Patch0/1/11）与RISC-V补丁链（Patch2起）的先后依赖。
2. 以独立进程的退出码作为指定用例通过依据，避免仅凭日志中出现正常输出判定通过。
3. checkasm失败项必须归因：上游代码（文件与原始tar包一致）或openEuler补丁引入。
4. 编码一致性采用"解码输出帧md5"口径，不直接比较容器文件md5。
5. 区分构建成功、功能通过和性能达标三个概念；无基线时不作达标承诺。
6. 明确QEMU、SP2实际环境与SP5源码分支之间的结论边界。

## 5.3 入口标准

- 指定服务器可访问，磁盘和内存满足原生构建需求。
- 源码包及40个补丁完整，spec版本和补丁顺序可核对。
- gcc、make及patch/bzip2工具可用。
- 工作目录为独立新建目录，不覆盖既有源码或系统安装文件。

## 5.4 出口标准

- 40个补丁全部应用成功，无拒绝块。
- configure/make/make checkasm成功，构建错误为0。
- checkasm8与checkasm10全部用例执行完成，失败项逐项归因披露。
- 3个编码用例均独立执行完成，退出码全部为0，输出可无错解码，日志完整。
- 编码一致性对照、性能对照、警告及环境信息已汇总。
- 所有构建警告和异常观察均已披露；阻塞问题为0。
- 报告明确未覆盖项，不将本轮结果扩大解释为SP5实机、全功能或性能达标认证。

# 6 附件

## 6.1 指定测试用例清单

```text
tests/checkasm8                     # 8-bit汇编单元验证（RVV/RVV128全部分派项）
tests/checkasm10                    # 10-bit汇编单元验证
x264 --preset medium 832x480        # 用例1：832x480 medium全量编码（600帧）
x264 --preset fast 832x480          # 用例2：832x480 fast编码（100帧）
x264 --preset ultrafast 1920x1080   # 用例3：1080p ultrafast编码（60帧）
ffmpeg -v error -i out.mkv -f null -  # 输出码流无错解码验证（每个用例）
```

## 6.2 构建与执行命令基线

```bash
# 在独立目录解包上游tar包，并按x264.spec顺序应用全部补丁
# Patch0 x264-nover, Patch1 x264-10b, Patch11 x264-opencl,
# Patch2~Patch39为RISC-V riscv64/RVV优化补丁（按spec声明顺序）
./configure --prefix=<install_dir> \
  --disable-lavf --disable-swscale --disable-ffms \
  --enable-debug --enable-shared --system-libx264 --enable-pic
make -j32
make -j32 checkasm

# 汇编单元验证（8-bit与10-bit两套）
export LD_LIBRARY_PATH=<src>:$LD_LIBRARY_PATH
./checkasm8
./checkasm10

# 编码命令行用例（样例媒体由ffmpeg lavfi本地生成，无网络依赖）
ffmpeg -f lavfi -i "testsrc2=duration=20:size=832x480:rate=30" -pix_fmt yuv420p -f rawvideo test_832x480.yuv
ffmpeg -f lavfi -i "testsrc2=duration=5:size=1920x1080:rate=24" -pix_fmt yuv420p -f rawvideo test_1080p.yuv
./x264 --input-res 832x480 --fps 30 --preset medium --crf 23 -o out_480p.mkv test_832x480.yuv
./x264 --input-res 832x480 --fps 30 --preset fast --crf 28 --frames 100 -o out_480p_fast.mkv test_832x480.yuv
./x264 --input-res 1920x1080 --fps 24 --preset ultrafast --frames 60 -o out_1080p.mkv test_1080p.yuv
# 输出码流无错解码验证
ffmpeg -v error -i out_480p.mkv -f null -

# C参考构建对照（独立源码副本，禁用全部汇编）
./configure --disable-asm ...   # 其余参数同上
```
