![avatar](../../images/openEuler.png)


版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称"CC BY-SA 4.0")的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| ---- | ----------- | -------- | ---- |
| 2026/12/5 | v1.0 | CIS适配OpenSCAP扫描工具安全配置基线 | 方华 |


关键词： CIS、OpenSCAP、安全配置基线、scap-security-guide

摘要：本文档为openEuler 24.03 LTS SP5版本CIS适配OpenSCAP扫描工具安全配置基线的测试报告，覆盖安全基线扫描、自动化加固、手动加固及openscap复检验收场景共3轮测试的执行情况与结论。


缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| ------ | -------- | -------- |
| CIS | Center for Internet Security | 互联网安全中心 |
| SSG | SCAP Security Guide | SCAP安全指南 |
| XCCDF | Extensible Configuration Checklist Description Format | 可扩展配置检查清单描述格式 |

# 1     特性概述

CIS适配OpenSCAP扫描工具安全配置基线：提供的安全检查脚本与安全加固脚本支持OpenSCAP工具，无法自动化执行的检查项与加固项提供人工检查与加固指导；执行自动化加固并按照人工指导完成加固后，通过OpenSCAP扫描复检，检查失败项与告警项清零。


# 2     特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| -------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5（内核 Linux openEuler 6.6.0-184.0.0.166.oe2403sp5.aarch64 / x86_64） | 2026.11.26 | 2026.11.26 |
| openEuler-24.03-LTS-SP5（内核 Linux openEuler 6.6.0-184.0.0.166.oe2403sp5.aarch64 / x86_64） | 2026.11.28 | 2026.11.28 |
| openEuler-24.03-LTS-SP5（内核 Linux openEuler 6.6.0-184.0.0.166.oe2403sp5.aarch64 / x86_64） | 2026.12.1 | 2026.12.1 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| -------- | ------------ | ---- |
| 通用环境 | ARM64 和 X86_64 通用硬件配置 | 不涉及特殊硬件配置 |

软件配置：

| 类型 | 软件名称 | 软件版本 | 开源/闭源 | 仓库地址 |
| ---- | -------- | -------- | --------- | -------- |
| 开源 | OpenSCAP | openscap-1.3.16-1.oe2403sp5.x86_64 / openscap-1.3.16-1.oe2403sp5.aarch64 | 开源 | https://atomgit.com/src-openeuler/openscap?source_module=search_project |
| 开源 | scap-security-guide | scap-security-guide-0.1.68-13.oe2403sp5.noarch | 开源 | https://atomgit.com/src-openeuler/scap-security-guide |

# 3     测试结论概述

## 3.1   测试整体结论

CIS适配OpenSCAP扫描工具安全配置需求共计完成3轮测试，每轮测试均执行1个验证用例，覆盖基线扫描+自动化加固+手动加固+验收场景openscap复检全部测试，共计发现4个问题均已解决并回归验证，无遗留风险，整体质量良好。测试执行率100%，测试通过率100%。

| 测试活动 | 测试子项 | 活动评价 |
| ------- | -------- | ------- |
| 功能测试 | 继承特性测试 | 不涉及 |
| 功能测试 | 新增特性测试 | 不涉及 |
| 兼容性测试 | 不涉及 | 不涉及 |
| DFX专项测试 | 性能测试 | 不涉及 |
| DFX专项测试 | 可靠性/韧性测试 | 不涉及 |
| DFX专项测试 | 安全测试 | 通过：安全性用例1条，覆盖基线扫描、自动化加固、手动加固、openscap复检4个场景，全部Pass，执行率100%，通过率100% |
| 资料测试 | 不涉及 | 不涉及 |
| 其他测试 | 不涉及 | 不涉及 |

## 3.2   约束说明

1. 不涉及。

## 3.3   遗留问题分析

### 3.3.1 遗留问题影响以及规避措施

无遗留问题，测试发现的问题均已解决并回归验证通过。

### 3.3.2 问题统计

|        | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| ------ | -------- | ---- | ---- | ---- | ------ |
| 数目   | 4        | 1    | 3    | 0    | 0      |
| 百分比 | 100%     | 25%  | 75%  | 0    | 0      |

问题列表：

