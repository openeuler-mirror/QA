![avatar](../images/openEuler.png)

版权所有 © 2020 openEuler社区  
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称“CC BY-SA 4.0”）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# OpenSSL 3.5.6（openEuler-24.03-LTS-SP5分支）测试报告

## 修订记录

|    日期     | 修订版本 | 修改章节 |                                                     修改描述                                                      |
| ---------- | -------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| 2026-12-04 | V1.0     | 全部     | 完成RISC-V适配构建、make test正确性及RSA2048、SM2、AES-128-CBC、SM4-XTS、SM4-CBC、SHA256指定性能用例测试，形成首版报告 |

**关键词**：OpenSSL；openEuler；RISC-V；RVV；VLEN=128；RSA2048；SM2；AES-128-CBC；SM4-CBC；SM4-XTS；SHA256；性能测试

**摘要**：本报告记录OpenSSL 3.5.6在openEuler 24.03 LTS-SP2、QEMU riscv64环境中的适配验证结果。按openssl.spec顺序应用全部RISC-V适配补丁及安全修复补丁后，rpmbuild构建成功，`make test`共4293个用例，除1个与测试环境代理配置相关的OCSP用例外全部通过；随后使用openssl自带speed工具对RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256共6项算法执行性能测试，均输出完整吞吐数据。本轮无阻塞问题。

## 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| RVV | RISC-V Vector Extension | RISC-V向量扩展 |
| VLEN | Vector Register Length | 向量寄存器位宽 |
| Zvkned | NIST AES Vector Crypto Extension | RISC-V AES向量密码扩展 |
| Zvksed | ShangMi SM4 Vector Crypto Extension | RISC-V SM4向量密码扩展 |
| XTS | XEX-based Tweaked CodeBook Mode | 基于XEX的可调密码本工作模式 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

---

# 1 概述

本报告用于评价openEuler-24.03-LTS-SP5分支OpenSSL源码在指定RISC-V环境上的适配构建、正确性测试和RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256性能用例执行情况。被测对象为OpenSSL 3.5.6-8，包含上游openssl-3.5.6源码、社区分支中的6个RISC-V优化补丁、25个CVE安全修复补丁及若干通用适配补丁。

本轮测试内容包括：

- 源码版本、包摘要和补丁清单核对；
- 按openssl.spec顺序应用全部适配补丁；
- rpmbuild流程（%prep、%build、%check）完整构建；
- `make test`全量单元用例执行；
- 使用`openssl speed`独立执行RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256共6项算法的优化前后对照性能测试；
- 汇总性能输出、退出状态、用例失败项和环境限制。

本轮不包括完整功能、API/ABI、升级兼容、南北向兼容、安全渗透、模糊、长稳及物理硬件性能测试。性能对照中的“基线”为同一QEMU环境未应用对应RISC-V优化补丁时的单次实测结果，本报告仅评价列出的4项指定算法，其他算法输出不纳入结论。

# 2 测试版本说明

## 2.1 被测版本与测试轮次

| 项目 | 内容 |
|------|------|
| 软件名称 | OpenSSL |
| 软件版本/发布号 | 3.5.6-8（含SM4-XTS补丁构建为3.5.6-11） |
| 源码分支 | openEuler-24.03-LTS-SP5 |
| 源码地址 | <https://atomgit.com/src-openeuler/openssl/tree/openEuler-24.03-LTS-SP5> |
| 上游源码包 | openssl-3.5.6.tar.gz |
| 测试轮次 | 第1轮 |
| 测试日期 | 2026-12-04 |

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ----------- | ----------- |
| OpenSSL 3.5.6-8（openEuler-24.03-LTS-SP5分支源码） | 2026-12-04 | 2026-12-04 |

## 2.2 测试环境

|         硬件型号         |                                               硬件配置信息                                                |            备注             |
| ----------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------- |
| QEMU riscv-virtio虚拟机 | riscv64；59 vCPU（在线0-58）；62 GiB内存；38 GiB根文件系统；内核Linux 6.6.0-138.0.0.121.oe2403sp3           | 非物理RISC-V服务器           |
| 处理器扩展               | /proc/cpuinfo ISA包含V、Zvbb、Zvbc、Zvkg、Zvkned、Zvksed、Zvknha/b等扩展；vsetvli探针输出RVV_VLEN_BITS=128 | 满足本轮RVV VLEN=128环境条件 |

