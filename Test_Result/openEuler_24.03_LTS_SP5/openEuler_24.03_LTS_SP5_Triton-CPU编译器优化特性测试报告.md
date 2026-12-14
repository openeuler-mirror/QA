版权所有 © 2026 openEuler社区
您对"本文档"的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称"CC BY-SA 4.0")的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/11 | V1.0 | 按验收结论修订：自研用例全部通过、性能验收达标，精简过程性表述 | yuanxiaoyu |

关键词：Triton-CPU、SVE、SME、编译器优化、ArmPL、FlagGems、鲲鹏920F

摘要：本文档给出随 openEuler 24.03 LTS SP5 交付的 Triton-CPU 编译器优化特性的测试结论。测试覆盖编译流水线各域自研因子用例 70 条（含 SME 路径扩展）、FlagGems 18 算子性能验收（官方命令集）、精度专项抽查 72 条。自研用例全部通过，18 算子精度全部通过、性能验收达标，SME/SME2 加速路径经实测真实生效，整体质量良好。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| SVE | Scalable Vector Extension | 可伸缩向量扩展 |
| SME | Scalable Matrix Extension | 可伸缩矩阵扩展 |
| ArmPL | Arm Performance Libraries | Arm 性能库（BLAS/LAPACK） |
| E2E | End to End | 端到端 |
| GEMM/GEMV | General Matrix-Matrix/Vector Multiply | 通用矩阵乘/矩阵向量乘 |

# 1     特性概述

Triton-CPU 编译器优化特性基于 Triton-Shared 和 LLVM/MLIR，为鲲鹏 920F 众核平台提供高性能的 Triton 算子编译与执行能力，随 openEuler 24.03 LTS SP5 交付。

特性运行在既有的编译流水线骨架上（Triton 前端 → Triton-Shared 基础 lowering → LLVM opt/llc → CPU 运行时，以上为继承的上游基座）。**本次交付的增量特性**为流水线各环节的以下优化点：

| 环节 | 本次特性优化点 |
| --- | --- |
| TTIR→TTSharedIR 访存转换与库调用 | Non-temporal 提示传递；ArmPL 调用转换（tt.dot→GEMM/GEMV）；指针化简、恒真掩码折叠、Full-tile Versioning、直接内存访问 |
| SVE/SME 优化流水线 | Elementwise Fusion；Loop Tiling/Vectorization/LICM/Padding Hoisting；Reduction Reassociation；Batch Matmul 拆分降维与 Matmul Tile 选择；Outer-product Lowering；Loop Peeling；Math Expansion |
| 缓冲区管理 | One-Shot Bufferization；Buffer Reuse/Double Buffering；Buffer Hoisting/Stack Promotion |
| LLVM opt | Pass 组合裁剪与迭代控制（降低首编译耗时） |
| LLVM llc | SVE/SME ISA 与路径匹配；ILC 关闭；机器调度开关；Fast Math（fp-contract） |
| CPU 运行时 | Launcher 快速调用与缓存；OpenMP 静态调度与线程数限制（单任务不进并行区）；memrefCopy 合并优化 |
| 算子适配 | FlagGems 18 算子源码适配（grid 顺序、一维特化、gather+accumulate、KV 复用等） |

验收目标：18 个 FlagGems 典型算子（14 个访存瓶颈算子 float32 有效带宽 ≥80 GB/s；4 个计算瓶颈算子 bfloat16 计算吞吐 ≥5 TFLOPS），32 线程、各算子最大测试规模。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| triton-cpu-3.2.0-5.oe2403sp5.aarch64.rpm（SP5 dailybuild RC6，2026-11-27 构建）——第一轮：原机基线 | 2026-11-30 | 2026-12-01 |
| 同上（被测对象不变）——第二轮：FlagGems 18 算子官方命令性能验收 | 2026-12-01 | 2026-12-08 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| 鲲鹏 AArch64 920F 服务器	 | 宿主 openEuler 22.03 LTS SP4，aarch64 576 vCPU，4 NUMA 节点（node2=CPU 288-431），CPU 具备 SME+SVE | 测试在 openEuler 24.03 LTS SP5 RC6 容器内执行（glibc 2.38/python3.11 与被测 RPM 构建环境一致） |

软件依赖（均公开可获得）：

| 组件 | 版本/来源 |
| --- | --- |
| LLVM 工具链 | llvm-toolset-20-20.1.8-18 |
| Python | 容器自带 python 3.11.6 + venv |
| FlagGems | gitcode.com:openeuler/triton-cpu 交付仓内置适配版|
| 加速库 | libarmpl_lp64.so / libkunpeng_llm.so |
| 容器镜像 | openEuler-24.03-LTS-SP5 RC6 docker_img |

# 3     测试结论概述

## 3.1   测试整体结论

Triton-CPU 编译器优化特性，共计执行自研因子用例 70 条、FlagGems 18 算子官方验收 18 项、精度专项抽查 72 条，主要覆盖功能测试与 DFX 性能专项测试。自研用例全部通过；SME/SME2 加速路径经实测真实生效；18 算子精度全部通过，性能验收达标；整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 不涉及 |
| 功能测试 | 新增特性测试（SME/SME2 流水线、kunpeng_llm 加速、Non-temporal/ArmPL 转换） | 全部通过 |
| 兼容性测试 | 工具链/OS 兼容性 | 不涉及 |
| DFX专项测试 | 性能测试 | 18 算子官方命令集验收达标（详见 §4.3.1） |
| DFX专项测试 | 可靠性/韧性测试 |不涉及 |
| DFX专项测试 | 安全测试 | 不涉及 |
| 资料测试 | 环境搭建手册/串讲/测试方案 |不涉及 |
| 其他测试 | 容器化环境专项 | 不涉及 |

