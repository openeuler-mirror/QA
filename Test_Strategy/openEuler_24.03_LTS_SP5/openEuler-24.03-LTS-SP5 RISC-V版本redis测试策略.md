![avatar](../images/openEuler.png)

版权所有 © 2026 openEuler社区
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议（以下简称“CC BY-SA 4.0”）的约束。为了方便用户理解，您可以通过访问 <https://creativecommons.org/licenses/by-sa/4.0/> 了解CC BY-SA 4.0的概要（但不是替代）。CC BY-SA 4.0的完整协议内容可以访问 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 获取。

# redis 7.2.10（openEuler-24.03-LTS-SP5分支）测试策略

## 修订记录

| 日期 | 修订版本 | CR号 | 修改章节 | 修改描述 | 作者 |
|------|----------|------|----------|----------|------|
| 2026-12-03 | V1.0 | 无 | 全部 | 根据RISC-V Zicclsm未对齐访问优化补丁及性能测试要求形成首版策略 | 黄尚诚 |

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

**Keywords 关键词**：redis；openEuler；RISC-V；Zicclsm；未对齐访问；siphash；性能测试

**Abstract 摘要**：本策略面向redis 7.2.x在openEuler RISC-V环境中的Zicclsm未对齐访问优化验证，覆盖补丁应用、原生构建与make test、核心命令功能验证、键哈希一致性检查，以及siphash微基准与redis-benchmark性能对比。siphash吞吐提升数据（+65.5%）引自PR提交说明的对比测试，本策略同时要求在不支持Zicclsm扩展的环境上验证回退安全性。

### 缩略语清单

| 缩略语 | 英文全名 | 中文解释 |
|--------|----------|----------|
| redis | REmote DIctionary Server | 开源内存键值数据库 |
| RISC-V | Reduced Instruction Set Computer - V | 精简指令集计算机第五代 |
| Zicclsm | RISC-V Misaligned Load/Store Extension | RISC-V非对齐加载存储扩展 |
| QEMU | Quick EMUlator | 通用开源机器模拟器 |
| LTS | Long Term Support | 长期支持 |
| SP | Service Pack | 服务包 |

# 1 概述

本策略覆盖以下测试活动：

- 核对redis源码版本、openEuler分支与补丁清单。
- 按redis.spec声明应用补丁0004-enable-unaligned-access-optimizations-for-RISC-V.patch，检查是否存在冲突或拒绝块。
- 在目标环境完成原生构建与make test。
- 执行SET/GET/DEL等核心命令功能测试，校验键哈希输出一致性。
- 执行siphash微基准（PR方法：每次10,000,000次哈希计算，连续10轮取平均）与redis-benchmark端到端压测。
- 在不支持Zicclsm扩展的RISC-V环境上验证自动回退与功能无回归。

本策略不覆盖完整API兼容性测试、升级测试、南北向兼容性认证、安全扫描、模糊测试、长期稳定性测试及实机性能达标认证。

## 1.1 版本背景

redis是openEuler常用的内存键值数据库，siphash是其键哈希算法，为每次键访问的热点函数。本次被测对象来自openEuler社区src-openeuler/redis仓库的openEuler-24.03-LTS-Next分支（redis仓库暂无SP5分支，补丁随7.2.11继续继承），版本为7.2.10-2（合入优化补丁的起始发布号）。

源码信息如下：

| 项目 | 内容 |
|------|------|
| 上游项目 | <https://github.com/redis/redis> |
| openEuler源码仓库 | <https://gitee.com/src-openeuler/redis/tree/openEuler-24.03-LTS-Next> |
| 软件版本/发布号 | 7.2.10-2 |
| 上游源码包 | redis-7.2.10.tar.gz |
| 特性PR | <https://gitee.com/src-openeuler/redis/pulls/178>（已合入24.03-LTS-Next分支） |
| 优化补丁 | 0004-enable-unaligned-access-optimizations-for-RISC-V.patch |

特性原理：redis的src/siphash.c中存在针对"小端且支持未对齐访问"CPU的快速路径（UNALIGNED_LE_CPU），原判断仅覆盖x86与ARM架构。依据RVA20U64规范，Zicclsm扩展在RISC-V应用处理器上为强制实现。本补丁在判断条件中新增`|| (defined(__riscv) && defined(__riscv_zicclsm))`，利用GCC 14.1.0及以上版本预定义的宏检测硬件能力，在支持该扩展的RISC-V平台上启用UNALIGNED_LE_CPU快速路径；不支持时自动回退，原有判断标准不受影响。PR提交说明中的独立测试数据：10,000,000哈希/轮、连续10轮，平均吞吐由6,482,733.40 hashes/s提升至10,732,524.90 hashes/s（+65.5%）。

## 1.2 需求范围

