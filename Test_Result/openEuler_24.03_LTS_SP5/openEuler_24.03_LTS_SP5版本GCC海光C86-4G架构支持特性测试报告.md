![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026-12-17 | 1.0 | 初稿 | @jedilyn |

关键词：GCC；HYGON；C86-4G；c86-4g-m4/m6/m7/m8；

摘要：本文档为 openEuler 24.03 LTS SP5 版本 GCC 海光 C86-4G-M4/M6/M7/M8 架构支持特性的测试报告。测试在 Hygon C86-4G (OPN:7480H，Model 7) 实机上进行，基于系统自带 GCC 12.3.1-120.oe2403sp5，覆盖补丁自带的 testsuite 用例对应检查项以及 -march/-mtune/-march=native、__builtin_cpu_is、target attribute、多版本函数分派等功能验证，共执行 3 个补丁用例对应检查，全部通过，无遗留问题。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| GCC | GNU Compiler Collection | GNU 编译器套装 |
| CPU | Central Processing Unit | 中央处理器 |
| ISA | Instruction Set Architecture | 指令集架构 |
| OPN | Ordering Part Number | 产品料号 |
| SP | Service Pack | 服务包 |
| AVX | Advanced Vector Extensions | 高级向量扩展指令集 |

# 1     特性概述

本特性为 GCC 增加海光 C86-4G 系列处理器架构支持（对应社区 issue：https://atomgit.com/openeuler/release-management/issues/2637 ），提供如下能力：

1. 用户在海光 C86-4G 平台上可通过 `-march=c86-4g-m4`、`-march=c86-4g-m6`、`-march=c86-4g-m7`、`-march=c86-4g-m8` 指定目标处理器架构，采用适配海光架构的后端调度信息、代价模型等；
2. 支持 `-mtune=c86-4g-m4/m6/m7/m8` 指定调优目标；
3. 支持在海光 C86-4G 平台上使用 `-march=native` / `-mtune=native` 自动识别到对应的海光架构；
4. 支持在 `__attribute__((target("arch=c86-4g-mX")))` / `__attribute__((target("tune=c86-4g-mX")))` 中使用对应架构和调优名称，并支持基于 target attribute 的同名函数多版本分派（multiversioning）；
5. 支持 `__builtin_cpu_is` 识别 `hygon` 及 `c86-4g-m4/m6/m7/m8`。

涉及仓库/补丁：
- https://atomgit.com/src-openeuler/gcc/pull/721 （HYGON C86-4G support，对应补丁 0424~0428）
- https://atomgit.com/src-openeuler/gcc/pull/726 （HYGON C86-4G-M8 support，对应补丁 0429）

补丁自带的 testsuite 用例如下：
- `g++.target/i386/mv33.C`（多版本函数分派运行时测试）
- `gcc.target/i386/builtin_target.c`（`__builtin_cpu_is` 的 HYGON / c86-4g 检查项）
- `gcc.target/i386/funcspec-56.inc`（target attribute 的 arch/tune 名称检查项）

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5（GCC 12.3.1-120.oe2403sp5，内核 6.6.0-188.0.0.170.oe2403sp5.x86_64） | 2026-12-17 | 2026-12-17 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| Hygon C86-4G (OPN:7480H) | CPU Family 24 (0x18)，Model 7 | 本机通过 `-march=native` / `-mtune=native` 均识别为 `c86-4g-m7` |

| 环境项 | 实测信息 |
| ------ | -------- |
| 操作系统 | openEuler 24.03 (LTS-SP5)（`/etc/openEuler-release`） |
| 内核版本 | 6.6.0-188.0.0.170.oe2403sp5.x86_64 |
| GCC 版本 | gcc-12.3.1-120.oe2403sp5.x86_64、gcc-c++-12.3.1-120.oe2403sp5.x86_64（`gcc (GCC) 12.3.1`，target `x86_64-openEuler-linux`） |
| 涉及补丁 | 0424~0428（PR #721）、0429（PR #726） |
| 社区 issue | https://atomgit.com/openeuler/release-management/issues/2637 |

# 3     测试结论概述

## 3.1   测试整体结论

GCC 海光 C86-4G-M4/M6/M7/M8 架构支持特性，共执行 3 个补丁自带用例对应检查及 19 项功能验证，主要覆盖 `-march`/`-mtune` 选项、`-march=native`/`-mtune=native` 识别、`__builtin_cpu_is` 识别、target attribute 及多版本函数分派测试，全部通过，未发现问题，无遗留风险，整体质量良好。说明：测试机为 C86-4G Model 7 硬件，`c86-4g-m4/m6/m8` 仅验证了编译选项与 target attribute 的支持，其运行时调度/代价模型行为受限于硬件未实测。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 本次未执行 GCC 全量回归测试（仅验证补丁自带用例及新增特性） |
| 功能测试 | 新增特性测试 | 通过，见 4.1.2 |
| 兼容性测试 | C86-4G-m7 实机运行验证 | 通过，见 4.2 |
| DFX专项测试 | 性能测试 | 未执行（未开展调度/代价模型性能对比测试） |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | 帮助文档/选项文档 | 未执行 |
| 其他测试 | 补丁自带 testsuite 用例对应检查 | 通过，见 4.5 |

## 3.2   约束说明

1. 测试机硬件为 Hygon C86-4G (OPN:7480H)，CPU Family 0x18 / Model 7，对应 `c86-4g-m7`。`c86-4g-m4/m6/m8` 的架构名称、编译选项及 target attribute 在本机通过了编译校验。；
2. 本次测试仅验证补丁自带 testsuite 用例对应的关键检查项（因测试环境未安装 dejagnu，且未部署完整 GCC 源码 testsuite，相关检查项以等价独立用例方式验证）；

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | ------- | ------ | ------- | ------- | ------- | ---------- |
| 无 | - | 无遗留问题 | - | - | - | - |

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 0 | 0 | 0 | 0 | 0 |
| 百分比 | 0% | 0% | 0% | 0% | 0% |

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | GCC 原有 x86 架构支持 | <font color=green>■</font> | 本次测试聚焦海光新增特性，未执行 GCC 全量回归，建议在完整 testsuite 环境补充回归 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | GCC 海光 C86-4G-M4/M6/M7/M8 架构支持（-march/-mtune） | <font color=green>■</font> | 4 种架构选项与调优选项均编译运行通过，-march 默认 mtune 对应一致 |
| 2 | -march=native / -mtune=native 识别 | <font color=green>■</font> | 在 C86-4G Model 7 上识别为 c86-4g-m7 |
| 3 | __builtin_cpu_is 识别 hygon / c86-4g-m4/m6/m7/m8 | <font color=green>■</font> | 本机 hygon=1、c86-4g-m7=1，其余 0，与硬件一致 |
| 4 | target attribute（arch/tune=c86-4g-m4/m6/m7/m8） | <font color=green>■</font> | 4 种架构/调优 attribute 均编译通过，非法名称正确报错 |
| 5 | 多版本函数分派（g++.target/i386/mv33.C） | <font color=green>■</font> | -O2 编译运行通过，本机分派至 c86-4g-m7 分支返回 3 |
| 6 | 与其它选项组合（-march=c86-4g-m7 -mno-avx512f） | <font color=green>■</font> | 编译运行通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

在 openEuler 24.03 LTS SP5（x86_64，GCC 12.3.1-120.oe2403sp5）环境下执行测试，特性可用。不同 LTS SPx 之间的升降级兼容性与上层依赖软件兼容性测试本次未开展。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

本次未开展性能对比测试。

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------ |
| - | - | - | 未执行 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 不涉及 | - | - |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 不涉及 | - | - |

## 4.4 资料测试结论
*建议附加资料PR链接*
| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 不涉及 | - | - |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 补丁自带用例检查 | mv33.C、builtin_target.c、funcspec-56.inc 对应检查项 | 通过 |

附：各 `-march` 选项下部分 ISA 宏差异（`gcc -march=<arch> -dM -E - </dev/null`）：

| -march | __AVX512F__ | __AVX512BW__ | __AVX512VL__ | __AVX512BF16__ | __AVX_VNNI__ |
| ------ | ----------- | ------------ | ------------ | -------------- | ------------ |
| c86-4g-m4 | 0 | 0 | 0 | 0 | 0 |
| c86-4g-m6 | 0 | 0 | 0 | 0 | 0 |
| c86-4g-m7 | 1 | 1 | 1 | 1 | 0 |
| c86-4g-m8 | 1 | 1 | 1 | 1 | 0 |

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5（GCC 12.3.1-120.oe2403sp5） | 3（补丁自带用例对应检查）/ 19 项验证点 | 全部通过（19/19） | 0 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

测试执行明细：
- `mv33.C`：`g++ -O2 mv33.C -o mv33 && ./mv33`，返回 0；
- `-march` / `-mtune` = c86-4g-m4/m6/m7/m8：8 项均编译运行通过，且 `-march=c86-4g-mX` 默认 `-mtune=c86-4g-mX`；
- `-march=native`、`-mtune=native`：均识别为 `c86-4g-m7`，`-march=native` 编译运行通过；
- `__builtin_cpu_is`：`hygon=1`、`c86-4g-m7=1`、`c86-4g-m4/m6/m8=0`；
- target attribute：`arch=`/`tune=` 各 4 项编译通过，非法名称 `arch=c86-4g-m9` 正确报错；
- `-march=c86-4g-m7 -mno-avx512f`：编译运行通过。

## 5.2   后续测试建议

无。

# 6     附件

*此处可粘贴各类专项测试数据或报告*

无