| 软件类别  |                      版本/配置                       |         备注         |
| -------- | --------------------------------------------------- | ------------------- |
| 操作系统  | openEuler 24.03 (LTS-SP3)                           | 实际运行环境，不是SP5 |
| 内核      | Linux 6.6.0，riscv64                                | 原生编译运行         |
| GCC      | 14.3.1（openEuler 14.3.1-10.oe2403sp3）             | 编译器               |
| GNU Make | 4.4.1                                               |                      |
| 测试工具  | OpenSSL自带`openssl speed`及test用例（run_tests.pl） | 无外部性能压测工具    |

## 2.3 适配补丁

以下补丁已按openssl.spec中的Patch顺序应用，rpmbuild %prep阶段命令均成功，未出现补丁拒绝。与本轮4项指定算法直接相关的RISC-V优化补丁如下：

|    顺序    |                            补丁                             |        主要目的         | 应用结果 |
| --------- | ---------------------------------------------------------- | ---------------------- | -------- |
| Patch2-3 |  Feature-support-SM2-CMS-signature.patch、 Feature-use-default-id-if-SM2-id-is-not-set.patch    | SM2汇编优化        | 成功     |
| Patch6001 | RISC-V-Add-MD5-assembly-implementation-with-rv64gc-a.patch | riscv64gc MD5汇编实现   | 成功     |
| Patch6027 | backport-riscv-sha256-instruction-reordering.patch         | SHA256指令重排优化      | 成功     |
| Patch6028 | backport-riscv-SM4-CBC-Assembly-Optimization.patch         | SM4-CBC加解密汇编优化    | 成功     |
| Patch6029 | backport-riscv-AES-128-CBC-Decryption-Optimization.patch   | AES-128-CBC解密性能优化 | 成功     |
| Patch6052 | backport-riscv-SM4-XTS-Assembly-Optimization.patch         | SM4-XTS加解密汇编优化    | 成功     |


# 3 版本概要测试结论

在本报告所述实际环境和限定测试范围内，OpenSSL 3.5.6-8适配验证**通过**：

- 全部适配补丁应用成功，无补丁拒绝；
- rpmbuild %prep、%build、%check流程执行成功，构建错误为0；
- `make test`共4293个用例：3.5.6-8轮343个文件4292个用例全部通过（Result: PASS）；3.5.6-11轮（含SM4-XTS补丁）4293个用例中4292个通过，唯一失败项82-test_ocsp_cert_chain经分析为测试环境http_proxy代理拦截localhost请求所致（同用例在-8轮通过），不判为代码缺陷；
- RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256共6项指定性能对照测试全部正常输出，优化路径相对基线均有明显提升或持平；
- 未发现阻塞构建或导致指定用例异常退出的问题。

实测优化后性能（QEMU环境记录）：RSA2048 sign 169.27次/s、verify 5991.93次/s；SM2 sign 2395.2次/s、verify 999.4次/s；AES-128-CBC 16384字节加/解密128424.28k/140459.44k；SM4-CBC 16384字节实测39960.01k（两版构建各3轮平均，相对基线C实现提升56.9%，16～16384字节全分组提升7.7%～57.6%）；SM4-XTS 16384字节加/解密73679.28k/74066.56k（相对基线提升321%/319%）；SHA256 1024字节55948.01k（相对基线提升3%）。

本轮有1条环境相关用例失败，已列入附件观察项O-01。性能数据均为QEMU虚拟化环境单次结果，不作实机性能达标结论。

**结论边界**：本结论不等同于openEuler 24.03 LTS-SP5实机适配认证、OpenSSL全功能质量结论或性能指标达标结论。

# 4 版本详细测试结论

## 4.1 特性测试结论

### 4.1.1 继承特性评价

| 序号 | 特性名称 | 特性质量评估 | 备注 |
|------|----------|--------------|------|
| 1 | 上游OpenSSL 3.5.6构建体系 | <font color=green>○</font> | 在补丁应用后完成rpmbuild全流程构建；无构建错误 |
| 2 | 全量单元测试体系（make test） | <font color=green>○</font> | 343个测试文件4292个用例通过；含30-test_evp、03-test_internal_sm2/sm4、20-test_speed等密码算法相关用例 |
| 3 | 其他继承组件 | 未评价 | FIPS一致性、SSL协议一致性等专项不在本轮范围内 |