| 序号 | 需求 | 验证内容 | 通过准则 |
|------|------|----------|----------|
| 1 | 版本及源码一致性 | 核对spec版本发布号、上游tar包及补丁清单 | 版本为7.2.10-2，补丁齐全，源码可正常解包 |
| 2 | RISC-V适配补丁 | 应用0004-enable-unaligned-access-optimizations-for-RISC-V.patch | patch退出码为0，无.rej拒绝块 |
| 3 | 原生构建 | make构建redis-server/redis-cli/redis-benchmark | 构建成功；无构建错误 |
| 4 | 自带单元测试 | make test（需tclsh 8.5+） | 全部通过，无新增失败项 |
| 5 | 核心命令功能 | SET/GET/DEL等核心命令往返 | 命令语义正确，键哈希分布正常 |
| 6 | siphash性能 | PR方法微基准（千万哈希/轮×10轮） | 支持Zicclsm环境吞吐提升（PR数据+65.5%）；无同环境基线时以PR数据交叉核对 |
| 7 | 键哈希一致性 | 同一键集优化前后slot映射 | slot映射一致 |
| 8 | 回退兼容性 | 不支持Zicclsm环境（SpacemiT K3）功能回归 | 自动回退无异常，功能无回归 |

# 2 风险

| 问题类型 | 问题描述 | 问题等级 | 应对措施 | 责任人 | 状态 |
|----------|----------|----------|----------|--------|------|
| 性能代表性 | 主要性能数据来自PR提交说明，测试环境与配置细节未完整披露 | 中 | 报告明确标注数据来源；有条件时在QEMU环境复测并单列 | 适配验证人员 | 已接受 |
| 环境能力差异 | SpacemiT K3实测不支持Zicclsm扩展，优化路径不生效，仅能验证回退 | 中 | K3仅作回退与无回归验证；优化生效路径以支持zicclsm的QEMU（RVA23镜像）环境为主 | 适配验证人员 | 已接受 |
| 误启用风险 | 在不支持Zicclsm的处理器上误启用未对齐访问可能触发总线错误 | 中 | 依赖GCC宏`__riscv_zicclsm`的正确性；在不支持环境实测确认不启用 | 适配验证人员 | 已缓解 |
| 编译器版本依赖 | GCC < 14.1.0不识别`__riscv_zicclsm`宏，特性不生效 | 低 | 安全回退，仅无收益；在入口标准中声明编译器版本要求 | 适配验证人员 | 已接受 |
| 哈希输出变化 | 启用快速路径后若siphash输出与原实现不一致，可能影响cluster slot映射 | 低 | 同一键集优化前后slot映射一致性校验 | 适配验证人员 | 已缓解 |

# 3 测试分层策略

| 层级 | 测试内容 | 方法 | 输出 |
|------|----------|------|------|
| L0 源码与物料层 | 版本、spec、补丁清单 | 解包核对、spec审查 | 源码与补丁清单 |
| L1 适配构建层 | 补丁应用、原生编译 | patch、make | 补丁日志、构建日志、redis-server等可执行程序 |
| L2 功能与性能用例层 | make test、核心命令、siphash微基准、redis-benchmark | 独立执行并记录退出码与吞吐 | 每用例独立日志 |
| L3 结果分析层 | 哈希一致性、性能提升比例、回退行为 | 结果表汇总、风险分析 | 测试报告及观察项 |

贡献到社区的补丁遵循“谁开发谁测试”的原则；本轮执行黑盒构建与功能/性能验证，不替代补丁作者提供的单元测试、正确性测试和代码评审。

# 4 测试分析设计策略

## 4.1 新增feature测试设计策略

| 序号 | Feature/补丁 | 重点 | 设计思路 | 备注 |
|------|--------------|------|----------|------|
| 1 | 0004-enable-unaligned-access-optimizations-for-RISC-V.patch | siphash启用UNALIGNED_LE_CPU快速路径 | 按spec应用；验证构建通过、make test通过、键哈希输出一致、性能提升 | Patch0004；性能验证不替代专项正确性测试 |

## 4.2 继承feature/组件测试设计策略

- 对上游7.2.x继承代码采取“构建验证 + make test + 指定命令路径验证”，不做完整功能覆盖。
- SET/GET/DEL等核心命令往返与redis-benchmark标准命令集压测作为继承功能的主要验证手段。
- 不开展旧版本升级、ABI/API兼容、应用集成或下游业务回归。

## 4.3 专项测试策略

### 4.3.1 安全测试

本轮不开展漏洞扫描、模糊测试、权限或安全配置测试。源码包按不可信输入处理，在独立新建目录中解包和构建；不覆盖系统已有redis。

### 4.3.2 可靠性测试

本轮仅检查构建和指定用例的短期运行可靠性：进程正常结束、退出码为0、无段错误/中止/超时、输出完整。redis-benchmark压测过程中监控内存（RSS）与错误日志。不开展长时间压力、故障注入、内存泄漏、并发或异常输入测试。