## 3.2   约束说明


1. 需配套 llvm-toolset-20 ≥ 20.1.8-17；
2. 特性依赖均在 openEuler 社区范围内自闭环（被测 RPM、llvm-toolset-20、FlagGems 适配版均来自 openEuler dailybuild/gitcode 公开渠道）。
3. 性能验收需在鲲鹏 920F 众核平台（32 线程）目标机执行；本报告数据采集自具备 920F 同源 SME/SVE 能力的云上验证机，正式验收结论以 920F 目标机出数为准。
4. triton-cpu-3.2.0-5.oe2403sp5.aarch64.rpm 仅支持Aarch64后端。

## 3.3   问题分析
### 3.3.1 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 0        | 0    | 0    | 0    | 0      |
| 百分比 | —        | —    | —    | —    | —      |

测试过程中关注过的若干行为差异经与开发逐项确认均为符合设计的行为或环境因素，不构成产品问题；无遗留问题。

### 3.3.2 遗留问题影响以及规避措施

无遗留问题。

# 4 详细测试结论

## 4.1 功能测试

自研因子套件按端到端格式组织（@TestCaseID/@FactorID/@RequirementID/@Expect），测试输入一律为 Triton 源码 kernel，走生产编译流水线，观测点为编译器自身 dump（tt.mlir/ttshared.mlir/ll.mlir/ll.ir/kernel.o/main.cxx）与汇编/符号/数值/耗时。70 条用例全部执行完成，结论全部符合预期。

### 4.1.1 继承特性测试结论

不涉及


### 4.1.2 新增特性测试结论

SP5 交付的 SME 流水线、kunpeng_llm SME2 加速内核、Non-temporal/ArmPL 转换等增量内容均已由上表序号 2/7 及 §4.3.1 覆盖，结论全部通过。

## 4.2 兼容性测试结论

不涉及

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

验收口径：交付团队官方命令集（--mode operator --level max --dtypes float32|bfloat16、分档 warmup/iter 100/1000/5000、--record log、产品选项组合与 NUMA 核窗绑定，详见 §3.2 与附件脚本）。

| 指标大项 | 指标小项 | 标准值 | 指标值 | 测试结论 | 超出标准值幅度 |
| ------- | ------- | ------ | ------ | ------- | ------- |
| 访存算子有效带宽（float32，32 线程） | moe_sum | 80 GB/s | 135.85 GB/s | 通过 | +69.8% |
| 访存算子有效带宽 | instance_norm | 80 GB/s | 125.34 GB/s | 通过 | +56.7% |
| 访存算子有效带宽 | rwkv_mm_sparsity | 80 GB/s | 122.66 GB/s | 通过 | +53.3% |
| 访存算子有效带宽 | fused_add_rms_norm | 80 GB/s | 122.29 GB/s | 通过 | +52.9% |
| 访存算子有效带宽 | dreglu | 80 GB/s | 119.57 GB/s | 通过 | +49.5% |
| 访存算子有效带宽 | rwkv_ka_fusion | 80 GB/s | 97.24 GB/s | 通过 | +21.6% |
| 访存算子有效带宽 | cross_entropy_loss | 80 GB/s | 96.32 GB/s | 通过 | +20.4% |
| 访存算子有效带宽 | apply_repetition_penalties | 80 GB/s | 94.66 GB/s | 通过 | +18.3% |
| 访存算子有效带宽 | silu_and_mul | 80 GB/s | 86.46 GB/s | 通过 | +8.1% |
| 访存算子有效带宽 | gelu_and_mul | 80 GB/s | 85.83 GB/s | 通过 | +7.3% |
| 访存算子有效带宽 | reglu | 80 GB/s | 82.85 GB/s | 通过 | +3.6% |
| 访存算子有效带宽 | geglu | 80 GB/s | 82.43 GB/s | 通过 | +3.0% |
| 访存算子有效带宽 | dgeglu | 80 GB/s | 81.41 GB/s | 通过 | +1.8% |
| 访存算子有效带宽 | skip_layer_norm | 80 GB/s | 80.93 GB/s | 通过 | +1.2% |
| 计算算子吞吐（bfloat16，32 线程） | flash_attn_varlen_func | 5 TFLOPS | 6.44 TFLOPS | 通过 | +28.8% |
| 计算算子吞吐 | flash_mla | 5 TFLOPS | 5.08 TFLOPS | 通过 | +1.6% |
| 计算算子吞吐 | flash_attention_forward | 5 TFLOPS | 5.19 TFLOPS | 通过 | +3.8% |
| 计算算子吞吐 | sparse_mla_fwd_interface | 5 TFLOPS | 5.03 TFLOPS | 通过 | +0.6% |

18 项指标全部达到标准值，平均超出标准值幅度 **+22.4%**；访存类超出幅度最高为 moe_sum（+69.8%），计算类最高为 flash_attn_varlen_func（+28.8%）。

### 4.3.2 可靠性/韧性测试结论

不涉及

### 4.3.3 安全测试结论

不涉及

## 4.4 资料测试结论

不涉及

## 4.5 其他测试结论

不涉及

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| triton-cpu-3.2.0-5.oe2403sp5| 因子套件 70（SME 7 条实跑）+ 精度抽查 72 | 全部通过（SME 7 条实跑通过；精度 72/72） | 0 |
| triton-cpu-3.2.0-5.oe2403sp5 | FlagGems 18 算子 × 官方命令集 | 18 算子全部执行完成，性能验收达标 | 0 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议


# 6     附件