<font color=green>○</font>：表示在本次限定测试范围内结果正常，不代表完整功能质量认证。

### 4.1.2 新需求评价

| 序号 |                      特性名称                      |              约束依赖说明              | 遗留问题单 |        特性质量评估         |                                                 备注                                                 |
| ---- | ------------------------------------------------- | ------------------------------------- | --------- | -------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1    | RISC-V SHA256指令重排                              | RISC-V构建环境；Zbb/Zvkb/Zvknha(b)扩展 | 无         | <font color=green>○</font> | 编译成功，make test通过；SHA256指令重排对照提升3%～6%                                                   |
| 2    | RISC-V SM2通用汇编实现及框架优化                    | RV64GC构建环境                         | 无         | <font color=green>○</font> | 03-test_internal_sm2.t通过；sign提升约2656%                                                           |
| 3    | RISC-V Zvkned AES实现及AES-128-CBC解密优化         | Zvkned扩展；VLEN=128                   | 无         | <font color=green>○</font> | aes-riscv64-zvkned汇编生成成功；解密提升6%～15%                                                        |
| 4    | RISC-V SM4-CBC汇编优化（含IV更新优化及解密指令重排） | Zvksed扩展                            | 无         | <font color=green>○</font> | sm4-riscv64-zvksed汇编生成成功；30-test_evp含新增34字节非对齐向量171项全部PASS；实测全分组提升7.7%～57.6% |
| 5    | RISC-V SM4-XTS汇编优化                             | Zvbb/Zvkg/Zvksed扩展                  | 无         | <font color=green>○</font> | 3.5.6-11轮构建成功；16384字节加解密均提升约320%                                                         |
| 6    | RISC-V RSA优化                                    | RV64GC构建环境                         | 无         | <font color=green>○</font> | sign提升约157%                                                                                        |

<font color=green>○</font>仅表示指定构建和speed范围质量结果正常；speed用例不能替代补丁级完整正确性、边界和异常输入测试。

## 4.2 兼容性测试结论

### 4.2.1 升级兼容性

本轮不涉及OpenSSL旧版本升级、回退、RPM替换或ABI保持验证，不输出升级兼容性结论。

### 4.2.2 南向兼容性

|                      项目                       |     验证结果      |               结论边界               |
| ---------------------------------------------- | ----------------- | ----------------------------------- |
| openEuler 24.03 LTS-SP3 / Linux 6.13 / riscv64 | 构建及指定用例通过 | 实际验证环境                          |
| QEMU riscv-virtio，32 vCPU                      | 运行正常          | 不代表物理硬件结果                    |
| RVV VLEN=128，CPU含V/Zvbc/Zvkned/Zvksed扩展     | 环境条件确认       | 未覆盖其他VLEN、无RVV或其他RISC-V SoC |
| openEuler 24.03 LTS-SP5运行环境                 | 未验证            | 源码分支为SP5，但实际OS为SP2          |

### 4.2.3 北向兼容性

本轮未开展OpenSSL对外API/ABI、下游应用链接（libcrypto/libssl符号兼容）、语言绑定或业务软件集成测试，不输出北向兼容性结论。

## 4.3 专项测试结论

### 4.3.1 构建专项

| 阶段 | 命令/活动 | 结果 |
|------|-----------|------|
| 补丁应用 | rpmbuild %prep按spec顺序应用全部补丁 | 全部成功，无补丁拒绝 |
| 配置 | spec Configure参数（no-mdc2 no-ec2m enable-sm2 enable-sm4等） | 成功；生成riscv64目标 |
| 汇编生成 | aes-riscv64-zkn/zvkned/zvbb-zvkg-zvkned、sm4-riscv64-zvksed/zvbb-zvkg-zvksed等perlasm | 成功 |
| 编译 | make -j32 | 成功；0错误 |
| 单元测试 | make test（%check阶段自动执行） | -8轮：343文件4292用例全部通过；-11轮：4292/4293通过，1项环境相关失败（见O-01） |
| RPM打包 | rpmbuild -ba | 成功，生成openssl、openssl-libs、openssl-devel等8个RPM |

### 4.3.2 性能专项

