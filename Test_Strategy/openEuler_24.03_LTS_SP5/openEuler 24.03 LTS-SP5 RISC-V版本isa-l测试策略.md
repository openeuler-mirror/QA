![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称“CC BY-SA 4.0”）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# ISA-L 2.30.0-8（openEuler-24.03-LTS-SP5分支）测试策略

## 修订记录

| 日期 | 修订版本 | CR号 | 修改章节 | 修改描述 | 作者 |
|------|----------|------|----------|----------|------|
| 2026-12-04 | V1.0 | 无 | 全部 | 根据指定源码包、RISC-V适配补丁及性能测试要求形成首版策略 | AI辅助生成 |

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

**Keywords 关键词**：ISA-L；openEuler；RISC-V；RVV；adler32；CRC；性能测试

**Abstract 摘要**：本策略面向ISA-L 2.30.0-8在openEuler RISC-V环境中的源码适配验证，覆盖源码版本核对、6个适配补丁应用、原生构建、make perf生成测试程序，以及adler32和CRC相关8个性能测试程序的执行与结果分析。测试吞吐仅作当前环境实测记录，不替代实机性能基准或全功能认证。

### 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| ISA-L | Intelligent Storage Acceleration Library | 智能存储加速库 |
| CRC | Cyclic Redundancy Check | 循环冗余校验 |
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

# 1 概述

本策略覆盖以下测试活动：

- 核对ISA-L源码版本、openEuler分支归档标识、源码包完整性及补丁清单。
- 按isa-l.spec声明的顺序应用6个RISC-V适配补丁，检查是否存在冲突或拒绝块。
- 在目标服务器上完成autogen、configure、make及make perf。
- 单独执行make perf生成的adler32及CRC相关8个性能测试程序，收集退出码、运行时间、吞吐和校验输出。
- 分析构建警告、运行环境限制及性能观察项，形成测试报告。

本策略不覆盖完整功能测试、API兼容性测试、升级测试、南北向兼容性认证、安全扫描、模糊测试、长期稳定性测试及实机性能达标认证。make perf目标如联动执行其他组件，仅保留原始日志，不将其纳入本次范围结论。

## 1.1 版本背景

ISA-L是存储场景中常用的校验、压缩和纠删码加速库。本次被测对象来自openEuler社区src-openeuler/isa-l仓库的openEuler-24.03-LTS-SP5分支，版本为2.30.0-8，重点包含RISC-V CRC向量优化和adler32 RVV支持及VLEN=128优化。

源码信息如下：

| 项目 | 内容 |
|------|------|
| 上游项目 | <https://github.com/intel/isa-l> |
| openEuler源码仓库 | <https://atomgit.com/src-openeuler/isa-l/tree/openEuler-24.03-LTS-SP5> |
| 软件版本/发布号 | 2.30.0-8 |
| 上游源码包 | v2.30.0.tar.gz |
| 分支归档提交标识 | 39bf841b1a1a1e252dae8091ebe44979bc11a58b |
| 已获取ZIP包SHA-256 | 8449fb836752b1e9c34fc874bc61d1a249b7cfc4d40e309a9550efd9542728fd |

实际执行环境为openEuler 24.03 LTS-SP2的QEMU RISC-V虚拟机，并非SP5实机环境。因此，本策略将“指定分支源码在当前SP2环境中的适配验证”和“SP5目标环境认证”严格区分。

## 1.2 需求范围

| 序号 | 需求 | 验证内容 | 通过准则 |
|------|------|----------|----------|
| 1 | 版本及源码一致性 | 核对spec、上游tar包、分支归档标识及ZIP摘要 | 版本为2.30.0-8，6个补丁齐全，源码可正常解包 |
| 2 | RISC-V适配补丁 | 按Patch1～Patch6顺序应用 | 所有补丁退出码为0，无.rej拒绝块 |
| 3 | 原生构建 | autogen、configure、make、make perf | 命令成功，生成目标*_perf程序；无构建错误 |
| 4 | adler32性能用例 | 执行igzip/adler32_perf | 退出码为0，输出完整，无崩溃或异常报错 |
| 5 | CRC性能用例 | 执行7个CRC相关*_perf程序，其中crc64_funcs_perf聚合6种CRC64算法 | 8个指定程序（含adler32）全部退出码为0，输出完整 |
| 6 | 结果记录 | 记录cold测试吞吐、运行时间、finish校验值及构建警告 | 数据可追溯；无预设基线的吞吐不作数值达标判定 |

# 2 风险

| 问题类型 | 问题描述 | 问题等级 | 应对措施 | 责任人 | 状态 |
|----------|----------|----------|----------|--------|------|
| 环境版本差异 | 源码来自SP5分支，实际操作系统为SP2，不能直接代表SP5运行环境 | 中 | 报告明确标注实际OS；如需SP5认证，在SP5环境复测 | 适配验证人员 | 已接受，SP5复测待开展 |
| 性能代表性 | 测试平台为QEMU riscv-virtio虚拟机，指令翻译和虚拟化开销可能使向量路径吞吐与实机不同 | 中 | 以退出码和输出完整性作为主要通过依据；吞吐仅作当前环境记录；实机复测性能 | 适配验证人员 | 已接受 |
| 性能基线缺失 | 除crc32_gzip_refl_perf自带base对照外，其余用例无同环境标量基线或历史阈值 | 中 | 不虚构性能指标；有base对照的项目单独说明差异 | 适配验证人员 | 已接受 |
| 服务器时钟异常 | 目标机初始日期为2026-05-18，与任务执行日期2026-12-04不一致，曾导致HTTPS证书有效性误判 | 低 | 使用已上传源码包；文档采用任务执行日期；不依据文件时间戳统计测试周期 | 环境维护人员 | 已规避 |
| 构建警告 | Autoconf弃用宏和编译器“可能未初始化”警告可能影响后续维护或掩盖问题 | 低 | 保留警告原文，区分已确认故障与非阻塞观察项，建议后续清理 | 软件维护人员 | 观察中 |
| 路径覆盖确认 | 仅运行perf程序不能直接证明每个优化分支均被分派执行 | 低 | 检查CPU的V/Zvbc扩展并用vsetvli探针确认VLEN=128；不扩大为全分派覆盖率结论 | 适配验证人员 | 已缓解 |

# 3 测试分层策略

| 层级 | 测试内容 | 方法 | 输出 |
|------|----------|------|------|
| L0 源码与物料层 | 版本、归档标识、SHA-256、补丁清单 | 解包核对、摘要计算、spec审查 | 源码与补丁清单 |
| L1 适配构建层 | 补丁应用、构建系统生成、原生编译 | patch、autogen、configure、make | 补丁日志、构建日志、可执行程序 |
| L2 指定用例层 | adler32与CRC性能程序 | 独立执行8个程序并记录退出码 | 每用例独立日志和状态文件 |
| L3 结果分析层 | 吞吐、base对照、警告和环境限制 | 结果表汇总、风险分析 | 测试报告及遗留观察项 |

贡献到社区的补丁遵循“谁开发谁测试”的原则；本轮由适配验证人员执行黑盒构建与指定perf验证，不替代补丁作者提供的单元测试、正确性测试和代码评审。

# 4 测试分析设计策略

## 4.1 新增feature测试设计策略

| 序号 | Feature/补丁 | 重点 | 设计思路 | 备注 |
|------|--------------|------|----------|------|
| 1 | Feature-Add-Basic-RISC-V-And-CRC-Vector-support.patch | RISC-V构建接入、CRC向量基础支持 | 首先应用；验证autotools配置、汇编编译及CRC perf程序可执行 | Patch1 |
| 2 | Feature-Optimize-CRC-calculation-for-the-RISC-V.patch | CRC16/32/64向量计算优化 | 在基础支持之上应用；覆盖CRC16、CRC32及6种CRC64 perf输出 | Patch2 |
| 3 | Fix-the-processing-flow-of-RISC-V-iSCSI-checksum.patch | RISC-V iSCSI校验处理流程 | 执行crc32_iscsi_perf，检查退出状态、吞吐和finish值 | Patch3；perf验证不替代专项正确性测试 |
| 4 | 0001-add-riscv64-adler32-support.patch | adler32 RISC-V支持与分派接入 | 编译igzip/riscv64相关对象，执行adler32_perf | Patch4 |
| 5 | 0002-Add-adler32_rvv-optimization-for-VLEN-128.patch | VLEN=128 RVV优化 | 确认RVV VLEN=128后执行adler32_perf | Patch5 |
| 6 | 0003-optimize-adler32_rvv-for-VLEN-128.patch | VLEN=128路径进一步优化 | 与Patch5共同通过构建和adler32_perf回归；记录最终吞吐 | Patch6 |

## 4.2 继承feature/组件测试设计策略

- 对上游2.30.0继承代码采取“构建验证 + 指定perf路径验证”，不做完整功能覆盖。
- crc32_gzip_refl_perf同时输出优化路径和base路径结果，用于同次运行内的观察性对照，不预设数值性能门槛。
- erasure_code、raid、mem及igzip其他功能不属于本轮评价范围。make perf若自动执行这些组件，只说明该构建目标已完成，不在本策略中作质量评价。
- 不开展旧版本升级、ABI/API兼容、应用集成或下游业务回归。

## 4.3 专项测试策略

### 4.3.1 安全测试

本轮不开展漏洞扫描、模糊测试、病毒扫描、权限或安全配置测试。源码包按不可信输入处理，在独立新建目录中解包和构建；不安装到系统目录，不覆盖系统已有ISA-L库。

### 4.3.2 可靠性测试

本轮仅检查构建和指定性能程序的短期运行可靠性：进程正常结束、退出码为0、无段错误/中止/超时、输出完整。不开展长时间压力、故障注入、内存泄漏、并发或异常输入测试。

### 4.3.3 性能测试

| 指标大项 | 指标小项 | 指标值/验收策略 | 说明 |
|----------|----------|-----------------|------|
| adler32 | adler32_cold | 正常退出并输出有效吞吐；记录实测值 | 无实机基线，不设数值阈值 |
| CRC16 | t10dif、t10dif_copy、t10dif streaming insert | 3个程序正常退出并输出结果 | 记录cold吞吐和finish值 |
| CRC32 | gzip_refl、ieee、iscsi | 3个程序正常退出并输出结果 | gzip_refl同时记录base对照 |
| CRC64 | ecma norm/refl、iso norm/refl、jones norm/refl | 聚合程序正常退出，6项均输出结果 | 记录6项cold吞吐和finish值 |
| 构建质量 | 编译错误与警告 | 构建错误为0；警告逐项披露 | 警告不自动等同于功能故障 |
| 执行完整性 | 指定程序退出码 | 8/8为0 | 这是本轮主要功能层面的通过准则 |

性能数据为程序单次cold输出，单位沿用程序报告的MB/s，不开展多轮统计、均值/方差分析或跨平台横向比较。

### 4.3.4 兼容性测试

| 兼容性类别 | 覆盖策略 | 结论边界 |
|------------|----------|----------|
| 操作系统兼容 | 在openEuler 24.03 LTS-SP2、Linux 6.10.3、riscv64环境原生构建运行 | 不等同于SP5认证 |
| 处理器扩展 | 核对V、Zvbc等ISA扩展；独立vsetvli探针确认VLEN=128 | 不声称覆盖其他VLEN或无RVV环境 |
| 升级兼容性 | 本轮不涉及 | 不输出升级结论 |
| 南向兼容性 | 仅QEMU riscv-virtio虚拟平台 | 不覆盖物理RISC-V开发板/服务器 |
| 北向兼容性 | 本轮不涉及应用/API/ABI测试 | 不输出北向兼容结论 |

### 4.3.5 资料测试

| 手册名称 | 覆盖策略 | 中英文测试策略 |
|----------|----------|----------------|
| isa-l.spec | 核对版本、发布号、Source0、Patch1～Patch6及构建步骤 | 英文技术字段与源码包交叉核对 |
| README/README.en | 仅核对物料存在性，不评价其占位安装说明的完整性 | 不作为用户交付文档验收 |
| 测试策略与测试报告 | 中文编写，命令、补丁名和程序名保留英文 | 保持版本、结果和限制说明一致 |

# 5 测试执行策略

## 5.1 测试计划

| 阶段 | 测试活动 | 输入 | 输出/完成条件 |
|------|----------|------|---------------|
| 环境检查 | 核对OS、内核、CPU、内存、编译工具及磁盘 | 指定服务器 | 环境记录完整，构建工具可用 |
| 源码准备 | 解包、版本核对、补丁排序 | 已上传ZIP源码包 | 独立工作目录及源码树 |
| 适配构建 | 应用6个补丁并执行构建 | 上游tar包和补丁 | patch.log、build.log、*_perf程序 |
| 指定用例执行 | 独立运行1个adler32和7个CRC程序 | 已构建测试程序 | 8份日志、8个退出码均为0 |
| 结果分析 | 汇总14项性能输出、警告和限制 | 原始日志 | 测试报告、观察项清单 |

## 5.2 测试重点

1. 严格按spec顺序应用补丁，避免漏用最新adler32优化补丁。
2. 以独立进程的退出码作为指定用例通过依据，避免仅凭日志中出现吞吐值判定通过。
3. 将crc64_funcs_perf展开为6项算法结果，同时保持用例程序总数为8个。
4. 区分构建成功、性能记录和性能达标三个概念；无基线时不作达标承诺。
5. 明确QEMU、SP2实际环境与SP5源码分支之间的结论边界。

## 5.3 入口标准

- 指定服务器可访问，磁盘和内存满足原生构建需求。
- 源码包及6个补丁完整，spec版本和补丁顺序可核对。
- gcc、make、autoconf、automake、libtool、yasm及patch/unzip工具可用。
- 工作目录为独立新建目录，不覆盖既有源码或系统安装文件。

## 5.4 出口标准

- 6个补丁全部应用成功，无拒绝块。
- autogen/configure/make/make perf成功，构建错误为0。
- adler32及CRC相关8个指定程序均独立执行完成，退出码全部为0，日志完整。
- 实测吞吐、运行时间、finish值及环境信息已汇总。
- 所有构建警告和性能异常观察均已披露；阻塞问题为0。
- 报告明确未覆盖项，不将本轮结果扩大解释为SP5实机、全功能或性能达标认证。

# 6 附件

## 6.1 指定测试程序清单

```text
igzip/adler32_perf
crc/crc16_t10dif_copy_perf
crc/crc16_t10dif_op_perf
crc/crc16_t10dif_perf
crc/crc32_gzip_refl_perf
crc/crc32_ieee_perf
crc/crc32_iscsi_perf
crc/crc64_funcs_perf
```

## 6.2 构建与执行命令基线

```bash
# 在独立目录解包上游tar包，并按isa-l.spec顺序应用Patch1～Patch6
./autogen.sh --no-oshmem   # 仅当源码树中不存在configure时执行
./configure
make -j32
make -j32 perf

# 在源码树根目录逐一执行附件6.1中的8个程序，并分别保存stdout/stderr和退出码
./igzip/adler32_perf
./crc/crc16_t10dif_copy_perf
./crc/crc16_t10dif_op_perf
./crc/crc16_t10dif_perf
./crc/crc32_gzip_refl_perf
./crc/crc32_ieee_perf
./crc/crc32_iscsi_perf
./crc/crc64_funcs_perf
```
