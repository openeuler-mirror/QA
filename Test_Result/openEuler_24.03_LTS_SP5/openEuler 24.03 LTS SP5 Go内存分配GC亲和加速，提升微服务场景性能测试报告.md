![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订   版本 | 修改描述                                     | 作者   |
| ---------- | ----------- | -------------------------------------------- | ------ |
| 2026/12/04 | v1.0        | Go内存分配/GC亲和加速，相同业务吞吐下 CPU 开销降低 11.8%，资源效率提升 11.8% | 林涵杰 |

关键词：Go，内存分配，GC亲和

摘要：本报告针对 openEuler 24.03 LTS SP5 上 golang-1.26（go1.26.4）内存分配与 GC 亲和加速相关特性开展功能与性能测试。测试覆盖 go1.26.4 随包新增的 8 项特性（pageshift14、memequalopt、alignhotloop、fetchgroupalign、pgodevirtinline、greentea16b、greentearoute、greenteaprefetch）以及由 go1.24.6 迁移而来的 5 项继承特性（widetrie、intrinsicmatchh2、ccmp+funcalign、aggressiveprove、atomicvar）。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| GC     | Garbage Collection | 垃圾回收 |
| PGO    | Profile-Guided Optimization | 配置文件引导优化 |

# 1     特性概述

针对微服务场景下的性能特征，在内存、gc、代码对齐、代码内联等方面进行性能优化：对 go 的 greentea gc 算法进行算法和路由加速，提升 gc 运行时性能；使能 arm64 memequal 优化、热循环32B对齐、fetch group 对齐、内联后保留 PGO 去虚拟化。相关特性均以 GOEXPERIMENT 或编译/链接选项控制，默认关闭，可按需组合开启：

- 新增特性：
  - pageshift14：arm64 上启用 16 KiB runtime 页；
  - memequalopt：重构 arm64 memequal 16~127B 小尺寸比较路径；
  - alignhotloop：PGO 热循环头部 32B 对齐；
  - fetchgroupalign：按 PGO/全部循环对齐取指组；
  - pgodevirtinline：PGO 场景下的去虚化内联；
  - greentea16b：GreenTea GC 16B 标量路径特化；
  - greentearoute：标量/向量扫描内核路由；
  - greenteaprefetch：GreenTea GC span 尾部预取。
- 继承特性（由 go1.24.6 迁移）：
    - widetrie：hashtriemap 树结构调整；
    - intrinsicmatchh2：swissmap matchh2 假阳性消除；
    - ccmp：ccmp等亲和指令生成；
    - aggressiveprove：Prove优化增强；
    - atomicvar：内存屏障优化。

# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称                    | 测试起始时间 | 测试结束时间 |
| --------------------------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC6 | 2026/11/29   | 2026/12/04   |

描述特性测试的硬件环境信息

| 硬件型号    | 硬件配置信息                    | 备注     |
| ----------- | ------------------------------- | -------- |
| Kunpeng 950 | openEuler 24.03 LTS SP5(docker) | 功能测试 |
| Kunpeng 950 | openEuler 24.03 LTS SP3         | 性能测试 |

# 3     测试结论概述

## 3.1   测试整体结论

功能测试：覆盖基础编译、继承特性与新增特性功能验证、GC 正确性回归、内存比较与热循环对齐等，全部通过，未发现问题，无遗留风险，整体质量良好。

性能测试：基于 goservicebench 微服务负载对比基线与全特性优化版本，固定 QPS 120 下两版本吞吐均稳定达标，**全特性版本在相同业务吞吐下 CPU 资源开销降低 11.8%，资源效率等效提升 11.8%**，未发现降级或失败，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | -------- |
| 基础功能测试 | 源码编译 make.bash 无报错 | 测试通过 |
| 继承特性测试 | 继承特性 run.bash 全量回归 | 测试通过 |
| 功能测试 | 新增特性选项接受性与生效验证 | 测试通过 |
| 功能测试 | greentea16b 16B 标量路径特化 | 测试通过 |
| 功能测试 | greentea SVE/NEON 扫描内核 | 测试通过 |
| 功能测试 | 标量/NEON/SVE 扫描路由算法 | 测试通过 |
| 功能测试 | GC 功能正确性回归 | 测试通过 |
| 功能测试 | arm64 memequal 小尺寸重构 | 测试通过 |
| 功能测试 | 热循环 32B 对齐（PGO 场景） | 测试通过 |
| 性能测试 | DSB 微服务负载测试（基线与全特性对比） | 测试通过 |
| 资料测试 | 文档无明显错误 | 测试通过 |

## 3.2   约束说明

无。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

不涉及。

# 4 详细测试结论

## 4.1 功能测试
*开源软件：主要关注开源软件升级后的变动点，继承特性由开源软件自带用例保证（需额外关注软件包提供可执行命令、库、服务功能）*
*社区孵化软件：主要参考以下列表*

### 4.1.1 继承特性测试结论

|      | 组件/特性名称                                        |        特性质量评估        | 备注 |
| ---- | ---------------------------------------------------- | :------------------------: | ---- |
| 1    | widetrie（GOEXPERIMENT=widetrie） | <font color=green>■</font> | run.bash ALL TESTS PASSED |
| 2    | intrinsicmatchh2（GOARM64=v9.0,intrinsicmatchh2） | <font color=green>■</font> | run.bash ALL TESTS PASSED |
| 3    | ccmp（-gcflags=all=-ccmp_gen -ldflags=all=-funcalign=32） | <font color=green>■</font> | run.bash ALL TESTS PASSED；CCMP 1→189 条，函数入口对齐率 48%→89% |
| 4    | aggressiveprove（-gcflags=all=-aggressiveprove） | <font color=green>■</font> | run.bash ALL TESTS PASSED |
| 5    | atomicvar（GOEXPERIMENT=atomicvar） | <font color=green>■</font> | run.bash ALL TESTS PASSED；mallocgc 路径 DMB 7→2 |
| 6    | aggressivepatterns、aggressivedse、aggressivelooprotate、kpmemopt | N/A | 开关在本版本不存在，PR100 明确“不迁移”（相关优化已默认包含或 go1.26 路径变化后失效） |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| 1 | pageshift14（GOEXPERIMENT=pageshift14） | <font color=green>■</font> | 开关接受、生效印记与组合构建正常 |
| 2 | memequalopt（GOEXPERIMENT=memequalopt） | <font color=green>■</font> | bytes/strings/internal/bytealg 全通过，28 档边界交叉验证通过 |
| 3 | alignhotloop（GOEXPERIMENT=alignhotloop） | <font color=green>■</font> | PGO 热循环 32B 对齐可检测，输出一致 |
| 4 | fetchgroupalign（GOEXPERIMENT=fetchgroupalign） | <font color=green>■</font> | 开关接受、作用点确认 |
| 5 | pgodevirtinline（GOEXPERIMENT=pgodevirtinline） | <font color=green>■</font> | 开关接受、生效印记确认 |
| 6 | greentea16b（GOEXPERIMENT=greentea16b） | <font color=green>■</font> | 16B 快速路径触发，边界路由 46 子用例全通过 |
| 7 | greentearoute（GOEXPERIMENT=greentearoute） | <font color=green>■</font> | 标量/NEON 正确选路，多内核一致性通过 |
| 8 | greenteaprefetch（GOEXPERIMENT=greenteaprefetch） | <font color=green>■</font> | 开关接受、生效印记与 GC 回归通过 |

<font color=red>●</font>： 表示特性不稳定，风险高
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题
<font color=green>■</font>： 表示特性质量良好

### 4.1.3 功能测试明细

**（1）源码编译与继承特性回归**

- widetrie、intrinsicmatchh2、ccmp(+funcalign)、aggressiveprove、atomicvar 五项继承特性分别在独立 GOROOT 副本中执行 `src/run.bash` 全量回归，均为 `ALL TESTS PASSED`（各轮 945 行日志、同一测试集合）；默认基线同样通过。
- 生效证据：widetrie/atomicvar 工具链版本印记为 `go1.26.4-X:<exp>`；intrinsicmatchh2 通过构建标签互斥编译；ccmp 全二进制 CCMP/CCMN 指令数 1→189、funcalign=32 后函数入口 32B 对齐率 48%→89%；atomicvar 全二进制 DMB 7→2，消除点均位于 mallocgc 分配路径。

**（2）新增特性选项验证**

- 干净环境 `go env GOEXPERIMENT` 为空，8 项特性默认关闭，符合设计。
- 8 个开关逐项开启后均正确回显、构建成功且产物嵌入对应 GOEXPERIMENT 构建设置；8 开关组合构建与运行正常。

**（3）GC 与内存相关正确性**

- greentea16b：`go test -short runtime internal/runtime/gc/scan` 开关开/关均 ok；`BenchmarkScanObjectsSmall16` 在 1%/5%/10% 密度下正常运行，确认 16B 专用收集路径生效；`greentea16b,greentearoute` 组合下 `TestSelectSpanScan` 46 个子用例全部 PASS。
- greentea 扫描范围说明：本版本 arm64 向量化扫描内核为 NEON（不存在 zld1/zst1/ptrue 等 SVE 扫描内核），SVE 能力落在汇编器/后端指令编码层；SVE 指令汇编与硬件执行正确性验证通过，NEON 扫描内核 size 8~512B × density 10%/50%/100% 全部 PASS。
- greentearoute：能力检测与选路实现正确，覆盖低密度选标量、达到密度选 NEON、满密度必选 NEON、8B 不路由、512B 超范围等边界；各组合（含 pageshift14、greentea16b 三组合）均 ok。
- GC 全量回归：基线及 greentea 三特性组合下 runtime、internal/runtime/gc、internal/runtime/gc/scan 均通过（TestMkmalloc 原因为容器无法访问 proxy.golang.org，属网络环境问题，切换 GOPROXY 后两版均通过）；自研 mark-heavy 压力程序两版本输出逐位一致，无漏标/误标、无崩溃卡死。
- memequalopt：28 个尺寸档 × 每档 200 轮“等值必须相等/单字节翻转必须不等”交叉验证通过；反汇编确认新增 `CMP $33` 分支及 16~32B 精细比较路径，二进制 text 段 +249B。
- alignhotloop：采集 CPU profile 后带 `-pgo` 运行 sort、encoding/json 测试均 ok；编译器日志显示 symMerge/rotate/partition/Search 等热函数实际执行 32B 对齐，反汇编确认 NOP 填充与指令数变化。

## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

采用 goservicebench 微服务负载对比基线（baseline）与全特性优化版本（allfeat）。两版本均使用 go version go1.26.4 linux/arm64 构建，测试负载、副本数、绑核、镜像、主机和 pprof 设置一致；wrk2 固定到达率 -R 120，每用例执行 5 轮并剔除首轮，共分析 2 个 DSB 结果，全部 `passed`（降级 0、失败 0），两轮 CV 均为 0.00%。

**优化配置**

| 用例 | 优化配置 | 运行环境 |
| ---- | -------- | -------- |
| baseline（基线） | 无 | GOMAXPROCS=48，GOGC=off，GOMEMLIMIT=48GiB |
| allfeat（全特性） | GOEXPERIMENT=pageshift14,alignhotloop,fetchgroupalign,pgodevirtinline,memequalopt,greentea16b,greentearoute,greenteaprefetch；-ldflags=all=-funcalign=32；PGO=true | GOMAXPROCS=48，GOGC=off，GOMEMLIMIT=48GiB |

**测试配置与绑核**

| 用例 | wrk 参数 | Server1 | Server2/Proxy | wrk | k3s |
| ---- | -------- | ------- | ------------- | --- | --- |
| 基线/全特性 | t=6, c=60, d=30s, runs=5, qps=120 | 独占绑核 | 独占绑核 | 独占绑核 | 独占绑核 |

**性能结果**

| 指标 | 基线（baseline） | 全特性（allfeat） | 变化 |
| ---- | ---------------------- | --------------------- | ---- |
| 平均 RPS（剔除首轮） | 119.795 | 119.788 | 吞吐保持稳定 |
| CPU 核使用率 | 1525.82 | 1345.90 | CPU 开销降低 11.8%                   |

**结果说明**

1. 测试采用 wrk2 固定到达率 120 QPS，两版本均能稳定达到目标吞吐且 CV 为 0.00%，因此性能收益主要体现在完成相同业务吞吐所需的 CPU 资源下降。
2. 全特性版本 Server1 CPU 平均核占用由 1525.82% 降至 1345.90%，减少 179.92 个百分点，降幅 11.8%。
3. 基线负载与全特性负载在绑核、副本数、镜像、主机及 pprof 设置上完全一致，结果可比；未发现结构化降级或失败记录。

**结论**：反馈优化后，在 goservicebench 微服务负载固定 QPS 120 场景下，全特性优化版本吞吐保持稳定，Server1 CPU 平均核占用降低 11.8%，即在相同业务吞吐下单位请求 CPU 开销下降 11.8%，**资源效率等效提升 11.8%**，优化对基线取得明确的性能收益。

### 4.3.2 可靠性/韧性测试结论

不涉及。

### 4.3.3 安全测试结论

不涉及。

## 4.4 资料测试结论
| 测试类型 | 测试内容     | 文档链接                                             | 测试结论   |
| -------- | ------------ | ---------------------------------------------------- | ---------- |
| 文档测试 | 外部文档测试 | https://gitcode.com/openeuler/compiler-docs/pull/121 | 未发现问题 |

## 4.5 其他测试结论

无。

# 5     测试执行

## 5.1   测试执行统计数据

*本节内容根据测试用例及实际执行情况进行特性整体测试的统计，可根据第二章的测试轮次分开进行统计说明。*

| 版本名称                    | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --------------------------- | ---------- | ------------ | ------------ |
| openEuler 24.03 LTS SP5 RC6 | 54         | 成功         | 0            |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

后续测试需要关注点(可选)

# 6     附件

*此处可粘贴各类专项测试数据或报告*