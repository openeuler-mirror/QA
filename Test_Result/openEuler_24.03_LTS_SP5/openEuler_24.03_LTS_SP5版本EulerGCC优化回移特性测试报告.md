![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026-12-21 | 1.0 | 初稿 | 郭忠杰（`@qq_56722097`） |

关键词：EulerGCC；优化回移；GCC 12.3.1；IRA；向量化；Fortran；openEuler 24.03 LTS SP5

摘要：本文档为 openEuler 24.03 LTS SP5 版本 EulerGCC 优化回移特性（对应 `src-openeuler/gcc` PR #743 同步的七组优化及 Fortran `BIND(C)` 配套修复，共 32 个补丁 `Patch433`–`Patch464`）的测试报告。测试在 Hygon C86-4G（OPN:7480H，Model 7）实机上进行，基于 SP5 系统默认安装的 `gcc/gcc-c++/gcc-gfortran` `12.3.1-120.oe2403sp5.x86_64`，执行 C/C++/Fortran 三语言基础冒烟测试及七组改动与 `Patch462` 对应的 28 项定向验证，共计执行 31 项测试：30 项通过（PASS）、1 项预期失败（XFAIL，为补丁自带已知 XFAIL）、0 项意外失败（FAIL），本轮新增问题单 0 个，登记历史已知次要遗留问题 1 个（`openeuler/gcc#102`，具备明确规避措施），特性功能正常、整体质量良好。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| GCC | GNU Compiler Collection | GNU 编译器套装 |
| IRA | Integrated Register Allocator | GCC 集成寄存器分配器 |
| SLP | Superword-Level Parallelism | 将一组标量语句合并为向量操作的向量化方式 |
| SVE | Scalable Vector Extension | AArch64 可伸缩向量扩展 |
| FMA | Fused Multiply-Add | 融合乘加指令 |
| ELF | Executable and Linkable Format | 可执行与可链接格式 |
| OPN | Ordering Part Number | 处理器产品料号 |

# 1     特性概述

本特性将 openEuler GCC 源码仓已合入的七组编译优化与正确性修复及配套补丁同步至 openEuler 24.03 LTS SP5（对应打包仓 [src-openeuler/gcc#743](https://atomgit.com/src-openeuler/gcc/pull/743)，将打包版本由 `12.3.1-118` 更新至 `12.3.1-119`，SP5 当前送测发布版本为 `12.3.1-120.oe2403sp5`，新增 `Patch433` 至 `Patch464` 共 **32 个补丁文件**），提供如下能力：

1. **x86 向量宽度成本比较**（[openeuler/gcc#389](https://atomgit.com/openeuler/gcc/pull/389)，`Patch463`）：在 x86 平台默认启用 `--param=ix86-vect-compare-costs=1`，比较不同向量宽度的成本模型以选择更优向量化模式，同时支持显式设为 `0` 关闭。
2. **IRA 寄存器类别成本优化**（[openeuler/gcc#390](https://atomgit.com/openeuler/gcc/pull/390)，`Patch433`–`Patch434`、`Patch464`）：优化 IRA 中 `NO_REGS` 成本计算范围，提升宽向量寄存器复用能力（如 AVX-512 FMA 共用向量操作数）并保持相关目标假依赖消除行为正确。
3. **循环内不变 `switch` 外提**（[openeuler/gcc#391](https://atomgit.com/openeuler/gcc/pull/391)，`Patch445`–`Patch454`）：为 GIMPLE loop unswitching 增加 `switch` 分支外提支持及成本/代码增长预算控制，同时在 `Patch446` 中保持旧参数 `--param=max-unswitch-level=N` 兼容。
4. **x86 热点紧凑循环对齐**（[openeuler/gcc#393](https://atomgit.com/openeuler/gcc/pull/393)，`Patch455`–`Patch459`）：为海光 `c86-4g-m7` 等指定调优目标启用热点紧凑循环 32 字节对齐（`.p2align 5`），并对 `generic` 等非目标调优保持关闭。
5. **AVX-512 跨 lane 置换成本调优**（[openeuler/gcc#394](https://atomgit.com/openeuler/gcc/pull/394)，`Patch460`–`Patch461`）：在 `c86-4g-m7` 上识别 AVX-512 跨 lane 置换并合理调整代价模型，在适用场景下优先选择 32 字节（256 位）向量化方案。
6. **Fortran 私有过程跨文件链接与 `BIND(C)` 可见性配套修复**（[openeuler/gcc#395](https://atomgit.com/openeuler/gcc/pull/395) · [openeuler/gcc#437](https://atomgit.com/openeuler/gcc/pull/437)，`Patch435`、`Patch462`）：允许 Fortran 子模块链接父模块的 `PRIVATE` 过程并将普通私有符号设为 `GLOBAL HIDDEN`，同时通过 `Patch462` 保证带 `BIND(C)` 标签的实体保留 `GLOBAL DEFAULT` 可见性以支持与 C 混合链接调用。
7. **IRA Callee-save 成本建模优化**（[openeuler/gcc#397](https://atomgit.com/openeuler/gcc/pull/397)，`Patch436`–`Patch444`）：在寄存器分配中引入 callee-save 保存/恢复代价评估与目标钩子，改进 x86 shrink-wrapping 与 AArch64 callee-save / SVE 跨调用寄存器选择。

对应测试策略文档：[openEuler-24.03-LTS-SP5-EulerGCC优化回移测试策略.md](https://atomgit.com/openeuler/QA/pull/1580)（QA PR #1580）。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5（GCC `12.3.1-120.oe2403sp5`，内核 `6.6.0-188.0.0.170.oe2403sp5.x86_64`） | 2026-12-21 | 2026-12-21 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| Hygon C86-4G (OPN:7480H) | x86_64，256 逻辑核，CPU Family 24 (0x18)，Model 7 | 本机 `-march=native` 与 `-mtune=native` 均识别为 `c86-4g-m7` |

测试环境软件与工具明细：

| 环境项 | 实测信息 |
| ------ | -------- |
| 操作系统 | `openEuler release 24.03 (LTS-SP5)`（`/etc/openEuler-release`） |
| 内核版本 | `6.6.0-188.0.0.170.oe2403sp5.x86_64` |
| GCC 工具与运行库 RPM | `gcc-12.3.1-120.oe2403sp5.x86_64`、`gcc-c++-12.3.1-120.oe2403sp5.x86_64`、`gcc-gfortran-12.3.1-120.oe2403sp5.x86_64`、`libgcc-12.3.1-120.oe2403sp5.x86_64`、`libstdc++-12.3.1-120.oe2403sp5.x86_64`、`libgfortran-12.3.1-120.oe2403sp5.x86_64` |
| 编译器标识 | `gcc version 12.3.1 (openEuler 12.3.1-120.oe2403sp5) (GCC)`，Target `x86_64-openEuler-linux`，使用系统默认 `/usr/bin/gcc`、`/usr/bin/g++`、`/usr/bin/gfortran` |
| 辅助工具 | `GNU readelf (GNU Binutils) 2.41` |
| 涉及打包 PR 与补丁 | [src-openeuler/gcc#743](https://atomgit.com/src-openeuler/gcc/pull/743)（提交 `54d1f9d`，`Patch433`–`Patch464` 共 32 个补丁，均已合入 SP5 `12.3.1-120`） |

# 3     测试结论概述

## 3.1   测试整体结论

EulerGCC 七组优化回移与 Fortran `BIND(C)` 配套修复特性，本轮在 openEuler 24.03 LTS SP5（x86_64 Hygon C86-4G，GCC `12.3.1-120.oe2403sp5`）上共计执行 **31 项**独立定向测试，覆盖 C/C++/Fortran 三语言基础冒烟测试、全部七组优化及 `Patch462` 对应的编译参数、向量化决策、汇编形态、ELF 符号可见性、跨语言动态库链接与运行结果校验。实测结果为 **30 PASS、1 XFAIL、0 FAIL**（1 项 XFAIL 为补丁自带的 GCC 12 已知预期失败 `avx512_avoid_vec_perm-3.c`），本轮新增发现问题单 0 个，登记历史已知次要遗留问题 1 个（[openeuler/gcc#102](https://atomgit.com/openeuler/gcc/issues/102)，已定位且具备有效规避措施），本轮测试范围内功能符合预期，未发现新增功能缺陷。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | C/C++/Fortran 三语言编译运行冒烟通过（3/3）；本轮未在 SP5 实机执行 GCC 全量 DejaGnu 回归，见 3.2 与 4.1.1 |
| 功能测试 | 新增特性测试 | 七组优化及 `Patch462` 共 28 项定向验证完成（27 PASS、1 已知 XFAIL、0 FAIL），见 4.1.2 |
| 兼容性测试 | 编译参数兼容与跨语言互操作 | 旧参数 `--param=max-unswitch-level=3`、优化开关显式关闭及 C/Fortran `BIND(C)` 动态库混编运行全部通过；未开展跨 SPx 升降级测试，见 4.2 |
| DFX专项测试 | 性能测试 | 本轮未对 SP5 发布包开展整套 SPEC CPU2017 A/B 性能对比；已有 STREAM 布局敏感性单点复现记录见 3.3 与 4.3.1 |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及（未执行长稳或自举重复构建） |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | 补丁清单与参数核对 | 通过，见 4.4 |
| 其他测试 | 历史打包/源码回归佐证 | 已核对并单独引用打包仓 #743 与源码仓 PR #397 历史记录，见 4.5 |

## 3.2   约束说明

1. **架构覆盖约束**：本轮测试基于 openEuler 24.03 LTS SP5 x86_64（Hygon C86-4G Model 7）系统默认 GCC 开展。受测试环境限制，未在 AArch64 SP5 实机上重复执行 AArch64 专属用例（`callee_save_1.c`–`3.c`、`gcc.dg/rtl/aarch64/pr122827.c`、`gcc.target/aarch64/sve/pr122827.c`）。相关改动在源码仓合入阶段已有 AArch64 适配与回归记录（详见 [openeuler/gcc#397](https://atomgit.com/openeuler/gcc/pull/397)），本轮未对 AArch64 SP5 发布包执行结果作独立确认。
2. **测试框架与回归范围约束**：测试实机未安装 DejaGnu（`runtest`），亦未部署完整 GCC 源码树，因此本轮测试从打包仓对应补丁及 GCC 源码仓选取 21 个相关 testsuite 源文件，参照原用例的编译选项及检查规则在独立目录中逐项开展定向验证；同时未在 SP5 实机重跑 GCC bootstrap、完整 DejaGnu 回归、RPM 升降级测试及 SPEC CPU2017 整套性能对比（与原测试策略 #1580 中相关计划项的覆盖差异如实说明）。
3. **已知 XFAIL 说明**：`avx512_avoid_vec_perm-3.c` 的 64 字节向量化断言在 GCC 12 补丁本身即标记为 `xfail`，本轮实测选择 32 字节向量，符合既有预期，不计为新增缺陷。
4. **依赖自闭环说明**：本特性全部代码变更均包含在 openEuler 社区 `gcc` 源包补丁内，使用社区标准构建与运行依赖，无外部闭源依赖。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | ------- | ------ | ------- | ------- | ------- | ---------- |
| 1 | [openeuler/gcc#102](https://atomgit.com/openeuler/gcc/issues/102) | 部分 AMD x86_64 平台上 STREAM Scale 单线程带宽下降 | 次要 | PR #397 调整 IRA callee-save 代价后改变了寄存器分配（`rbp`→`r14`），相关指令因增加 REX 前缀导致函数代码长度增加 3 字节，使 `-O` 未开启循环对齐且非 PIE 链接时，STREAM Scale 热点内层循环起始地址偏移跨越 64 字节边界。在 AMD EPYC 9754 上实测单线程带宽下降 28.94%（原 issue 报告 18%），2 线程下降 4.21%，4/32/64 线程变化分别为 -0.03%、+0.02%、-0.05%（无明显回退）；循环体机器码完全一致，无任何功能正确性问题。 | 对受代码布局对齐敏感的程序编译时增加 `-mtune-ctrl=align_tight_loops`（或启用常规循环对齐选项），使热点循环入口按 32 字节对齐；实测单线程带宽即可恢复至原有水平。SP5 保留本次 IRA 成本模型优化，后续继续评估扩大紧凑循环对齐默认适用范围的可行性。 | PR #397 合入后，在 AMD x86_64 服务器进行 STREAM 内存带宽对比测试时发现 |

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 1 | 0 | 0 | 1 | 0 |
| 百分比 | 100% | 0% | 0% | 100% | 0% |

*注：上表统计截至本轮测试结束时关联的已知遗留问题（历史公开 issue #102，暂按次要级登记）；本轮 SP5 实机定向测试新增发现问题单数为 0。*

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | GCC C 编译器（`/usr/bin/gcc`，`12.3.1-120.oe2403sp5`） | <font color=green>■</font> | `-O2` 数组计算程序编译、链接、运行通过（TC01，输出 `c_ok=5050`） |
| 2 | GCC C++ 编译器（`/usr/bin/g++`，`12.3.1-120.oe2403sp5`） | <font color=green>■</font> | `-O2` STL `std::vector` 与模板程序编译、链接、运行通过（TC02，输出 `cpp_ok=100`） |
| 3 | GCC Fortran 编译器（`/usr/bin/gfortran`，`12.3.1-120.oe2403sp5`） | <font color=green>■</font> | `-O2` 数组求和程序编译、链接、运行通过（TC03，输出 `f90_ok=10`） |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | x86 向量宽度成本比较（#389，Patch463） | <font color=green>■</font> | TC04–TC07 全部通过：默认 `--param=ix86-vect-compare-costs=1` 下 `pr120398` 选 `V8QI`、`pr123603`（`c86-4g-m7`）选 8B 向量；显式设为 `0` 时分别退回主循环 `V4SF`（16B）与 `V4SI`（16B） |
| 2 | IRA 寄存器类别成本优化（#390，Patch433–434, 464） | <font color=green>■</font> | TC08–TC14 全部通过：`pr108707` 生成 3 条全寄存器操作数 `vfmadd*ps` 复用同一输入；6 个假依赖汇编用例共计 33 项 `scan-assembler-times` 断言零偏差通过 |
| 3 | 循环内不变 `switch` 外提（#391，Patch445–454） | <font color=green>■</font> | TC15–TC17 全部通过：`loop-unswitch-18.c` 开启 `-funswitch-loops` 检出 6 次 `switch` 外提且运行校验通过，关闭 `-fno-unswitch-loops` 运行一致；`max-unswitch-level-compat.c` 接受旧参数编译通过 |
| 4 | x86 热点紧凑循环对齐（#393，Patch455–459） | <font color=green>■</font> | TC18–TC19 全部通过：`pr116174.c` 在 `-mtune=c86-4g-m7` 下 `endbr64` 后生成 `.p2align 5`；`align-tight-loop-generic.c` 在 `-mtune=generic` 下不生成该对齐指令 |
| 5 | AVX-512 跨 lane 置换成本调优（#394，Patch460–461） | <font color=green>■</font> | TC20–TC21 通过（`-1.c` 选用 32B 向量、`-2.c` 在 `slp2` 检出 1 次 `Detected avx512 cross-lane permutation`）；TC22（`-3.c`）按预期命中 GCC 12 已知 `XFAIL`（实际 32B 向量） |
| 6 | Fortran 私有过程链接与 `BIND(C)` 可见性（#395 + #437，Patch435, 462） | <font color=green>■</font> | TC23–TC29 全部通过：`submodule_private_host` 在 `-O0/-O1/-O2/-O3/-Os` 五档优化下跨文件链接运行通过且私有过程为 `GLOBAL HIDDEN`；`bind_c_private_1.f90` 5 个 ELF 符号属性完全符合预期；C 调用 Fortran `libbindtest.so` 动态库混编运行通过（`bindc_ok=42`） |
| 7 | IRA Callee-save 成本建模优化（#397，Patch436–444） | <font color=blue>▲</font> | TC30–TC31 均通过（`pr110071.c`、`pr111673.c` 均触发 1 次 `Performing shrink-wrapping`）。存在已知的特定 AMD 平台 STREAM Scale 性能回退问题（[openeuler/gcc#102](https://atomgit.com/openeuler/gcc/issues/102)），已完成原因定位及规避验证，详见 3.3。AArch64 专属用例本轮受测试环境限制未执行。 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

本轮在 openEuler 24.03 LTS SP5（x86_64，GCC `12.3.1-120.oe2403sp5`）环境下验证了三类接口与行为兼容性：
1. **旧编译参数向后兼容**：使用 `-O3 --param=max-unswitch-level=3` 编译 `Patch446` 自带兼容性用例 `max-unswitch-level-compat.c`（TC17），编译器正常接受旧参数且零告警通过。
2. **优化显式关闭与行为回退兼容**：显式设置 `--param=ix86-vect-compare-costs=0` 后，向量化模式选择按预期回退（TC05、TC07）；使用 `-fno-unswitch-loops` 关闭循环外提后，程序运行结果正确（TC16）。
3. **Fortran 与 C 跨语言动态库互操作兼容**：将 `bind_c_private_1.f90` 编译为共享库 `libbindtest.so`，通过 `readelf --dyn-syms -W` 确认 3 个 `BIND(C)` 符号（`bc_var`、`bc_named`、`bc_unnamed`）以 `GLOBAL DEFAULT` 正常导出，两个普通私有符号未导出，并由 C 程序动态链接访问变量与调用两个过程，运行退出码 0（TC29）。

不同 openEuler LTS SPx 版本间升降级兼容性及上层依赖软件包批量重编兼容性本轮未开展。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

本轮未在 SP5 实机针对整包 `12.3.1-120` 开展 SPEC CPU2017 全套 A/B 性能对比测试。对于社区在 `openeuler/gcc#102` 中反馈的 STREAM Scale 单点性能波动，已在此前 AMD EPYC 9754 复现定位中完成 ABBA 测量与规避验证，摘要如下：

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------ |
| SPEC CPU2017 整套性能 | SP5 `12.3.1-120` A/B 对比 | - | 本轮未执行 |
| STREAM Scale 带宽复现（`#102`，AMD EPYC 9754，`-O` 非 PIE） | 1 / 2 / 4 / 32 / 64 线程变化 | `-28.94%` / `-4.21%` / `-0.03%` / `+0.02%` / `-0.05%` | 单线程和双线程分别下降 28.94% 和 4.21%，4/32/64 线程未观察到明显回退；经验证，单线程性能下降与热点循环跨越 64 字节边界有关，启用 `-mtune-ctrl=align_tight_loops` 后恢复至原有水平 |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 不涉及 | 本轮未开展长稳或 GCC 自举重复构建 | 未执行 |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 不涉及 | 不涉及新增网络服务或权限接口 | 不涉及 |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 补丁清单与参数说明核对 | 对照 [PR #1580 测试策略](https://atomgit.com/openeuler/QA/pull/1580)、[src-openeuler/gcc#743](https://atomgit.com/src-openeuler/gcc/pull/743) 与 SP5 `gcc.spec` 核对 32 个补丁编号（`Patch433`–`Patch464`）及 `--param=ix86-vect-compare-costs`、`--param=max-unswitch-level` 选项可用性 | 通过 |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 打包仓历史 DejaGnu 回归佐证 | 打包仓 PR #743 提交期间已开展 x86_64 非 bootstrap 构建、C/C++/Fortran 冒烟及 DejaGnu 定向回归，PR 记录结果为 `208 PASS`、`7 XFAIL`、`3 UNSUPPORTED`、无意外失败（注：PR 正文记录的测试范围为 31 个补丁，未明确包含后续补充的 `Patch462`，因此该结果仅作历史参考，不计入本轮统计） | 历史参考，无意外失败 |
| 源码仓 AArch64 历史验证佐证 | 源码仓 PR #397 在合入阶段已记录 AArch64 适配与回归验证结果，含 `callee_save_*.c` 及 PR122827 SVE 回归用例；本轮因仅有 x86_64 SP5 实机未对 AArch64 SP5 RPM 作独立复测 | 历史参考，待 AArch64 环境补测 |

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5（GCC `12.3.1-120.oe2403sp5`） | 31（3 项语言冒烟 + 28 项补丁定向验证） | 30 PASS、1 XFAIL、0 FAIL | 0（历史遗留问题 1 个见 3.3） |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

测试执行明细：

| 编号 | 归属 | 用例与验证项 | 实测结果与关键观察 |
| ---- | ---- | ------------ | ------------------ |
| TC01 | 冒烟 | `smoke_c.c`（`gcc -O2`） | **PASS**：编译链接运行返回 0（`c_ok=5050`） |
| TC02 | 冒烟 | `smoke_cpp.cpp`（`g++ -O2`，STL/模板） | **PASS**：编译链接运行返回 0（`cpp_ok=100`） |
| TC03 | 冒烟 | `smoke_f90.f90`（`gfortran -O2`） | **PASS**：编译链接运行返回 0（`f90_ok=10`） |
| TC04 | #389 | `costmodel-pr120398.c` 默认（`compare-costs=1`） | **PASS**：默认参数值为 `1`，选中 `V8QI`（8 byte vectors） |
| TC05 | #389 | `costmodel-pr120398.c` 关闭（`compare-costs=0`） | **PASS**：参数值为 `0`，主循环回退 `V4SF`（16 byte vectors） |
| TC06 | #389 | `costmodel-pr123603.c` 默认（`c86-4g-m7`） | **PASS**：选中 `V8QI`（8 byte vectors） |
| TC07 | #389 | `costmodel-pr123603.c` 关闭（`c86-4g-m7`） | **PASS**：主循环回退 `V4SI`（16 byte vectors） |
| TC08 | #390 | `pr108707.c`（`-O2 -mavx512f -S`） | **PASS**：生成 3 条全寄存器操作数 `vfmadd*ps`（`%zmm0/%zmm4` 复用） |
| TC09–TC14 | #390 | 6 个 `*-dest-false-dep-for-glc.c`（avx2/avx512dq/f/fp16/fp16vl/vl） | **PASS**（6/6）：合计 33 项 `scan-assembler-times` 断言全部精准匹配 |
| TC15 | #391 | `loop-unswitch-18.c`（`-funswitch-loops`） | **PASS**：`unswitch` dump 检出 6 次 `switch` 外提，运行返回 0 |
| TC16 | #391 | `loop-unswitch-18.c`（`-fno-unswitch-loops`） | **PASS**：关闭外提后运行返回 0，语义一致 |
| TC17 | #391 | `max-unswitch-level-compat.c`（`-O3 --param=max-unswitch-level=3`） | **PASS**：旧参数编译返回 0，无告警 |
| TC18 | #393 | `pr116174.c`（`-mtune=c86-4g-m7 -fcf-protection=branch`） | **PASS**：汇编中 `endbr64` 后生成 `.p2align 5` |
| TC19 | #393 | `align-tight-loop-generic.c`（`-mtune=generic`） | **PASS**：汇编中未生成 `.p2align 5` |
| TC20 | #394 | `avx512_avoid_vec_perm-1.c`（`-march=c86-4g-m7`） | **PASS**：`vect` dump 输出 `loop vectorized using 32 byte vectors` |
| TC21 | #394 | `avx512_avoid_vec_perm-2.c`（`-march=c86-4g-m7`） | **PASS**：`slp2` dump 检出 1 次 `Detected avx512 cross-lane permutation` |
| TC22 | #394 | `avx512_avoid_vec_perm-3.c`（`-march=c86-4g-m7`） | **XFAIL**：实测选用 32 byte vectors，符合 GCC 12 补丁既有 XFAIL 预期 |
| TC23–TC27 | #395 | `submodule_private_host.f90` + `_aux.f90`（`-O0/-O1/-O2/-O3/-Os`） | **PASS**（5/5）：跨文件编译链接运行全部返回 0，私有过程为 `GLOBAL HIDDEN` |
| TC28 | #437 | `bind_c_private_1.f90`（`gfortran -O -c` + `readelf -sW`） | **PASS**：`bc_var`/`bc_named`/`bc_unnamed` 为 `GLOBAL DEFAULT`，`__m_MOD_plain_var`/`__m_MOD_plain_sub` 为 `GLOBAL HIDDEN` |
| TC29 | #437 | C 调用 Fortran `libbindtest.so` 动态库混编运行 | **PASS**：`--dyn-syms` 确认 3 个 `BIND(C)` 符号正常导出且两个普通私有符号未导出，C 程序链接运行返回 0（`bindc_ok=42`） |
| TC30 | #397 | `pr110071.c`（`-O2 -fdump-rtl-pro_and_epilogue`） | **PASS**：`pro_and_epilogue` 检出 1 次 `Performing shrink-wrapping` |
| TC31 | #397 | `pr111673.c`（`-O2 -fdump-rtl-pro_and_epilogue`） | **PASS**：`pro_and_epilogue` 检出 1 次 `Performing shrink-wrapping` |

## 5.2   后续测试建议

无。

# 6     附件

无
