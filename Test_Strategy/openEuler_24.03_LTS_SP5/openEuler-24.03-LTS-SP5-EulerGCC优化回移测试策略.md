# openEuler 24.03 LTS SP5 EulerGCC 优化回移测试策略

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026-12-08 | 1.0 | 初稿 | 郭忠杰 |

**关键词**　EulerGCC、优化回移、RPM、DejaGnu

**摘要**　SP5 的 GCC 包同步了源码仓的七组优化与修复。本次测试检查 RPM 能否正常构建和安装、各项优化是否按预期触发，以及整组补丁是否引入回归。

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| IRA | Integrated Register Allocator | GCC 集成寄存器分配器 |
| SLP | Superword-Level Parallelism | 将一组标量语句合并为向量操作的向量化方式 |
| SVE | Scalable Vector Extension | AArch64 可伸缩向量扩展 |

## 1. 特性描述

### 1.1 需求清单

| 编号 | 特性 | 状态 | SIG | Owner | 发布方式 | 涉及软件包 |
| --- | --- | --- | --- | --- | --- | --- |
| [src-openeuler/gcc #743](https://gitcode.com/src-openeuler/gcc/pull/743) | EulerGCC 七组优化与修复 | 已合入 `openEuler-24.03-LTS-Next`，已同步到 SP5 | Compiler SIG | 郭忠杰（`qq_56722097`） | GCC RPM | `gcc` 源包。重点测试 `gcc`、`gcc-c++`、`gcc-gfortran` |

PR #743 将 GCC 从 `12.3.1-118`（`29186c9`）更新到 `12.3.1-119`（`54d1f9d`），新增 `Patch433` 至 `Patch464` 共 **32 个补丁文件**。`Patch462` 是 Fortran `BIND(C)` 符号可见性的配套修复。 [打包 PR](https://gitcode.com/src-openeuler/gcc/pull/743) · [Fortran 配套修复](https://gitcode.com/openeuler/gcc/pull/437)

12 月 8 日核对时，SP5 打包分支为 `370420c0`，`gcc.spec` 中的版本是 `12.3.1-120`。#743 的 32 个补丁均已纳入，文件名和应用顺序与 #743 一致。SP5 验收使用实际送测的 RPM，并记录包版本和打包提交。 [SP5 打包分支 gcc.spec](https://gitcode.com/src-openeuler/gcc/blob/openEuler-24.03-LTS-SP5/gcc.spec)

### 1.2 特性应用场景分析

- 在 x86 上编译包含向量运算、热点小循环或寄存器压力较大的程序。
- 编译循环内含 `switch` 的程序。当选择表达式在循环中恒定且代码增长未超过预算时，编译器可以把判断移到循环外。
- 分别编译并链接 Fortran 父模块和子模块，或通过 `BIND(C)` 调用 Fortran 过程。

### 1.3 特性实现流程描述

构建 RPM 时，`gcc.spec` 的 `%prep` 按规定顺序应用补丁。编译程序时，Fortran 前端处理模块符号的链接和可见性，中端处理循环分支。向量化器根据 x86 成本模型选择向量宽度，IRA 计算寄存器分配成本，x86 后端按目标处理器的调优选项处理热点循环对齐。

### 1.4 与其他特性交互描述

- 在 x86 上，跨 lane 置换开销会影响向量宽度的选择。分别检查 `generic` 和 `c86-4g-m7` 的向量化 dump。
- 寄存器类别和 callee-save 开销都会影响 IRA 的选择。x86 侧检查向量值复用及寄存器保存恢复，AArch64 侧检查跨调用的 SVE 值。
- Fortran 普通私有过程需要能被子模块链接。带 `BIND(C)` 的实体还要保留默认 ELF 可见性。

### 1.5 风险项

打包时重点检查补丁应用顺序及旧编译参数。运行正确性重点检查 Fortran 跨文件链接和 AArch64 SVE 跨调用场景。向量成本模型可能改变生成的向量宽度，循环外提和对齐也可能增加代码体积。

## 2. 特性分层策略

### 2.1 总体测试策略

| 测试目标 | 测试方法 | 检查项 |
| --- | --- | --- |
| #743 整组补丁回归 | 用相同架构、构建配置和用例对比 `12.3.1-118` 与 `12.3.1-119` | 逐项比较 DejaGnu 结果，抽查生成代码 |
| 单项优化 | 用同一编译器切换选项或处理器调优设置。没有独立开关的优化，使用同一用例对比基线和候选 | 按场景表检查向量宽度、汇编、运行结果或 ELF 符号 |
| SP5 交付包 | 在 SP5 环境安装送测 RPM，记录包版本和打包提交，复跑适用用例 | 安装、编译冒烟和定向回归。按包版本记录新版差异 |

新增用例从候选源码取出，用基线和候选编译器分别执行。比较完整回归结果时，记录新增用例、已知 `XFAIL` 以及各平台跳过的 `UNSUPPORTED` 项。

### 2.2 接口与功能测试

| 接口 | 设计思路 | 测试重点 | 备注 |
| --- | --- | --- | --- |
| `gcc`、`g++`、`gfortran` | 安装同一批 RPM，用三个编译器各编译、链接并运行一个小程序 | 记录工具版本，检查程序能否正常编译和运行 | C、C++、Fortran 冒烟测试 |
| `--param=ix86-vect-compare-costs` | 在 x86 上对比默认配置与显式设为 `0` | 检查参数默认值和关闭后的向量化决策 | 查看向量化 dump |
| `-funswitch-loops` 与 `--param=max-unswitch-level=N` | 开启和关闭循环外提各跑一次 switch 用例。用 SP5 RPM 的 GCC 另测旧参数 | 两种配置的运行结果正确，SP5 GCC 接受旧参数 | 打包补丁 `Patch446` 保留了旧参数 |
| Fortran `PRIVATE` 与 `BIND(C)` | 分开编译父模块、子模块和调用方，查看 ELF 符号 | 子模块能调用父模块的私有过程，普通私有符号为隐藏可见性，`BIND(C)` 符号为默认可见性 | 检查链接、运行及符号属性 |

### 2.3 场景测试

用例来自候选 GCC 源码的 `gcc/testsuite`。通过 DejaGnu 使用用例自带的选项和断言。需要对照开关或处理器调优设置时，用 RPM 中的编译器重编同一用例，保留汇编或 dump。

| 改动与来源 | RPM Patch | 平台 | 测试方法 | 判定标准 |
| --- | --- | --- | --- | --- |
| x86 向量宽度成本比较 [#389](https://gitcode.com/openeuler/gcc/pull/389) | 463 | x86_64 | 用 `x86_64-costmodel-vect.exp` 跑 `costmodel-pr120398.c` 和 `costmodel-pr123603.c`，再加 `--param=ix86-vect-compare-costs=0` 重编。第二个用例保留 `-mtune=c86-4g-m7`。 | 默认参数值为 1，可显式设为 0。默认配置下，第一个用例选中 `V8QI`，第二个用例向量化后使用 8 字节向量。 |
| IRA 寄存器类别成本 [#390](https://gitcode.com/openeuler/gcc/pull/390) | 464、433–434 | x86_64 定向，AArch64 随完整回归检查通用路径 | 用基线和候选分别以 `-O2 -mavx512f -S` 编译 `pr108707.c`，并跑补丁调整的 x86 假依赖用例。 | 候选生成 3 条 `vfmadd*ps`，这三条指令从寄存器复用同一个向量输入。 |
| 循环内不变 `switch` 外提 [#391](https://gitcode.com/openeuler/gcc/pull/391) | 445–454 | x86_64、AArch64 | 按原选项跑 `loop-unswitch-18.c`，再用 `-fno-unswitch-loops` 重编并运行。用 `-O3 --param=max-unswitch-level=3` 编译 `max-unswitch-level-compat.c`。 | 开启时 dump 记录 `switch` 外提，两种配置都通过用例内的结果和副作用次数检查。SP5 GCC 能用旧参数编译兼容性用例。 |
| x86 热点小循环对齐 [#393](https://gitcode.com/openeuler/gcc/pull/393) | 455–459 | x86_64 | 用 `-O2 -g0 -fcf-protection=branch -mtune=c86-4g-m7 -S` 编译 `pr116174.c`，用 `-mtune=generic` 编译 `align-tight-loop-generic.c`。 | M7 用例的汇编在 `endbr64` 后有 `.p2align 5`。generic 用例的汇编里没有这条对齐指令。 |
| AVX-512 跨 lane 置换成本 [#394](https://gitcode.com/openeuler/gcc/pull/394) | 460–461 | x86_64，`c86-4g-m7` | 用 `-O2 -march=c86-4g-m7` 跑 `avx512_avoid_vec_perm-1.c` 至 `-3.c`，查看 `vect` 和 `slp2` dump。 | `-1.c` 选中 32 字节向量，`-2.c` 检测到一次 AVX-512 跨 lane 置换。`-3.c` 的 64 字节向量断言是 GCC 12 的已知 `XFAIL`。 |
| Fortran 私有过程链接与 `BIND(C)` 可见性 [#395](https://gitcode.com/openeuler/gcc/pull/395) · [#437](https://gitcode.com/openeuler/gcc/pull/437) | 435、462 | x86_64、AArch64 | 分别编译 `submodule_private_host.f90` 和辅助文件，链接后运行。编译 `bind_c_private_1.f90`，用 `readelf -sW` 查看对象文件。 | 子模块调用父模块私有过程，结果正确。`bc_var`、`bc_named`、`bc_unnamed` 为 `GLOBAL DEFAULT`，普通私有符号为 `HIDDEN`。 |
| IRA callee-save 成本 [#397](https://gitcode.com/openeuler/gcc/pull/397) | 436–444 | x86_64、AArch64 | x86 跑 `pr110071` 和 `pr111673` 相关用例。AArch64 跑 `callee_save_*.c` 和 PR122827 的 RTL 用例。PR122827 的执行用例在支持 128 位 SVE 的小端环境运行。 | 保存恢复相关汇编检查通过。PR122827 的 RTL 用例检查跨调用的 SVE 值避开未完整保存的 Z8–Z15，执行用例检查计算结果。 |

### 2.4 专项测试

#### 2.4.1 RPM 构建、安装与自举

1. 在对应架构的 SP5 构建环境中准备 SRPM 源文件，安装 `gcc.spec` 声明的构建依赖。构建 RPM 时保存 `%prep` 日志，确认 32 个补丁按顺序应用且没有 reject。
2. 在干净的 SP5 环境安装同一批 GCC 二进制包和运行库。记录 `rpm -q gcc gcc-c++ gcc-gfortran`、`gcc -v` 和系统版本。再做三个语言的编译运行冒烟测试，并按场景表检查代表性用例。
3. SP5 的 RPM 使用单阶段构建。另建基线和候选的自举目录，两侧使用相同的构建依赖和 configure 选项，启用 `--enable-bootstrap` 后执行 `make bootstrap`。检查构建是否成功、stage2 与 stage3 的对象比较是否通过。 [SP5 gcc.spec](https://gitcode.com/src-openeuler/gcc/blob/openEuler-24.03-LTS-SP5/gcc.spec)

#### 2.4.2 定向测试与完整 DejaGnu 回归

SP5 的 `gcc.spec` 默认将 `check_enable` 设为 0，因此在基线和候选的构建目录里分别执行 `make -k check`。保留 `gcc.sum`、`g++.sum`、`gfortran.sum` 和相应日志，用 `contrib/compare_tests` 或同类工具逐项比较。排查新增的 `FAIL`、`UNRESOLVED` 和变化的 `XPASS`，记录已知 `XFAIL` 和架构限制。 [SP5 gcc.spec](https://gitcode.com/src-openeuler/gcc/blob/openEuler-24.03-LTS-SP5/gcc.spec)

下面是单项回归的调用示例。`GCC_BUILD` 指向相应编译器的源码树外构建目录。

```bash
make -C "$GCC_BUILD/gcc" check-gcc RUNTESTFLAGS='dg.exp=loop-unswitch-18.c'
make -C "$GCC_BUILD/gcc" check-gcc RUNTESTFLAGS='i386.exp=pr108707.c'
make -C "$GCC_BUILD/gcc" check-gfortran RUNTESTFLAGS='dg.exp=bind_c_private_1.f90'
```

## 3. 特性测试执行策略

### 3.1 特性测试依赖描述

- 目标分支的软件包源码、构建仓库及 `gcc.spec` 声明的构建依赖。
- DejaGnu、Expect、Tcl、Binutils。按用例查看编译 dump、汇编和 ELF 符号。

### 3.2 特性测试约束

- 功能验证记录目标架构和实际编译选项。`c86-4g-m7` 调优测试需使用相应目标选项，SVE 执行用例需在支持 SVE 的平台运行。
- 分别记录源码验证和 RPM 验证所用的提交和包版本。回归对照使用相同的架构、编译选项和用例。

### 3.3 特性测试环境描述

| 硬件型号／架构 | 配置信息 | 用途 |
| --- | --- | --- |
| x86_64 通用环境 | 采用 SP5 候选镜像，使用 RPM 自带的 GCC 默认配置，并记录具体 CPU、内核和工具版本 | RPM 构建与安装、自举、通用默认配置和定向回归 |
| 海光 `c86-4g-m7` 平台 | 记录 CPU 型号、目标选项和可用 ISA | 循环对齐和 AVX-512 跨 lane 置换 |
| AArch64 小端 SVE 环境 | 记录 CPU 型号、SVE 硬件支持和实际向量长度。PR122827 运行用例需满足 `aarch64_sve128_hw` | RPM 构建、通用优化回归、Fortran 和 SVE 跨调用验证 |

### 3.4 测试计划与已有记录

**已有测试和检查记录**

| 阶段 | 开始 | 结束 | 测试执行策略 | 状态 |
| --- | --- | --- | --- | --- |
| 源码定向测试 | 见各源码 PR | 见各源码 PR | 分别测试七组改动 | 配置和结果见场景表链接的源码 PR |
| 打包范围核对 | 2026-12-08 | 2026-12-08 | 对照 `29186c9` 与 `54d1f9d` 的补丁文件和 `gcc.spec` | `12.3.1-119` 中的 32 个补丁均有对应的应用项 |
| #743 中的测试 | 见 #743 | 见 #743 | 补丁应用、x86_64 单阶段构建、C/C++/Fortran 编译冒烟和 DejaGnu 定向测试 | PR 记录 `208 PASS`、`7 XFAIL`、`3 UNSUPPORTED`，无意外失败。该记录对应的测试构建版本待核实 |
| SP5 打包范围核对 | 2026-12-08 | 2026-12-08 | 核对 SP5 分支 `370420c0` 的 `gcc.spec` | `12.3.1-120` 包含 #743 的全部 32 个补丁，应用顺序一致 |

**后续计划**

测试时间按 SP5 总体策略安排。每轮记录送测包版本、测试环境和结果。 [SP5 版本总体测试策略](openEuler_24.03-LTS-SP5版本测试策略.md)

| 轮次 | 开始 | 结束 | 天数 | 计划内容 | 交付记录 |
| --- | --- | --- | --- | --- | --- |
| Test round 7 | 2026-12-04 | 2026-12-10 | 7 | 确定基线、候选和 SP5 送测包。执行 RPM 构建、安装冒烟和定向测试，开始自举和完整回归 | 工具及包版本、定向测试结果、首轮回归日志 |
| Test round 8 | 2026-12-11 | 2026-12-17 | 7 | 完成 x86_64 和 AArch64 的回归对照，补齐 SVE 和 Fortran 链接用例，复测有差异的用例 | DejaGnu 差异及处理结果 |
| Test round 9 | 2026-12-18 | 2026-12-24 | 7 | 用最终候选包重跑安装冒烟和受更新影响的用例 | 最终包版本、测试结果及遗留问题 |
| Release Review | 2026-12-24 | 2026-12-25 | 2 | 按出口标准核对测试记录 | 版本评审材料 |

### 3.5 入口标准

确认基线和候选的提交号、包版本和补丁顺序。准备好测试环境、工具及用例后开始执行。

### 3.6 出口标准

1. 候选 RPM 构建、安装和 C/C++/Fortran 冒烟测试通过。
2. 保存自举和完整 DejaGnu 回归日志。七组适用用例的生成代码、运行结果和符号属性符合预期，新增失败和平台限制均已查明并记录。

## 4. 附件

无。
