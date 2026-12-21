![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订   版本 | 修改描述                                                | 作者   |
| ---------- | ----------- | ------------------------------------------------------- | ------ |
| 2026/12/18 | v1.0        | GCC14优化，SPEC2026 INT rate超开源35%，FP rate超开源15% | 林涵杰 |

关键词： 编译器优化，GCC14，SPECCPU 2026

摘要：依据测试要求，对 GCC14 增强副版本进行功能测试及 SPECCPU 2026 INT/FP 性能测试和x86上的兼容性测试。




# 1     特性概述

GCC14.3增强副版本优化，提升SPEC2026性能：  
1、INT rate上，GCC14.3 POC超开源35%；  
2、FP rate上，GCC14.3 POC 超开源15%。  
相关特性均由 GCC14 优化编译选项控制，可按需组合开启：

- 新增特性：
  - 128 位高位乘法指令优化：将 2 条 64 位乘法合并为 128 位乘法操作，生成 `umulh`/`smulh` 高位乘法指令，编译选项 `-mmul-widen128`；
  - 循环拆分及向量化：识别点积、累加等循环，通过循环拆分、向量化生成高效向量指令，编译选项 `-flim-after-jam -fipa-array-load-inline -fpreserve-vect-idioms -ftree-loop-invariant-split`；
  - 函数中常量输入的特化优化：对函数中的固定常量运算与对比进行精简并生成特化函数克隆，编译选项 `-fdebruijn-clz -ftree-bitset-store-coalescing -fcomponent-type-flow -fbit-scan-loop-idiom -ftree-phiprop-disjoint-stores -finline-memcmp -ftree-constant-byte-range -ftree-immutable-loop-specialization -fipa-value-specialization -ftree-replacement-index-prefetch -ftree-static-byte-cfg -funsafe-dynamic-cast-cache`；
  - 后端流水优化：按鲲鹏亲和流水与 cost model 优化 RTL 排布与寄存器分配；
  - 鲲鹏加速驱动（KAD）框架：插件注册、场景识别与最优插件自动调用，实现仅在鲲鹏平台使能；
  - 优化场景打包与二进制生成：将 FP 优化整理为 GCC 可调用的插件 `.so`。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称                    | 测试起始时间 | 测试结束时间 |
| --------------------------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC8 | 2026/12/14   | 2026/12/18   |

描述特性测试的硬件环境信息

| 硬件型号         | 硬件配置信息                     | 备注                   |
| ---------------- | -------------------------------- | ---------------------- |
| Kunpeng 920 6426 | (docker) openEuler 24.03 LTS SP5 RC8 | 基础功能测试、新增特性功能测试 |
| Kunpeng 950      | openEuler 24.03 LTS SP3          | 性能测试               |
| Intel Xeon Gold 6130 | openEuler 24.03 LTS SP3，x86_64 | 兼容性测试（X86 平台优化不使能） |

# 3     测试结论概述

## 3.1   测试整体结论

功能测试：覆盖基础功能测试与新增特性测试，基础功能10个测试套全部通过，新增特性 62 个用例全部通过，未发现问题，无遗留风险，整体质量良好。

性能测试：覆盖 SPEC CPU 2026 INT rate 负载测试；**INT rate 对比不开选项和使能 kad 提升 36.01%**，符合 35% 的需求。**FP rate 对比不加插件性能提升 16.7%**，达到 15% 的目标。

兼容性测试：在 x86_64 平台验证 KAD/鲲鹏优化不使能，测试通过。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 基础功能测试 | 基础功能测试（dejagnu，bstest，llvmcase，Anghabench，jotai和codedb，fuzz） | 测试通过 |
| 新增特性测试 | 128 位高位乘法、循环拆分及向量化、函数常量输入特化、后端流水优化、KAD 框架、优化场景打包 | 测试通过 |
| 性能测试 | SPEC CPU 2026 INT rate | 测试通过 |
| 性能测试 | SPEC CPU 2026 FP rate | 测试通过 |
| 兼容性测试 | x86_64 平台优化不使能（KAD 不使能验证） | 测试通过 |
| 资料测试 | 文档无明显错误 | 测试通过 |

## 3.2   约束说明

无

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

不涉及

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

不涉及

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1. | 128 位高位乘法：`-mmul-widen128` | <font color=green>■</font> | 8/8 通过 |
| 2. | 循环拆分及向量化：`-flim-after-jam -fipa-array-load-inline -fpreserve-vect-idioms -ftree-loop-invariant-split` | <font color=green>■</font> | 10/10 通过 |
| 3. | 函数常量输入特化：`-fdebruijn-clz -ftree-bitset-store-coalescing -fcomponent-type-flow -fbit-scan-loop-idiom -ftree-phiprop-disjoint-stores -finline-memcmp -ftree-constant-byte-range -ftree-immutable-loop-specialization -fipa-value-specialization -ftree-replacement-index-prefetch -ftree-static-byte-cfg -funsafe-dynamic-cast-cache` | <font color=green>■</font> | 10/10 通过 |
| 4. | 后端流水优化：`-mcpu=tsv110` 调度、寄存器分配、cost model、亲和指令等 | <font color=green>■</font> | 12/12 通过 |
| 5. | 鲲鹏加速驱动 KAD 框架 | <font color=green>■</font> | 11/11 通过 |
| 6. | 优化场景打包与二进制插件 | <font color=green>■</font> | 11/11 通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.3 功能测试明细

#### 4.1.3.1 **基础功能测试**

基础功能测试沿用既有测试项（dejagnu、bstest、llvmcase、Anghabench、jotai、codedb、fuzz），测试项与基线一致；llvmcase 与 dejagnu 对比开源 14.3.0 基线均无新增失败，测试通过。

#### 4.1.3.2 **执行结果**

```
PASS=62  FAIL=0  SKIP=0
```

| 功能 | PASS | FAIL | SKIP | 结论 |
|------|------|------|------|------|
| 01 函数常量输入特化 | 10 | 0 | 0 | 通过 |
| 02 循环拆分及向量化 | 10 | 0 | 0 | 通过 |
| 03 128 位高位乘法 | 8 | 0 | 0 | 通过 |
| 04 后端流水优化 | 12 | 0 | 0 | 通过 |
| 05 KAD 框架 | 11 | 0 | 0 | 通过 |
| 06 优化场景打包 | 11 | 0 | 0 | 通过 |
| **合计** | **62** | **0** | **0** | **全部通过** |

#### 4.1.3.3 **关键验证结果**

- 常量特化：克隆生成、常量折叠、字符串比较、switch 死代码、阈值、语义等价、选项开关全部通过。
- 循环拆分及向量化：点积/累加、剥尾、非对齐、依赖循环、多类型/窄类型归约、边界、向量化选项控制通过。
- 128 位乘法：`umulh`/`smulh` 生成、完整 `mul+high`、20 万组随机与 7×7 边界对拍、循环内合并、`-O2+` 生成全部通过。
- 后端流水：调度开/关、寄存器分配/溢出、`tsv110` cost model、亲和指令、长依赖链、超大函数稳定、协同优化全部通过。
- KAD：场景识别、注册信息、最优选择、选项增强、rpm、开箱即用、BIOS 降级、隐蔽性、未知场景降级、插件异常隔离全部通过。
- 打包：`.so` 生成/格式/导出符号、加载激活、参数传递、size、版本兼容、异常处理、无符号泄漏、加载失败回退、与 `-O0/O2/O3/Ofast` 协同、多场景参数、重复加载稳定性全部通过。

## 4.2 兼容性测试结论

在 x86_64 平台开展 KAD 不使能验证，覆盖 `verify.sh` 场景调用、aarch64 RPM 安装预检、KAD 运行时与插件加载、默认编译 KAD 变换判据、编译器功能自检等测试项。

测试环境：

| 项目 | 内容 |
| ---- | ---- |
| 操作系统/架构 | openEuler 24.03 LTS SP3，内核 `6.6.0-132.0.0.111.oe2403sp3.x86_64`，**x86_64** |
| CPU | Intel(R) Xeon(R) Gold 6130 @ 2.10GHz，2 路 × 16 核 × 2 线程 = 64 逻辑 CPU |
| 测试对象 | KAD 1.0 评审制品（`kad-14.3.0-106.rc11`）+ 本地构建 gcc for openeuler 14.3.1 |

测试项与结果：

| 编号 | 测试项 | 结果 |
| ---- | ------ | ---- |
| T1 | `verify.sh` 默认场景 | FAIL（rc=1）：`请选择原生 AArch64 测试环境` |
| T2 | `verify.sh` 指定本地 gcc | FAIL（rc=1）：同上 |
| T3 | `verify.sh --gnu` 场景 | FAIL（rc=1）：同上 |
| T4 | aarch64 RPM 安装预检 | FAIL（rc=1）：`is intended for a different architecture` |
| T5 | KAD 运行时是否存在 | `rpm -q kad`、`kadctl`、`/usr/share/kad`、`/usr/lib64/kad` 全部不存在 |
| T6 | KAD 插件加载 | FAIL（rc=1）：`cannot open shared object file` |
| T7 | 默认编译是否发生 KAD 变换 | 未发生：默认组与 `-fkad=off` 的 GIMPLE dump 逐字节一致，均保留原生 `table[...]` 访问 |
| T8 | 编译器功能自检 | 正常：测试程序 16 次调用 0 异常 |

**结论**：KAD 在本机不使能，验证通过。根因是目标主机为 x86_64（非原生 AArch64），且 KAD 交付物为 aarch64 RPM；本地构建的 GCC 14.3.1 虽含 KAD 接入层代码，但因 KAD provider 缺失使 `kad_install_active()` 恒为 false，默认编译未发生任何 KAD 变换，编译器自身功能正常。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

#### 4.3.1.1 INT rate

cfg文件关键配置参数：

```
   OPTIMIZE      += -flim-after-jam -fipa-array-load-inline -fpreserve-vect-idioms -ftree-loop-invariant-split -fdebruijn-clz -ftree-bitset-store-coalescing -fcomponent-type-flow -mmul-widen128 -fbit-scan-loop-idiom -ftree-phiprop-disjoint-stores -finline-memcmp -ftree-constant-byte-range -ftree-immutable-loop-specialization -fipa-value-specialization -ftree-replacement-index-prefetch -ftree-static-byte-cfg -funsafe-dynamic-cast-cache

```

测试结果如下（单 P，192 线程，copies=192）：

| 子项                  | 不加选项 | gcc14.3.1开新增优化+kad | 性能提升 |
| --------------------- | -------------- | ---------------- | -------- |
| 706.stockfish_r       | 473            | 651              | 37.63%   |
| 707.ntest_r           | 262            | 293              | 11.83%   |
| 708.sqlite_r          | 266            | 278              | 4.51%    |
| 710.omnetpp_r         | 269            | 395              | 46.84%   |
| 714.cpython_r         | 356            | 404              | 13.48%   |
| 721.gcc_r             | 260            | 287              | 10.38%   |
| 723.llvm_r            | 310            | 378              | 21.94%   |
| 727.cppcheck_r        | 247            | 526              | 112.96%  |
| 729.abc_r             | 260            | 292              | 12.31%   |
| 734.vpr_r             | 226            | 314              | 38.94%   |
| 735.gem5_r            | 325            | 475              | 46.15%   |
| 750.sealcrypto_r      | 256            | 566              | 121.09%  |
| 753.ns3_r             | 382            | 618              | 61.78%   |
| 777.zstd_r            | 211            | 250              | 18.48%   |
| **SPECrate2026_int_base** | **286**    | **389**          | **36.01%** |

**结论**：在 SPEC CPU 2026 INT rate 场景下，开启新增优化 + KAD 对比不开优化**性能提升 36.01%**，符合性能提升 35% 的需求。

#### 4.3.1.2 FP rate

cfg文件关键配置参数：

```
   OPTIMIZE       = -O3 -mcpu=native -flto=auto -flto-partition=one -fplugin=/path/to/libkpopt.so -fplugin-arg-libkpopt-libpath=%{bisheng-lib-dir}/libDriverAPI.so -fplugin-arg-libkpopt-spectype=2026
```

测试结果如下（单 P，192 线程，copies=192）：

| Benchmark | baseline | 使能插件 | 提升 |
| --------- | ----: | ---------: | ---: |
| 709.cactus_r | 284 | 284 | 0.0% |
| 722.palm_r | 319 | 322 | +0.9% |
| 731.astcenc_r | 338 | 444 | +31.4% |
| 736.ocio_r | 389 | 410 | +5.4% |
| 737.gmsh_r | 266 | 268 | +0.8% |
| 748.flightdm_r | 477 | 494 | +3.6% |
| 749.fotonik3d_r | 134 | 146 | +9.0% |
| 765.roms_r | 135 | 138 | +2.2% |
| 766.femflow_r | 439 | 589 | +34.2% |
| 767.nest_r | 354 | 356 | +0.6% |
| 772.marian_r | 738 | 735 | -0.4% |
| 782.lbm_r | 48.7 | 140 | +187.5% |
| **geoMEAN** | **270** | **315** | **+16.7%** |

**结论**：本次测试（baseline vs 插件）**FP rate 提升约 16.7%**，达到性能提升 15% 的目标。

### 4.3.2 可靠性/韧性测试结论

不涉及

### 4.3.3 安全测试结论

不涉及

## 4.4 资料测试结论

| 测试类型 | 测试内容     | 文档链接                                             | 测试结论   |
| -------- | ------------ | ---------------------------------------------------- | ---------- |
| 文档测试 | 外部文档测试 | https://gitcode.com/openeuler/compiler-docs/pull/123 | 未发现问题 |



## 4.5 其他测试结论

无

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称                    | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --------------------------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC8 | 74         | 成功         | 0            |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*