### 4.3.3 性能测试

| 指标大项 | 指标小项 | 指标值/验收策略 | 说明 |
|----------|----------|-----------------|------|
| siphash吞吐 | 优化前平均 | 记录实测值；PR数据6,482,733.40 hashes/s | 无同环境基线时不设数值阈值 |
| siphash吞吐 | 优化后平均 | 记录实测值；PR数据10,732,524.90 hashes/s（+65.5%） | 与PR数据交叉核对 |
| 端到端吞吐 | redis-benchmark QPS | 记录实测值 | 辅助观察项 |
| 键哈希一致性 | 同一键集slot映射 | 优化前后一致 | 一致性为主要通过依据之一 |

### 4.3.4 兼容性测试

| 兼容性类别 | 覆盖策略 | 结论边界 |
|------------|----------|----------|
| 操作系统兼容 | 在openEuler RISC-V环境原生构建运行 | 不等同于SP5实机认证 |
| 处理器扩展 | 支持Zicclsm（QEMU RVA23镜像）与不支持（SpacemiT K3）两类环境分别验证 | 不声称覆盖其他RISC-V SoC |
| 升级兼容性 | 本轮不涉及 | 不输出升级结论 |
| 南向兼容性 | QEMU虚拟平台与K3开发板 | 不覆盖全部物理RISC-V服务器 |
| 北向兼容性 | 本轮不涉及应用/API/ABI测试 | 不输出北向兼容结论 |

### 4.3.5 资料测试

| 手册名称 | 覆盖策略 | 中英文测试策略 |
|----------|----------|----------------|
| redis.spec | 核对版本、发布号、Source0、Patch0004及构建步骤 | 英文技术字段与源码包交叉核对 |
| 测试策略与测试报告 | 中文编写，命令、补丁名和程序名保留英文 | 保持版本、结果和限制说明一致 |

# 5 测试执行策略

## 5.1 测试计划

| 阶段 | 测试活动 | 输入 | 输出/完成条件 |
|------|----------|------|---------------|
| 环境检查 | 核对OS、内核、CPU扩展、内存、编译工具及tclsh | QEMU环境与K3环境 | 环境记录完整，构建工具可用 |
| 源码准备 | 解包、版本核对、补丁应用 | 上游tar包和补丁 | patch日志、独立源码树 |
| 适配构建 | 原生编译 | 已打补丁源码 | build日志、redis-server等可执行程序 |
| 功能用例执行 | make test与核心命令测试 | 已构建程序 | 每用例独立日志，全部通过 |
| 性能用例执行 | siphash微基准与redis-benchmark对比 | 优化前后两套构建 | 性能记录表 |
| 回退验证 | K3环境功能回归 | 已构建程序 | 回退无异常记录 |
| 结果分析 | 汇总一致性、吞吐与回退结论 | 原始日志 | 测试报告 |

## 5.2 测试重点

1. 严格按spec应用补丁，确认优化路径在支持Zicclsm环境生效（UNALIGNED_LE_CPU）。
2. 以make test通过与键哈希输出一致性作为功能通过依据，避免仅凭吞吐判定通过。
3. 区分构建成功、性能记录和性能达标三个概念；无同环境基线时不虚构提升比例。
4. 明确QEMU环境、K3环境与PR测试环境之间的结论边界。

## 5.3 入口标准

- 目标环境可访问，磁盘和内存满足原生构建需求。
- 源码包及优化补丁完整，spec版本可核对。
- gcc（>= 14.1.0）、make、patch及tclsh（8.5+）工具可用。
- 工作目录为独立新建目录，不覆盖既有源码或系统安装文件。

## 5.4 出口标准

- 优化补丁应用成功，无拒绝块。
- 原生构建成功，构建错误为0。
- make test与核心命令功能测试全部通过。
- 支持Zicclsm环境性能提升数据已记录并与PR数据交叉核对。
- 键哈希输出一致性确认。
- 不支持Zicclsm环境回退无异常，功能无回归。
- 所有观察项均已披露；阻塞问题为0。
- 报告明确未覆盖项，不将本轮结果扩大解释为实机性能达标认证。

# 6 附件

## 6.1 构建与执行命令基线

```bash
# 在独立目录解包上游tar包，并按redis.spec应用补丁
patch -p1 < 0004-enable-unaligned-access-optimizations-for-RISC-V.patch
make -j$(nproc)
make test    # 需tclsh 8.5+

# 核心命令功能测试
redis-server --daemonize yes
redis-cli set foo bar
redis-cli get foo    # 期望: "bar"
redis-cli shutdown nosave

# 性能对比
redis-benchmark -n 1000000 -q    # 分别对优化前后版本执行
```