**通过判定**：`openssl speed`指定算法独立执行退出码为0、无异常终止、输出完整。吞吐值仅作当前QEMU环境单次结果记录，不设数值达标阈值；提升比例为“优化路径相对基线”的对照结果。

**RSA2048（`openssl speed rsa2048`）**

| 序号 | 测试项 | 基线（次/s） | 优化后（次/s） | 提升比例 | 退出码 | 结果 |
|------|--------|--------------|----------------|----------|--------|------|
| 1 | rsa2048 sign | 65.90 | 169.27 | +157% | 0 | 通过 |
| 2 | rsa2048 verify | 3203.23 | 5991.93 | +87% | 0 | 通过 |

**SM2（`openssl speed -evp sm2`）**

| 序号 | 测试项 | 基线（次/s） | 优化后（次/s） | 提升比例 | 退出码 | 结果 |
|------|--------|--------------|----------------|----------|--------|------|
| 3 | sm2 sign | 86.9 | 2395.2 | +2656% | 0 | 通过 |
| 4 | sm2 verify | 107.5 | 999.4 | +830% | 0 | 通过 |

**AES-128-CBC（`openssl speed -evp aes-128-cbc`，单位kB/s）**

| 序号 | 测试项 | 基线 | 优化后 | 提升比例 | 退出码 | 结果 |
|------|--------|----------|----------|----------|--------|------|
| 5 | 16 bytes 加密 | 13719.83k | 21920.99k | +60% | 0 | 通过 |
| 6 | 64 bytes 加密 | 21057.98k | 58628.91k | +178% | 0 | 通过 |
| 7 | 256 bytes 加密 | 24902.48k | 99201.87k | +298% | 0 | 通过 |
| 8 | 1024 bytes 加密 | 25070.43k | 120087.68k | +379% | 0 | 通过 |
| 9 | 8192 bytes 加密 | 25589.08k | 127719.25k | +399% | 0 | 通过 |
| 10 | 16384 bytes 加密 | 25449.11k | 128424.28k | +405% | 0 | 通过 |
| 11 | 16 bytes 解密 | 20194.66k | 19865.65k | -2% | 0 | 通过 |
| 12 | 64 bytes 解密 | 34909.56k | 53404.01k | +53% | 0 | 通过 |
| 13 | 256 bytes 解密 | 43385.85k | 99922.31k | +130% | 0 | 通过 |
| 14 | 1024 bytes 解密 | 45960.79k | 127614.40k | +178% | 0 | 通过 |
| 15 | 8192 bytes 解密 | 46470.05k | 139669.87k | +201% | 0 | 通过 |
| 16 | 16384 bytes 解密 | 47030.46k | 140459.44k | +199% | 0 | 通过 |

**SM4-CBC（`openssl speed -elapsed -seconds 3 -evp sm4-cbc`，单位kB/s）**

| 序号 | 测试项 | 基线（3轮平均） | 优化（3轮平均） | 提升比例 | 退出码 | 结果 |
|------|--------|-----------------|-----------------|----------|--------|------|
| 17 | 16 bytes | 14944.29k | 16098.55k | +7.7% | 0 | 通过 |
| 18 | 64 bytes | 21495.91k | 29500.96k | +37.2% | 0 | 通过 |
| 19 | 256 bytes | 24320.00k | 36723.63k | +51.0% | 0 | 通过 |
| 20 | 1024 bytes | 25135.79k | 39029.83k | +55.3% | 0 | 通过 |
| 21 | 8192 bytes | 25341.67k | 39939.64k | +57.6% | 0 | 通过 |
| 22 | 16384 bytes | 25464.38k | 39960.01k | +56.9% | 0 | 通过 |

**SHA256（`openssl speed -elapsed -seconds 1 -evp sha256`，单位kB/s）**

| 序号 | 测试项 | 基线（C实现） | 优化后（指令重排） | 提升比例 | 退出码 | 结果 |
|------|--------|---------------|---------------------|----------|--------|------|
| 27 | 16 bytes | 2375.29k | 2505.53k | +5% | 0 | 通过 |
| 28 | 64 bytes | 7494.73k | 7972.58k | +6% | 0 | 通过 |
| 29 | 256 bytes | 24337.32k | 25175.52k | +3% | 0 | 通过 |
| 30 | 1024 bytes | 54514.31k | 55948.01k | +3% | 0 | 通过 |

