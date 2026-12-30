![openEuler ico](../../images/openEuler.png)

版权所有 © 2026  openEuler社区
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问[*https://creativecommons.org/licenses/by-sa/4.0/*](https://creativecommons.org/licenses/by-sa/4.0/) 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：[*https://creativecommons.org/licenses/by-sa/4.0/legalcode*](https://creativecommons.org/licenses/by-sa/4.0/legalcode)。

修订记录

| 日期      | 修订版本 | 修改章节                | 修改描述  |
| --------- | -------- | ----------------------- | --------- |
| 2026/12/21 | 1.0.0    | 初稿                    | linqian0322  |
| 2026/12/24 | 1.0.1    | 新增Loongarch64测试结果                    | liqianwen  |
| 2026/12/25 | 1.0.2    | 刷新新需求结论                   | linqian0322  |
| 2026/12/28 | 1.0.3    | 补充Loongarch64问题分析结论                   | liqianwen  |
| 2026/12/30 | 1.0.4   | 刷新遗留问题结论                   | linqian0322  |


摘要：

文本主要描述openEuler 24.03 LTS SP5版本的整体测试过程，详细叙述测试覆盖情况，并通过问题分析对版本整体质量进行评估和总结。

缩略语清单：

| 缩略语 | 英文全名                             | 中文解释       |
| ------ | ------------------------------------ | -------------- |
| OS     | Operation System                     | 操作系统       |


# 1   概述

openEuler是一款开源操作系统。当前openEuler内核源于Linux，支持鲲鹏及其它多种处理器，能够充分释放计算芯片的潜能，是由全球开源贡献者构建的高效、稳定、安全的开源操作系统，适用于数据库、大数据、云计算、人工智能等应用场景。

本文主要描述openEuler 24.03 LTS SP5版本的总体测试活动，按照社区开发模式进行运作，结合社区release-manager团队制定的版本计划规划相应的测试计划及活动。测试报告覆盖新需求、继承需求的测试执行情况和评估，并结合各类专项测试活动和版本问题单总体情况进行整体的说明和质量评估。

# 2   测试版本说明

openEuler 24.03 LTS SP5版本是基于6.6内核的增强扩展版本，面向服务器、云、边缘计算和嵌入式场景，持续提供更多新特性和功能扩展，给开发者和用户带来全新的体验，服务更多的领域和更多的用户。该版本基于openEuler 24.03 LTS-Next分支拉出，发布范围相较24.03 LTS版本主要变动：

1.  软件版本选型升级，详情请见[版本变更说明](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/release-change.yaml)
2.  修复bug和cve
3.  交付需求，列表详情见[openEuler-24.03-LTS-SP5 release plan](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/release-plan.md)


## 2.1 版本测试计划
openEuler 24.03 LTS SP5版本按照社区release-manager团队的计划，共规划9轮测试，详细的版本信息和测试时间如下表：

| Stage Name                  | Deadline for PR  | Begin Time | End Time   | Days | Notes                                      |
| --------------------------- | ---------------- | ---------- | ---------- | ---- | ------------------------------------------ |
| Collect key features        | -                | 2026/9/1   | 2026/10/30 | 60   | 版本需求收集                                     |
| Change Review 1             | -                | 2026/10/1  | 2026/11/6  | 37   | Review 软件包变更（升级）SP版本尽可能保持版本不变              |
| Herited features            | -                | 2026/10/1  | 2026/10/29 | 29   | 继承特性合入（Branch前完成合入）                        |
| Develop                     | -                | 2026/10/1  | 2026/12/4  | 65   | 新特性开发，合入24.03 LTS Next                     |
| Kernel freezing             | -                | 2026/10/1  | 2026/11/5  | 36   | 内核冻结，KABI稳定                                |
| Next Build                  | -                | 2026/10/1  | 2026/10/15 | 15   | 启动新版本构建，新开发特性合入                            |
| Alpha                       |                  | 2026/10/16 | 2026/10/22 | 7    | Alpha版本发布，24.03 LTS Next开发者测试              |
| Test round 1                | 2026/10/22 12:00 | 2026/10/23 | 2026/10/29 | 7    | 24.03 LTS Next模块测试                         |
| Test round 2                | 2026/10/29 12:00 | 2026/10/30 | 2026/11/5  | 7    | 24.03 LTS Next模块测试                         |
| Change Review 2             |                  | 2026/11/2  | 2026/11/5  | 4    | 发起软件包淘汰评审                                  |
| Test round 3 (Beta Version) | 2026/11/5 12:00  | 2026/11/6  | 2026/11/12 | 7    | 24.03 LTS Next Beta版本发布，24.03 LTS SP5 模块测试 |
| Test round 4                | 2026/11/12 12:00 | 2026/11/13 | 2026/11/19 | 7    | 24.03 LTS Next 模块测试                        |
| Test round 5                | 2026/11/19 12:00 | 2026/11/20 | 2026/11/26 | 7    | 24.03 LTS Next 模块测试                        |
| Test round 6                | 2026/11/26 12:00 | 2026/11/27 | 2026/12/3  | 7    | 24.03 LTS Next 模块测试                        |
| Change Review 3             |                  | 2026/12/1  | 2026/12/3  | 3    | 确定软件包发布范围                                  |
| Test round 7                | 2026/12/3 12:00  | 2026/12/4  | 2026/12/10 | 7    | 全量验证(全量SIT，分支冻结，只允许bugfix)                 |
| Branch                      | -                | 2026/12/4  | 2026/12/8  | 5    | **24.03 LTS Next 拉取 24.03 LTS SP5 分支**     |
| Test round 8                | 2026/12/10 12:00 | 2026/12/11 | 2026/12/17 | 7    | 回归测试（基于24.03-LTS-SP5）                      |
| Test round 9-1              | 2026/12/17 12:00 | 2026/12/18 | 2026/12/21 | 3    | 回归测试  (基于24.03-LTS-SP5)                    |
| Test round 9-2              | 2026/12/21 12:00 | 2026/12/22 | 2026/12/24 | 3    | 回归测试 (基于24.03-LTS-SP5,bugfix也冻结)           |
| Release Review              | -                | 2026/12/24 | 2026/12/25 | 2    | 版本发布决策/ Go or No Go                        |
| Release preparation         | -                | 2026/12/20 | 2026/12/29 | 10   | 发布前准备阶段，发布件系统梳理                            |
| Release                     | -                | 2026/12/30 | 2026/12/31 | 2    | 社区Release评审通过正式发布                          |


## 2.2 测试硬件信息
测试的硬件环境如下：

| 硬件型号                         | 硬件配置信息                                | 重点场景   |      |
| -------------------------------- | ------------------------------------------- | ---------- | ---- |
| TaiShan 200 2280均衡型           | Kunpeng 920(支持1.70以上的bios版本)         | OS集成测试 |      |
| TaiShan 200 2280均衡型           | Kunpeng 950(支持1.70以上的bios版本)         | OS集成测试 |      |
| RH2288H V5                       | Intel(R) Xeon(R) Gold 6266c CPU @ 2.30GHz   | OS集成测试 |      |
| H3C UniServer R4950 G6           | AMD EPYC 9654 96-Core Processor             | OS集成测试 |      |
| TC512A0                          | 3C5000+7A2000 16核 TC512A0_V1.1 单路        | OS集成测试 |      |
| LS2C5LC2                         | 3C5000+7A2000 LS2C5LC2_V2.1 双路            | OS集成测试 |      |
| LS2C5LC6                         | 3C5000+7A2000 LS2C5LC6_V1.0 双路            | OS集成测试 |      |
| TC542F0                          | 3C5000+7A2000 TC542F0 V1.0 四路双桥         | OS集成测试 |      |
| TD542F0                          | 3D5000 TD542F0_V1.0 四路主板                | OS集成测试 |      |
| TC512A0                          | 3C5000+7A2000 12核 TC512A0_V1.1 单路主板    | OS集成测试 |      |
| loongson-3C6000/s                | 3C6000+7A2000 单路                          | OS集成测试 |      |
| Loongson-QC622D0V10              | 3C6000+7A2000 双路                          | OS集成测试 |      |
| Loongson-3C6000/Dx2-7A2000x1-EVB | 3D6000+7A2000 双路                          | OS集成测试 |      |


## 2.3 需求清单

  openEuler 24.03 LTS SP5版本交付需求列表如下，详情见[openEuler-24.03-LTS-SP5 release plan](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/release-plan.md)：

| no                                                                   | feature                                                                                                            | status     | sig                        | owner                                                                                                                                                                                       | 发布方式       | 涉及软件包列表                                               |
| :------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :--------- | :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------- | :---------------------------------------------------- |
| [2607](https://atomgit.com/openeuler/release-management/issues/2607) | 提升lz4 riscv架构的压缩速度                                                                                                 | Testing    | sig-Base-service           | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | lz4                                                   |
| [2608](https://atomgit.com/openeuler/release-management/issues/2608) | 提升snappy riscv架构的压缩和解压缩速度                                                                                          | Testing    | sig-Base-service           | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | snappy                                                |
| [2609](https://atomgit.com/openeuler/release-management/issues/2609) | 优化redis riscv架构下的性能                                                                                                | Testing    | sig-DB                     | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | redis                                                 |
| [2610](https://atomgit.com/openeuler/release-management/issues/2610) | zstd 增加 RISC-V 64 位架构检测，启用 64 位优化代码路径                                                                              | Testing    | sig-Base-service           | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | zstd                                                  |
| [2611](https://atomgit.com/openeuler/release-management/issues/2611) | x264库：RISC-V架构的系列优化                                                                                                | Testing    | sig-Desktop                | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | x264                                                  |
| [2612](https://atomgit.com/openeuler/release-management/issues/2612) | ffmpeg库：RISC-V架构优化                                                                                                 | Testing    | sig-Desktop                | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | ffmpeg                                                |
| [2613](https://atomgit.com/openeuler/release-management/issues/2613) | openssl库：RISC-V架构的系列优化                                                                                             | Testing    | sig-security-facility      | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | openssl                                               |
| [2614](https://atomgit.com/openeuler/release-management/issues/2614) | isa-l库：CRC算法和adler算法在RISC-V架构的优化                                                                                   | Testing    | sig-dev-utils              | [@zhengziyang\_z](https://atomgit.com/zhengziyang_z)                                                                                                                                        | ISO        | isa-l                                                 |
| [2634](https://gitcode.com/openeuler/release-management/issues/2634) | 内生国密核心组件                                                                                                           | Developing | sig-confidential-computing | [@gongchangsui](https://gitcode.com/gongchangsui)                                                                                                                                           | ISO        | itrustee_client,itrustee_tzdriver,vtz_proxy,vtzdriver |
| [2635](https://atomgit.com/openeuler/release-management/issues/2635) | 非临时存储（Non-temporal Store，NT Store）优化拓展                                                                             | Testing    | sig-Compiler               | [@optivex](https://atomgit.com/optivex)                                                                                                                                                     | ISO        | gcc                                                   |
| [2636](https://atomgit.com/openeuler/release-management/issues/2636) | 回移 Cache Aware Scheduling（CAS）特性                                                                                   | Developing | sig-Kernel                 | [@xrace](https://atomgit.com/xrace)                                                                                                                                                         | ISO        | kernel                                                |
| [2637](https://atomgit.com/openeuler/release-management/issues/2637) | GCC: 海光C86-4G-M4/6/7/8架构支持                                                                                         | Accepted   | sig-Compiler               | [@jedilyn](https://atomgit.com/jedilyn)                                                                                                                                                     | ISO        | gcc                                                   |
| [2639](https://atomgit.com/openeuler/release-management/issues/2639) | GCC：向量化以及IRA等优化backport与正确性修复同步                                                                                    | Developing | sig-Compiler               | [@haibaoo](https://atomgit.com/haibaoo)                                                                                                                                                     | ISO        | gcc                                                   |
| [2638](https://atomgit.com/openeuler/release-management/issues/2638) | 支持hygon CSV3 热迁移                                                                                                   | Developing | sig-Kernel                 | [@nileilei](https://atomgit.com/nileilei)                                                                                                                                                   | ISO        | kernel                                                |
| [2640](https://atomgit.com/openeuler/release-management/issues/2640) | 支持用户态VMM直接管理CSV3虚拟机的加密内存和非加密内存                                                                                     | Developing | sig-Kernel                 | [@nileilei](https://atomgit.com/nileilei)                                                                                                                                                   | ISO        | kernel                                                |
| [2641](https://atomgit.com/openeuler/release-management/issues/2641) | vTKM支持CSV3虚拟机                                                                                                      | Developing | sig-Kernel                 | [@xisme](https://atomgit.com/xisme)                                                                                                                                                         | ISO        | kernel                                                |
| [2642](https://atomgit.com/openeuler/release-management/issues/2642) | zlib：海光C86-4G/H平台zlib性能优化                                                                                          | Developing | sig-Base-service           | [@zhuchao576991830](https://atomgit.com/zhuchao576991830)                                                                                                                                   | ISO        | zlib                                                  |
| [2643](https://atomgit.com/openeuler/release-management/issues/2643) | gzip：海光C86-4G/H平台gzip性能优化                                                                                          | Developing | sig-Base-service           | [@zhuchao576991830](https://atomgit.com/zhuchao576991830)                                                                                                                                   | ISO        | gzip                                                  |
| [2648](https://atomgit.com/openeuler/release-management/issues/2648) | 基于海光平台的snappy压缩库性能优化                                                                                               | Accepted   | sig-Base-service           | [@MaMaodi](https://atomgit.com/MaMaodi)                                                                                                                                                     | ISO        | snappy                                                |
| [2649](https://atomgit.com/openeuler/release-management/issues/2649) | 基于海光平台的zstd压缩库性能优化                                                                                                 | Testing    | sig-Base-service           | [@MaMaodi](https://atomgit.com/MaMaodi)                                                                                                                                                     | ISO        | zstd                                                  |
| [2677](https://atomgit.com/openeuler/release-management/issues/2677) | 引入 syskits 3.3.13-2 基础命令工具集及结构化数据管线能力                                                                              | Testing    | sig-MCP-Tools-Ecosystem    | [@chr2301137125](https://atomgit.com/chr2301137125)                                                                                                                                         | Everything | syskits                                               |
| [2660](https://atomgit.com/openeuler/release-management/issues/2660) | 【openEuler 24.03 LTS SP5】支持鲲鹏超节点千级节点百TB级内存池高性能KVCache访问                                                            | Developing | sig-yuanrong               | [@ougongchang](https://atomgit.com/ougongchang)                                                                                                                                             | EPOL       | yuanrong-datasystem                                   |
| [2661](https://atomgit.com/openeuler/release-management/issues/2661) | 【openEuler 24.03 LTS SP5】RAM-A支持Agent语义映射与KVC协同调度                                                                  | Developing | sig-Intelligence           | [@xtchen](https://atomgit.com/xtchen),[@vanient9gap](https://atomgit.com/vanient9gap)                                                                                                       | EPOL       | RAM-A                                                 |
| [2662](https://atomgit.com/openeuler/release-management/issues/2662) | 【openEuler 24.03 LTS SP5】openEuler兼容oGMemory记忆系统，支持动态图谱与混合检索；支持数据引用与按需引入                                           | Developing | openGauss                  | [@Jonathan666](https://atomgit.com/Jonathan666)                                                                                                                                             | 社区协同       | oGMemory                                              |
| [2663](https://atomgit.com/openeuler/release-management/issues/2663) | 【openEuler 24.03 LTS SP5】可观测系统框架：构建基于进程/文件/网络等系统接口的Agent旁路可观测系统，导出标准OpenTelemetry接口到管理面对接普罗等运维系统使用，并支持内核态治理管控、动态更新 | Developing | sig-intelligence           | [@yaozhenhe](https://atomgit.com/yaozhenhe)                                                                                                                                                 | EPOL       | AcTrail                                               |
| [2664](https://atomgit.com/openeuler/release-management/issues/2664) | 【openEuler 24.03 LTS SP5】AgentMoss全链路行为监控                                                                          | Developing | sig-intelligence           | [@kenhkl](https://atomgit.com/kenhkl),[@smartwangwang](https://atomgit.com/smartwangwang)                                                                                                   | EPOL       | AgentMoss,AgentSecurity                               |
| [2665](https://atomgit.com/openeuler/release-management/issues/2665) | 【openEuler 24.03 LTS SP5】AgentCensor 安全护栏和隐私保护                                                                     | Developing | sig-DevStation             | [@coco12373](https://atomgit.com/coco12373)                                                                                                                                                 | EPOL       | AgentCensor                                           |
| [2666](https://atomgit.com/openeuler/release-management/issues/2666) | 【openEuler 24.03 LTS SP5】支持Agent亲和的文件系统可回滚能力                                                                       | Developing | sig-kernel                 | [@yubo-liu1](https://atomgit.com/yubo-liu1),[@mingrui-liu](https://atomgit.com/mingrui-liu)                                                                                                 | EPOL       | kernel                                                |
| [2682](https://atomgit.com/openeuler/release-management/issues/2682) | 【openEuler 24.03 LTS SP5】【虚拟化】24.03LTS的host使用22.03LTS的Guest，支持热调整规格                                                | Developing | sig-virt                   | [@LSS5773](https://atomgit.com/LSS5773)                                                                                                                                                     | Everything | qemu                                                  |
| [2683](https://atomgit.com/openeuler/release-management/issues/2683) | 【openEuler 24.03 LTS SP5】虚拟化支持memlink回收Guest内的pagecache和Guest内空闲内存规整能力                                             | Developing | sig-long                   | [@leizongkun](https://atomgit.com/leizongkun)                                                                                                                                               | Everything | memlinkd,kernel,qemu,libvirt                          |
| [2684](https://atomgit.com/openeuler/release-management/issues/2684) | 【openEuler 24.03 LTS SP5】【编译器】首发毕昇JDK25，基础性能提升10%                                                                  | Developing | Compiler SIG               | [@xiejf2020](https://atomgit.com/xiejf2020)                                                                                                                                                 | Everything | bishengjdk-25                                         |
| [2685](https://atomgit.com/openeuler/release-management/issues/2685) | 【openEuler 24.03 LTS SP5】llvm-bolt 18支持golang应用二进制反馈优化                                                             | Developing | Compiler SIG               | [@rfwang07](https://atomgit.com/rfwang07)                                                                                                                                                   | Everything | llvm-project,golang                                   |
| [2686](https://atomgit.com/openeuler/release-management/issues/2686) | 【openEuler 24.03 LTS SP5】在GCC14副版本，对SPECCPU2017场景性能提升                                                              | Developing | Compiler SIG               | [@CutieDeng](https://atomgit.com/CutieDeng)                                                                                                                                                 | Everything | gcc-14,gcc                                            |
| [2702](https://atomgit.com/openeuler/release-management/issues/2702) | 【openEuler 24.03 LTS SP5】GCC4oE 鲲鹏950亲和特性和内存优化，数据库RocksDB性能↑5%                                                     | Developing | Compiler SIG               | [@yly97](https://atomgit.com/yly97)                                                                                                                                                         | ISO        | gcc                                                   |
| [2687](https://atomgit.com/openeuler/release-management/issues/2687) | 【openEuler 24.03 LTS SP5】【AI】【智能诊断】vmcore 宕机问题小时级分析定位                                                              | Developing | sig Intelligence           | [@zxstty](https://atomgit.com/zxstty)                                                                                                                                                       | EPOL       | witty-agents                                          |
| [2688](https://atomgit.com/openeuler/release-management/issues/2688) | 【openEuler 24.03 LTS SP5】虚拟机与物理机场景支持UVB over UB message 通信方式                                                       | Developing | sig-kernel                 | [@Morax\_Zhongli](https://atomgit.com/Morax_Zhongli)                                                                                                                                        | ISO        | kernel                                                |
| [2689](https://atomgit.com/openeuler/release-management/issues/2689) | 【openEuler 24.03 LTS SP5】OBMM预留内存池支持设置调整单节点借出上限                                                                    | Developing | sig-kernel                 | [@yuhao\_zhang](https://atomgit.com/yuhao_zhang)                                                                                                                                            | ISO        | kernel                                                |
| [2690](https://atomgit.com/openeuler/release-management/issues/2690) | 【openEuler 24.03 LTS SP5】qemu支持UVB通道信息上报需求描述                                                                       | Developing | sig-virt                   | [@caojinhuahw](https://atomgit.com/caojinhuahw)                                                                                                                                             | Everything | qemu                                                  |
| [2691](https://atomgit.com/openeuler/release-management/issues/2691) | 【openEuler 24.03 LTS SP5】支持弹性内存技术                                                                                  | Developing | sig-kernel                 | [@gesefudiao](https://atomgit.com/gesefudiao)                                                                                                                                               | ISO        | kernel                                                |
| [2692](https://atomgit.com/openeuler/release-management/issues/2692) | 【openEuler 24.03 LTS SP5】【AI】【推理加速】通智算资源动态隔离，降低智算服务性能影响                                                            | Developing | sig-kernel                 | [@zqiao216](https://atomgit.com/zqiao216)                                                                                                                                                   | ISO        | kernel                                                |
| [2693](https://atomgit.com/openeuler/release-management/issues/2693) | 【openEuler 24.03 LTS SP5】多类运行时兼容：新增shim组件，对接K8S，兼容Runc/Kata运行时                                                     | Developing | sig-CloudNative            | [@zhourenjianz](https://atomgit.com/zhourenjianz)                                                                                                                                           | EPOL       | KASandbox                                             |
| [2694](https://atomgit.com/openeuler/release-management/issues/2694) | 【openEuler 24.03 LTS SP5】Conch沙箱管理引擎和StratoVirt虚拟化运行时，支持安全沙箱能力                                                     | Developing | sig-CloudNative            | [@hu-zhangying](https://atomgit.com/hu-zhangying)                                                                                                                                           | EPOL       | stratovirt,conch                                      |
| [2695](https://atomgit.com/openeuler/release-management/issues/2695) | 【openEuler 24.03 LTS SP5】E2B支持安卓沙箱类型                                                                               | Developing | sig-CloudNative,sig-Virt   | [@feijianqiang](https://atomgit.com/feijianqiang),[@kevinzhu1](https://atomgit.com/kevinzhu1)                                                                                               | EPOL       | KASandbox                                             |
| [2696](https://atomgit.com/openeuler/release-management/issues/2696) | 【openEuler 24.03 LTS SP5】【嵌入式】实时容器运行时（MicRun）                                                                      | Developing | sig-Embedded               | [@wanminghu](https://atomgit.com/wanminghu),[@aixxxx1](https://atomgit.com/aixxxx1)                                                                                                         | Everything | mcs,yocto-meta-openeuler                              |
| [2697](https://atomgit.com/openeuler/release-management/issues/2697) | 【openEuler 24.03 LTS SP5】【灵衢】【部署运维】超节点故障定界工具定界能力增强和性能优化，减少问题定界时长                                                   | Developing | sig-intelligence           | [@yukizhao](https://atomgit.com/yukizhao),[@li-yuanrong1](https://atomgit.com/li-yuanrong),[@Eusford\_0526](https://atomgit.com/Eusford_0526),[@hongyu-shi](https://atomgit.com/hongyu-shi) | Everything | witty-ub                                              |
| [2698](https://atomgit.com/openeuler/release-management/issues/2698) | 【openEuler 24.03 LTS SP5】【嵌入式】软实时调优                                                                                | Developing | sig-Embedded               | [@fanglinxu2025](https://atomgit.com/fanglinxu2025)                                                                                                                                         | Everything | src-kernel,yocto-meta-openeuler                       |
| [2699](https://atomgit.com/openeuler/release-management/issues/2699) | 【openEuler 24.03 LTS SP5】KubeOS裸金属部署：Live ISO镜像安装；OS原子升级(支持只准备、不立刻重启)；常规重启和系统升级自定义执行脚本；首次启动本地配置                    | Developing | sig-CloudNative            | [@li-yuanrong](https://atomgit.com/li-yuanrong),[@NEARU](https://atomgit.com/NEARU),[@ddcc111](https://atomgit.com/ddcc111)                                                                 | Everything | KubeOS                                                |
| [2700](https://atomgit.com/openeuler/release-management/issues/2700) | 【openEuler 24.03 LTS SP5】鲲鹏亲和沙箱 Checkpoint 与跨节点 Fork 快速克隆恢复                                                        | Developing | sig-CloudNative            | [@zhourenjianz](https://atomgit.com/zhourenjianz)                                                                                                                                           | EPOL       | KASandbox                                             |
| [2701](https://atomgit.com/openeuler/release-management/issues/2701) | 【openEuler 24.03 LTS SP5】快启高并发：提升单机沙箱并发启动效率，提升集群沙箱的并发启动效率                                                          | Developing | sig-CloudNative            | [@zouziqiang](https://atomgit.com/zouziqiang),[@zhoudong01](https://atomgit.com/zhoudong01),[@XiaoluPaul](https://atomgit.com/XiaoluPaul)                                                   | EPOL       | KASandbox                                             |
| [2703](https://atomgit.com/openeuler/release-management/issues/2703) | 【openEuler 24.03 LTS SP5】openEuler CCA DA特性加固并支持UB设备直通                                                             | Developing | sig-kernel,sig-virt        | [@bob\_1211](https://atomgit.com/bob_1211),[@hjx\_gitff](https://atomgit.com/hjx_gitff)                                                                                                     | ISO        | kernel,qemu                                           |
| [2704](https://atomgit.com/openeuler/release-management/issues/2704) | 【openEuler 24.03 LTS SP5】E2B 沙箱启动与快照性能全面优化                                                                         | Developing | sig-CloudNative            | [@fqy\_Sandbox](https://atomgit.com/fqy_Sandbox)                                                                                                                                            | EPOL       | KASandbox                                             |
| [2705](https://atomgit.com/openeuler/release-management/issues/2705) | 【openEuler 24.03 LTS SP5】Firecracker 双版本分支维护与 openEuler 生态适配                                                       | Developing | sig-CloudNative            | [@houhc7](https://atomgit.com/houhc7)                                                                                                                                                       | EPOL       | KASandbox                                             |
| [2706](https://atomgit.com/openeuler/release-management/issues/2706) | 鲲鹏支持PV spinlock，提升虚拟机超分部署下的业务性能不下降                                                                                 | Developing | sig-Virt                   | [@gcw\_dHdTuzmg](https://atomgit.com/gcw_dHdTuzmg)                                                                                                                                          | Everything | kernel,qemu,libvirt                                   |
| [2707](https://atomgit.com/openeuler/release-management/issues/2707) | 【openEuler 24.03 LTS SP5】LLVM使能编译优化特性，提升数据压缩zlib、数据库levelDB应用性能                                                    | Developing | Compiler SIG               | [@eastb233](https://atomgit.com/eastb233)                                                                                                                                                   | Everything | llvm-project                                          |
| [2708](https://atomgit.com/openeuler/release-management/issues/2708) | 【openEuler 24.03 LTS SP5】LLVM支持鲲鹏950 HBC指令，并自动实现高偏置指令到HBC指令的转换，提升应用性能                                              | Developing | Compiler SIG               | [@eastb233](https://atomgit.com/eastb233)                                                                                                                                                   | Everything | llvm-project                                          |
| [2709](https://atomgit.com/openeuler/release-management/issues/2709) | 【openEuler 24.03 LTS SP5】发布Rust for oE接入LLVM for oE，使能LLVM for oE优化能力，在Rust Benchmark上获得性能提升                       | Developing | Compiler SIG               | [@eastb233](https://atomgit.com/eastb233)                                                                                                                                                   | Everything | llvm-project,rust                                     |
| [2710](https://atomgit.com/openeuler/release-management/issues/2710) | 【openEuler 24.03 LTS SP5】提供高性能版Triton-CPU编译器，提升FlagGems典型算子性能                                                      | Developing | Compiler SIG               | [@eastb233](https://atomgit.com/eastb233)                                                                                                                                                   | Everything | llvm-project,triton-cpu                               |
| [2711](https://atomgit.com/openeuler/release-management/issues/2711) | 【openEuler 24.03 LTS SP5】优化算子下发性能，提升CPU侧性能                                                                         | Developing | Compiler SIG               | [@linjiyuan](https://atomgit.com/linjiyuan)                                                                                                                                                 | EPOL       | cinderx                                               |
| [2712](https://atomgit.com/openeuler/release-management/issues/2712) | 【openEuler 24.03 LTS SP5】通过CPython插件式JIT优化，提升CPython解释器执行效率                                                        | Developing | Compiler SIG               | [@linjiyuan](https://atomgit.com/linjiyuan)                                                                                                                                                 | EPOL       | cinderx                                               |
| [2713](https://atomgit.com/openeuler/release-management/issues/2713) | 【编译器】突破双卡表等GC算法优化、SVE向量化指令优化等技术，Java微服务↑5~10%                                                                      | Developing | Compiler SIG               | [@xiejf2020](https://atomgit.com/xiejf2020)                                                                                                                                                 | Everything | bishengjdk-21                                         |
| [2714](https://atomgit.com/openeuler/release-management/issues/2714) | 【openEuler 24.03 LTS SP5】ANNC支持TF1.15/ORT 1.26                                                                     | Developing | Compiler SIG               | [@yly97](https://atomgit.com/yly97)                                                                                                                                                         | Everything | ANNC                                                  |
| [2715](https://atomgit.com/openeuler/release-management/issues/2715) | 【openEuler 24.03 LTS SP5】AI图编译器ANNC自动图融合优化，领先开源XLA性能20%                                                            | Developing | Compiler SIG               | [@yuyufeng](https://atomgit.com/yuyufeng)                                                                                                                                                   | Everything | ANNC                                                  |
| [2716](https://atomgit.com/openeuler/release-management/issues/2716) | 【openEuler 24.03 LTS SP5】Go内存分配/GC亲和加速，提升微服务场景性能                                                                   | Developing | Compiler SIG               | [@rfwang07](https://atomgit.com/rfwang07)                                                                                                                                                   | Everything | golang                                                |
| [2717](https://atomgit.com/openeuler/release-management/issues/2717) | 【openEuler 24.03 LTS SP5】鲲鹏950上，SPECCPU2026场景，通过编译器优化，提升性能                                                         | Developing | Compiler SIG               | [@huang-xiaoquan](https://atomgit.com/huang-xiaoquan)                                                                                                                                       | Everything | gcc-14,gcc                                            |
| [2718](https://atomgit.com/openeuler/release-management/issues/2718) | 【openEuler 24.03 LTS SP5】更新openEuler安全配置规范条目，并适配OpenSCAP扫描工具                                                       | Developing | sig-security-facility      | [@zhengxiaoxiaoGitee](https://atomgit.com/zhengxiaoxiaoGitee)                                                                                                                               | Everything | scap-security-guide,security-configuration-benchmark  |
| [2663](https://atomgit.com/openeuler/release-management/issues/2663) | 【openEuler 24.03 LTS SP5】可观测系统框架：构建基于进程/文件/网络等系统接口的Agent旁路可观测系统，导出标准OpenTelemetry接口到管理面对接普罗等运维系统使用，并支持内核态治理管控、动态更新 | Developing | sig-intelligence           | [@yaozhenhe](https://atomgit.com/yaozhenhe)                                                                                                                                                 | EPOL       | AcTrail                                               |
| [2732](https://atomgit.com/openeuler/release-management/issues/2732) | 【openEuler 24.03 LTS SP5】openEuler OS提供开箱即用的AI Infra和Agent Infra基础软件包和工具集                                          | Developing | sig-intelligence           | [@fulaonainaitiaowu](https://atomgit.com/fulaonainaitiaowu),[@zxstty](https://atomgit.com/zxstty)                                                                                           | 独立发布       | ai-cluster-recipes,openeuler-docker-images            |
| [2734](https://atomgit.com/openeuler/release-management/issues/2734) | 【openEuler 24.03 LTS SP5】南向-推理镜像：基于xlite、核隔离和npu时分复用等特性，打造一体机推理加速镜像                                                | Developing | sig-intelligence           | [@zxstty](https://atomgit.com/zxstty)                                                                                                                                                       | EPOL,ISO   | openeuler-docker-images                               |
| [2733](https://atomgit.com/openeuler/release-management/issues/2733) | 【openEuler 24.03 LTS SP5】革新openEuler官网兼容性专区，增加AI算力板块                                                               | Developing | sig-intelligence           | [@fulaonainaitiaowu ](https://atomgit.com/fulaonainaitiaowu)                                                                                                                                | 独立发布       | compute-cards,openEuler-portal,cve-sa-backend         |
| [2719](https://atomgit.com/openeuler/release-management/issues/2719) | 【openEuler 24.03 LTS SP5】鲲鹏沙箱镜像构建流水线支持                                                                             | Developing | sig-CloudNative            | [@xhmlja ](https://atomgit.com/xhmlja)                                                                                                                                                      | EPOL       | KASandbox                                             |
| [2720](https://atomgit.com/openeuler/release-management/issues/2720) | 【openEuler 24.03 LTS SP5】沙箱模板存储压缩支持                                                                                | Developing | sig-CloudNative            | [@xhmlja ](https://atomgit.com/xhmlja)                                                                                                                                                      | EPOL       | KASandbox                                             |
| [2721](https://atomgit.com/openeuler/release-management/issues/2721) | 【openEuler 24.03 LTS SP5】基于 OverlayFS 增量快照的沙箱 Checkpoint/Restore 的性能优化                                             | Developing | sig-CloudNative            | [@fly\_1997](https://atomgit.com/fly_1997)                                                                                                                                                  | EPOL       | KASandbox                                             |
| [2722](https://atomgit.com/openeuler/release-management/issues/2722) | 【openEuler 24.03 LTS SP5】Sandbox-runtime 统一适配层对接多沙箱生态需求                                                            | Developing | sig-CloudNative            | [@zouziqiang](https://atomgit.com/zouziqiang),[@zhoudong01](https://atomgit.com/zhoudong01),[@XiaoluPaul](https://atomgit.com/XiaoluPaul)                                                   | EPOL       | KASandbox                                             |
| [2723](https://atomgit.com/openeuler/release-management/issues/2723) | 【openEuler 24.03 LTS SP5】支持Windows沙箱                                                                               | Developing | sig-CloudNative,sig-Virt   | [@feijianqiang](https://atomgit.com/feijianqiang),[@kevinzhu1](https://atomgit.com/kevinzhu1)                                                                                               | EPOL       | KASandbox                                             |
| [2724](https://atomgit.com/openeuler/release-management/issues/2724) | 【openEuler 24.03 LTS SP5】【混部】在离线混部相关特性支持CGroupV2                                                                   | Developing | sig-kernel                 | [@zqiao216](https://atomgit.com/zqiao216)                                                                                                                                                   | ISO        | kernel                                                |
| [2725](https://atomgit.com/openeuler/release-management/issues/2725) | 【openEuler 24.03 LTS SP5】鲲鹏支持嵌套虚拟化PVM                                                                              | Developing | sig-virt                   | [@yangqx123](https://atomgit.com/yangqx123),[@did-you-collect-the-wool-today](https://atomgit.com/did-you-collect-the-wool-today)                                                           | ISO        | kernel                                                |
| [2726](https://atomgit.com/openeuler/release-management/issues/2726) | 【openEuler 24.03 LTS SP5】【NPU存储直通】 实现NPU显存和NVMe SSD之间的数据搬移，消除Host DDR的中转                                           | Developing | sig-Kernel                 | [@htforge](https://atomgit.com/htforge),[@qq\_40119486](https://atomgit.com/qq_40119486)                                                                                                    | ISO        | kernel                                                |
| [2727](https://atomgit.com/openeuler/release-management/issues/2727) | 【openEuler 24.03 LTS SP5】用户态调度sched_ext支持Java微服务优化策略                                                               | Developing | sig-Kernel                 | [@MS\_555](https://atomgit.com/MS_555)                                                                                                                                                      | EPOL       | scx                                                   |
| [2728](https://atomgit.com/openeuler/release-management/issues/2728) | 【openEuler 24.03 LTS SP5】网络中断线程化调度                                                                                 | Developing | sig-Kernel                 | [@airsola0711](https://atomgit.com/airsola0711)                                                                                                                                             | ISO        | kernel                                                |
| [2729](https://atomgit.com/openeuler/release-management/issues/2729) | 【openEuler 24.03 LTS SP5】数据库共享内存数据无感回迁                                                                             | Developing | sig-Kernel,sig-loong       | [@TrueAI](https://atomgit.com/TrueAI),[@hazenoeasy](https://atomgit.com/hazenoeasy),[@gao-tianxiong](https://atomgit.com/gao-tianxiong)                                                     | ISO        | kernel,obmm                                           |
| [2730](https://atomgit.com/openeuler/release-management/issues/2730) | 【openEuler 24.03 LTS SP5】Page Offline特性优化需求描述                                                                      | Developing | sig-Kernel                 | [@hewanhan](https://atomgit.com/hewanhan)                                                                                                                                                   | ISO        | kernel                                                |
| [2731](https://atomgit.com/openeuler/release-management/issues/2731) | 【openEuler 24.03 LTS SP5】匿名内存支持压缩去重                                                                                | Developing | sig-Kernel                 | [@gesefudiao](https://atomgit.com/gesefudiao)                                                                                                                                               | ISO        | kernel                                                |


# 3 版本概要测试结论

   openEuler 24.03 LTS SP5版本整体测试按照release-manager团队的计划，1轮开发者自验证 + 6轮继承特性和新增特性合入测试 + 2轮全量测试 + 1轮回归测试（版本发布验收测试）；开发自验证轮次主要依赖各sig开发者自验证，聚焦于代码静态检查、安装卸载自编译、软件接口变更等测试项， RC1-RC3主要覆盖冒烟测试、安装部署、单包等OS测试项; RC4-RC6主要基于新需求测试，同步开展OS通用场景及专项测试，RC7/RC8全量测试版本交付的所有特性和各类专项测试；RC9重点对问题单较多模块的覆盖和扩展测试以及验证问题的修复；最后一轮还包括版本发布验收测试，是在版本正式发布至官网后开展的轻量化验证活动，旨在保证发布件和测试验证过程交付件的一致性。
   
   openEuler 24.03 LTS SP5版本所有测试活动已完成，版本共发现有效问题458个，已全部解决，回归验收通过，遗留问题0个，版本整体质量良好。


# 4 版本详细测试结论

openEuler 24.03 LTS SP5版本详细测试内容包括：

1、完成重要组件包括内核、容器、虚拟化、编译器和从历史版本继承特性的全量功能验证，组件和特性质量较好

2、对发布软件包通过软件包专项完成了软件包的安装卸载、升级回滚、编译、命令行、服务检查等测试，测试较充分，质量良好

3、系统集成测试覆盖系统配置、文件系统及网络系统等多个方面，系统整体集成验证无风险

4、专项测试包括安全专项、性能测试、可靠性测试、兼容性性测试、资料测试，均已完成验证，质量良好

5、对版本新增特性进行测试，新增特性均满足发布要求，测试较充分，质量良好


## 4.1   特性测试结论

### 4.1.1   继承特性评价

对产品所有继承特性进行评价，用表格形式评价，包括特性列表（与特性清单保持一致），验证质量评估

| 序号   | 需求 | 责任主体 | 测试重点  | arm/x86质量评估 | riscv rva23质量评估 | loongarch质量评估 |
|:--- |:--- |:--- |:--- |:--- |:--- |:--- |
|1| 支持UKUI桌面    |sig-UKUI  |验证UKUI桌面系统在openEuler版本上的可安装和基本功能    |<font color=green>█</font> ||<font color=green>█</font> |
|2|	DDE桌面	|sig-DDE| 验证DDE桌面系统在openEuler版本上的可安装和基本功能及其他性能指标 |  <font color=green>█</font>  ||<font color=green>█</font> |
|3|	Kiran桌面 |sig-KIRAN-DESKTOP | 验证kiran桌面在openEuler版本上的可安装卸载和基本功能    | <font color=green>█</font> ||<font color=green>█</font> |
|4|	安装部署 | sig-OS-Builder  |   验证覆盖裸机/虚机场景下，通过光盘/PXE等安装方式，覆盖最小化/虚拟化/服务器三种模式的安装部署 |<font color=green>█</font> ||<font color=green>█</font> |
|5|	内核	|sig-Kernel   |    关注本次版本发布特性涉及内核配置参数修改后，是否对原有内核功能有影响；采用开源测试套LTP/mmtest等进行内核基本功能的测试保障；通过开源性能测试工具对内核性能进行验证，保证性能基线与LTS基本持 |<font color=green>█</font> ||<font color=green>█</font> |
|6|	虚拟化	|sig-Virt    |  重点关注回合新特性后，新版本上虚拟化相关组件的基本功能|<font color=green>█</font> ||<font color=green>█</font> |
|7| A-Tune	|sig-A-Tune |	重点关注本次新合入部分优化需求后，A-Tune整体性能调优引擎功能在各类场景下是否能根据业务特征进行最佳参数的适配；另外A-Tune服务/配置检查也需重点关注|<font color=green>█</font> || NA |
|8|	secPaver|	sig-security-facility	|验证secPave策略开发工具在openEuler上的安装及基本功能，关注服务端的稳定性|<font color=green>█</font> ||<font color=green>█</font> |
|9| secGear	| sig-confidential-computing|	继承已有测试能力，验证secGear特性的功能完整性，包括远程证明基线与策略导入，查询，创建、加解密、边界检查、生成随机数、打印、销毁等特性正常运行|<font color=green>█</font> || NA |
|10| etmem	| sig-Storage|	重点验证继承特性的基本功能和稳定性，如memRouter内存策略框架的基本功能以及用户态页面切换技术userswap的内存迁移能力|<font color=green>█</font> | | NA |
|11| gazelle|	sig-high-performance-network	| 继承已有测试能力，验证gazelle高性能用户态协议栈功能，包括支持ceph,支持DWS，支持单网卡negligible，支持苏移krpc，一键脚本部署等继承功能|<font color=green>█</font> | | NA |
|12| 国密全栈	|sig-security-facility |	继承已有测试能力，验证SSH协议栈、TLCP协议栈、内核模块签名、安全启动、文件完整性保护、用户身份鉴别、磁盘加密、算法库等模块支持国密算法|<font color=green>█</font> | | <font color=green>█</font>  |
|13| pod带宽管理	|sig-high-performance-network| 	验证命令行接口，带宽管理功能场景，并发、异常流程、网卡故障以及ebpf程序篡改等故障注入，功能生效过程中反复使能/网卡Qos功能、反复修改cgroup优先级、反复修改在线水线、反复修改离线带宽等测试 |<font color=green>█</font> | | <font color=green>█</font>  |
|14| iSulad	|sig-iSulad	|继承已有测试能力，覆盖继承功能cgroup v2,热升级，健康检查，本地卷，容器生命周期管理，镜像管理，资源管理等，重点验证isulad长稳场景|<font color=green>█</font> | | <font color=green>█</font> |
|15| Kuasar|	sig-CloudNative|	继承已有测试能力，重点验证kuasa的容器运行时特性以及kuasa机密容器适配virtCCA、容器镜像加解密等|<font color=green>█</font> | | <font color=green>█</font>  |
|16| X-diagnose	|sig-ops	|继承已有测试能力，覆盖x-diagnosis的问题定位工具集、系统巡检、ftrace增强等功能|<font color=green>█</font> | | NA |
|17| nvwa|	sig-ops	| 覆盖内核热升级管理能力：内核热升级命令行、保持业务的配置、升级状态查询、热升级特性开关等 |<font color=green>█</font> | | NA |
|18| dpu-utilities	|sig-DPU| 验证DPU支持将管理面进程无感卸载到DPU，搭配网络、存储、安全等的卸载，释放主机计算资源 |<font color=green>█</font> | | NA |
|19| syscare	|sig-ops|  验证热补丁服务管理工具syscare在补丁管理、补丁制作等能力 |<font color=green>█</font> | | NA |
|20| DIM	|sig-security-facility|	继承已有测试能力，验证dim_core、dim_monitor模块各启动参数的功能测试，例如开启签名校验、配置度量算法、配置自动周期度量、配置度量调度时间等，用户态程序、ko、内核代码段在篡改前后的dim_core动态基线创建及度量，以及度量策略篡改前后dim_monitor对dim_core的代码段和关键数据的动态基线创建及度量|<font color=green>█</font> | | NA |
|21| secDetector| sig-security-facility	|继承已有测试能力，验证secDetector 入侵检测系统支持检测能力、响应能力和服务能力等|<font color=green>█</font> | | NA |
|22| devmaster	|sig-dev-utils|	继承已有测试能力，验证devmaster的安装部署、进程配置、客户端工具等使用场景|<font color=green>█</font> | | NA |
|23| TPCM	|sig-Base-service|	验证openEuler支持TPCM能力，覆盖shim和grub支持国密算法度量、上报度量信息到BMC、接收BMC控制命令等|<font color=green>█</font> | | NA |
|24| sysMaster	|sig-dev-utils|	验证sysMaster组件支持进程、容器和虚拟机的统一管理能力，覆盖创建单元配置文件、管理单元服务等场景|<font color=green>█</font> | | NA |
|25| sysmonitor	|sig-ops|	继承已有测试能力，验证sysmonitor监控OS系统运行过程中的异常，并将监控到的异常记录到系统日志的能力，覆盖文件监控、磁盘分区监控、网卡监控、cpu监控等场景|<font color=green>█</font> | | <font color=green>█</font> |
|26| 混合部署	|sig-CloudNative |	结合容器场景，验证在线对离线业务的抢占，以及混部情况下的调度优先级测试|<font color=green>█</font> | | <font color=green>█</font> |
|27| 安全配置工具	|sig-security-facility|	使用Linux系统安全检查工具 secureguardian，通过执行一系列的安全检查脚本, 查看生成的安全报告，评估系统的安全性是否存在风险|<font color=green>█</font> || NA |
|28| 安全配置规范框架设计及核心内容构建	|sig-security-facility|	继承已有测试能力，验证安全配置构建工程可以正常构建，安全配置指导内容正确，具有指导性|<font color=green>█</font> | | NA |
|29| IMA	|sig-security-facility|	验证rpm构建时，使用第三方证书对rpm摘要列表进行签名，内核导入第三方证书后，IMA摘要列表功能正常，以及xfs文件系统下，正常开启IMA摘要列表评估模式|<font color=green>█</font> | | NA |
|30| 支持IMA virtCCA	|sig-security-facility|	验证可信根为virtcca时，IMA度量扩展日志可正常扩展到可信根，以及存在全0度量日志，系统不会crash等|<font color=green>█</font> | | <font color=green>█</font> |
|31| 安全启动	|sig-security-facility	|验证bios导入证书后，正常开启安全启动，以及防回滚功能开启后，无法进行版本降级操作等|<font color=green>█</font> | | NA |
|32| Kmesh	|sig-ebpf|	验证mdacore使能\去使能\查询功能，k8s场景的fortio网格加速测试、非容器场景的tcp网格加速功能，kmesh支持pod粒度/namespace粒度流量治理功能等|<font color=green>█</font> | | NA |
|33| openssl |	sig-security-facility|	验证相比关闭指令集加速开关，sm4算法的加解密速度在默认打开情况下提升40倍以上|<font color=green>█</font> | | <font color=green>█</font> |
|34| 远程证明统一框架|	sig-security-facility	|继承已有测试能力，重点验证ta被篡改后、严格模式和宽松模式下的远程通道能力等功能|<font color=green>█</font> | | NA |
|35| A-ops	|sig-ops	|继承已有测试功能，验证容器干扰检测，微服务性能问题分钟级定位定界场景、AI集群慢节点快速发现、 基于通信算子的低开销高精度慢节点检测 、支持典型内存故障定位等异常检测、故障诊断能力|<font color=green>█</font> | | NA |
|36| 编译器(gcc/jdk)  | sig-Compiler | 	基于开源测试套对gcc和jdk相关功能进行验证    |  <font color=green>█</font> | | <font color=green>█</font> |
|37| 支持HA软件|  sig-Ha   |验证HA软件的安装和软件的基本功能，重点关注服务的可靠性和性能等指标  |<font color=green>█</font> | | NA |
|38| 支持k3s   |sig-K8sDistro|  	继承已有测试能力，验证k3s软件的部署功能正常|<font color=green>█</font> | | NA |
|39| 智能问答在线服务  |   sig-intelligence	|继承已有测试能力，验证openEuler统一知识问答平台支持用户通过自然语言提问获取准确的答案，并具备多轮对话能力|<font color=green>█</font> | | NA |
|40| 支持GreatSQL     |sig-DB  |验证openEuler支持高可用、高性能、高安全、高兼容的GreatSQL开源数据库|<font color=green>█</font> | | <font color=green>█</font> |
|41| 增加 utsudo 支持    | sig-memsafety |	继承已有测试能力，验证utsudo基础命令使用正常|<font color=green>█</font> | | <font color=green>█</font> |
|42| 增加 utshell支持  |  sig-memsafety |继承已有测试能力，验证utshell基础命令使用正常|<font color=green>█</font> | | <font color=green>█</font> |
|43| LLVM多版本实现  |sig-Compiler| 继承已有测试能力，验证LLVM多版本下，全量版本构建正常、LLVM多版本包能够正常工作和使用 |<font color=green>█</font> | | <font color=green>█</font> |
|44| 新增密码套件openHiTLS |  sig-security-facility |继承已有测试能力，重点验证openHiTLS密码算法、密码协议和证书的功能测试 |<font color=green>█</font> | | NA |
|45| 支持oeaware    |  sig-A-Tune  |继承已有测试能力，重点验证oeaware插件框架以及采集、感知等插件，主要覆盖了服务测试、客户端测试、框架测试、可靠性测试、安全测试等测试内容|<font color=green>█</font> | | NA |
|46| 鲲鹏KAE加速器驱动安装包合入   |sig-kernel |继承已有测试能力，验证KAE加解密加速SSL/TLS应用和使用KAEzip进行数据压缩 |<font color=green>█</font> | | NA |
|47| Add Intel QAT packages support  | sig-Intel-Arch |  继承已有测试能力，重点验证intel qat相关软件包的功能和性能 |<font color=green>█</font> |   |  NA |      
|48| 版本引入ACPO包 |sig-Compiler |继承已有测试能力，重点验证使能ACPO、使用ACPO进行模型训练和推理，覆盖功能、性能和可靠性测试内容|<font color=green>█</font> | | NA |
|49| openAMDC合入	|sig-BigData|	验证软件的核心功能模块，包括string、list、hash、set、sortedset等数据类型读写和主从复制、服务高可用功能|<font color=green>█</font> | | NA |
|50| 支持树莓派 |SIG-SBC |继承已有测试能力，对树莓派镜像进行内核版本检查，安装、基本功能、管理工具、硬件兼容性等测试   |<font color=green>█</font> | | NA |
|51| 智能诊断+智能调优 |sig-intelligence|	验证干扰检测、干扰源分析、负载感知、参数推荐等接口能力 以及配置错误检测功能|<font color=green>█</font> | | NA |
|52| CCA机密虚机基本能力	|sig-security-facility	|验证基于CCA架构的机密虚机生命周期管理-定义、销毁虚拟机域，创建、启动、销毁虚拟机功能以及获取证明报告的功能测试|<font color=green>█</font> | |NA |
|53| 慢IO检测	|sig-AccLib	|验证ai阈值、平均阈值、IO采集、告警插件配置文件的功能|<font color=green>█</font> | | NA |
|54| CCA机密虚机基于DA的设备直通	|sig-security-facility	|主要验证CCA机密虚机支持nvme磁盘/网卡设备/KAE等设备直通能力以及直通机密虚机后各设备的基础功能| <font color=green>█</font> | | NA |
|55| OS层性能分析调优skills	|sig-intelligence|	主要验证AgentOS场景下，自动化数据收集分析模式下的skill对于数据级别判断，流程执行的遵从情况|<font color=green>█</font> | | NA |
|56| KubeOS |sig-CloudNative|	验证kubeOS提供的镜像制作工具和制作出来镜像在K8S集群场景下的双区升级的能力；可靠性需关注在分区信息异常及升级过程中故障异常场景下的恢复能力；另外关注连续反复的双区交替升级|<font color=green>█</font>|  | NA |
|57| 异构通用内存管理框架gmem |sig-Kernel|	继承已有测试能力，重点验证异构通用内存管理框架能力，如基础融合内存能力，通过内存协同，互相借用扩大内存空间提升异构资源利用率等|<font color=green>█</font> | | NA |
|58| RH2D |sig-Long|	验证RH2D多级缓存直通加速特性，包含命令行参数测试、接口测试、基础功能测试等 |<font color=green>█</font> | | NA |
|59| 共享内存支持gdb |sig-Kernel |	继承已有测试能力，验证共享内存段支持gdb操作|<font color=green>█</font> | | NA |
|60| obmm |sig-Kernel |	继承已有测试能力，主要覆盖接口／功能，以及场景测试,验证OBMM提供跨节点内存访问与一致性控制能力功能正常|<font color=green>█</font> | | NA |
|61| sysSentry-灵衢	|sig-Base-service|	继承已有测试能力，重点覆盖panic/reboot场景劫持通过URMA/UVB通道上报消息答复功能；主动下电/oom通过sysSentry内逻辑上报消息答复功能；ub内存故障上报以及故障上报后根据物理地址杀掉对应的业务进程功能|<font color=green>█</font> | | NA |
|62| 支持OpenStack  |sig-OpenStack   |重点验证openstack稳定版本发布主要组件的安装部署、基本功能|<font color=green>█</font> | | <font color=green>█</font> |
|63| 发布Nestos-kubernetes-deployer  |sig-K8sDistro   |继承已有测试能力，覆盖在NestOS上部署，升级和维护kubernetes集群功能正常|<font color=green>█</font> | | NA |
|64| 支持NestOS |sig-CloudNative  |验证NestOS各项特性：ignition自定义配置、nestos-installer安装、zincati自动升级、rpm-ostree原子化更新、双系统分区验证|<font color=green>█</font> | | NA |
|65| virtCCA机密虚机特性合入     |	sig-kernel/sig-virt |  继承已有测试能力，重点验证机密虚机的基本功能、安全、兼容性以及虚拟机注入故障/宿主机注入故障/老化测试/并发测试的可靠性测试  |<font color=green>█</font> | | NA |
|66| virtcca: 支持virtCCA机密虚机热迁移    |	sig-kernel,virt  |继承已有测试能力，主要覆盖功能测试、可靠性测试、性能测试，功能重点覆盖不同虚机规格、数量热迁移执行，业务不中断，可靠性重点覆盖迁移前可用资源检查、迁移失败源虚机恢复、并发/反复迁移稳定性、内存完整性检查等|<font color=green>█</font> | | NA |
|67| 集成openGauss 6.0.0 LTS企业版   |sig-DB   |	重点验证openGauss 6.0.0数据库系统工具、SQL功能、数据库升级、兼容B库模块等功能测试  |<font color=green>█</font> | | NA |
|68| 海光CSV3支持（支持主机创建CSV3虚拟机，支持虚拟机中运行内核）     |sig-kernel |	重点验证CSV3虚拟机的不同启动方式，覆盖功能、稳定性、兼容性测试 |<font color=green>█</font> | | NA |
|69| OVMF_CODE.fd支持CSV1/2/3开箱即用 |  sig-edk2     |继承已有测试能力，主要覆盖功能测试和稳定性测试，验证普通/CSV1/CSV2/CSV3虚拟机启动是否正常、在各种配置下混合启动是否正常以及虚拟机循环启动的压力测试是否正常;部分功能验证不通过；影响范围：全磁盘加密启动必现失败，OVMF.fd 全盘加密开箱即用场景不可用；部分场景功能概率失败，稳定性受影响，详见[测试报告](https://atomgit.com/openeuler/QA/pull/1652/) 经评估不影响x86架构其他机型功能，风险可接受，后续update合入解决|  <font color=red>●</font>| |NA |
|70| OVMF.fd支持CSV1/2/3开箱即用 |  sig-edk2 |继承已有测试能力，主要覆盖功能测试和稳定性测试，验证Kernel Direct Boot方式或机密计算全磁盘加密方案启动CSV1、CSV2、CSV3虚拟机的功能测试及多种类型海光机密虚拟机同时启动的功能稳定性；部分功能验证不通过；影响范围：全磁盘加密启动必现失败，OVMF.fd 全盘加密开箱即用场景不可用；部分场景功能概率失败，稳定性受影响，详见[测试报告](https://atomgit.com/openeuler/QA/pull/1652/) 经评估不影响x86架构其他机型功能，风险可接受，后续update合入解决 |<font color=red>●</font>| | NA |
|71| 新的psp/ccp device id支持 |  sig-kernel/sig-qemu | 继承已有测试能力，主要覆盖海光可信功能验证|<font color=green>█</font>| | NA |
|72| 可信功能内核驱动剥离sev依赖  |sig-kernel  |    继承已有测试能力，主要覆盖海光可信功能验证|<font color=green>█</font>| | NA |
|73| vTKM 性能优化  |sig-kernel  |   继承已有测试能力，主要覆盖普通虚拟机和CSV虚拟机下的TKM功能验证，性能测试验证,内密钥的SM2签名、SM2解密、SM4加密、SM4解密等功能|<font color=green>█</font>| | NA |
|74| FUSE passthrough支持      |sig-kernel  | 继承已有测试能力，主要覆盖功能测试、性能测试和可靠性测试，验证fuse新增passthrough模式，在打开文件后，后续的读写直接通过fuse透传到tmpfs，达成io密集场景下性能提升|<font color=green>█</font>| | NA |
|75| 支持IP over URMA  |sig-unifiedbus   |继承已有测试能力，验证IP over URMA支持智算组网TCP/IP协议通信，主要覆盖API接口测试，功能测试，并发压力测试，可靠性测试以及安全测试等|<font color=green>█</font>| | NA |
|76| URMA：URMA支持UB基础通信能力  |sig-UnifiedBus   | 	继承已有测试能力，重点覆盖对用户呈现的接口测试，功能方面覆盖URMA初始化、管理面建链、数据面收发等测试，对资源不足、对端进程异常退出等可靠性场景开展测试|<font color=green>█</font>| | NA |
|77| UMS：UMS支持socket接口通信   |sig-UnifiedBus  | 	继承已有测试能力，重点覆盖用户使用UMS的主要场景，功能方面覆盖UMS的正常建链、逃生通道触发、建链信息打印以及配置参数写入等场景|<font color=green>█</font>| | NA |
|78| DLock：支持基于UB的分布式锁  |  sig-UnifiedBus | 继承已有测试能力，覆盖对用户呈现的接口测试，功能方面覆盖DLock初始化、管理面建链、数据面收发等测试，对资源上限、进程异常退出等可靠性开展测试|<font color=green>█</font>| | NA |
|79| URPC：URPC支持UB | sig-UnifiedBus |	继承已有测试能力，功能方面覆盖对用户呈现的接口测试、URPC初始化、管理面建链、数据面收发等功能测试，对资源不足、对端进程异常退出等可靠性场景开展测试，并开展正常使用流程的长稳压测|<font color=green>█</font>| | NA |
|80| UBTurbo: HAM支持确定性热迁移能力 |  sig-UnifiedBus  |  继承已有测试能力，主要覆盖基于灵衢总线的远端内存访问能力与大带宽，实现确定性时长的虚机热迁移能力|<font color=green>█</font>| | NA |
|81| UBTurbo： SMAP支持内存冷热扫描和迁移能力  |  sig-UnifiedBus  |继承已有测试能力，重点验证SMAP可进行页面的冷热判断，根据冷热把页面在本地内存和远端内存之间做迁移，主要覆盖功能测试、可靠性测试和安全测试|<font color=green>█</font>| | NA |
|82| UBTurbo：RMRS Agent支持内存迁移决策与执行 |  sig-UnifiedBus  |继承已有测试能力，重点覆盖RMRS Agent对用户提供的API接口，验证内存迁移决策与执行功能|<font color=green>█</font>| | NA |
|83| UBTurbo： UBTurbo提供基础框架(配置读取、插件加载、日志管理、IPC通信等)能力  |  sig-UnifiedBus  |继承已有测试能力，构建UBTurbo测试插件，覆盖UBTurbo框架提供的插件注册/去注册,配置项获取以及日志记录功能|<font color=green>█</font>| | NA |
|84| UBS Engine: UBS Engine支持UB池化资源管理能力|sig-UB-ServiceCore  |继承已有测试能力，结合UBS Engine需求的交付的能力，覆盖接口/功能、场景、专项测试|<font color=green>█</font>| | NA |
|85| UBS Comm: HCOM支持UB通信能力 |sig-UB-ServiceCore  |  继承已有测试能力，重点测试UB通信单边Read/Write，双边send以及多路径能力，基于场景侧通信能力要求，多并发大数据量发送验证|<font color=green>█</font>| | NA |
|86| utpam：基于Rust开发的身份认证模块  | sig-memsafety   |  继承已有测试能力，重点验证utpam在openEuler版本上可正常编辑PAM配置文件设置认证策略|<font color=green>█</font>| | NA |
|87| UB lib & tool：灵衢基础工具和库  | sig-UnifiedBus    | 继承已有测试能力，重点验证ubctl作为dfx工具查询公共功能配置、模块状态、统计数据和固件信息等功能|<font color=green>█</font>| | NA |
|88| secScanner:操作系统安全加固组件    |  sig-security_facility   |	继承已有测试能力，重点验证安全加固、漏洞扫描、入侵检测在openEuler系统下正常运行，以及检测组件使用权限限制、组件日志未泄露系统敏感信息|<font color=green>█</font>| | NA |
|89| VMAnalyzer:轻量级虚拟化性能监控组件   | sig-ops  |  	继承已有测试能力，重点验证虚拟机运行状况和性能采集检测、宿主机信息/虚拟化环境信息/虚机基本信息采集检测测试|<font color=green>█</font>|| NA |
|90| 毕昇JDK21支持元数据压缩优化降低堆数据内存使用  |sig-Compiler |继承已有测试能力，重点验证通过降低Java对象头占用而减少Java堆内存（Heap Memory）占用能力，主要覆盖功能和可靠性测试|<font color=green>█</font>| | NA |
|91| TF原生Embedding算子图优化提高推理性能  | sig-Compiler | 继承已有测试能力，重点验证图算优化提升推理性能，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|92| 毕昇JDK21版本 G1、PS支持堆内存扩缩容  |	sig-Compiler  | 继承已有测试能力，重点验证用户可在应用运行时动态扩展Java堆内存的上限无需重启JVM的能力，主要覆盖功能、性能和可靠性测试|<font color=green>█</font>| | NA |
|93| LLVM编译器提升数据库（MySQL）、压缩解压缩（lz4/zstd/xz）等性能|sig-Compiler   |继承已有测试能力，重点验证通过编译器优化提升应用性能，主要覆盖功能、性能和可靠性测试|<font color=green>█</font>| | NA |
|94| 毕昇JDK21支持JIT warmup， 提升Java启动性能   |sig-Compiler  |     	继承已有测试能力，重点验证开启优化特性可避免编译竞争提升应用性能，主要覆盖功能、性能和可靠性测试|<font color=green>█</font>| | NA |
|95| OS灵衢组件一键安装配置，业务可感知的通信故障场景快速定位  |sig-unifiedbus   | 继承已有测试能力，UB组件可一键快速安装部署与驱动自动加载，重点验证ub-pkg-cli命令用于配置UB相关组件的配置参数与基础功能检测能力|<font color=green>█</font>| | NA |
|96| E2B Agent沙箱提供生命周期管理统一接口，支持脚本、K8S方式部署E2B集群    |sig-CloudNative  | 	继承已有测试能力，验证E2B沙箱平台在openEuler上可一键部署，并可使用K8S进行管理部署，主要覆盖功能测试和可靠性测试|<font color=green>█</font>| | NA |
|97| sysSentry支持硬盘寿命检测和健康监控  |   sig-Base-service    | 	继承已有测试能力，增强sysSentry故障检测能力，支持上报BMC所有硬盘告警事件，支持告警事件类型可配置化等，主要覆盖功能测试和可靠性测试|<font color=green>█</font>|  | NA |
|98| Go语言map SIMD加速、hashtriemap算法优化等，提升hashmap性能    |  	sig-golang   |	继承已有测试能力，验证Go语言map SIMD加速、hashtriemap算法优化等效果，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|99| AI图编译器TF+XLA动态batch场景并行化优化，提升性能  |sig-Compiler    |  	继承已有测试能力，验证XLA编译器支持动态batch和并行优化的效果，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|100| LLVM实现RabitQ性能提升   |  sig-Compiler   | 	继承已有测试能力，验证向量化增强优化和memcpy inline优化效果，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|101| LLVM优化降低数据库、搜推场景编译时长   |  sig-Compiler   | 	继承已有测试能力，验证LLVM使能编译优化效果，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|102| 毕昇JDK GC算法、SVE/DMB指令等优化，提升大数据性能  |sig-Compiler| 	继承已有测试能力，验证毕昇JDK17 GC算法、SVE/DMB指令等优化特性效果，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|103| 海光ccp驱动升级，支持sm4-xts和sm4-gcm	|sig-Kernel    | 继承已有测试能力，主要覆盖功能测试、可靠性测试、安全测试和兼容性测试，验证 SM4-XTS 和 SM4-GCM 的加密、解密、异常输入、stream/multithread 调用等场景 |<font color=green>█</font>| | NA|
|104| 引入IOInflight QoS控制器，降低混部场景在线业务干扰率  | sig-kernel  | 	继承已有测试能力，重点验证识别和优先处理关键任务的读写请求能力，主要覆盖功能测试和可靠性测试|<font color=green>█</font>| | NA |
|105| ModelFS提升推理服务启动速度  |   sig-kernel |继承已有测试能力，重点验证ModelFS 语义功能和事件管理功能，以及长稳测试|<font color=green>█</font>| | NA |
|106| 内核态操作用户态内存场景，通过容错机制避免UCE故障上报导致系统panic   |	sig-kernel   | 	继承已有测试能力，重点验证内核在已知故障模式下可保持稳定，避免远端UB内存故障引发的内核崩溃，主要覆盖功能测试和可靠性测试|<font color=green>█</font>| | NA |
|107| NPU时域切分及隔离提升利用率  |  sig-kernel  | 	继承已有测试能力，验证算力切分特性实现任务到异构算力的按需调度机制，主要覆盖功能、性能和可靠性测试 |<font color=green>█</font>| | NA |
|108| cgroup v2支持内存异步回收功能  | sig-kernel  |	继承已有测试能力，验证cgroup v2 内存异步回收解决当前cgroup隔离方案导致的易卡死，同步内存回收带来性能下降的痛点，主要覆盖功能测试、性能测试和可靠性测试|<font color=green>█</font>| | NA |
|109| sockmap加速同主机tcp流  	| sig-kernel   | 继承已有测试能力，验证sockmap在socket层旁路tcp协议栈，降低延迟的作用，主要覆盖功能测试和性能测试|<font color=green>█</font>| | NA |
|110| GIC超分优化，提升Nginx性能  | sig-kernel | 继承已有测试能力，验证相同亲和组动静态迁移测试，跨亲和组动静态迁移测试，主要覆盖功能、性能和可靠性测试等|<font color=green>█</font>| | NA| 
|111| 内存支持zone粒度内存回收（异步模式） |  sig-kernel  |继承已有测试能力，验证使能node_reclaim后唤醒kswapd进行异步回收，主要覆盖功能测试、可靠性测试 |<font color=green>█</font>| | NA |
|112| 混部场景，降低在线任务P99劣化率，提高整机的CPU利用率|sig-Kernel   | 继承已有测试能力，验证混部场景下SMT QoS提升CPU利用率，覆盖功能测试如选核策略、绑核/隔离核、cpu上下线等场景测试，可靠性测试如选核迁移等  | <font color=green>█</font>| | NA |
|113| 支持 NPU 显存 MB 级切分及隔离	|sig-Kernel  | 继承已有测试能力，验证算力切分特性支持 NPU 卡显存切分，多模型混部时显存隔离最低支持1MB，主要覆盖功能测试、显存切分稳定性测试、相关功能并发场景测试 |<font color=green>█</font>| | NA |
|114| 支持CGroupV2	|sig-Kernel| 继承已有测试能力，验证支持cgroup v2,增强资源管理和隔离能力，提升容器运行可靠性,主要覆盖功能测试和cgroup v2各子系统功能并发压力测试 |<font color=green>█</font>| | NA |


<font color=red>●</font>： 表示特性不稳定，风险高

<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题

<font color=green>█</font>： 表示特性质量良好

### 4.1.2   新需求评价

		

| 需求编号                                                                   | 需求标题                                                                                                            | 测试覆盖情况     | aarch64/x86_64质量评估                                                                                                                                                                                       | risc-v质量评估       | loongarch 质量评估                                               |
| :------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :--------- | :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |:---------------------------------------------------- |
| [2607](https://atomgit.com/openeuler/release-management/issues/2607) | 提升lz4 riscv架构的压缩速度    |  验证lz4源码在RISC-V环境上的适配构建和压缩/解压功能与性能用例执行情况；主要覆盖功能、兼容性和性能测试等，发现问题已逐一确认，无阻塞问题，特性验证通过      ||<font color=green>█</font>| NA |                       
| [2608](https://atomgit.com/openeuler/release-management/issues/2608) | 提升snappy riscv架构的压缩和解压缩速度     | 验证Snappy源码在RISC-V服务器上的适配构建、单元测试和roundtrip功能用例执行情况；主要覆盖功能测试、兼容性测试和性能测试等，发现问题已逐一确认，无阻塞问题，特性验证通过  | |<font color=green>█</font>| NA | 
| [2609](https://atomgit.com/openeuler/release-management/issues/2609) | 优化redis riscv架构下的性能     |  验证redis源码在RISC-V环境上的适配构建和功能与性能用例执行情况；主要覆盖功能、兼容性和性能测试等，未发现问题，无阻塞问题，特性验证通过     | |<font color=green>█</font>|NA |                    
| [2610](https://atomgit.com/openeuler/release-management/issues/2610) | zstd 增加 RISC-V 64 位架构检测，启用 64 位优化代码路径   |   验证zstd源码在RISC-V环境上的适配构建和功能用例执行情况；主要覆盖功能、兼容性和性能测试等，未发现问题，无阻塞问题，特性验证通过     | |<font color=green>█</font>|   NA |                                                
| [2611](https://atomgit.com/openeuler/release-management/issues/2611) | x264库：RISC-V架构的系列优化|  x264源码在指定RISC-V服务器上的适配构建、汇编单元验证和编码命令行用例执行情况；主要覆盖功能、兼容性和性能测试等，发现问题已逐一确认，无阻塞问题，特性验证通过     | |<font color=green>█</font>| NA |  
| [2612](https://atomgit.com/openeuler/release-management/issues/2612) | ffmpeg库：RISC-V架构优化   |  验证FFmpeg源码在RISC-V服务器上的适配构建、汇编单元验证和命令行功能;主要覆盖功能、兼容性和性能测试等，发现问题已逐一确认，无阻塞问题，特性验证通过    ||<font color=green>█</font>| NA |                          
| [2613](https://atomgit.com/openeuler/release-management/issues/2613) | openssl库：RISC-V架构的系列优化|  验证OpenSSL源码在RISC-V环境上的适配构建、正确性测试和RSA2048、SM2、AES-128-CBC、SM4-CBC、SM4-XTS、SHA256性能；主要覆盖功能测试、兼容性测试和性能测试；发现问题已逐一确认，无阻塞问题，特性验证通过    |  |<font color=green>█</font>| NA |                          
| [2614](https://atomgit.com/openeuler/release-management/issues/2614) | isa-l库：CRC算法和adler算法在RISC-V架构的优化 |  验证ISA-L 2.30.0-8适配补丁在RISC-V环境上的原生构建及应用成功；主要覆盖功能、兼容性和性能测试等，发现问题已逐一确认，无阻塞问题，特性验证通过 |  |<font color=green>█</font>|NA | 
| [2634](https://gitcode.com/openeuler/release-management/issues/2634) | 内生国密核心组件 |  共执行681个用例，验证host、虚拟机、容器、虚机容器场景下CA/TA应用基本功能、可靠性；主要涵盖了多场景下CA/TA正常任务执行、可靠性、兼容性，发现问题已解决，回归通过，无遗留风险，整体质量良好   |     <font color=green>█</font>    |     |NA | 
| [2635](https://atomgit.com/openeuler/release-management/issues/2635) | 非临时存储（Non-temporal Store，NT Store）优化拓展 |  共计执行17测试，验证候选包功能测试、多线程场景优化的果，覆盖功能测试、兼容性测试、性能测试和可靠性测试等，未发现问题，功能正确性及已测场景下的优化效果评估达成目标  |         <font color=green>█</font>   | | NA |
| [2636](https://atomgit.com/openeuler/release-management/issues/2636) | 回移 Cache Aware Scheduling（CAS）特性 |  需求未交付   |        | | NA |
| [2637](https://atomgit.com/openeuler/release-management/issues/2637) | GCC: 海光C86-4G-M4/6/7/8架构支持 |  共执行 3 个补丁自带用例对应检查及 19 项功能验证，主要覆盖 `-march`/`-mtune` 选项、`-march=native`/`-mtune=native` 识别、`__builtin_cpu_is` 识别、target attribute 及多版本函数分派测试，全部通过，未发现问题，无遗留风险，整体质量良好   |         <font color=green>█</font>    | | NA|
| [2639](https://atomgit.com/openeuler/release-management/issues/2639) | GCC：向量化以及IRA等优化backport与正确性修复同步  |  共计执行 31 项独立定向测试，覆盖 C/C++/Fortran 三语言基础冒烟测试、全部七组优化及 Patch462 对应的编译参数、向量化决策、汇编形态、ELF 符号可见性、跨语言动态库链接与运行结果校验。本轮测试范围内功能符合预期，未发现新增功能缺陷。   |    <font color=green>█</font>    |     | NA| |                                             
| [2638](https://atomgit.com/openeuler/release-management/issues/2638) | 支持hygon CSV3 热迁移 | 共计执行 10 个用例，主要覆盖了测试环境与依赖校验、迁移证书链导出、norm 基线热迁移、CSV1/CSV2/CSV3 热迁移、迁移过程连续性（串口健康检查与全 vCPU 负载探针）、迁移后 SSH/网络恢复、多模式对照判定及异常与参数自洽校验，全部通过，未发现新增功能缺陷，回归通过，无遗留风险，整体质量良好   |    <font color=green>█</font>     |     | NA|                                            |
| [2640](https://atomgit.com/openeuler/release-management/issues/2640) | 支持用户态VMM直接管理CSV3虚拟机的加密内存和非加密内存  |   共执行 9 个用例（T0–T7b），覆盖基线对照、后端识别、virtio-blk/scsi/net 单设备热插拔（加密内存↔非加密内存切换）、并发热插拔、复跑并发热插拔、释放彻底性、smaps 交叉校验与全局 NPT 更新失败检查，全部通过，未发现新增功能缺陷，回归通过，无遗留风险，整体质量良好  |   <font color=green>█</font>    |     | NA| |                                             
| [2641](https://atomgit.com/openeuler/release-management/issues/2641) | vTKM支持CSV3虚拟机 |   共计执行 10 个用例，主要覆盖了 vTKM 实例创建与销毁、CSV3 虚拟机绑定 vid 启动、Guest 内 TKM 环境验证与密钥管理/密码运算、多虚拟机密钥空间隔离及异常场景测试，全部通过，未发现新增功能缺陷，回归通过，无遗留风险，整体质量良好  |     <font color=green>█</font>   | | NA|              |
| [2642](https://atomgit.com/openeuler/release-management/issues/2642) | zlib：海光C86-4G/H平台zlib性能优化  |   需求未交付  |       |     | NA | |
| [2643](https://atomgit.com/openeuler/release-management/issues/2643) | gzip：海光C86-4G/H平台gzip性能优化 |   需求未交付  |       |     | NA | |                                        
| [2648](https://atomgit.com/openeuler/release-management/issues/2648) | 基于海光平台的snappy压缩库性能优化 |   需求未交付  |       |     | NA | |                                        
| [2649](https://atomgit.com/openeuler/release-management/issues/2649) | 基于海光平台的zstd压缩库性能优化  |  需求未交付   |       |     |  NA | |        
| [2677](https://atomgit.com/openeuler/release-management/issues/2677) | 引入 syskits 3.3.13-2 基础命令工具集及结构化数据管线能力 |  验证目标环境的可成功构建，RPM 安装、卸载及 GNU coreutils 共存验证无问题；主要覆盖功能测试、性能测试、兼容性测试和安全测试等，未发现特性问题（遗留arm架构测试需补充测试） |   <font color=green>█</font>      |     | NA | | 
| [2660](https://atomgit.com/openeuler/release-management/issues/2660) | 【openEuler 24.03 LTS SP5】支持鲲鹏超节点千级节点百TB级内存池高性能KVCache访问  |  共执行321个用例，支持鲲鹏超节点千级节点百TB级内存池高性能KVCache访问 在 openEuler-24.03-LTS-SP5 版本，主要验证基本功能及版本兼容性，无新增问题   |   <font color=green>█</font>       |     | NA | |    
| [2661](https://atomgit.com/openeuler/release-management/issues/2661) | 【openEuler 24.03 LTS SP5】RAM-A支持Agent语义映射与KVC协同调度 |   RAM-A-KV,共计执行21用例，主要验证了kv数据集分析生成报告功能以及对接deepagent；覆盖了场景、接口、功能、可靠性、性能、安全和资料测试，发现有效问题2个，已提issue解决，回归通过，无遗留风险，整体质量良好  |        <font color=green>█</font>   | | NA  |                                            |
| [2662](https://atomgit.com/openeuler/release-management/issues/2662) | 【openEuler 24.03 LTS SP5】openEuler兼容oGMemory记忆系统，支持动态图谱与混合检索；支持数据引用与按需引入 |   共计执行1540个用例，验证oGMemory长期记忆问答的效果，测试结果集成 oGMemory 的 B 组比原生 A 组多答对 143 题，原始准确率从 81.10% 升至 90.39%，已记录的问答阶段 Token 减少 81.82%，未发现特性问题  |   <font color=green>█</font>     |     | NA  | | 
| [2663](https://atomgit.com/openeuler/release-management/issues/2663) | 【openEuler 24.03 LTS SP5】可观测系统框架：构建基于进程/文件/网络等系统接口的Agent旁路可观测系统，导出标准OpenTelemetry接口到管理面对接普罗等运维系统使用，并支持内核态治理管控、动态更新 |  AcTrail 沙箱可观测特性本轮共计执行 43 个测试用例（功能 20、接口 15、可靠性 4、安全 3、性能 1），覆盖功能测试（含接口测试）、性能测试、可靠性和安全测试，全部通过，通过率 100%。共发现确认问题 9 个，均已整改并经回归验证确认修复，遗留问题为 0。整体质量良好   |   <font color=green>█</font>      |     | NA | |        
| [2664](https://atomgit.com/openeuler/release-management/issues/2664) | 【openEuler 24.03 LTS SP5】AgentMoss全链路行为监控  |   共执行 6,088 个测试用例，全部通过，失败 0 个；提交AgentMoss 相关 issue 共 5 个，均已修复关闭，无遗留问题；功能、接口、兼容性、性能、可靠性、安全与资料测试均通过，整体质量良好。  |   <font color=green>█</font>     |     | NA | 
| [2665](https://atomgit.com/openeuler/release-management/issues/2665) | 【openEuler 24.03 LTS SP5】AgentCensor 安全护栏和隐私保护 | 共执行 222 个测试用例，覆盖行为采集、操作治理、隐私保护、文件试验、DSH 集成及相关 DFX 场景。功能、接口、兼容性、性能、可靠性、安全和资料测试均通过，共发现确认问题 1 个，均已整改并经回归验证确认修复，遗留问题为 0。整体质量良好    |    <font color=green>█</font>   | | NA |
| [2666](https://atomgit.com/openeuler/release-management/issues/2666) | 【openEuler 24.03 LTS SP5】支持Agent亲和的文件系统可回滚能力    |  共计执行272个用例，主要覆盖了功能测试、可靠性测试、syzkaller测试。其中功能测试用例通过；经过3*24的可靠性测试，用例全部测试通过，整体质量良好   |   <font color=green>█</font>     |  | NA | |
| [2671](https://atomgit.com/openeuler/release-management/issues/2671) | 【openEuler 24.03 LTS SP5】远程证明服务&RBS服务支持k8s容器化集群部署 | 共执行用例398个,验证远程证明服务与RBS服务在k8s容器化集群部署形态下的功能、安全合规性与资料可用性,主要覆盖了功能、资料测试，所有测试活动均完成且充分开展。版本内共发现问题单1个，1个问题均已闭环|<font color=green>█</font> | |NA| 
| [2682](https://atomgit.com/openeuler/release-management/issues/2682) | 【openEuler 24.03 LTS SP5】【虚拟化】24.03LTS的host使用22.03LTS的Guest，支持热调整规格 |  共计执行约3个测试项，验证vCPU热插兼容方案，主要覆盖了功能测试、可靠性测试、兼容性测试，未发现问题，整体质量良好 |  <font color=green>█</font> | | NA |
| [2683](https://atomgit.com/openeuler/release-management/issues/2683) | 【openEuler 24.03 LTS SP5】虚拟化支持memlink回收Guest内的pagecache和Guest内空闲内存规整能力 |   共计执行约4个测试项，主要覆盖了虚拟化组件功能测试、memlink功能测试、兼容性测试和可靠性场景测试，整体质量良好  |    <font color=green>█</font>     |     | NA | |
| [2684](https://atomgit.com/openeuler/release-management/issues/2684) | 【openEuler 24.03 LTS SP5】【编译器】首发毕昇JDK25，基础性能提升10%  |  毕昇JDK25实现BytecodeEnhancement、G1GC双卡表零同步优化、PrimitiveHashSet、快速序列化特性，共计执行93507个用例，主要覆盖了功能测试和性能测试，通过经过fuzz和7*24的长稳测试，无遗留风险，整体质量良好   |     <font color=green>█</font>    |     | NA |  |                              |
| [2685](https://atomgit.com/openeuler/release-management/issues/2685) | 【openEuler 24.03 LTS SP5】llvm-bolt 18支持golang应用二进制反馈优化  |  需求未交付   |       |     |  NA | |
| [2686](https://atomgit.com/openeuler/release-management/issues/2686) | 【openEuler 24.03 LTS SP5】在GCC14副版本，对SPECCPU2017场景性能提升  |  共执行11个用例，验证基础功能测试及自研特性迁移后的编译选项验证。基础功能测试与基线一致，自研特性迁移所列编译选项接受性、编译通过及代码生成正确性验证通过，性能测试目标达成，未发现问题，无遗留风险，整体质量良好   |    <font color=green>█</font>    |     | NA | |                             |
| [2702](https://atomgit.com/openeuler/release-management/issues/2702) | 【openEuler 24.03 LTS SP5】GCC4oE 鲲鹏950亲和特性和内存优化，数据库RocksDB性能↑5% |  共执行59个用例，验证基础功能、继承特性、kqmalloc 适配、SVE memcall inline 选项生效、条件检查与代码生成、BOLT 兼容性、异常与边界条件等；性能测试目标达成，未发现问题，无遗留风险，整体质量良好。   |   <font color=green>█</font>    |     | NA | |                                   |
| [2687](https://atomgit.com/openeuler/release-management/issues/2687) | 【openEuler 24.03 LTS SP5】【AI】【智能诊断】vmcore 宕机问题小时级分析定位   |  共执行4轮测试，验证宕机日志解析、崩溃特征提取、故障定位、案例检索和诊断报告生成等，主要覆盖功能、性能、可靠性等测试，未发现问题  |   <font color=green>█</font>       |     | NA | |
| [2688](https://atomgit.com/openeuler/release-management/issues/2688) | 【openEuler 24.03 LTS SP5】虚拟机与物理机场景支持UVB over UB message 通信方式   |   UVB over UB Message（CIS CALL 回调与下发）特性在 openEuler 24.03 LTS-SP5（6.6.0-184.0.0.166）环境实测，共计执行 17 个测试用例，覆盖 CIS CALL 下发（单帧/多帧/溢出/对端错误/发送失败）、CIS 表扩展（增/覆盖/删/非存在删/配额上限）、RX 回调分发（Notify 增删、Call 有/无输出缓冲）、信息查询接口（命中/未命中）与 probe/remove 注册注销，17/17 通过，通过率 100%，测试后模块栈完整恢复、与测前一致；本轮测试未发现问题，无遗留风险，整体质量良好  |     <font color=green>█</font>   |  | NA |
| [2689](https://atomgit.com/openeuler/release-management/issues/2689) | 【openEuler 24.03 LTS SP5】OBMM预留内存池支持设置调整单节点借出上限  |   共执行用例15个，验证新增sysfs max_total接口正常、异常传参及功能验证；主要覆盖接口测试，功能测试，长稳及可靠性测试，未发现问题,整体质量良好  |    <font color=green>█</font>   |     | NA | |
| [2690](https://atomgit.com/openeuler/release-management/issues/2690) | 【openEuler 24.03 LTS SP5】qemu支持UVB通道信息上报需求描述  |  共计执行 17 个测试用例，覆盖 CIS CALL 下发（单帧/多帧/溢出/对端错误/发送失败）、CIS 表扩展（增/覆盖/删/非存在删/配额上限）、RX 回调分发（Notify 增删、Call 有/无输出缓冲）、信息查询接口（命中/未命中）与 probe/remove 注册注销，17/17 通过，通过率 100%，测试后模块栈完整恢复、与测前一致；本轮测试未发现问题，无遗留风险，整体质量良好   |   <font color=green>█</font>      |     |  NA| |                                      |
| [2691](https://atomgit.com/openeuler/release-management/issues/2691) | 【openEuler 24.03 LTS SP5】支持弹性内存技术 |   主要覆盖接口测试、功能测试（包含继承功能）、长稳压力测试（3*24h长稳）；发现问题已解决回归通过，无遗留风险  |   <font color=green>█</font>     |     | NA| |
| [2692](https://atomgit.com/openeuler/release-management/issues/2692) | 【openEuler 24.03 LTS SP5】【AI】【推理加速】通智算资源动态隔离，降低智算服务性能影响  |  智算资源动态隔离特性共执行 3 轮测试、测试用例 3 个，主要覆盖功能测试（亲和脚本执行与绑核生效、参数组合、异常/约束场景）、性能测试（30% CPU 干扰下 TPOT 对比）与可靠性测试（3 轮重复执行结果一致性）。测试过程中未发现问题，各并发档位 TPOT 劣化均小于 5%，符合需求，无遗留风险，整体质量良好   |    <font color=green>█</font>    | | NA |
| [2693](https://atomgit.com/openeuler/release-management/issues/2693) | 【openEuler 24.03 LTS SP5】多类运行时兼容：新增shim组件，对接K8S，兼容Runc/Kata运行时  |  共计执行28个用例，验证可以同时创建普通pod（runc和kata运行时）和E2B pod并可进行生命周期管理；主要覆盖了功能测试、可靠性测试和资料测试，未发现问题，整体质量良好 |    <font color=green>█</font>   | | NA|                                      |
| [2694](https://atomgit.com/openeuler/release-management/issues/2694) | 【openEuler 24.03 LTS SP5】Conch沙箱管理引擎和StratoVirt虚拟化运行时，支持安全沙箱能力 |  本轮测试共执行 47 个用例，验证Conch镜像管理、数据卷挂载、网络管控、沙箱生命周期管理和安全隔离在功能完整性、系统稳定性及安全性等，主要覆盖了接口测试、功能点测试、安全测试、可靠性测试、性能测试，发现问题已解决，回归通过，无遗留风险   |  <font color=green>█</font>      |     | NA | |    
| [2695](https://atomgit.com/openeuler/release-management/issues/2695) | 【openEuler 24.03 LTS SP5】E2B支持安卓沙箱类型  |   共执行 54 个用例，验证E2B支持Android沙箱生命周期管理（创建、暂停、恢复、销毁）、命令执行等能力，覆盖Android 14/15/16 镜像主要覆盖了接口测试、功能点测试、安全测试、可靠性测试，未发现问题，回归通过，无遗留风险  |   <font color=green>█</font>     |     |  NA | |
| [2696](https://atomgit.com/openeuler/release-management/issues/2696) | 【openEuler 24.03 LTS SP5】【嵌入式】实时容器运行时（MicRun）|  MicRun 实时容器运行时特性共设计 25 个测试用例，B001 执行 25 个（通过 16、失败 9），测试过程录入问题单 15 个；缺陷类问题经修复、其余经澄清为设计内行为或非问题后，问题单全部关闭，无遗留风险，整体质量良好   |   <font color=green>█</font>      |     | NA |
| [2697](https://atomgit.com/openeuler/release-management/issues/2697) | 【openEuler 24.03 LTS SP5】【灵衢】【部署运维】超节点故障定界工具定界能力增强和性能优化，减少问题定界时长   |  共执行38个用例，验证资产库管理、KVCache时延故障监控、KVCache通断故障监控、AI故障诊断助手四个核心模块，主要覆盖了场景测试、接口测试、功能点测试、特性耦合测试、可靠可用性测试、性能测试、安全隐私测试和资料测试，发现问题已解决，回归通过，无遗留风险   |   <font color=green>█</font>     |     |NA  | |
| [2698](https://atomgit.com/openeuler/release-management/issues/2698) | 【openEuler 24.03 LTS SP5】【嵌入式】软实时调优 |  共计执行 14 个测试用例，主要覆盖了基础性检查、cyclictest 9 场景 45 轮内核调度延迟测试、RTOS MPI 应用周期实时性测试及资料测试，用例全部通过，未发现问题单；性能方面，cyclictest 各压力场景 5 轮平均延迟均满足验收阈值，MPI 应用平均端到端步长 44-45us（<50us）、稳态业务抖动 7-8us（<10us）、稳态零超期，深度隔离与干扰控制效果经反向验证有效；挑战值 <5us 未达到已列入后续测试建议，无遗留风险，整体质量良好   |   <font color=green>█</font>     |     | NA | |                    |
| [2699](https://atomgit.com/openeuler/release-management/issues/2699) | 【openEuler 24.03 LTS SP5】KubeOS裸金属部署：Live ISO镜像安装；OS原子升级(支持只准备、不立刻重启)；常规重启和系统升级自定义执行脚本；首次启动本地配置  |   共计执行76个用例（56个继承用例+20个新增用例），验证ISO镜像安装KubeOS、KubeOS升级命令行以及ignition支持首次启动配置，主要覆盖了继承用例测试、新增功能、场景、可靠可用、安全、资料测试，发现1个问题已闭环  |   <font color=green>█</font>      |     | NA | |     
| [2700](https://atomgit.com/openeuler/release-management/issues/2700) | 【openEuler 24.03 LTS SP5】鲲鹏亲和沙箱 Checkpoint 与跨节点 Fork 快速克隆恢复  |  共计执行 3 个用例，主要覆盖了功能测试（单节点快照状态恢复、跨节点多实例从同一快照恢复、同一快照模板在 8 节点批量创建并跨节点分发）。测试过程中未发现问题，用例全部通过，特性功能齐全、状态一致性校验（文件内容与 sha256）全部一致，跨节点恢复可以正常工作，整体质量良好 |   <font color=green>█</font>    | | NA|                                        
| [2701](https://atomgit.com/openeuler/release-management/issues/2701) | 【openEuler 24.03 LTS SP5】快启高并发：提升单机沙箱并发启动效率，提升集群沙箱的并发启动效率   |  共计执行 4 个用例，主要覆盖了性能测试（单实例沙箱启动时延、单超节点并发启动时延），在 920-7270Z 与 950 超节点两种硬件平台上完成验证。4 个用例全部达成预期指标，测试过程未发现问题，无遗留风险，整体质量良好  |   <font color=green>█</font>   | |NA |
| [2703](https://atomgit.com/openeuler/release-management/issues/2703) | 【openEuler 24.03 LTS SP5】openEuler CCA DA特性加固并支持UB设备直通  |  共执行95个测试用例。主要涵盖了设备直通基础功能、可靠性、兼容性、性能，发现问题已解决，回归通过，无遗留风险，整体质量良好   |  <font color=green>█</font>      |     | NA | |
| [2704](https://atomgit.com/openeuler/release-management/issues/2704) | 【openEuler 24.03 LTS SP5】E2B 沙箱启动与快照性能全面优化  |  共计执行129个用例，围绕E2B沙箱启动与快照性能优化开展功能与性能测试。E2B 功能回归测试通过；测试11项基线性能指标耗时全部下降，耗时降幅为57.95%～98.21%，单实例启动、100并发启动及Snapshot、暂停、恢复关键路径耗时均明显缩短，性能优化目标达成，并发承载能力在关键路径耗时维度得到支持。测试期间共发现问题1项（KASandbox#139），为配置易用性次要缺陷，当前状态为已验收，无遗留问题。综合评估，新增特性及性能质量良好，测试通过   |   <font color=green>█</font>     |     |NA  | |
| [2705](https://atomgit.com/openeuler/release-management/issues/2705) | 【openEuler 24.03 LTS SP5】Firecracker 双版本分支维护与 openEuler 生态适配  |  共计执行 5 个用例，覆盖构建测试、包安装与完整性测试、二进制检查、microVM 启动测试，在 Kunpeng 920-7270Z（aarch64）与 x86_64 虚拟机两种环境下完成验证。5 个用例全部通过，测试过程未发现问题，无遗留风险，整体质量良好   |  <font color=green>█</font>       |     |NA | |
| [2706](https://atomgit.com/openeuler/release-management/issues/2706) | 鲲鹏支持PV spinlock，提升虚拟机超分部署下的业务性能不下降   |  共计执行8个测试用例，主要验证特性开启/关闭生效、性能收益、约束条件（单CPU、nopvspin参数、GuestOS版本）及热迁移功能，覆盖了功能测试、性能测试、兼容性测试和可靠性测试。1:3超分3台虚拟机并发场景下，特性开启时perf bench sched messaging耗时约31.1s，关闭时约49.6s，性能提升约37%；3倍超分Nginx整机吞吐相对1倍超分未降低。测试过程中未发现问题，回归通过，无遗留风险，整体质量良好   |       <font color=green>█</font>   | | NA |
| [2707](https://atomgit.com/openeuler/release-management/issues/2707) | 【openEuler 24.03 LTS SP5】LLVM使能编译优化特性，提升数据压缩zlib、数据库levelDB应用性能     |  共计执行 44 个用例（asm 33、ir 5、e2e 6），覆盖三必选项开关、延迟/miss 密度/距离/预算阈值边界、循环结构与 load 模式、调优选项与 ThinLTO 跨模块、端到端正确性；校准用例后 44 通过、0 失败，主要功能路径（画像匹配 → 过滤 → 预取插入 → 二进制中可见 prf 指令 → 程序语义不变）工作正常，无问题，整体质量良好   |  <font color=green>█</font>      |     | NA | |
| [2708](https://atomgit.com/openeuler/release-management/issues/2708) | 【openEuler 24.03 LTS SP5】LLVM支持鲲鹏950 HBC指令，并自动实现高偏置指令到HBC指令的转换，提升应用性能  | 共执行 41 条用例，主要覆盖门控触发/排除、三种分支指令变换与语义等价、NZCV 安全性、Bias 阈值边界、指令编码、pipeline 位置以及真实 CSSPGO 链路测试。41 条通过；变换前后运行结果全部语义等价，无崩溃、无错误结果。发现缺陷 1 个，已修复  |      <font color=green>█</font>    | |NA |
| [2709](https://atomgit.com/openeuler/release-management/issues/2709) | 【openEuler 24.03 LTS SP5】发布Rust for oE接入LLVM for oE，使能LLVM for oE优化能力，在Rust Benchmark上获得性能提升 |   对提供LLVM后端优化能力特性共计执行 111个用例，覆盖了4个新增功能特性和1个性能专项测试，发现2个问题，性能验收通过，无遗留风险，整体质量良好  |    <font color=green>█</font>     |     | NA | |
| [2710](https://atomgit.com/openeuler/release-management/issues/2710) | 【openEuler 24.03 LTS SP5】提供高性能版Triton-CPU编译器，提升FlagGems典型算子性能  | 共计执行自研因子用例 70 条、FlagGems 18 算子官方验收 18 项、精度专项抽查 72 条，主要覆盖功能测试与 DFX 性能专项测试。自研用例全部通过；SME/SME2 加速路径经实测真实生效；18 算子精度全部通过，性能验收达标；整体质量良好    |   <font color=green>█</font>   | | NA|
| [2711](https://atomgit.com/openeuler/release-management/issues/2711) | 【openEuler 24.03 LTS SP5】CPython 3.11 解释器层通用属性访问优化  |  本次针对 CPython 3.11 解释器层通用属性访问优化特性开展专项功能测试，共执行 10 个用例，覆盖属性访问语义一致性、属性访问特化、异常处理及重入机制、缓存及解释器配置等场景，通过率 100%，未发现问题，质量良好   | <font color=green>█</font>       |     | NA | |
| [2712](https://atomgit.com/openeuler/release-management/issues/2712) | 【openEuler 24.03 LTS SP5】通过CPython插件式JIT优化，提升CPython解释器执行效率   |  本次 CPython 3.11 JIT 特性优化共执行 46 个测试用例，覆盖功能、资料、可靠性、安全等测试类型；发现问题均已解决并验证通过，无遗留风险，整体质量良好   |    <font color=green>█</font>    |     |NA  | |
| [2713](https://atomgit.com/openeuler/release-management/issues/2713) | 【编译器】突破双卡表等GC算法优化、SVE向量化指令优化等技术，Java微服务↑5~10%        |  毕昇JDK21实现双卡表GC算法优化、毕昇JDK21实现SVE向量化指令优化技术，共计执行42612个用例，主要覆盖了功能、性能测试，通过经过fuzz和7*24的长稳测试，无遗留风险，整体质量良好   |    <font color=green>█</font>   |     |NA | |
| [2714](https://atomgit.com/openeuler/release-management/issues/2714) | 【openEuler 24.03 LTS SP5】ANNC支持TF1.15/ORT 1.26     |  共执行18个用例，主要覆盖功能测试和性能测试，验证插件自动加载、图优化正确性、tensordot 模式匹配与替换、多融合算子、ORT EP 接入与 pipeline 优化，共 8 个用例全部通过；另复测 3 项继承特性，全部通过；性能达成目标，未发现问题，无遗留风险，整体质量良好。   |   <font color=green>█</font>      |     |NA | |
| [2715](https://atomgit.com/openeuler/release-management/issues/2715) | 【openEuler 24.03 LTS SP5】AI图编译器ANNC自动图融合优化，领先开源XLA性能20%  | 共执行31个用例，主要覆盖功能测试和性能测试，验证KDNN 真实接入与回退、GEMM 常量折叠与复用、目标融合模式识别、优化算子 .so 加载注册与自动替换、TF2.20 模型解析及端到端正确性；性能目标达成，未发现问题，整体质量良好    |   <font color=green>█</font>    |     | NA | |
| [2716](https://atomgit.com/openeuler/release-management/issues/2716) | 【openEuler 24.03 LTS SP5】Go内存分配/GC亲和加速，提升微服务场景性能    |  共执行54个用例，验证基础编译、继承特性与新增特性功能验证、GC 正确性回归、内存比较与热循环对齐等；性能测试目标达成，未发现问题，无遗留风险，整体质量良好  |    <font color=green>█</font>      |     | NA| |
| [2717](https://atomgit.com/openeuler/release-management/issues/2717) | 【openEuler 24.03 LTS SP5】鲲鹏950上，SPECCPU2026场景，通过编译器优化，提升性能   |   共执行74个用例，基础功能测试沿用既有测试项（dejagnu、bstest、llvmcase、Anghabench、jotai、codedb、fuzz），测试项与基线一致；llvmcase 与 dejagnu 对比开源 14.3.0 基线均无新增失败；性能测试目标达成，未发现问题，无遗留风险，整体质量良好。  |    <font color=green>█</font>       |     | NA| |
| [2718](https://atomgit.com/openeuler/release-management/issues/2718) | 【openEuler 24.03 LTS SP5】更新openEuler安全配置规范条目，并适配OpenSCAP扫描工具    |  CIS适配OpenSCAP扫描工具安全配置需求共计完成3轮测试，每轮测试均执行1个验证用例，覆盖基线扫描+自动化加固+手动加固+验收场景openscap复检全部测试，共计发现4个问题均已解决并回归验证，无遗留风险，整体质量良好。测试执行率100%，测试通过率100%   |      <font color=green>█</font>   | |NA  |
| [2732](https://atomgit.com/openeuler/release-management/issues/2732) | 【openEuler 24.03 LTS SP5】openEuler OS提供开箱即用的AI Infra和Agent Infra基础软件包和工具集    |  AI infra共计执行 10 项测试（8 项功能与工具测试用例 + 2 项部署资料测试），主要覆盖了容器镜像、推理服务部署、四项功能验证（动态扩缩容、负载均衡、亲和性调度、内存池化）与工具集功能测试，全部通过；测试过程中未发现问题，多节点相关观察项见约束说明与后续测试建议，整体质量良好；Agent Infra共计执行 677 项用例与实机验收场景（自动化回归用例 631 条 + 实机验收场景 46 项），覆盖离线包校验、环境预检、在线/离线冷装与离线回归、DNS/代理处理、断点续跑、DSH 模板构建、DSH 控制面插件、TUI/国际化、性能对比与安全脱敏等维度，全部通过；测试发现问题 6 项，已全部修复并回归通过，无遗留风险，整体质量良好   |     <font color=green>█</font>     | | NA|
| [2734](https://atomgit.com/openeuler/release-management/issues/2734) | 【openEuler 24.03 LTS SP5】南向-推理镜像：基于xlite、核隔离和npu时分复用等特性，打造一体机推理加速镜像 |  共计执行 5 个用例，主要覆盖了功能测试和兼容性测试。5 项子特性均达到预期目标，TPOT 优化满足 8% 指标要求；容器 CPU 核隔离与 NPU 时分复用功能可用。测试过程中发现的 4 个问题均已解决、回归通过，无遗留风险，整体质量良好  |    <font color=green>█</font>    |     | NA | |
| [2733](https://atomgit.com/openeuler/release-management/issues/2733) | 【openEuler 24.03 LTS SP5】革新openEuler官网兼容性专区，增加AI算力板块  |   功能特性共计执行 22 项测试项（功能 14 项、体验 5 项、接口 3 项），主要覆盖了功能测试、体验测试和集成测试，22 项全部通过、未发现问题。测试过程中通过两轮 UX 检视与串讲遗留跟踪累计跟踪样式及文案问题 77 项，其中纳入本轮统计的 10 项已全部修复并验收通过；无遗留风险，整体质量良好  |    <font color=green>█</font>    | | NA|
| [2719](https://atomgit.com/openeuler/release-management/issues/2719) | 【openEuler 24.03 LTS SP5】鲲鹏沙箱镜像构建流水线支持 |  共计执行 4 个用例，主要覆盖了资料测试（资料一致性核对、openEuler 24.03 LTS SP5 从零搭建可操作性验证、配套示例脚本验证及端到端镜像转换与沙箱衔接验证）。4 个用例全部通过，测试过程未发现问题单，无遗留风险，整体质量良好   |    <font color=green>█</font>    |     | NA | |                                       |
| [2720](https://atomgit.com/openeuler/release-management/issues/2720) | 【openEuler 24.03 LTS SP5】沙箱模板存储压缩支持  |   共执行28个用例，验证可同时创建普通pod（runc和kata运行时）和E2B pod并可进行生命周期管理，主要覆盖了功能测试、可靠性测试和资料测试，未发现问题，整体质量良好  |   <font color=green>█</font>      |     | NA | |                                         |
| [2721](https://atomgit.com/openeuler/release-management/issues/2721) | 【openEuler 24.03 LTS SP5】基于 OverlayFS 增量快照的沙箱 Checkpoint/Restore 的性能优化 |  共计执行45个用例，基于 overlayFS 的增量快照能力，验证运行中的沙箱可在毫秒级完成 checkpoint（保存现场）与 restore（回滚现场）；主要覆盖了功能测试、性能测试、可靠性测试、安全测试和资料测试，发现2个问题，已全部修复并验收通过，整体质量良好   |    <font color=green>█</font>    | | NA|
| [2722](https://atomgit.com/openeuler/release-management/issues/2722) | 【openEuler 24.03 LTS SP5】Sandbox-runtime 统一适配层对接多沙箱生态需求 |  共计执行353个用例，测试验证了统一适配层连接 AgentENV 与 CubeSandbox 的可行性：两路后端的 CRI 生命周期、K8s 单节点 Pod 主路径、基础幂等、同步执行或 SDK 执行面以及暂停/检查点管理能力，及性能劣化百分比P95控制在5%左右。特性共识别70个问题，已全部完成闭环验收，综合评估，新增特性及性能质量良好，测试通过。   |  <font color=green>█</font>    | |NA |
| [2723](https://atomgit.com/openeuler/release-management/issues/2723) | 【openEuler 24.03 LTS SP5】支持Windows沙箱 |  共计执行了38个用例，主要验证了windows模板热启动全链路的端到端业务流程、快照保存恢复后状态一致性的端到端贯通等功能点，覆盖了接口测试、功能点测试、特性耦合测试、可靠可用性测试、性能测试、安全测试和资料测试，发现的所有问题都已解决，回归通过，无遗留风险，整体质量良好   |   <font color=green>█</font>   | | NA |
| [2724](https://atomgit.com/openeuler/release-management/issues/2724) | 【openEuler 24.03 LTS SP5】【混部】在离线混部相关特性支持CGroupV2    |  共执行49个用例，主要覆盖了功能测试和可靠性测试，经过7*24h的可靠性测试，发现问题已解决回归通过，无遗留风险，整体质量良好   |   <font color=green>█</font>     |     | NA | |
| [2725](https://atomgit.com/openeuler/release-management/issues/2725) | 【openEuler 24.03 LTS SP5】鲲鹏支持嵌套虚拟化PVM |  鲲鹏支持嵌套虚拟化 PVM 特性，在920高性能服务器双平台完成 10 个系统测试用例，共 20 次执行：20 PASS、0 FAIL、0 Blocked，执行率 100%，执行通过率 100%。功能与可靠性核心场景全部通过；长稳按累计口径两平台均达标。基本功能：LKP 1527 项、GCC 编译、Cube bench/snapshot、QEMU/Firecracker L2 均通过。整体质量良好   |   <font color=green>█</font>   | | NA|                                   |
| [2726](https://atomgit.com/openeuler/release-management/issues/2726) | 【openEuler 24.03 LTS SP5】【NPU存储直通】 实现NPU显存和NVMe SSD之间的数据搬移，消除Host DDR的中转 |  共执行72个用例（C/Python/Shell三形态），主要覆盖功能、边界、负向、并发、生命周期、故障注入与长稳压力测试；经过7*24小时长稳与多轮夜航，发现问题已全部闭环，无遗留风险整体质量良好   |   <font color=green>█</font>    |     |NA | |
| [2727](https://atomgit.com/openeuler/release-management/issues/2727) | 【openEuler 24.03 LTS SP5】用户态调度sched_ext支持Java微服务优化策略  |用户态调度SCX特性，共计执行14个用例, 主要验证载体识别、CPU软绑核、进程接管、生命周期、cpuset约束、边界与拓扑等调度机制功能，覆盖功能测试，可靠性测试、性能测试、安全性测试与白盒源码检视。 发现问题2个，均回归通过，无遗留风险，核心调度机制与性能收益符合优化目标，整体质量评估为良好|    <font color=green>█</font> || NA |
| [2728](https://atomgit.com/openeuler/release-management/issues/2728) | 【openEuler 24.03 LTS SP5】网络中断线程化调度 |   共计执行29个用例，主要覆盖了功能测试和可靠性测试，接口为功能开关接口，只涉及简单参数开关参数，已在接口功能测试覆盖，不涉及模糊测试。通过7*24的长稳测试，发现问题1已解决，回归通过，无遗留风险，整体质量良好。基础功能无质量风险  |   <font color=green>█</font>     |     | NA | |                                           |
| [2729](https://atomgit.com/openeuler/release-management/issues/2729) | 【openEuler 24.03 LTS SP5】数据库共享内存数据无感回迁   |   OBMM共享内存无感切换特性，共计执行40个用例，主要覆盖了接口测试、功能测试、性能测试、可靠性测试、安全测试及资料测试，未发现问题，整体质量良好  |    <font color=green>█</font>   | | NA|
| [2730](https://atomgit.com/openeuler/release-management/issues/2730) | 【openEuler 24.03 LTS SP5】Page Offline特性优化需求描  |   PageOffline特性优化,共执行23个用例,6.6和5.10内核各8条用例,覆盖功能测试和DFX测试;4.19内核7条用例,仅涉及功能测试,发现问题已解决，回归通过，无遗留风险，整体质量良好  |   <font color=green>█</font>   | | NA |
| [2731](https://atomgit.com/openeuler/release-management/issues/2731) | 【openEuler 24.03 LTS SP5】匿名内存支持压缩去重  |   共执行7个用例，覆盖了功能接口输入正确性测试，接口为功能开关接口，只涉及简单开关参数，已在接口功能测试覆盖，不涉及模糊测试，经过3*24h的长稳测试，未发现问题，无遗留风险，整体质量良好  |   <font color=green>█</font>     |     | NA | |                                                                             

<font color=red>●</font>： 表示特性不稳定，风险高

<font color=blue>▲</font>： 表示特性基本可用，或遗留少量问题

<font color=green>█</font>： 表示特性质量良好

## 4.2   兼容性测试结论

### 4.2.1 南向兼容性

整机

| CPU架构   | **CPU厂商** | **CPU代号**        | **整机厂商** | 测试结果 |                           |
| ------- | --------- | ---------------- | -------- | ---- | ------------------------- |
| aarch64 | huawei    | kunpeng920       | huawei   | pass |                           |
| aarch64 | huawei    | kunpeng920 7270z | huawei   | pass |                           |
| aarch64 | huawei    | kunpeng950       | huawei   | pass |  |
| x86     | intel       | cascades           | xFusion | pass | 
| loongarch64     | loongson      |  3C5000         | loongson  | pass |  |
| loongarch64     | loongson      |   3C6000      | loongson  | pass |  |
| loongarch64    | loongson       |   3D6000         | loongson   | pass|  |

板卡

| **对应团队**  | **芯片型号**      | **板卡型号**                        | **x86_64架构测试结果** | **aarch64架构测试结果** |     |
| --------- | ------------- | ------------------------------- | ---------------- | ----------------- | --- |
| huawei    | Hi1822        | SP580                           | pass             | pass              |     |
|           | 板载网卡          |                                 | NA               | pass              |     |
| microchip | PM8204        | PMC3152                         | pass             | pass              |     |
| nvidia    | ConnectX-6 DX | MCX623106AN-CDAT                | pass             | pass              |     |
|           | GA100         | Tesla A100                      | pass             | pass              |     |
| broadcom  | SAS3908       | 9560-8i                         | pass             | pass              |     |
|           | BCM57508      | P2100G                          | pass             | pass              |     |
| intel     | I350          | I350-F2                         | pass             | pass              |     |
|           | 82599ES       | SP310                           | pass             | pass              |     |
|           | E810-XXV      | E810-XXV-2                      | pass             | pass              |     |
| marvell   | ISP2812       | QLE2770/QLE2772/QLE2870/QLE2872 | pass             | pass              |     |
| netswift  | WX1860A2      | SF200T                          | pass             | pass              |     |
|           | WX1860A4      | SF400T                          | pass             | pass              |     |



### 4.2.2 虚机兼容性

| HostOS                  | GuestOS (虚拟机)       | 架构      | 测试结果 |
| ----------------------- | ------------------- | ------- | ---- |
| openEuler 24.03 LTS SP5 | Centos 6            | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | Centos 7            | aarch64 | PASS |
| openEuler 24.03 LTS SP5 | Centos 7            | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | Centos 8            | aarch64 | PASS |
| openEuler 24.03 LTS SP5 | Centos 8            | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | Windows Server 2016 | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | Windows Server 2019 | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | redhat 10.0 | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | SUSE 15 SP5 | x86_64  | PASS |
| openEuler 24.03 LTS SP5 | Anolis os 8.10 | loongarch64  | PASS |
| openEuler 24.03 LTS SP5 | Loongnix server 23.3 | loongarch64  | PASS |
| openEuler 24.03 LTS SP5 | openCloudOS 9.6 | loongarch64  | PASS |
| openEuler 24.03 LTS SP5 | TencentOS Server 4.6 | loongarch64  | PASS |

## 4.3   专项测试结论

### 4.3.1 安全测试

openEuler-24.03-LTS-SP5 版本安全测试已完成【2.2-版本安全测试项目】的所有安全测试。所有项目均已完成分析和评估

风险项：高危漏洞风险挂起数量还有80个，遗留安全委员会&安全技术sig给出最后评审结论
--评审结论：在rm例会上各CVE分析结论已同步，评审同意挂起

详细报告见[24.03-LTS-SP5版本安全测试报告](https://atomgit.com/openeuler/QA/pull/1605/)

### 4.3.2 可靠性测试

| 测试类型   | 测试内容                                                      | Arm/X86测试结果 | RISC-V RVA23 测试结果 | Loongarch 测试结果 |
| ------ | --------------------------------------------------------- | ----------- | ----------------- | -------------- |
| 操作系统长稳 | 系统在各种压力背景下，随机执行LTP等测试；过程中关注系统重要进程/服务、日志的运行情况；稳定性测试时长7\*24 | 通过          | 通过 |  通过             |


### 4.3.3 性能测试


| **指标大项** | **指标小项**                                                 | **指标值**           | Arm/X86测试结果                                   | RISC-V RVA23 测试结果                                 | Loongarch 测试结果                                           |
| ------------ | ------------------------------------------------------------ | -------------------- | ------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| OS基础性能   | 进程调度子系统，内存管理子系统、进程通信子系统、系统调用、锁性能、文件子系统、网络子系统。 | 参考版本相应指标基线 | 与基线版本（24.03-LTS）对比不劣化5%以内目标已达成 | 与基线版本（24.03-LTS SP3）对比不劣化5%以内目标已达成 | 与基线版本（24.03-LTS）对比性能数据上下浮动在5%范围内，测试结果属于正常 |


# 5   问题单统计

openEuler 24.03-LTS-SP5版本共有效问题458(arm/x86 366个, loongarch 92个)，其中遗留问题0个，详细分布见下表:

| 测试阶段          | 有效问题单数（arm/x86）| 有效问题单数(loongarch) | 挂起问题单数 |     
| ------------------------------ | ---- | ------ | ------ | 
| openEuler 24.03 LTS SP5  alpha | 68   |3|   0  |
| openEuler 24.03 LTS SP5  RC1   | 91  | 11 | 0  |
| openEuler 24.03 LTS SP5  RC2   | 29   | 8 | 0  | 
| openEuler 24.03 LTS SP5  RC3   | 20   | 19 | 0  |
| openEuler 24.03 LTS SP5  RC4   | 4   |  22| 0  | 
| openEuler 24.03 LTS SP5  RC5   | 101   | 13 |  0    |
| openEuler 24.03 LTS SP5 RC6    | 16   |  7| 0 | 
| openEuler 24.03 LTS SP5 RC7    | 19   | 6| 0 | 
| openEuler 24.03 LTS SP5 RC8    | 16    | 2|0 | 
| openEuler 24.03 LTS SP5 RC9    | 2   |  1 | 0|


# 6 版本测试过程评估

#### 6.1 问题单分析


本次版本测试各迭代从RC1到RC9，每一轮迭代转测前问题解决率符合QA-sig制定的转测质量checklist要求。社区有效issue共计455个(loongarch发现有效问题89个)，新增issue总体趋势下降, 符合质量预期，风险可控

各阶段问题分析（arm/x86）
1. alpha为开发自验证轮次，测试未提前介入，全部为next分支保障软件包正常发布发现的构建问题68个
2. rc1发现问题多为os通用场景测试发现问题，其中67个降级问题为软件版本变更检查专项发现，即检查前序版本的代码变动是否在当前版本继承，即当前版本软件包版本号不能低于上一个发行版本，保证代码不漏合；包管理及单包问题11个，另外少量构建问题
3. rc2-rc4由于新需求基本未转测试，仅发现少量新增需求问题7个，继承需求启动测试后发现问题10+，另构建安装类问题20+，安全专项问题6个，单包问题5个
4. rc5-rc7新需求开始大量转测，集中暴露新需求问题94个，继承需求发现问题27
5. rc7阶段构建问题10个，少量继承需求、新需求问题开始明显收敛，rc7转测试需求多但新需求问题少原因为生态类需求及性能优化需求
6. rc8资料测试发现了几个文档问题及包管理问题
7. rc9 2个问题为继承需求（1）构建问题（1）

各阶段问题分析（loongarch64）
1. alpha阶段：启动openEuler 24.03 LTS Next模块测试，共发现3个问题，包括2个软件包构建失败问题和1个安装启动失败问题；其中安装问题已通过升级固件版本解决。
2. rc1阶段：主要开展压力测试和Gnome桌面基础功能测试，共发现11个问题，其中压力测试问题8个，桌面问题3个，压力问题已通过内核合入pr解决
3. rc2阶段：主要展开系统功能和其他桌面环境（DDE、kiran等）的测试，共发现问题8个
4. rc3-rc6阶段：集中开展全量版本的系统测试，覆盖虚拟化、功能、压力、性能等全部模块，问题集中暴露，共发现kvm功能问题22，内核测试15个，系统问题12个，压力测试5个，测试脚本修改7个，合计61个
5. rc7阶段：开始24.03 LTS SP5版本测试，主要展开24.03 LTS Next模块的问题回归，共发现6个新增问题
6. rc8-rc9阶段：对新内核进行新一轮压力测试和已解决问题的回归测试，共发现3个问题，均已解决


TOP问题分析和改进（arm/x86）

TOP1: 构建失败问题，占比31.4% TOP2: 新需求问题，占比27.6% TOP3:降级问题 18.3%

——针对构建失败和降级问题：LTS版本自SP5起，在next主干开发分支冻结后拉取版本分支，冻结后仅接受通过sync合入的方式，该机制可有效避免因代码未及时回合到next主干而导致的构建失败和版本降级问题。相关改进效果预计在下一个SP版本中体现

——针对新需求问题：当前问题较集中于沙箱生态需求、actrail可观测系统框架等模块，已在推进质量加固以保障需求问题持续收敛，后续将组织转侧质量等回溯分析，推动研发前端改进，从源头降低需求缺陷流入

TOP问题分析和改进（loongarch64）

TOP1: KVM功能问题，占比44.33%   TOP2：内核问题，占比34.02%

——针对KVM功能问题：这部分问题主要与Avocado框架中Avocado-VT虚拟化测试插件的适配有关，针对热迁移这部分功能，由于arch相关的标志丢失，导致热迁移后的内核大页存在问题，从而导致热迁移失败；edk2固件加载时，错误的擦除了变量的存储分区，导致热重启失败，这部分的缺陷目前均已提交补丁，适配Avocado-VT组件的使用。


——针对内核问题：在展开重启压力测试时，3C6000 多路可能存在因芯片 LCL 互联前期基频不通导致的卡死问题，通过更新固件版本解决，将固件升级到stable202608之后的版本上即可；
runltp压力测试时，测试结束后，无法正常返回命令提示符问题，分析存在两个独立的 OLK-6.6 内核缺陷：
1. OLK-6.6 提交 0defd1ee1ef1 将定时器热插拔钩子误注册到 ONLINE 区的 CPUHP_AP_ONLINE_DYN（上游 8ef7f3132e40 为 STARTING 区的 CPUHP_AP_LOONGARCH_ARCH_TIMER_STARTING），导致 cpuhotplug04 下线失败回滚后 CPU 定时器永久停摆、RCU 回调积压，进而阻塞 rcu_barrier 卡死 fspick01。
2. OLK-6.6 提交 7c0f9d212563 放松原子操作为无 _db 指令，且 barrier.h 仍将 __smp_mb__before/after_atomic() 定义为 barrier()，缺少上游 85cebdfee765（或龙芯 v23 880b24669e97）修复，导致 pty03 触发 tasklet_unlock 丢失唤醒、19 个 D 状态进程占住管道写端。两个修复补丁均本地验证通过且提交到社区。



#### 6.2 OS集成测试迭代版本基线

| 迭代版本                    | 测试项           | 测试子项                       |
| --------------------------- | ---------------- | ------------------------------ |
| openEuler 24.03 LTS SP5 RC1 | 冒烟测试         |                                |
|                             | 包管理专项       | baseOS/everything/epol软件包安装卸载          |
|                             | 自编译                |                     |
|                             | 安全专项      |   | 
|                             | 性能专项      |        |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | 标准镜像PXE安装        |
|                             | 单包             |单包命令            |
|                             |                 | 单包服务           |
|                             | 文件系统                |            |
|                             | 网络系统                |            |
|                             | 版本变化检查专项 |             |
|                             |                 | 软件包升降级变化分析         |
|                             |                 | 软件范围变化测试                |
|                             | 内核专项         | 功能、标准、性能、安全   |   
|                             | 包管理专项       | 软件包安装卸载     |    
|                             | 重启专项     |  冷重启、热重启、高压重启等  | 
| openEuler 24.03 LTS SP5 RC2   | 冒烟测试         |                |
|                             | 包管理专项         | baseOS/everything/epol软件包升降级                     |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | 标准镜像u盘安装 |
|                             |                 | stratovirt镜像x86虚拟机     |
|                             |                 | stratovirt镜像aarch64虚拟机  |
|                             |                 | 边缘镜像x86虚拟机                |
|                             |                 | 边缘镜像aarch64虚拟机            |
|                             | k3s部署验证      |              |
|                             | 动态库检查       |                       |
| openEuler 24.03 LTS SP5 RC3 | 冒烟测试         |                                |
|                             | 包管理专项       |   baseOS/everything/epol软件包安装卸载  |  
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | 边缘镜像x86物理机                |
|                             |                 | 边缘镜像aarch64物理机           |
|                             |                 | everything镜像PXE安装 |
|                             |                 | 虚拟机兼容性              |
|                             | 内核专项         |                          |  
|                             | 包管理专项       | baseOS/everything/epol软件包安装卸载          |
|                             | 单包             | 单包命令            |
|                             |                 | 单包服务           |
|                             | 文件系统                |            |
|                             | 网络系统                |            |
|                             | 安全专项      |   | 
|                             | 版本变化检查专项 |             |
|                             |                 | 软件包升降级变化分析         |
|                             |                 | 软件范围变化测试                |
|                             | 自编译                |                     |
| openEuler 24.03 LTS SP5 RC4 | 冒烟测试         |                                |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | stratovirt镜像x86虚拟机     |
|                             |                 | stratovirt镜像aarch64虚拟机  |
|                             |                 | 标准镜像PXE安装        |
|                             | 包管理专项         | baseOS/everything/epol软件包升降级                     |
|                             | 重启专项     |  冷重启、热重启、高压重启等  | 
| openEuler 24.03 LTS SP5 RC5 | 冒烟测试         |                                |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | 标准镜像u盘安装 |
|                             | 内核专项         |                          |  
|                             | 包管理专项       |   baseOS/everything/epol软件包安装卸载  |  
|                             | 自编译                |                     |
|                             | 单包             | 单包命令            |
|                             |                 | 单包服务           |
|                             | 文件系统                |            |
|                             | 网络系统                |            |
|                             | k3s部署验证      |              |
|                             | 安全专项      |   | 
|                             | 版本变化检查专项 |             |
| openEuler 24.03 LTS SP5 RC6     | 冒烟测试         |                                |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | everything镜像PXE安装 |
|                             |                 | 虚拟机兼容性              |
|                             | 包管理专项         | baseOS/everything/epol软件包升降级                     |
|                             | 重启专项     |  冷重启、热重启、高压重启等  | 
|                             | 动态库检查       |                       |
| openEuler 24.03 LTS SP5 RC7     |    冒烟测试   |                    |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | 边缘镜像x86物理机                |
|                             |                 | 边缘镜像aarch64物理机           |
|                             |                 | 标准镜像PXE安装        |
|                             | 内核专项         |                          |  
|                             | 包管理专项       | baseOS/everything/epol软件包安装卸载  |
|                             | 自编译                |                     |
|                             | 单包             | 单包命令            |
|                             |                 | 单包服务           |
|                             | 文件系统                |            |
|                             | 网络系统                |            |
|                             | 安全专项      |   | 
|                             | 版本变化检查专项 |             |
 openEuler 24.03 LTS SP5 RC8  |    冒烟测试   |                    |
|                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | stratovirt镜像x86虚拟机     |
|                             |                 | stratovirt镜像aarch64虚拟机  |
|                             |                 | 边缘镜像x86虚拟机                |
|                             |                 | 边缘镜像aarch64虚拟机            |
|                             |                 | everything镜像PXE安装 |
|                             | 包管理专项         | baseOS/everything/epol软件包升降级                     |
|                             | k3s部署验证      |              |
|                             | 重启专项     |  冷重启、热重启、高压重启等  | 
 openEuler 24.03 LTS SP5 RC9     |    冒烟测试   |                    |
 |                             | 安装部署         | 标准镜像x86_64物理机 |
|                             |                 | 标准镜像aarch64物理机 |
|                             |                 | 标准镜像x86_64虚拟机  |
|                             |                 | 标准镜像aarch64虚拟机  |
|                             |                 | 标准镜像PXE安装        |
|                             |                 | 标准镜像u盘安装 |
|                             |                 | 虚拟机兼容性    |
|                             | 内核专项         |                          |
|                             | 包管理专项       |   baseOS/everything/epol软件包安装卸载  |  
|                             |                 | baseOS/everything/epol软件包升降级                     |
|                             | 自编译                |                     |
|                             | 单包             | 单包命令            |
|                             |                 | 单包服务           |
|                             | 文件系统                |            |
|                             | 网络系统                |            |
|                             | 重启专项     |  冷重启、热重启、高压重启等  | 
|                             | 安全专项      |   | 
|                             | 动态库检查       |                       |
|                             | 版本变化检查专项 |             |
 openEuler 24.03 LTS SP5 release     |      |                    |
|                             | release发布件测试      |      AT                 |
|                             | 发布件sha256值校验      |                        |
|                             | SBOM文件签名      |                        |
|                             | rpm包签名      |                        |


# 7   附件

## 遗留问题列表
