![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称"CC BY-SA 4.0"）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# Snappy 1.1.10-10（openEuler-24.03-LTS-SP5分支）测试策略

## 修订记录

| 日期 | 修订版本 | CR号 | 修改章节 | 修改描述 | 作者 |
|------|----------|------|----------|----------|------|
| 2026-12-04 | V1.0 | 无 | 全部 | 根据指定源码包、RISC-V适配补丁及单元/往返/性能测试要求形成首版策略 | AI辅助生成 |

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

**Keywords 关键词**：Snappy；openEuler；RISC-V；RVV；VLEN=128；压缩解压缩；roundtrip；性能测试

**Abstract 摘要**：本策略面向Snappy 1.1.10-10在openEuler RISC-V环境中的源码适配验证，覆盖源码版本核对、12个补丁应用、原生构建、snappy_unittest单元测试，以及基于C API的压缩/解压缩roundtrip功能用例与多轮性能对照（与上游无补丁参考构建）的执行与结果分析。测试吞吐仅作当前环境实测记录，不替代实机性能基准或全功能认证。

### 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| CMOV | Conditional Move | 条件传送指令 |
| AVX | Advanced Vector Extensions | 高级向量扩展 |
| API | Application Programming Interface | 应用程序编程接口 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

# 1 概述

本策略覆盖以下测试活动：

- 核对Snappy源码版本、openEuler分支归档标识、源码包完整性及补丁清单。
- 按snappy.spec声明顺序应用全部12个补丁（含4个RISC-V优化补丁、4个Hygon平台优化补丁及4个构建/警告修复补丁），检查是否存在冲突或拒绝块。
- 在目标服务器上完成cmake配置及make编译（含snappy_unittest）。
- 独立运行snappy_unittest单元测试。
- 基于snappy C API执行压缩/解压缩roundtrip功能用例（多数据集、多分块），验证正确性并收集吞吐。
- 以无补丁的上游v1.1.10参考构建做同输入多轮压缩/解压缩性能对照。
- 分析构建警告、运行环境限制及性能观察项，形成测试报告。

本策略不覆盖API/ABI兼容性测试、升级测试、南北向兼容性认证、安全扫描、模糊测试、长期稳定性测试及实机性能达标认证。测试数据为服务器已有混合数据集及上传压缩包，仅覆盖C API主路径，不扩大结论。

## 1.1 版本背景

Snappy是Google开发的高速压缩/解压缩库，以极快的压缩速度和合理的压缩率为设计目标，被Leveldb、Kafka、Cassandra等广泛使用。本次被测对象来自openEuler社区src-openeuler/snappy仓库的openEuler-24.03-LTS-SP5分支，版本为1.1.10-10，重点包含RISC-V FindMatchLength/MemCopy64/branchless解压优化及Hygon平台优化。

源码信息如下：

| 项目 | 内容 |
|------|------|
| 上游项目 | <https://github.com/google/snappy> |
| openEuler源码仓库 | <https://atomgit.com/src-openeuler/snappy/tree/openEuler-24.03-LTS-SP5> |
| 软件版本/发布号 | 1.1.10-10 |
| 上游源码包 | snappy-1.1.10.tar.gz |
| 分支归档提交标识 | 1e76690ed6deadd074881936dd700e0f6de60163 |
| 已获取源码包SHA-256 | 49d831bffcc5f3d01482340fe5af59852ca2fe76c3e05df0e67203ebbe0f1d90 |

实际执行环境为openEuler 24.03 LTS-SP2的QEMU RISC-V虚拟机，并非SP5实机环境。因此，本策略将"指定分支源码在当前SP2环境中的适配验证"和"SP5目标环境认证"严格区分。

## 1.2 需求范围

| 序号 | 需求 | 验证内容 | 通过准则 |
|------|------|----------|----------|
| 1 | 版本及源码一致性 | 核对spec、上游tar包、分支归档标识及源码包摘要 | 版本为1.1.10-10，12个补丁齐全，源码可正常解包 |
| 2 | 适配补丁应用 | 按spec声明顺序应用Patch0、Patch2～Patch12 | 所有补丁退出码为0，无.rej拒绝块 |
| 3 | 原生构建 | cmake配置、make编译 | 命令成功，生成libsnappy.so.1.1.10及snappy_unittest；无构建错误 |
| 4 | 单元测试 | 运行snappy_unittest | 退出码为0，全部用例PASSED |
| 5 | roundtrip功能用例 | 基于C API对多数据集执行压缩→解压缩→逐字节比对 | 解压输出与原始输入逐字节一致，退出码为0 |
| 6 | 性能对照 | 补丁构建与上游无补丁参考构建对同一数据集各3轮压缩/解压缩 | 记录吞吐；无预设基线不作数值达标判定 |
| 7 | 结果记录 | 记录吞吐、运行时间、警告及环境信息 | 数据可追溯 |

# 2 风险

| 问题类型 | 问题描述 | 问题等级 | 应对措施 | 责任人 | 状态 |
|----------|----------|----------|----------|--------|------|
| 环境版本差异 | 源码来自SP5分支，实际操作系统为SP2，不能直接代表SP5运行环境 | 中 | 报告明确标注实际OS；如需SP5认证，在SP5环境复测 | 适配验证人员 | 已接受，SP5复测待开展 |
| 性能代表性 | 测试平台为QEMU riscv-virtio虚拟机，指令翻译和虚拟化开销可能使向量路径吞吐与实机不同 | 中 | 以退出码和roundtrip正确性作为主要通过依据；吞吐仅作当前环境记录；实机复测性能 | 适配验证人员 | 已接受 |
| 路径覆盖确认 | 仅运行测试不能直接证明每个RISC-V优化分支均被分派执行 | 中 | 核对CPU的V/Zbb扩展并用csrr vlenb探针确认VLEN=128；检查编译目标含riscv优化路径；不扩大为全分派覆盖率结论 | 适配验证人员 | 已缓解 |
| 性能基线缺失 | 除上游无补丁参考构建对照外，无同环境历史阈值 | 中 | 以pristine v1.1.10参考构建做同环境多轮对照；不虚构性能指标 | 适配验证人员 | 已接受 |
| Hygon补丁平台依赖 | 补丁集含4个Hygon x86平台优化补丁，在RISC-V上应不生效但可能引入构建/逻辑风险 | 低 | 构建验证覆盖全部补丁；unittest覆盖压缩解压主路径 | 软件维护人员 | 观察中 |
| 服务器时钟异常 | 目标机初始日期与任务执行日期不一致，可能影响时间戳记录 | 低 | 文档采用任务执行日期；不依据文件时间戳统计测试周期 | 环境维护人员 | 已规避 |
| 构建警告 | 编译器警告可能影响后续维护或掩盖问题 | 低 | 保留警告原文，区分已确认故障与非阻塞观察项，建议后续清理 | 软件维护人员 | 观察中 |

# 3 测试分层策略

| 层级 | 测试内容 | 方法 | 输出 |
|------|----------|------|------|
| L0 源码与物料层 | 版本、归档标识、SHA-256、补丁清单 | 解包核对、摘要计算、spec审查 | 源码与补丁清单 |
| L1 适配构建层 | 补丁应用、cmake配置、原生编译 | patch、cmake、make | 补丁日志、构建日志、libsnappy.so/snappy_unittest程序 |
| L2 单元与功能层 | snappy_unittest、C API roundtrip用例 | 独立执行并记录退出码和比对结果 | 每用例独立日志 |
| L3 结果分析层 | 吞吐对照、警告和环境限制 | 多轮结果表汇总、风险分析 | 测试报告及遗留观察项 |

贡献到社区的补丁遵循"谁开发谁测试"的原则；本轮由适配验证人员执行黑盒构建与指定用例验证，不替代补丁作者提供的单元测试、正确性测试和代码评审。

# 4 测试分析设计策略

## 4.1 新增feature测试设计策略

| 序号 | Feature/补丁 | 重点 | 设计思路 | 备注 |
|------|--------------|------|----------|------|
| 1 | remove-dependency-on-google-benchmark-and-gmock.patch | 解除benchmark/gmock第三方依赖 | 构建验证：cmake无需third_party子模块即可完成 | Patch0 |
| 2 | add-option-to-enable-rtti-set-default-to-current-ben.patch | RTTI开关 | 通过-DSNAPPY_ENABLE_RTTI=ON构建验证 | Patch2 |
| 3 | optimized-RV-FindMatchLength-improving-compress-speed--upstream-accepted.patch | RISC-V压缩路径FindMatchLength优化 | roundtrip正确性+压缩吞吐对照 | Patch3 |
| 4 | fix-Wsign-compare-warning.patch | 修复-Wsign-compare警告 | 构建警告核查（snappy.cc:2134仍有1条同类警告，记录观察项） | Patch4 |
| 5 | backport-riscv-add-rvv-support-for-MemCopy64.patch | MemCopy64 RVV优化 | roundtrip正确性+压缩吞吐对照 | Patch5 |
| 6 | backport-gate-__builtin_ctzll-behind-Zbb-to-avoid-10.patch | Zbb存在性检查 | 构建验证；目标机含Zbb扩展 | Patch6 |
| 7 | refactor-Align-RISC-V-implementation-with-AArch64-branchless-mask-extraction.patch | branchless掩码提取对齐 | unittest+roundtrip覆盖解压路径 | Patch7 |
| 8 | RISC-V-Optimize-decompression-with-branchless-AdvanceToNextTagRVOptimized.patch | branchless解压优化 | unittest+roundtrip覆盖解压路径；解压吞吐对照 | Patch8 |
| 9 | Vendor-check-and-CMOV-opt-in-EmitCopy-for-Hygon.patch | Hygon平台CMOV优化 | 构建验证（x86专属，RISC-V不生效） | Patch9 |
| 10 | CMOV-opt-in-AdvanceToNextTag-for-Hygon.patch | Hygon平台CMOV优化 | 同上 | Patch10 |
| 11 | AVX-wildcopy-in-decompress-for-Hygon.patch | Hygon平台AVX优化 | 同上 | Patch11 |
| 12 | Change-hash-func-for-Hygon.patch | Hygon平台哈希函数调整 | 同上 | Patch12 |

## 4.2 继承feature/组件测试设计策略

- 对上游1.1.10继承代码采取"构建验证 + snappy_unittest + C API roundtrip"，不覆盖全部框架格式接口（framing format等由unittest部分覆盖）。
- 正确性以"压缩→解压缩→逐字节memcmp一致"作为判定依据，覆盖混合文本/二进制数据集与多分块大小。
- 性能以上游无补丁参考构建为对照，同一数据集各运行3轮，记录吞吐范围；不预设数值门槛。
- 不开展旧版本升级、ABI/API兼容、应用集成或下游业务回归。

## 4.3 专项测试策略

### 4.3.1 安全测试

本轮不开展漏洞扫描、模糊测试、病毒扫描、权限或安全配置测试。源码包按不可信输入处理，在独立新建目录中解包和构建；不安装到系统目录，不覆盖系统已有Snappy库。本轮补丁集中不含CVE修复。

### 4.3.2 可靠性测试

本轮仅检查构建和指定用例的短期运行可靠性：进程正常结束、退出码为0、无段错误/中止/超时、输出完整。不开展长时间压力、故障注入、内存泄漏、并发或异常输入测试。

### 4.3.3 性能测试

| 指标大项 | 指标小项 | 指标值/验收策略 | 说明 |
|----------|----------|-----------------|------|
| 构建质量 | 编译错误与警告 | 构建错误为0；警告逐项披露 | 警告不自动等同于功能故障 |
| 单元测试 | snappy_unittest通过情况 | 退出码为0，全部PASSED | 这是本轮库层面的主要质量依据 |
| roundtrip | 多数据集逐字节一致 | 全部OK | 正确性判定，非性能指标 |
| 压缩性能 | silesia.tar压缩吞吐 | 记录实测MB/s | 与参考构建3轮对照 |
| 解压性能 | silesia.tar解压吞吐 | 记录实测MB/s | 与参考构建3轮对照 |

性能数据为程序多次输出，单位沿用测试程序报告的MB/s，不开展方差分析或跨平台横向比较。

### 4.3.4 兼容性测试

| 兼容性类别 | 覆盖策略 | 结论边界 |
|------------|----------|----------|
| 操作系统兼容 | 在openEuler 24.03 LTS-SP2、Linux 6.10.3、riscv64环境原生构建运行 | 不等同于SP5认证 |
| 处理器扩展 | 核对V、Zbb等ISA扩展；csrr vlenb探针确认VLEN=128 | 不声称覆盖其他VLEN或无RVV环境 |
| 升级兼容性 | 本轮不涉及 | 不输出升级结论 |
| 南向兼容性 | 仅QEMU riscv-virtio虚拟平台 | 不覆盖物理RISC-V开发板/服务器 |
| 北向兼容性 | 仅验证C API（snappy-c.h）主路径，不涉及下游应用链接或语言绑定 | 不输出北向兼容结论 |

### 4.3.5 资料测试

| 手册名称 | 覆盖策略 | 中英文测试策略 |
|----------|----------|----------------|
| snappy.spec | 核对版本、发布号、Source0、Patch清单及构建步骤 | 英文技术字段与源码包交叉核对 |
| README.md | 仅核对物料存在性 | 不作为用户交付文档验收 |
| 测试策略与测试报告 | 中文编写，命令、补丁名和程序名保留英文 | 保持版本、结果和限制说明一致 |

# 5 测试执行策略

## 5.1 测试计划

| 阶段 | 测试活动 | 输入 | 输出/完成条件 |
|------|----------|------|---------------|
| 环境检查 | 核对OS、内核、CPU、内存、编译工具及磁盘 | 指定服务器 | 环境记录完整，构建工具可用 |
| 源码准备 | 解包、版本核对、补丁排序 | 已上传源码包 | 独立工作目录及源码树 |
| 适配构建 | 应用12个补丁并执行构建 | 上游tar包和补丁 | patch.log、build.log、libsnappy.so程序 |
| 单元测试 | 运行snappy_unittest | 已构建测试程序 | unittest日志及通过统计 |
| roundtrip用例执行 | 独立运行C API roundtrip程序 | 已构建libsnappy及测试数据 | 日志、退出码为0、逐字节一致 |
| 性能对照 | 参考构建多轮对照 | 参考构建及测试数据 | 吞吐对照记录 |
| 结果分析 | 汇总退出码、吞吐、警告和限制 | 原始日志 | 测试报告、观察项清单 |

## 5.2 测试重点

1. 严格按spec顺序应用补丁，确认RISC-V补丁与Hygon补丁均无冲突。
2. 以独立进程的退出码作为指定用例通过依据，避免仅凭日志中出现正常输出判定通过。
3. roundtrip比对必须逐字节memcmp，且在压缩与解压之间不共享不可信状态。
4. 参考构建与补丁构建除补丁外编译选项一致，保证对照可比。
5. 区分构建成功、功能通过和性能达标三个概念；无基线时不作达标承诺。
6. 明确QEMU、SP2实际环境与SP5源码分支之间的结论边界。

## 5.3 入口标准

- 指定服务器可访问，磁盘和内存满足原生构建需求。
- 源码包及12个补丁完整，spec版本和补丁顺序可核对。
- gcc/g++、make、cmake及patch工具可用。
- 工作目录为独立新建目录，不覆盖既有源码或系统安装文件。

## 5.4 出口标准

- 12个补丁全部应用成功，无拒绝块。
- cmake/make成功，构建错误为0，生成libsnappy.so.1.1.10。
- snappy_unittest全部用例PASSED，退出码为0。
- roundtrip功能用例全部逐字节一致，退出码为0。
- 性能对照、警告及环境信息已汇总。
- 所有构建警告和异常观察均已披露；阻塞问题为0。
- 报告明确未覆盖项，不将本轮结果扩大解释为SP5实机、全功能或性能达标认证。

# 6 附件

## 6.1 指定测试用例清单

```text
snappy_unittest                        # 库单元测试（gtest，21个用例）
snappy_bench silesia.tar 8             # roundtrip+性能：混合数据集202 MB，8 MB分块
snappy_bench isa-l zip 1               # roundtrip+性能：压缩包0.6 MB，1 MB分块
snappy_bench_cref silesia.tar 8        # 上游无补丁参考构建对照（3轮）
```

## 6.2 构建与执行命令基线

```bash
# 在独立目录解包上游tar包，并按snappy.spec顺序应用全部补丁（%autosetup -p1）
cmake -DCMAKE_BUILD_TYPE=Release -DSNAPPY_ENABLE_RTTI=ON \
  -DCMAKE_CXX_STANDARD=14 -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_INSTALL_PREFIX=<install_dir> .
make -j32

# 单元测试（对应spec %check: make test）
./snappy_unittest

# roundtrip功能与性能用例（自建C API测试程序，压缩→解压→memcmp）
./snappy_bench <data_file> <chunk_MB>

# 上游无补丁参考构建对照（独立源码副本，禁用tests/benchmarks）
cmake -DCMAKE_BUILD_TYPE=Release -DSNAPPY_BUILD_TESTS=OFF \
  -DSNAPPY_BUILD_BENCHMARKS=OFF -DCMAKE_CXX_STANDARD=14 .
make -j16 snappy
./snappy_bench_cref <data_file> <chunk_MB>
```