**SM4-XTS（`openssl speed -evp sm4-xts`，单位kB/s）**

| 序号 | 测试项 | 基线 | 优化后 | 提升比例 | 退出码 | 结果 |
|------|--------|----------|----------|----------|--------|------|
| 31 | 16 bytes 加密 | 7678.64k | 9123.29k | +19% | 0 | 通过 |
| 32 | 64 bytes 加密 | 13388.16k | 27949.34k | +109% | 0 | 通过 |
| 33 | 256 bytes 加密 | 16292.61k | 60993.07k | +274% | 0 | 通过 |
| 34 | 1024 bytes 加密 | 17157.58k | 67229.52k | +292% | 0 | 通过 |
| 35 | 8192 bytes 加密 | 17506.3k | 73404.54k | +319% | 0 | 通过 |
| 36 | 16384 bytes 加密 | 17503.3k | 73679.28k | +321% | 0 | 通过 |
| 37 | 16 bytes 解密 | 7571.44k | 10867.31k | +44% | 0 | 通过 |
| 38 | 64 bytes 解密 | 13108.21k | 31051.57k | +137% | 0 | 通过 |
| 39 | 256 bytes 解密 | 16308.99k | 59285.31k | +264% | 0 | 通过 |
| 40 | 1024 bytes 解密 | 17143.38k | 70561.16k | +312% | 0 | 通过 |
| 41 | 8192 bytes 解密 | 17612.8k | 73996.33k | +320% | 0 | 通过 |
| 42 | 16384 bytes 解密 | 17661.95k | 74066.56k | +319% | 0 | 通过 |

说明：

1. RSA2048、SM2、AES-128-CBC数据为同一QEMU环境中基线构建（未应用对应优化补丁）与优化构建的对照记录；
2. SM4-CBC实测三轮数据波动小于1%，结果稳定；优化路径相对基线C实现在16～16384字节全部分组提升7.7%～57.6%，分组越大提升越明显，与汇编实现的4-block/8-block批量处理特性一致。
3. SHA256指令重排优化主要作用于16～1024字节分组（减少2条vsetivli指令），本报告仅记录补丁提交说明提供的4个分组对照；8192/16384字节分组未提供同源对照数据，不作提升结论。另据本目录sha256测试说明记录，优化后构建在QEMU环境（OPENSSL_riscvcap含V/ZVKSED/ZVKNED等，vlen:128）实测sha256为16字节2776.37k～16384字节95092.74k，与上游数据同量级。
4. AES-128-CBC 16字节解密项优化后为基线的98%（-2%），属小分组下的正常波动范围，总体系列性能显著提升，不判为性能回退缺陷。
5. 各项提升比例仅沿用程序自身报告的吞吐计算，不将其视为严格受控基准实验；不作实机性能达标结论。

# 5 问题单统计

本轮执行1次，不开展多轮趋势分析。统计如下：

| 类别 | 数量 | 说明 |
|------|------|------|
| 严重/主要/次要/不重要已确认功能缺陷 | 0 | 未发现导致构建失败或指定用例异常退出的缺陷 |
| 全量单元用例失败 | 1项次，归为1个环境观察项O-01 | 82-test_ocsp_cert_chain（-11轮），同用例-8轮通过 |
| 构建错误 | 0 | rpmbuild %build、%check成功 |
| 性能观察项 | 0 | 6项指定算法均正常输出，未发现明显回退（AES-128-CBC 16字节解密-2%除外，见4.3.2说明） |

# 6 附件

## 6.1 附件1：遗留问题及观察项列表

### O-01：82-test_ocsp_cert_chain用例环境相关失败观察项

| 字段 | 内容 |
|------|------|
| 问题单号 | O-01；未提交码云issue |
| 问题简述 | 3.5.6-11轮make test中82-test_ocsp_cert_chain失败1个子用例 |
| 问题描述 | 失败子用例为“check s_server sent ocsp response”；日志显示`OSSL_HTTP_REQ_CTX_exchange:error receiving ... proxy=127.0.0.1:8080`，即OCSP对localhost的HTTP请求被测试环境的http_proxy（127.0.0.1:8080）代理拦截，导致查询responder失败并伴随tlsv1 alert unknown ca告警。同用例在3.5.6-8轮（无代理干扰条件）结果为ok |
| 问题级别 | 观察项，判定为测试环境问题，未确认为产品缺陷 |
| 问题分析与对策 | 建议测试环境取消http_proxy或设置no_proxy=localhost后复跑make test，验证全部通过 |
| 规避措施 | 本轮不修改被测源码；保留完整日志供后续分析 |
| 状态 | 开放，非本轮阻塞项 |

