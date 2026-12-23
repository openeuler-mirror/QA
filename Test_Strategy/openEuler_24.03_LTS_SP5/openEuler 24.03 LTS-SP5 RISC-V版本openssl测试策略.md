![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称“CC BY-SA 4.0”）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# OpenSSL 3.5.6-8（openEuler-24.03-LTS-SP5分支）测试策略

## 修订记录

|    日期     | 修订版本 | CR号 | 修改章节 |                                              修改描述                                               |
| ---------- | -------- | ---- | -------- | -------------------------------------------------------------------------------------------------- |
| 2026-12-05 | V1.0     | 无   | 全部     | 根据指定源码包、RISC-V适配补丁及RSA2048/SM2/AES-128-CBC/SM4-CBC/SM4-XTS/SHA256性能测试要求形成首版策略 |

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

**Keywords 关键词**：OpenSSL；openEuler；RISC-V；RVV；Zvkned；Zvksed；RSA2048；SM2；AES-128-CBC；SM4-CBC；SM4-XTS；SHA256；性能测试

**Abstract 摘要**：本策略面向OpenSSL 3.5.6-8在openEuler RISC-V环境中的源码适配验证，覆盖源码版本核对、38个适配补丁（含6个RISC-V优化补丁、25个CVE安全修复补丁）应用、rpmbuild原生构建与make test正确性验证，以及RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256共6项算法的openssl speed优化前后对照性能测试与结果分析。性能吞吐仅作当前环境实测记录，不替代实机性能基准或全功能认证。

### 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| Zvkned | NIST AES Vector Crypto Extension | RISC-V AES向量密码扩展 |
| Zvksed | ShangMi SM4 Vector Crypto Extension | RISC-V SM4向量密码扩展 |
| XTS | XEX-based Tweaked CodeBook Mode | 基于XEX的可调密码本工作模式 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

# 1 概述

本策略覆盖以下测试活动：

- 核对OpenSSL源码版本、openEuler分支、源码包完整性及补丁清单。
- 按openssl.spec声明的顺序应用全部适配补丁（Patch1～Patch5通用适配、Patch6000～Patch6052含6个RISC-V优化补丁与25个CVE安全修复补丁、Patch9000～Patch9002架构适配），检查是否存在冲突或拒绝块。
- 在目标服务器上完成Configure、make构建及make test正确性验证。
- 使用`openssl speed`对RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256共6项指定算法执行优化前后对照性能测试，收集退出码、吞吐输出。
- 分析构建错误、用例失败项、运行环境限制及性能观察项，形成测试报告。

本策略不覆盖完整功能测试、API/ABI兼容性测试、升级测试、南北向兼容性认证、安全渗透测试、模糊测试、长期稳定性测试及实机性能达标认证。rpmbuild %check阶段联动执行的完整make test结果仅作构建质量参考，本策略重点评价6项指定算法的speed对照结果。

## 1.1 版本背景

OpenSSL是密码学场景中通用的TLS/加密算法库。本次被测对象来自openEuler社区src-openeuler/openssl仓库的openEuler-24.03-LTS-SP5分支，版本为3.5.6-8，重点包含RISC-V Zbb/Zvkned/Zvksed等向量密码扩展汇编优化（RSA、SM2、AES-128-CBC、SHA256、SM4-CBC、SM4-XTS）。

源码信息如下：

|       项目        |                                   内容                                    |
| ----------------- | ------------------------------------------------------------------------ |
| 上游项目          | <https://github.com/openssl/openssl>                                     |
| openEuler源码仓库 | <https://atomgit.com/src-openeuler/openssl/tree/openEuler-24.03-LTS-SP5> |
| 软件版本/发布号    | 3.5.6-8（含SM4-XTS补丁轮次构建为3.5.6-11）                                 |
| 上游源码包         | openssl-3.5.6.tar.gz                                                     |

实际执行环境为openEuler 24.03 LTS-SP2/SP3的QEMU RISC-V虚拟机，并非SP5实机环境。因此，本策略将“指定分支源码在当前环境中的适配验证”和“SP5目标环境认证”严格区分。

## 1.2 需求范围

| 序号 | 需求 | 验证内容 | 通过准则 |
|------|------|----------|----------|
| 1 | 版本及源码一致性 | 核对spec版本发布号、上游tar包及补丁清单 | 版本为3.5.6-8，38个补丁齐全，源码可正常解包 |
| 2 | RISC-V适配补丁 | 按spec顺序应用全部补丁 | 所有补丁退出码为0，无.rej拒绝块 |
| 3 | 原生构建 | Configure、make | 命令成功，生成apps/openssl及libcrypto/libssl；构建错误为0 |
| 4 | 正确性验证 | make test全量单元用例（重点30-test_evp、03-test_internal_sm2/sm4） | 指定用例全部PASS；非环境因素失败为0 |
| 5 | RSA2048/SM2性能用例 | `openssl speed rsa2048`、`openssl speed -evp sm2` | 退出码为0，sign/verify输出完整 |
| 6 | AES-128-CBC性能用例 | `openssl speed -evp aes-128-cbc` | 退出码为0，16～16384字节加/解密输出完整 |
| 7 | SM4-CBC/SM4-XTS性能用例 | `openssl speed -evp sm4-cbc`、`openssl speed -evp sm4-xts` | 退出码为0，各分组加/解密输出完整；SM4-CBC执行两版构建对照 |
| 8 | SHA256性能用例 | `openssl speed -evp sha256` | 退出码为0，各分组输出完整 |
| 9 | 结果记录 | 记录实测吞吐、运行轮次及对照基线说明 | 数据可追溯；无预设基线的吞吐不作数值达标判定 |

# 2 风险

|     问题类型      |                                        问题描述                                        | 问题等级 |                                             应对措施                                              |    责任人    |         状态         |
| ----------------- | ------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------ | ----------- | -------------------- |
| 环境版本差异       | 源码来自SP5分支，实际操作系统为SP2/SP3，不能直接代表SP5运行环境                           | 中       | 报告明确标注实际OS；如需SP5认证，在SP5环境复测                                                       | 适配验证人员 | 已接受，SP5复测待开展 |
| 性能代表性         | 测试平台为QEMU riscv-virtio虚拟机，指令翻译和虚拟化开销可能使向量路径吞吐与实机不同         | 中       | 以退出码和输出完整性作为主要通过依据；吞吐仅作当前环境记录；实机复测性能                                | 适配验证人员 | 已接受               |
| 性能基线一致性     | 对照测试的基线版与优化版须为同环境、同配置的单补丁差异构建，否则提升比例失真                 | 中       | 基线版仅移除被测优化补丁（如SM4-CBC Patch6028），其余补丁与Configure参数保持一致；差异项在报告中披露    | 适配验证人员 | 已缓解               |
| 部分补丁存在依赖   | SM4-XTS补丁（Patch6052）依赖SM4-CBC补丁（Patch6028），基线版单独跳过6028会导致XTS编译失败 | 中       | 基线版构建时将6028及其依赖6052一并跳过，并从上游tar包恢复被半应用的文件；确认基线SM4-CBC/XTS走通用C路径 | 适配验证人员 | 已规避               |
| make test环境干扰 | 测试环境http_proxy代理会拦截用例对localhost的HTTP请求，导致OCSP类用例失败                 | 中       | 测试时取消代理或设置no_proxy=localhost；无法规避时将失败用例标注为环境观察项并与无代理轮次交叉验证      | 环境维护人员 | 已识别，复测待开展    |

# 3 测试分层策略

| 层级 | 测试内容 | 方法 | 输出 |
|------|----------|------|------|
| L0 源码与物料层 | 版本、源码包、补丁清单 | 解包核对、spec审查 | 源码与补丁清单 |
| L1 适配构建层 | 补丁应用、Configure、原生编译 | patch、Configure、make | 补丁日志、构建日志、apps/openssl及动态库 |
| L2 正确性层 | make test全量/指定单元用例 | run_tests.pl执行并记录结果 | 测试日志、PASS/FAIL统计 |
| L3 指定性能用例层 | 6项算法speed对照测试 | 两版构建（基线/优化）独立执行speed并记录退出码 | 每用例独立日志和原始吞吐输出 |
| L4 结果分析层 | 吞吐对照、提升比例、失败项和环境限制 | 结果表汇总、风险分析 | 测试报告及遗留观察项 |

贡献到社区的补丁遵循“谁开发谁测试”的原则；本轮由适配验证人员执行黑盒构建、指定用例及speed对照验证，不替代补丁作者提供的单元测试、正确性测试和代码评审。

# 4 测试分析设计策略

## 4.1 新增feature测试设计策略

| 序号 |                                         Feature/补丁                                         |                                  重点                                  |                                                  设计思路                                                   |    备注    |
| ---- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------- |
| 1    | Feature-support-SM2-CMS-signature.patch、 Feature-use-default-id-if-SM2-id-is-not-set.patch | SM2汇编优化                                                            | `openssl speed -evp sm2`对照；03-test_internal_sm2.t通过                                                    | Patch2-3  |
| 2    | backport-riscv-sha256-instruction-reordering.patch                                          | SHA256指令重排优化                                                     | 记录16～1024字节分组speed对照（基线C实现/优化后）                                                              | Patch6027 |
| 3    | backport-riscv-SM4-CBC-Assembly-Optimization.patch                                          | SM4-CBC加解密汇编优化（4/8-block批量处理、vrgather IV更新、解密指令重排） | 两版构建对照（基线跳过本补丁，走generic C路径）；sm4-cbc speed全分组加解密对照；30-test_evp含新增34字节非对齐向量 | Patch6028 |
| 4    | backport-riscv-AES-128-CBC-Decryption-Optimization.patch                                    | AES-128-CBC解密性能优化                                                | aes-128-cbc speed加/解密对照；关注解密小分组是否回退                                                          | Patch6029 |
| 5    | backport-riscv-SM4-XTS-Assembly-Optimization.patch                                          | SM4-XTS加解密汇编优化                                                  | sm4-xts speed加/解密对照；依赖Patch6028须在其后应用                                                           | Patch6052 |

## 4.2 继承feature/组件测试设计策略

- 对上游3.5.6继承代码采取“构建验证 + make test指定用例 + 指定speed路径验证”，不做完整功能覆盖。
- make test覆盖344个测试文件4300余项用例，作为继承质量的整体信号；其中30-test_evp（含各算法标准测试向量）、03-test_internal_sm2/sm4、20-test_speed为本轮重点观察用例。
- AES-128-CBC对照测试同时观察加/解密两组数据，用于发现小分组下的潜在回退（如16字节解密），回退幅度在正常波动范围内仅记录、不判缺陷。
- FIPS模块、SSL协议一致性、QUIC等专项不属于本轮评价范围；make test中相关用例结果只说明构建完整性，不在本策略中作专项质量评价。
- 不开展旧版本升级、ABI/API兼容、应用集成或下游业务回归。

## 4.3 专项测试策略

### 4.3.1 安全测试

本轮不开展漏洞扫描、模糊测试、渗透测试、权限或安全配置测试。源码包按不可信输入处理，在独立新建目录中解包和构建；不安装到系统目录，不覆盖系统已有OpenSSL库。CVE补丁仅验证应用成功与用例通过，不重复开展漏洞复现验证。

### 4.3.2 可靠性测试

本轮仅检查构建和指定用例的短期运行可靠性：进程正常结束、退出码为0、无段错误/中止/超时、输出完整。speed测试执行多轮（SM4-CBC对照两版各3轮）并检查轮间波动，波动大于阈值时增加轮次；不开展长时间压力、故障注入、内存泄漏、并发或异常输入测试。

### 4.3.3 性能测试

| 指标大项 | 指标小项 | 指标值/验收策略 | 说明 |
|----------|----------|-----------------|------|
| RSA2048 | sign/s、verify/s | 正常退出并输出有效速率；记录实测值及对照提升比 | 无实机基线，不设数值阈值 |
| SM2 | sign/s、verify/s | 同上 | 无实机基线，不设数值阈值 |
| AES-128-CBC | 16/64/256/1024/8192/16384字节加/解密 | 正常退出并输出完整分组数据 | 记录加/解密两组，关注解密小分组回退 |
| SM4-CBC | 16/64/256/1024/8192/16384字节 | 正常退出并输出完整分组数据 | 两版构建对照各3轮取平均；轮间波动<1% |
| SM4-XTS | 各分组加/解密 | 正常退出并输出完整分组数据 | 当前记录补丁提交说明仿真数据，实测待开展 |
| SHA256 | 各分组 | 正常退出并输出完整分组数据 | 当前记录补丁提交说明数据，实测待开展 |
| 构建质量 | 编译错误与用例失败 | 构建错误为0；失败用例逐项归因披露 | 环境因素失败须与无干扰轮次交叉验证 |
| 执行完整性 | 指定speed命令退出码 | 6项算法全部为0 | 这是本轮主要功能层面的通过准则 |

性能数据单位沿用openssl speed报告的kB/s或次/s，对照测试取多轮平均；无同环境基线的项目仅记录绝对值，不计算提升比例，不开展跨平台横向比较。

### 4.3.4 兼容性测试

| 兼容性类别 | 覆盖策略 | 结论边界 |
|------------|----------|----------|
| 操作系统兼容 | 在openEuler 24.03 LTS-SP2/SP3、riscv64环境原生构建运行 | 不等同于SP5认证 |
| 处理器扩展 | 核对V、Zvbb、Zvkned、Zvksed等ISA扩展；vsetvli探针确认VLEN=128 | 不声称覆盖其他VLEN或无向量扩展环境 |
| 升级兼容性 | 本轮不涉及 | 不输出升级结论 |
| 南向兼容性 | 仅QEMU riscv-virtio虚拟平台 | 不覆盖物理RISC-V开发板/服务器 |
| 北向兼容性 | 本轮不涉及应用/libcrypto/libssl API/ABI测试 | 不输出北向兼容结论 |

### 4.3.5 资料测试

| 手册名称 | 覆盖策略 | 中英文测试策略 |
|----------|----------|----------------|
| openssl.spec | 核对版本、发布号、Source0、Patch清单及构建步骤 | 英文技术字段与源码包交叉核对 |
| 补丁提交说明 | 核对补丁目的、上游PR引用及验证数据说明 | 与实际构建结果交叉核对 |
| 测试策略与测试报告 | 中文编写，命令、补丁名和程序名保留英文 | 保持版本、结果和限制说明一致 |

# 5 测试执行策略

## 5.1 测试计划

| 阶段 | 测试活动 | 输入 | 输出/完成条件 |
|------|----------|------|---------------|
| 环境检查 | 核对OS、内核、CPU及扩展、内存、编译工具及磁盘 | 指定服务器 | 环境记录完整，构建工具可用，扩展满足要求 |
| 源码准备 | 解包、版本核对、补丁排序 | 服务器源码与补丁目录 | 独立工作目录及两版源码树（基线/优化） |
| 适配构建 | 应用全部补丁并执行Configure、make | 上游tar包和补丁 | patch日志、build.log、apps/openssl |
| 正确性验证 | make test（重点30-test_evp、03-test_internal_sm2/sm4） | 已构建源码树 | 用例日志、PASS统计；失败项归因 |
| 指定用例执行 | 两版构建分别运行6项算法speed（SM4-CBC各3轮） | 已构建apps/openssl | 每用例独立日志、退出码均为0 |
| 结果分析 | 汇总对照吞吐、提升比例、失败项和限制 | 原始日志 | 测试报告、观察项清单 |

## 5.2 测试重点

1. 严格按spec顺序应用补丁；基线版跳过被测优化补丁时，须核查其依赖补丁并恢复被半应用的文件，避免编译失败干扰判断。
2. 以独立进程的退出码作为指定用例通过依据，避免仅凭日志中出现吞吐值判定通过。
3. SM4-CBC对照测试确认基线版SM4-CBC确实走通用C实现路径（检查cipher_sm4_hw_rv64i.inc分派），防止基线失真。
4. 区分构建成功、性能记录和性能达标三个概念；无实机基线时不作达标承诺。
5. 明确QEMU实际环境与SP5源码分支之间的结论边界。
6. speed测试规避http_proxy等环境干扰；make test失败项须归因为环境因素或代码缺陷，不得混同。

## 5.3 入口标准

- 指定服务器可访问，磁盘和内存满足原生构建需求。
- 源码包及全部补丁完整，spec版本和补丁顺序可核对。
- gcc、make、perl及patch工具可用。
- 工作目录为独立新建目录，不覆盖既有源码或系统安装文件。

## 5.4 出口标准

- 全部补丁应用成功（基线版跳过项及原因已披露），无未处理拒绝块。
- Configure/make成功，构建错误为0。
- make test指定用例全部PASS；非环境因素失败为0。
- RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256共6项指定speed测试均独立执行完成，退出码全部为0，日志完整。
- 实测吞吐、运行轮次、对照基线说明及环境信息已汇总。
- 所有构建警告、用例失败归因和性能异常观察均已披露；阻塞问题为0。
- 报告明确未覆盖项，不将本轮结果扩大解释为SP5实机、全功能或性能达标认证。

# 6 附件

## 6.1 指定测试命令清单

```text
apps/openssl speed -elapsed -seconds <N> rsa2048
apps/openssl speed -elapsed -seconds <N> -evp sm2
apps/openssl speed -elapsed -seconds <N> -evp aes-128-cbc
apps/openssl speed -elapsed -seconds <N> -evp sm4-cbc
apps/openssl speed -elapsed -seconds <N> -evp sm4-xts
apps/openssl speed -elapsed -seconds <N> -evp sha256
```

正确性验证重点用例：

```text
30-test_evp.t               # 各算法标准测试向量（含SM4-CBC补丁新增34字节非对齐向量）
03-test_internal_sm2.t      # SM2内部测试
03-test_internal_sm4.t      # SM4内部测试
20-test_speed.t             # speed命令自检
```

## 6.2 构建与执行命令基线

```bash
# 在独立目录解包上游tar包，并按openssl.spec顺序应用全部补丁
# 优化版：应用全部补丁；基线版：跳过被测优化补丁（如Patch6028及依赖它的Patch6052）

./Configure --prefix=<install-dir> --openssldir=<install-dir>/ssl --libdir=lib \
    zlib enable-camellia enable-seed enable-rfc3779 enable-cms enable-md2 enable-rc5 \
    enable-fips no-mdc2 no-ec2m enable-sm2 enable-sm4 enable-buildtest-c++ \
    shared linux64-riscv64 -O2 -g -DPURIFY -Wl,--allow-multiple-definition
make -j20

# 正确性验证（避免代理干扰，按需取消http_proxy或设置no_proxy=localhost）
LD_LIBRARY_PATH=. make test

# 在源码树根目录逐一执行附件6.1中的speed命令，并分别保存stdout/stderr和退出码
# 对照测试：基线版与优化版各执行相同轮次（建议≥3轮），取平均值计算提升比例
LD_LIBRARY_PATH=. ./apps/openssl speed -elapsed -seconds 3 -evp sm4-cbc
```
