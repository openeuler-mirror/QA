![openEuler](https://gitcode.com/openeuler/QA/raw/master/images/openEuler.png)

# openEuler 24.03 LTS SP5 兼容 oGMemory 记忆系统特性测试报告

版权所有 © 2026  openEuler社区

您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

**修订记录**

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026-12-20 | v1.0 | 无 | 林强 |

**关键词：** openEuler、openGauss、oGMemory、OpenClaw、记忆关系网络、混合检索、上下文缓存、LoCoMo

**摘要：** 在 openEuler 24.03 LTS SP5 环境下，两组分别完成 1,540 道长期记忆问答的评分。集成 oGMemory 的 B 组比原生 A 组多答对 143 题，原始准确率从 81.10% 升至 90.39%，已记录的问答阶段 Token 减少 81.82%。

**缩略语清单**

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| LoCoMo | Long-Term Conversational Memory | 长期对话记忆评测数据集 |
| QA | Question Answering | 问答 |
| LLM | Large Language Model | 大语言模型 |
| MCP | Model Context Protocol | 模型上下文协议 |
| KV | Key / Value | 注意力计算中的键和值 |
# 1 特性概述

oGMemory 将历史对话提取为可持久化的记忆。回答问题时，系统结合向量语义检索、BM25 关键词检索与关系网络扩展候选记忆，再按上下文预算组装模型输入。对较大的工具返回结果，系统支持保存原文、返回摘要与引用，并按索引检索或读取原文。

# 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| OpenClaw `2026.6.9` | 2026-12-18 | 2026-12-18 |
| oGMemory `64dd0bbe` | 2026-12-19 | 2026-12-20 |

**硬件环境信息**

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| 鲲鹏服务器 | 256 个逻辑 CPU，1 TiB 内存（32 条 × 32 GiB，标称速率 5600 MT/s，配置速率 4400 MT/s） |  |

**软件环境信息**

| 环境项 | 实际配置 |
| --- | --- |
| 测试操作系统 | openEuler 24.03 LTS SP5 |
| Agent | OpenClaw `2026.6.9` |
| 记忆服务 | oGMemory `64dd0bbe`、openGauss |
| 评测框架 | openGauss-MemoryWorkload `a2f479a7` |
| 模型 | 问答和判分使用 `deepseek-v4.1-flash-1214`；B 组记忆抽取使用同一模型；BGE-M3，1,024 维 |
| 数据 | LoCoMo，10 个独立对话样本，272 段历史会话，类别 1～4 共 1,540 题，排除类别 5 |

**分组与执行方法**

1. A 组使用 `memory_mode=memcore`，将历史记忆写入工作区文件，通过原生索引及 `memory_search`、`memory_get` 访问。按样本隔离状态目录和网关，最多 4 个样本并发。
2. B 组设置 `memory.extraction.mode=eager`、`dual_pass_enabled=false`，启用 BGE-M3 与 openGauss 原生 BM25 混合检索、SQL 图谱扩展和补充。图谱 `expand_top_k=5`、`expand_limit=3`、`edge_similarity_threshold=0.35`。启用工具结果外置、首次精简、Cache Delay 和输出过滤。
3. 按样本注入历史会话，执行问答与模型判分，按官方记录汇总正确题数和 Token。

# 3 测试结论概述

## 3.1 测试整体结论

**B 组多答对 143 题，原始准确率提高 9.29 个百分点，QA Token 减少 233,520,077。** 10 个样本的答对题数均高于 A 组，问答阶段的 Token 用量均低于 A 组。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 完成原生记忆写入、检索与问答流程 |
| 功能测试 | 新增特性测试 | 启用混合检索及图谱配置，完成 Eager 模式问答评测 |
| 兼容性测试 | openEuler 24.03 LTS SP5 | 已完成部署和问答测试 |
| DFX 专项测试 | 性能测试 | B 组原始准确率提高 9.29 个百分点，问答阶段 Token 用量减少 81.82% |
| DFX 专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX 专项测试 | 安全测试 | 不涉及 |
| 资料测试 | oGMemory 官方资料核对 | 已核对记忆关系网络、混合检索、上下文缓存优化及工具结果按需重载的配置与使用说明，详见第 4.4 节 |
| 其他测试 | 数据完整性 | 两组各 1,540 题均有评分，按全部题目统计 |

## 3.2 约束说明

1. 两组使用相同数据集和模型标识，执行器、提示词路径、记忆访问方式及工具权限有所不同。结果反映两套方案在本轮测试中的整体差异。
2. 两组统一比较包含缓存读取的 QA Token。B 组另列历史注入和记忆侧 LLM 用量，不计入 Judge 和 Embedding 用量。

## 3.3 遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

本节仅统计本报告中已登记并确认的产品遗留问题。

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | --- | --- | --- | --- | --- | --- |
| 无 | - | 无遗留问题 | - | - | - | - |

### 3.3.2 问题统计

| 统计项 | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| --- | --- | --- | --- | --- | --- |
| 数目 | 0 | 0 | 0 | 0 | 0 |
| 百分比 | 0% | 0% | 0% | 0% | 0% |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | :---: | --- |
| 1 | OpenClaw MemoryCore 原生问答流程 | <font color=green>■</font> |  |
| 2 | LoCoMo 评分记录完整性 | <font color=green>■</font> |  |

<font color=red>●</font>： 表示特性不稳定，风险高  
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题  
<font color=green>■</font>： 表示特性质量良好

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | :---: | --- |
| 1 | oGMemory 记忆抽取及提交 | <font color=green>■</font> |  |
| 2 | 混合检索与记忆召回 | <font color=green>■</font> |  |
| 3 | 上下文组装与缓存优化（含 MCP/Sub Agent 中间结果缓存、基于引用或索引的重载） | <font color=green>■</font> |  |

<font color=red>●</font>： 表示特性不稳定，风险高  
<font color=blue>▲</font>： 表示特性基本可用，遗留少量问题  
<font color=green>■</font>： 表示特性质量良好

## 4.2 兼容性测试结论

在 openEuler 24.03 LTS SP5 环境下，OpenClaw 通过插件接入 oGMemory，使用 openGauss 存储记忆，完成历史会话写入、记忆检索和问答测试。

## 4.3 DFX 专项测试结论

### 4.3.1 性能测试结论

两组均使用 DeepSeek 和 BGE-M3，在相同的 10 个 LoCoMo 样本上完成 1,540 道问答。以 A 组为基线，比较集成 oGMemory 前后的问答准确率和 QA Token 用量。

- **A 组（基线组）：** OpenClaw 使用原生 MemoryCore 写入和检索历史记忆，不接入 oGMemory。
- **B 组（实验组）：** OpenClaw 接入 oGMemory，采用 Eager 记忆抽取，启用向量与 BM25 混合检索、SQL 动态图谱及上下文缓存优化。

| 测试指标 | A 组：原生 OpenClaw | B 组：OpenClaw + oGMemory | B 组相对 A 组的变化 |
| --- | ---: | ---: | --- |
| 答对题数 / 总题数 | 1,249 / 1,540 | 1,392 / 1,540 | 多答对 143 题 |
| 原始准确率 | 81.10% | 90.39% | 提高 9.29 个百分点 |
| QA Token 总量（含缓存读取） | 285,394,226 | 51,874,149 | 减少 81.82% |
| 每题平均 QA Token | 185,321 | 33,685 | 平均每题减少约 151,636 Token |
| 其中：缓存读取 Token | 182,712,576 | 5,384,192 | 减少 177,328,384 Token |
| 其中：输出 Token | 1,953,486 | 361,908 | 减少 1,591,578 Token |

**按题型分解**

| LoCoMo 类别 | 题数 | A 答对 | B 答对 | 净增答对 |
| --- | ---: | ---: | ---: | ---: |
| 1 多跳推理 | 282 | 193 | 244 | 51 |
| 2 时间推理 | 321 | 270 | 275 | 5 |
| 3 开放域 | 96 | 61 | 71 | 10 |
| 4 单跳问答 | 841 | 725 | 802 | 77 |
| 合计 | 1,540 | 1,249 | 1,392 | 143 |

### 4.3.2 可靠性/韧性测试结论

不涉及。

### 4.3.3 安全测试结论

不涉及。

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 资料测试 | [https://gitcode.com/opengauss/oGMemory/merge_requests/328](https://gitcode.com/opengauss/oGMemory/merge_requests/328) | 通过 |
| 资料测试 | [https://gitcode.com/opengauss/oGMemory/merge_requests/327](https://gitcode.com/opengauss/oGMemory/merge_requests/327) | 通过 |
| 资料测试 | [https://gitcode.com/opengauss/oGMemory/merge_requests/513](https://gitcode.com/opengauss/oGMemory/merge_requests/513) | 通过 |
| 资料测试 | [https://gitcode.com/opengauss/oGMemory/merge_requests/486](https://gitcode.com/opengauss/oGMemory/merge_requests/486) | 通过 |

# 5 测试执行

## 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | ---: | --- | ---: |
| openEuler-24.03-LTS-SP5 | 1,540 | 成功 | 0 |

# 6 附件

## 6.1 各样本原始成绩和 QA Token

| 序号 | 样本 | 题数 | A 答对 | B 答对 | A QA Token | B QA Token |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 0 | conv-26 | 152 | 118 | 143 | 20,546,282 | 5,404,672 |
| 1 | conv-30 | 81 | 65 | 74 | 16,978,134 | 3,009,358 |
| 2 | conv-41 | 152 | 126 | 146 | 21,714,056 | 4,394,769 |
| 3 | conv-42 | 199 | 165 | 171 | 48,130,045 | 6,828,981 |
| 4 | conv-43 | 178 | 139 | 156 | 30,170,477 | 5,770,831 |
| 5 | conv-44 | 123 | 101 | 106 | 26,198,415 | 4,146,676 |
| 6 | conv-47 | 150 | 125 | 142 | 25,584,619 | 5,441,143 |
| 7 | conv-48 | 191 | 155 | 169 | 44,249,523 | 6,503,124 |
| 8 | conv-49 | 156 | 126 | 143 | 23,360,090 | 4,483,672 |
| 9 | conv-50 | 158 | 129 | 142 | 28,462,585 | 5,890,923 |
| 合计 | 10 个样本 | 1,540 | 1,249 | 1,392 | 285,394,226 | 51,874,149 |

## 6.2 oGMemory 关联 PR

https://gitcode.com/opengauss/oGMemory/merge_requests/314

https://gitcode.com/opengauss/oGMemory/merge_requests/122

https://gitcode.com/opengauss/oGMemory/merge_requests/156

https://gitcode.com/opengauss/oGMemory/merge_requests/163

https://gitcode.com/opengauss/oGMemory/merge_requests/165

https://gitcode.com/opengauss/oGMemory/merge_requests/166

https://gitcode.com/opengauss/oGMemory/merge_requests/328

https://gitcode.com/opengauss/oGMemory/merge_requests/327

https://gitcode.com/opengauss/oGMemory/merge_requests/513

https://gitcode.com/opengauss/oGMemory/merge_requests/486