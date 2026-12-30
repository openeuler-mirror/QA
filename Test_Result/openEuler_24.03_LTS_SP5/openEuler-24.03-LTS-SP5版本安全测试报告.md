# openEuler-24.03-LTS-SP5版本安全测试报告

![avatar](assets/openEuler-20260609100205-ipymvnz.png)

版权所有 © 2023 openEuler社区  
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期       | 修订版本 | 修改描述                                              | 作者      |
| ---------- | -------- | ----------------------------------------------------- | --------- |
| 2026/12/07 | v1       | openEuler-24.03-LTS-SP5 版本安全测试初版              | SPYFAMILY |
| 2026/12/22 | v2       | openEuler-24.03-LTS-SP5 版本安全测试-遗留问题闭环更新 | SPYFAMILY |

关键词： 版本安全测试 安全扫描 合规检查

摘要：本文根据 [openEuelr社区安全保障策略总纲--发布件安全保障要求](https://atomgit.com/openeuler/security-committee/blob/master/security-strategy-overview.md#9-%E5%8F%91%E5%B8%83%E5%AE%89%E5%85%A8%E4%BF%9D%E9%9A%9C%E8%A6%81%E6%B1%82) 、[版本发布网络安全质量要求](https://atomgit.com/openeuler/security-committee/blob/master/docs/zh/developer-guide/SecureRelease.md) 要求的版本安全测试项目进行相关测试。记录 openEuler-24.03-LTS-SP5 版本安全测试的相关安全测试数据及安全测试结果分析。

缩略语清单：

| 缩略语 | 英文全名                            | 中文解释       |
| ------ | ----------------------------------- | -------------- |
| TM     | Threat Modeling                     | 威胁建模       |
| LTS    | Long time support                   | 长时间维护     |
| OS     | Operation System                    | 操作系统       |
| CVE    | ommon Vulnerabilities and Exposures | 公共漏洞和暴露 |

# 1 安全测试概述

根据 [openEuelr社区安全保障策略总纲--发布件安全保障要求](https://atomgit.com/openeuler/security-committee/blob/master/security-strategy-overview.md#9-%E5%8F%91%E5%B8%83%E5%AE%89%E5%85%A8%E4%BF%9D%E9%9A%9C%E8%A6%81%E6%B1%82) 、[版本发布网络安全质量要求](https://atomgit.com/openeuler/security-committee/blob/master/docs/zh/developer-guide/SecureRelease.md) 要求的版本安全测试项目进行相关测试。

# 2 安全测试信息

## 2.1 安全测试轮次

| 版本名称                      | 测试起始时间 | 测试结束时间 |
| ----------------------------- | ------------ | ------------ |
| openEuler-24.03-LTS-SP5 (RC1) | 2026/10/23   | 2026/10/29   |
| openEuler-24.03-LTS-SP5 (RC4) | 2026/11/13   | 2026/11/19   |
| openEuler-24.03-LTS-SP5 (RC6) | 2026/11/27   | 2026/12/3    |
| openEuler-24.03-LTS-SP5 (RC7) | 2026/12/04   | 2026/12/10   |
| openEuler-24.03-LTS-SP5 (RC9) | 2026/12/18   | 2026/12/24   |



## 2.2 版本安全测试项目

| 版本安全测试项目    | 测试范围                               | 工具                       |
| ------------------- | -------------------------------------- | -------------------------- |
| 病毒扫描            | Everything(包含BaseOS) + EPOL          | openlibing病毒扫描工具     |
| 漏洞扫描            | BaseOS                                 | openlibing漏洞感知系统     |
| 安全编译选项扫描    | BaseOS                                 | openlibing二进制扫描工具   |
| 安全测试基线用例    | Everything(包含BaseOS) + EPOL          | openscap、mugen            |
| 安全片段引用扫描    | openEuler社区孵化软件                  | openlibing开源合规扫描工具 |
| 开源合规License检查 | Everything(包含BaseOS) + EPOL          | openEuler 貂蝉License检查  |
| 软件包签名检查      | Everything(包含BaseOS) + EPOL + SOURCE | rpm签名校验                |
| ISO签名及SBOM检查   | ISO镜像                                | sbom解析工具               |

# 3 测试结论概述

openEuler-24.03-LTS-SP5 版本安全测试已完成【2.2-版本安全测试项目】的所有安全测试。所有项目均已完成分析和评估，遗留问题均已闭环，无风险。

## 3.1 遗留问题

| 遗留问题                 | 预计闭环时间 | 实际闭环时间 | 闭环状态 |
| ------------------------ | ------------ | ------------ | -------- |
| 致命及高危漏洞80个修复   | 2026/12/17   | 2026/12/21   | 已闭环   |
| 开源片段引用合规风险处理 | 2026/12/17   | 2026/12/15   | 已闭环   |

# 4 版本安全测试详细结果

## 4.1 病毒扫描

测试内容：使用openlibing平台病毒扫描工具，对aarch64、x86_64架构的Everything(包含BaseOS)、EPOL所提供软件包、源码包进行病毒扫描。

测试结果：共计扫描53870个rpm包，未有病毒告警，无风险。

| 软件包范围              | 架构       | 扫描软件包数量 | 病毒总量 | 已修复 | 待办中 | 已挂起 |
| ----------------------- | ---------- | -------------- | -------- | ------ | ------ | ------ |
| Everything (包含BaseOS) | aarch64    | 19204          | 0        | 0      | 0      | 0      |
| Everything (包含BaseOS) | x86_64     | 19233          | 0        | 0      | 0      | 0      |
| EPOL                    | aarch64    | 4591           | 0        | 0      | 0      | 0      |
| EPOL                    | x86_64     | 4560           | 0        | 0      | 0      | 0      |
| SOURCE                  | Everything | 4947           | 0        | 0      | 0      | 0      |
| SOURCE                  | EPOL       | 1335           | 0        | 0      | 0      | 0      |

## 4.2 漏洞扫描

测试内容：使用openlibing平台漏洞感知平台对BaseOS范围软件包进行评估。

测试结果：根据版本发布节奏，版本PR合入截止时间为 2026/12/17。CVE统计时间：2024/01/01 ~ 2026/12/10，统计范围：24.03-LTS-SPx版本，后续新增CVE在update版本修复。已挂起漏洞均为 暂无解决方案或补丁，软件包维护者已确认复核，清单另附。

| 已拒绝漏洞总数 | 有效漏洞总数 | 已修复 | 修复率 | 已挂起 | 待处理 |
| -------------- | ------------ | ------ | ------ | ------ | ------ |
| 2981           | 27119        | 26595  | 98 %   | 167    | 357    |

> [!NOTE] ✏️ 漏洞状态说明
> 已拒绝漏洞：由软件包维护者判断该CVE不属于该软件包，并评论分析相关理由，并经由commiter确认并手动拒绝CVE。
>
> 有效漏洞数：社区除去已拒绝CVE外，软件包维护者判定与软件包相关的CVE
>
> 已修复漏洞：有效漏洞内，包含软件包维护者分析软件包不受该CVE影响；已合入修复PR，正常修复的CVE
>
> 已挂起漏洞：有效漏洞内，经软件包维护者分析，当前CVE上游社区暂无解决方案或补丁
>
> 待处理漏洞：有效漏洞内，待修复、待分析的CVE
>

> [!IMPORTANT] ❗ 特别说明
> 内核存在较多仅分支源码受CVE影响的情况，实际社区构建时相关CONFIG未打开，发布二进制不受影响，均计入已修复状态。
>
> 内核修复数据为内核主线实际合入数据，与 issue 状态数据（所有版本数据）存在差异为正常现象。

## 4.3 安全编译扫描

测试说明：使用openlibing平台二进制扫描工具，对aarch64、x86_64架构的BaseOS所提供软件包进行安全编译选项（包括BIND_NOW、  NX、PIE、RELRO、SP、NO Rpath/Runpath、Strip）扫描。

测试结果：共计扫描5000个rpm包，总计问题数0个，无风险。

| 架构    | 扫描软件包数量 | 问题总量 | 已修复 | 待办中 | 已挂起 |
| ------- | -------------- | -------- | ------ | ------ | ------ |
| aarch64 | 2494           | 0        | 0      | 0      | 0      |
| x86_64  | 2506           | 0        | 0      | 0      | 0      |

## 4.4 安全测试基线用例

测试说明：使用openscap(测试基线要求项)、mugen对标准镜像进行用例测试。覆盖初始部署、安全访问、运行服务、日志审计等方面。

测试结果：在aarch64与x86_64上分别测试345个用例，失败项均符合【[openEuler安全配置基线](https://gitee.com/openeuler/security-committee/blob/master/sub-projects/secure-configuration-benchmark/release/openEuler%E5%AE%89%E5%85%A8%E9%85%8D%E7%BD%AE%E5%9F%BA%E7%BA%BF.md)】的openEuler发行版本说明，无遗留问题无风险。

### 4.4.1 openscap测试结果

注：存在fail和notchecked项，均已通过手工检查，未通过检查项可参照 【[openEuler安全配置基线](https://gitee.com/openeuler/security-committee/blob/master/sub-projects/secure-configuration-benchmark/release/openEuler%E5%AE%89%E5%85%A8%E9%85%8D%E7%BD%AE%E5%9F%BA%E7%BA%BF.md)】对应检查项的openEuler发行版本说明

| 镜像架构 | 用例数 | 问题总数 | 已修复 | 待办中 | 已挂起 |
| -------- | ------ | -------- | ------ | ------ | ------ |
| aarch64  | 225    | 0        | 0      | 0      | 0      |
| x86_64   | 225    | 0        | 0      | 0      | 0      |

### 4.4.2 mugen测试结果

| 镜像架构 | 测试套         | 用例数 | 问题总数 | 已修复 | 待办中 | 已挂起 |
| -------- | -------------- | ------ | -------- | ------ | ------ | ------ |
| aarch64  | security_guide | 49     | 0        | 0      | 0      | 0      |
| aarch64  | security_test  | 71     | 0        | 0      | 0      | 0      |
| x86_64   | security_guide | 49     | 0        | 0      | 0      | 0      |
| x86_64   | security_test  | 71     | 0        | 0      | 0      | 0      |

## 4.5 开源片段引用扫描

测试说明：对openEuler社区孵化软件包仓库使用openlibing平台开源合规扫描工具进行扫描

测试结果：共计扫描仓库120个。清退未进入版本构建软件包、上游仓库切换至其余开源社区等 32 个，新增识别 32 个。已完成问题分析和修复。

| 序号 | 代码仓                      | 风险数 | 待处理风险数 |
| ---- | --------------------------- | ------ | ------------ |
| 1    | A-FOT                       | 2      | 0            |
| 2    | AI4C                        | 117    | 0            |
| 3    | ANNC                        | 31     | 0            |
| 4    | aops-apollo                 | 0      | 0            |
| 5    | aops-ceres                  | 1      | 0            |
| 6    | aops-diana                  | 7      | 0            |
| 7    | aops-hermes                 | 2      | 0            |
| 8    | aops-vulcanus               | 0      | 0            |
| 9    | aops-zeus                   | 0      | 0            |
| 10   | astream                     | 0      | 0            |
| 11   | A-Tune                      | 0      | 0            |
| 12   | A-Tune-BPF-Collection       | 0      | 0            |
| 13   | A-Tune-Collector            | 0      | 0            |
| 14   | BiSheng-Autotuner           | 2      | 0            |
| 15   | bishengjdk-11               | 31269  | 0            |
| 16   | bishengjdk-17               | 37829  | 0            |
| 17   | bishengjdk-21               | 39178  | 0            |
| 18   | bishengjdk-25               | 32767  | 0            |
| 19   | bishengjdk-8                | 31375  | 0            |
| 20   | ccb                         | 12     | 0            |
| 21   | clibcni                     | 0      | 0            |
| 22   | devstation-config           | 0      | 0            |
| 23   | dim                         | 0      | 0            |
| 24   | dim_tools                   | 1      | 0            |
| 25   | dpdk                        | 0      | 0            |
| 26   | dpu-utilities               | 7      | 0            |
| 27   | eagle                       | 0      | 0            |
| 28   | etmem                       | 0      | 0            |
| 29   | euler-copilot-framework     | 4      | 0            |
| 30   | euler-copilot-rag           | 13     | 0            |
| 31   | euler-copilot-shell         | 54     | 0            |
| 32   | euler-copilot-web           | 3      | 0            |
| 33   | euler-copilot-witchaind-web | 0      | 0            |
| 34   | fastblock                   | 8      | 0            |
| 35   | ft_surface                  | 12     | 0            |
| 36   | gala-anteater               | 7      | 0            |
| 37   | gala-gopher                 | 0      | 0            |
| 38   | gala-ragdoll                | 0      | 0            |
| 39   | gala-spider                 | 1      | 0            |
| 40   | gazelle                     | 4      | 0            |
| 41   | global-trust-authority      | 13     | 0            |
| 42   | ham                         | 0      | 0            |
| 43   | heolleo                     | 66     | 0            |
| 44   | hikptool                    | 12     | 0            |
| 45   | hsak                        | 0      | 0            |
| 46   | isula-build                 | 902    | 0            |
| 47   | iSulad                      | 5      | 0            |
| 48   | isula-rust-extensions       | 17     | 0            |
| 49   | itrustee_client             | 6      | 0            |
| 50   | itrustee_sdk                | 0      | 0            |
| 51   | knet                        | 0      | 0            |
| 52   | krun                        | 3      | 0            |
| 53   | KubeOS                      | 0      | 0            |
| 54   | kunpengsecl                 | 244    | 0            |
| 55   | lcr                         | 2      | 0            |
| 56   | libboundscheck              | 2      | 0            |
| 57   | libcdma                     | 2      | 0            |
| 58   | libgmem                     | 0      | 0            |
| 59   | lib-shim-v2                 | 35     | 0            |
| 60   | libummu                     | 1      | 0            |
| 61   | libvirt                     | 255    | 0            |
| 62   | llvm-project                | 93160  | 0            |
| 63   | lxcfs-tools                 | 2      | 0            |
| 64   | memlinkd                    | 0      | 0            |
| 65   | native-turbo                | 471    | 0            |
| 66   | obmm                        | 0      | 0            |
| 67   | oeAware-manager             | 1      | 0            |
| 68   | oec-hardware                | 0      | 0            |
| 69   | oeDeploy                    | 3      | 0            |
| 70   | oeDevPlugin                 | 1      | 0            |
| 71   | oeGitExt                    | 0      | 0            |
| 72   | oemaker                     | 28     | 0            |
| 73   | openEuler-Advisor           | 0      | 0            |
| 74   | openEuler-lsb               | 0      | 0            |
| 75   | openEuler-menus             | 11     | 0            |
| 76   | openEuler-rpm-config        | 14     | 0            |
| 77   | optimized-routines          | 494    | 0            |
| 78   | patch-tracking              | 0      | 0            |
| 79   | PilotGo                     | 0      | 0            |
| 80   | pin-gcc-client              | 1      | 0            |
| 81   | pin-server                  | 0      | 0            |
| 82   | powerapi                    | 0      | 0            |
| 83   | prefetch_tuning             | 0      | 0            |
| 84   | qemu                        | 841    | 0            |
| 85   | sdma-dk                     | 0      | 0            |
| 86   | secGear                     | 18     | 0            |
| 87   | security-tool               | 2      | 0            |
| 88   | skylark                     | 17     | 0            |
| 89   | SoftBR                      | 0      | 0            |
| 90   | spdk                        | 0      | 0            |
| 91   | stratovirt                  | 37     | 0            |
| 92   | syscare                     | 0      | 0            |
| 93   | syscontainer-tools          | 0      | 0            |
| 94   | sysHAX                      | 0      | 0            |
| 95   | sysmaster                   | 420    | 0            |
| 96   | sysmonitor                  | 0      | 0            |
| 97   | sysSentry                   | 1      | 0            |
| 98   | trustruntime                | 10     | 0            |
| 99   | ubctl                       | 1      | 0            |
| 100  | ublinkdt                    | 0      | 0            |
| 101  | ub-pkg-manager              | 0      | 0            |
| 102  | ubs-atomic                  | 0      | 0            |
| 103  | ubs-comm                    | 19     | 0            |
| 104  | ubs-engine                  | 254    | 0            |
| 105  | ubs-io                      | 8      | 0            |
| 106  | ubs-mem                     | 6      | 0            |
| 107  | ubs-virt                    | 10     | 0            |
| 108  | ubturbo                     | 8      | 0            |
| 109  | ubutils                     | 0      | 0            |
| 110  | umdk                        | 6      | 0            |
| 111  | unizip                      | 0      | 0            |
| 112  | UNT                         | 0      | 0            |
| 113  | virtCCA_driver              | 0      | 0            |
| 114  | virtCCA_sdk                 | 15     | 0            |
| 115  | VMAnalyzer                  | 1      | 0            |
| 116  | vmtop                       | 0      | 0            |
| 117  | witty-opentunex             | 0      | 0            |
| 118  | witty-profiler              | 2      | 0            |
| 119  | witty-ub                    | 5      | 0            |
| 120  | yocto-poky                  | 0      | 0            |

## 4.6 开源软件License合规检查

测试说明：对于Everything (包含BaseOS)、EPOL提供的软件包，根据SBOM文件扫描License合规情况。

测试结果：共计扫描53870个rpm包，发现问题6个，已完成6个。所有问题均已完成修复或评估，无风险。

| 软件包范围              | 扫描软件包数量 | 发现问题数量 | 已完成数量 | 待办中 | 已挂起 |
| ----------------------- | -------------- | ------------ | ---------- | ------ | ------ |
| Everything (包含BaseOS) | 43384          | 6            | 6          | 0      | 0      |
| EPOL                    | 10486          | 0            | 0          | 0      | 0      |

## 4.7 软件包签名检查

测试说明：对于Everything (包含BaseOS)、EPOL提供的软件包，使用rpm工具进行签名校验

测试结果：共计验证53870个rpm包，均通过签名检查

| 软件包范围              | 架构       | 扫描软件包数量 | 通过签名检查 | 未通过签名检查 |
| ----------------------- | ---------- | -------------- | ------------ | -------------- |
| Everything (包含BaseOS) | aarch64    | 19204          | 19204        | 0              |
| Everything (包含BaseOS) | x86_64     | 19233          | 19233        | 0              |
| EPOL                    | aarch64    | 4591           | 4591         | 0              |
| EPOL                    | x86_64     | 4560           | 4560         | 0              |
| SOURCE                  | Everything | 4947           | 4947         | 0              |
| SOURCE                  | EPOL       | 1335           | 1335         | 0              |

## 4.8 ISO签名及SBOM检查

测试说明：版本发布后对应的ISO镜像存在sha256sum签名文件，SBOM文件、SBOM文件签名

测试结果：待版本发布后检查