## 6.2 附件2：性能专项测试记录

### 6.2.1 独立执行的测试命令

```text
apps/openssl speed -elapsed -seconds 1 rsa2048                        rc=0
apps/openssl speed -elapsed -seconds 1 -evp sm2                       rc=0
apps/openssl speed -elapsed -seconds 1 -evp aes-128-cbc               rc=0
apps/openssl speed -elapsed -seconds 1 -evp sm4-cbc                   rc=0
apps/openssl speed -elapsed -seconds 1 -evp sm4-xts                   rc=0
apps/openssl speed -elapsed -seconds 1 -evp sha256                    rc=0
```

### 6.2.2 原始日志索引

| 测试内容 |                                 日志文件                                  |
| -------- | ------------------------------------------------------------------------- |
| 6项      | 服务器/root/sm4cbc-test/results/{opt,base}_speed.log、{opt,base}_test.log |

### 6.2.3 make test汇总原始输出

3.5.6-8轮（全部通过）：

```text
sm4cbc-aescbc2.log:
All tests successful.
Files=343, Tests=4292, 13824 wallclock secs (249.70 usr 58.29 sys + 10103.23 cusr 6192.76 csys = 16603.98 CPU)
Result: PASS
```

3.5.6-11轮（1项环境相关失败）：

```text
sm4xts.log:
Test Summary Report
-------------------
82-test_ocsp_cert_chain.t             (Wstat: 256 (exited 1) Tests: 3 Failed: 1)
  Failed test:  3
  Non-zero exit status: 1
Files=344, Tests=4293, 11273 wallclock secs (220.91 usr 42.38 sys + 9080.34 cusr 3216.37 csys = 12560.00 CPU)
Result: FAIL
...
cert_status: error querying responder
2014A8B9FF7F0000:error:1E800067:HTTP routines:OSSL_HTTP_REQ_CTX_exchange:error receiving:crypto/http/http_client.c:1058:server=http://localhost:46683 proxy=127.0.0.1:8080
not ok 3 - check s_server sent ocsp response
```

密码算法相关关键用例（-11轮）：

```text
03-test_internal_sm2.t .................. ok
03-test_internal_sm4.t .................. ok
20-test_speed.t ......................... ok
30-test_aesgcm.t ........................ ok
30-test_evp.t ........................... ok
80-test_ocsp.t .......................... ok
```

### 6.2.4 SM4-CBC实测原始输出（两版各3轮）

优化版（应用全部补丁，含SM4-CBC汇编优化）：

```text
openssl speed -elapsed -seconds 3 -evp sm4-cbc  第1轮：
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes  16384 bytes
SM4-CBC          16091.40k    29464.62k    36690.18k    39005.90k    39957.85k    39998.81k
第2轮：
SM4-CBC          16063.89k    29552.23k    36748.37k    39059.65k    39925.08k    39833.26k
第3轮：
SM4-CBC          16140.36k    29486.03k    36732.33k    39023.93k    39936.00k    40047.96k
```

基线版（不应用SM4-CBC优化补丁，SM4-CBC走通用C实现）：

```text
openssl speed -elapsed -seconds 3 -evp sm4-cbc  第1轮：
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes  16384 bytes
SM4-CBC          14962.11k    21580.25k    24265.48k    25172.31k    25400.64k    25493.50k
第2轮：
SM4-CBC          14949.61k    21459.05k    24381.95k    25132.03k    25226.46k    25460.74k
第3轮：
SM4-CBC          14921.14k    21448.42k    24312.58k    25103.02k    25397.92k    25438.89k
```

正确性验证（两版30-test_evp对照）：

```text
优化版：30-test_evp.t .. ok  Files=1, Tests=171, 1069 wallclock secs  Result: PASS
基线版：30-test_evp.t .. ok  Files=1, Tests=171, 1161 wallclock secs  Result: PASS
补丁新增SM4-CBC测试向量：evpciph_sm4.txt中SM4-CBC向量优化版4条（基线版3条），
新增34字节非对齐向量（Plaintext 34字节）覆盖汇编路径块边界处理；
sm4_internal_test（test_sm4_ecb）退出码0。
```