| 序号 | Issue链接 | 问题描述 | 问题优先级 | 当前状态 |
| --- | ------- | ------ | ------- | ------- |
| 1 | https://atomgit.com/src-openeuler/scap-security-guide/issues/48 | ARM场景下，根据手动加固指导执行到第25个加固项之后，重启虚机，虚机无法正常拉起 | 严重 | 问题解决关闭 |
| 2 | https://atomgit.com/src-openeuler/scap-security-guide/issues/49 | X86场景下，自动化加固+手动加固完成后，重新使用openscap复检，存在不满足的失败项，需修复 | 主要 | 问题解决关闭 |
| 3 | https://atomgit.com/src-openeuler/scap-security-guide/issues/47 | 执行自动化加固，并通过手动加固指导进行加固后，重新执行openscap自动化加固复检，存在1条不满足的fail项 | 主要 | 问题解决关闭 |
| 4 | https://atomgit.com/src-openeuler/scap-security-guide/issues/46 | 安全基线扫描后，存在error检查项，且scap-security-guide缺少手动加固指导，无法区分自动化加固失败项和需要手动加固项 | 主要 | 问题解决关闭 |

# 4 详细测试结论

## 4.1 功能测试

### 4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| - | 不涉及 | - | - |

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | ----------- | :--------: | --- |
| - | 不涉及 | - | - |


## 4.2 兼容性测试结论

不涉及。

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| 指标大项 | 指标小项 | 指标值 | 测试结论 |
| ------- | ------- | ------ | ------- |
| - | 不涉及 | - | - |

### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| - | 不涉及 | - |

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 安全基线扫描 | 使用openscap执行安全检查命令：oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_standard --results scan_results.xml --report scan_report.html /usr/share/xml/scap/ssg/content/ssg-openeuler2403-ds.xml | Pass（<font color=green>■</font>） |
| 自动化加固 | 对支持自动化加固的检查项进行自动加固，加固命令：oscap xccdf eval --remediate --profile xccdf_org.ssgproject.content_profile_standard --report scan_report.html --results scan_results.xml /usr/share/xml/scap/ssg/content/ssg-openeuler2403-ds.xml | Pass（<font color=green>■</font>） |
| 手动加固 | 对于无法通过脚本自动加固的检查项，按照配套的手工加固指导完成加固。手工加固文档在scap-security-guide检查/加固脚本仓库和security-configuration-benchmark仓库维护 | Pass（<font color=green>■</font>） |
| 复检验收 | 完成全部加固操作后，再次使用openscap执行安全检查命令，验证安全配置基线加固效果，检查失败项与告警项清零 | Pass（<font color=green>■</font>） |

## 4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| 安全基线加固指南 | 根据安全基线加固指南进行手动加固验证，加固指南链接：https://gitcode.com/openeuler/security-configuration-benchmark/blob/master/openEuler%E5%AE%89%E5%85%A8%E5%9F%BA%E7%BA%BF%E5%8A%A0%E5%9B%BA%E6%8C%87%E5%8D%97.md | Pass（<font color=green>■</font>） |

## 4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| ------- | ------- | -------- |
| - | 不涉及 | - |

# 5     测试执行

## 5.1   测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| -------- | ---------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5（第1轮，2026.11.26） | 1 | Pass 0 / Failed 1 / Blocked 0，执行率100%，通过率0% | 2 |
| openEuler-24.03-LTS-SP5（第2轮，2026.11.28） | 1 | Pass 0 / Failed 1 / Blocked 0，执行率100%，通过率0% | 2 |
| openEuler-24.03-LTS-SP5（第3轮，2026.12.1） | 1 | Pass 1 / Failed 0 / Blocked 0，执行率100%，通过率100% | 0 |
| 合计 | 1（每轮执行同一验证用例，共3轮） | 总用例数1，实测用例数1，Passed 1，Failed 0，Blocked 0 | 4 |

*数据项说明：*

*测试用例数－－到本测试活动结束时，所有可用测试用例数；*

*发现问题单数－－本测试活动总共发现的问题单数。*

## 5.2   后续测试建议

当前特性在openEuler社区代码仓 (https://atomgit.com/src-openeuler/scap-security-guide) ，均为规则类配置文件代码。建议后续版本持续关注CIS基线规则更新及扫描工具版本升级后的适配验证。

# 6     附件

不涉及