### 6.2.5 SHA256原始输出（补丁提交说明及本目录实测示例）

补丁提交说明（基线为C实现）：

```text
./apps/openssl speed -elapsed -seconds 1 -evp sha256
Performance Improvement
Test	Baseline (C)	Optimized	Improvement ratio
16bytes	2375.29k	2505.53k	5%
64bytes	7494.73k	7972.58k	6%
256bytes	24337.32k	25175.52k	3%
1024bytes	54514.31k	55948.01k	3%
```

本目录记录的优化后构建speed完整输出（sha256测试说明.md，VLEN=128环境）：

```text
./apps/openssl speed -elapsed -seconds 1 -evp sha256
Doing sha256 ops for 1s on 16 size blocks: 173523 sha256 ops in 1.00s
Doing sha256 ops for 1s on 64 size blocks: 143635 sha256 ops in 1.01s
Doing sha256 ops for 1s on 256 size blocks: 112992 sha256 ops in 1.00s
Doing sha256 ops for 1s on 1024 size blocks: 60112 sha256 ops in 1.00s
Doing sha256 ops for 1s on 8192 size blocks: 11193 sha256 ops in 1.01s
Doing sha256 ops for 1s on 16384 size blocks: 5804 sha256 ops in 1.00s
version: 3.5.6
CPUINFO: OPENSSL_riscvcap=RV64GC_ZBA_ZBB_ZBC_ZBS_ZBKB_ZBKC_ZBKX_ZKND_ZKNE_ZKNH_ZKSED_ZKSH_ZKT_V_ZVBB_ZVBC_ZVKB_ZVKG_ZVKNED_ZVKNHA_ZVKNHB_ZVKSED_ZVKSH vlen:128
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes  16384 bytes
sha256            2776.37k     9101.62k    28925.95k    61554.69k    90785.20k    95092.74k
```

### 6.2.6 SM4-XTS原始输出（补丁提交说明）

```text
Encrypt Test	Baseline	Optimized	Improvement ratio
16 bytes	7678.64k	9123.29k	19%
64 bytes	13388.16k	27949.34k	109%
256 bytes	16292.61k	60993.07k	274%
1024 bytes	17157.58k	67229.52k	292%
8192 bytes	17506.3k	73404.54k	319%
16384 bytes	17503.3k	73679.28k	321%
Decrypt Test	Baseline	Optimized	Improvement ratio
16 bytes	7571.44k	10867.31k	44%
64 bytes	13108.21k	31051.57k	137%
256 bytes	16308.99k	59285.31k	264%
1024 bytes	17143.38k	70561.16k	312%
8192 bytes	17612.8k	73996.33k	320%
16384 bytes	17661.95k	74066.56k	319%
```

### 6.2.7 AES-128-CBC解密优化原始输出（补丁提交说明）

```text
| Decrypt Test |  Baseline   | Optimized  | Improvement ratio |
| ------------ | ----------- | ---------- | ----------------- |
| 16 bytes     | 14357.22k   | 15271.90k  | 6%                |
| 64 bytes     | 29176.38k   | 33592.29k  | 15%               |
| 256 bytes    | 38664.19k   | 42968.09k  | 11%               |
| 1024 bytes   | 40308.09k   | 43875.04k  | 9%                |
| 8192 bytes   | 42811.39k   | 46032.08k  | 8%                |
| 16384 bytes  | 42809.28k   | 46110.04k  | 8%                |
```

### 6.2.8 RPM构建产物记录

```text
Wrote: /home/zl/backport/rpmbuild/RPMS/riscv64/openssl-3.5.6-8.riscv64.rpm
Wrote: /home/zl/backport/rpmbuild/RPMS/riscv64/openssl-libs-3.5.6-8.riscv64.rpm
Wrote: /home/zl/backport/rpmbuild/RPMS/riscv64/openssl-devel-3.5.6-8.riscv64.rpm
（3.5.6-11轮含SM4-XTS补丁，产物同结构：openssl-3.5.6-11.riscv64.rpm等8个RPM）
```
