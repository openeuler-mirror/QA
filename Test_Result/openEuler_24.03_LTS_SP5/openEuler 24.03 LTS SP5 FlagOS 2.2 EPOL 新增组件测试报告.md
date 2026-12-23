![openEuler](../../images/openEuler.png)

版权所有 © 2026  openEuler社区
 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

# openEuler 24.03 LTS SP5 FlagOS 2.2 EPOL 新增组件测试报告

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026-12-23 | 0.2 | 明确三个新增源包的评审范围与 A100 测试版本 | 李程 |

**关键词**　FlagOS、EPOL、NVIDIA、RPM

**摘要**　三个新增源包在 x86_64 和 aarch64 上均构建成功。每个架构的 5 个 SP5 每日构建 RPM 均通过签名校验、全新安装、卸载和重装。GPU 功能评估采用 12 月初在 x86_64 单卡 A100 上的 Next 分支测试记录。工程包和同配方示例程序的结果见第 4.1.2 节。

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| GPU | Graphics Processing Unit | 图形处理器 |
| FFT | Fast Fourier Transform | 快速傅里叶变换 |

## 1 特性概述

[SP5 EPOL 清单](https://atomgit.com/openeuler/release-management/blob/master/openEuler-24.03-LTS-SP5/epol/pckg-mgmt.yaml#L5274) 共收录 FlagOS 2.2 的 13 个源包，其中 10 个于 11 月 30 日列入。本次仅评审 12 月 16 日通过 [!2901](https://atomgit.com/openeuler/release-management/merge_requests/2901) 新增的 3 个源包。对应的[分支申请 !7828](https://atomgit.com/openeuler/community/merge_requests/7828) 已合入。下表列出 NVIDIA 后端的软件包，版本链接指向 SP5 源码提交。

| 源包及版本 | 功能 | 每个架构的二进制包 |
| --- | --- | --- |
| [FlagDNN 0.3.0-2](https://atomgit.com/src-openeuler-sig/FlagDNN/commit/9a12f2d5bfda11d51ed2911b80284106c83011b7) | 深度学习计算图 | libflagdnn-nvidia、libflagdnn-nvidia-devel |
| [FlagFFT 0.2.0-2](https://atomgit.com/src-openeuler-sig/FlagFFT/commit/b530db0557066489f79184b8aa7d0c498a3de942) | 快速傅里叶变换 | libflagfft-nvidia、libflagfft-nvidia-devel |
| [FlagTree 0.7.0-2](https://atomgit.com/src-openeuler-sig/FlagTree/commit/69aae23d2fc145afcd5054a1d57854a6c806b138) | Triton 编译器 | python3-flagtree-nvidia |

## 2 特性测试信息

| 日期 | 测试对象 | 环境及范围 |
| --- | --- | --- |
| 2026-12-17 | SP5 EPOL 工程及每日构建 | EulerMaker 的 x86_64、aarch64 构建任务及两套软件源索引 |
| 2026-12-22 | SP5 每日构建的 10 个目标 RPM | x86_64 原生容器、aarch64 QEMU 容器。使用 SP5 RC8 的 OS、Everything 和 EPOL 依赖，在空目录中安装 |
| 2026-12-04 更新的历史记录 | Next EPOL 工程，RPM 发行号为 1 | openEuler 24.03 LTS，x86_64，单张 NVIDIA A100-SXM4-40GB，Python 3.11.6，CUDA 12.8，PyTorch 2.10.0+cu128 |

## 3 测试结论概述

### 3.1 测试整体结论

双架构构建和安装验证通过。GPU 功能评估沿用 Next 分支的 A100 实测记录，测试范围见第 4.1.2 节。

| 测试活动 | x86_64 | aarch64 |
| --- | --- | --- |
| 源包构建及工程安装检查 | 3 个源包均通过 | 3 个源包均通过 |
| 每日构建与工程源的 RPM 摘要比对、下载文件验签 | 5 个均通过 | 5 个均通过 |
| 全新安装、卸载、重装 | 通过 | 通过，使用 QEMU |
| GPU 功能验证 | Next 分支 A100 实测 | 未开展实卡测试 |

### 3.2 约束说明

- FlagTree 与 `python3-triton`、`triton-cpu` 存在包冲突。测试时需确认 Python 导入的 `triton` 来自 `python3-flagtree-nvidia`。
- GPU 计算需要兼容的 NVIDIA 驱动和 CUDA 环境。A100 测试使用 GPU 版 PyTorch。FlagDNN 和 FlagFFT 还依赖 `libtriton-jit-nvidia`。本轮安装测试未验证外部运行依赖是否齐备。

### 3.3 测试范围与限制

#### 3.3.1 GPU 实测结果的适用范围

每个组件在 Next 和 SP5 分支上的上游版本相同。A100 测试使用发行号为 1 的工程包。测试资源已回收，发行号为 2 的 SP5 RPM 未另做实卡测试。aarch64 的 QEMU 测试覆盖软件包操作。

#### 3.3.2 问题统计

本轮构建和安装检查未发现失败项。A100 功能结果单独列示，不计入双架构软件包测试的通过数。

## 4 详细测试结论

### 4.1 功能测试

#### 4.1.1 继承特性测试结论

本次范围仅含新增组件，不评价已有组件的功能。

#### 4.1.2 新增特性测试结论

12 月初的 A100 实测使用 Next 分支的 EPOL 工程包。下表分别列出工程包和同配方示例程序的实测结果。打包修改涉及 Git LFS 地址、RPM 发行号和变更记录。

| A100 测试版本 | Next 工程包实测 | 同配方编译的独立示例程序实测 |
| --- | --- | --- |
| FlagDNN 0.3.0-1.oe2403sp5 | 动态库加载成功 | C++20 程序执行 ReLU 计算图，最大绝对误差为 0 |
| FlagFFT 0.2.0-1.oe2403sp5 | 动态库加载成功 | C++ 程序执行 64 点复数 FFT，频谱峰值为 32，未记录全谱误差 |
| FlagTree 0.7.0-1.oe2403sp5 | 编译并运行 `tl.math.erf` 核函数，最大绝对误差为 0 | 不涉及 |

### 4.2 兼容性测试结论

12 月 22 日分别在两个架构上执行以下步骤。容器关闭网络，DNF 仅使用本地 RC8 依赖源和第 6 节的 5 个对应架构 RPM。安装时关闭弱依赖，启用 GPG 校验。

1. 对照每日构建索引校验每个文件的 SHA-256。使用 openEuler 公钥执行 `rpm -K`。
2. 使用 `dnf --installroot` 在空目录安装 5 个包。逐包核对名称、版本、发行号和架构，执行 `rpm -V`。在安装目录中执行 `python3 -V`。
3. 保留依赖，卸载 5 个目标包。查询 RPM 数据库，确认这 5 个包均已移除。
4. 从相同文件重新安装，重复步骤 2 的检查。

两个架构均通过上述检查。下表列出 DNF 事务记录。全新安装的数量包含依赖包。

| 架构 | 全新安装 | 卸载 | 重装 | 两次安装后的 `rpm -V` | 两次启动 Python |
| --- | --- | --- | --- | --- | --- |
| x86_64 | 安装 92 个包 | 移除 5 个包 | 安装 5 个包 | 均通过 | 均为 3.11.6 |
| aarch64 | 安装 92 个包 | 移除 5 个包 | 安装 5 个包 | 均通过 | 均为 3.11.6 |

安装的依赖包括 `libtriton-jit-nvidia-0.2.0-0.2.git474a70b.oe2403sp5`。本轮未验证目标包的跨版本升级、降级和回退。

### 4.3 DFX 专项测试结论

本轮未执行性能、长时间稳定性和独立安全专项测试。

### 4.4 资料测试结论

12 月 16 日使用 Next 工程 x86_64 开发包的头文件检查了示例。下表仅记录编译和语法检查。

| 示例 | 环境 | 结果 |
| --- | --- | --- |
| `check_flagdnn.cpp` | GCC 14.2.0，C++20，FlagDNN 0.3.0-2.oe2403next | 生成目标文件 |
| `check_flagfft.cpp` | GCC 14.2.0，C++20，FlagFFT 0.2.0-2.oe2403next | 生成目标文件 |
| `check_flagtree.py` | Python 3.11.15 | 语法检查通过 |

以上编译和语法检查不计入 GPU 实测结果。

### 4.5 其他测试结论

12 月 17 日，两个架构的工程安装检查状态均为 `success`。以下统计按源包任务计数。第 4.2 节另行验证了实际安装和卸载。

| 架构 | EulerMaker 工程构建 ID | 构建成功 | 工程安装检查通过 |
| --- | --- | --- | --- |
| x86_64 | `fdce33f6-f9b2-11f1-a447-fa163e4740a0` | 3/3 | 3/3 |
| aarch64 | `fdcb2d64-f9b2-11f1-a447-fa163e4740a0` | 3/3 | 3/3 |

## 5 测试执行

### 5.1 测试执行统计数据

每个架构执行一次全新安装、一次卸载和一次重装，每次同时操作 5 个目标 RPM。共执行 6 次软件包操作，全部通过。两个架构合计校验 10 个 RPM，下载文件的 SHA-256 均与两套索引记录一致。

### 5.2 GPU 功能用例设计

下表列出测试方案中的输入和判定标准。A100 实测结果见第 4.1.2 节。FlagFFT 的实测记录仅包含频谱峰值，未报告全谱误差。

| 组件 | 用例设计 | 判定标准 |
| --- | --- | --- |
| FlagDNN | 用 256 个含正数、负数和零的 FP32 值执行 ReLU 图 | 结果均有限，逐项等于 CPU 参考值 |
| FlagFFT | 对 `x[n] = sin(πn/2)` 执行未归一化的正向复数 FFT，n 从 0 到 63 | 第 16、48 号频点的参考值分别为 −32i、+32i，其余为零。全谱最大绝对误差不超过 `1e-4` |
| FlagTree | 用 Triton 编译并执行 256 个 FP32 值的 `tl.math.erf` | 与 CPU 参考值的最大绝对误差不超过 `1e-6` |

## 6 附件

本次每日构建批次为 `openeuler-2026-12-17-08-45-51`。工程源随构建更新。复核本轮产物请以表中的文件名和 SHA-256 为准。

| 架构 | 每日构建索引 | 工程源索引 |
| --- | --- | --- |
| x86_64 | [每日构建](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/openeuler-2026-12-17-08-45-51/EPOL/main/x86_64/repodata/repomd.xml) | [EulerMaker](https://eulermaker.openeuler.openatom.cn/api/ems4/repositories/openEuler-24.03-LTS-SP5:epol/openEuler:24.03-LTS-SP5/x86_64/repodata/repomd.xml) |
| aarch64 | [每日构建](https://dailybuild.openeuler.openatom.cn/dailybuild/EBS-openEuler-24.03-LTS-SP5/openeuler-2026-12-17-08-45-51/EPOL/main/aarch64/repodata/repomd.xml) | [EulerMaker](https://eulermaker.openeuler.openatom.cn/api/ems4/repositories/openEuler-24.03-LTS-SP5:epol/openEuler:24.03-LTS-SP5/aarch64/repodata/repomd.xml) |

| RPM 文件名 | SHA-256 |
| --- | --- |
| `libflagdnn-nvidia-0.3.0-2.oe2403sp5.x86_64.rpm` | `16835a9bb657bbdd1fca48a0139545618b07f2d13cc615edefcec01d5bc00759` |
| `libflagdnn-nvidia-devel-0.3.0-2.oe2403sp5.x86_64.rpm` | `74b28dd58e5e7e0ade616134a098c9b29ebd5dc89d63bf43418373fd054f16fd` |
| `libflagfft-nvidia-0.2.0-2.oe2403sp5.x86_64.rpm` | `b02775f1614de72672ee374edc7ff04ce11ec9f4679f65ac1ba5b03afa3ac669` |
| `libflagfft-nvidia-devel-0.2.0-2.oe2403sp5.x86_64.rpm` | `abc934a326b93ac576abb94ec64b27f1eae2ec01cfcf99fc98d66582170c60f1` |
| `python3-flagtree-nvidia-0.7.0-2.oe2403sp5.x86_64.rpm` | `b1617935773845a033c7cfec2e5157e4108e89b06465c6390addf9bdd2926ad0` |
| `libflagdnn-nvidia-0.3.0-2.oe2403sp5.aarch64.rpm` | `7874d1689585af2be77f6098baf6939b9f06ea2c9a178c987383e4baf029860e` |
| `libflagdnn-nvidia-devel-0.3.0-2.oe2403sp5.aarch64.rpm` | `22d94136a9e7175e8f87dd53cdc140f1b6ac863a58c2e85c6fbe7e2287ebe170` |
| `libflagfft-nvidia-0.2.0-2.oe2403sp5.aarch64.rpm` | `899aa2c9b6397b241ea2095a36791304da58d6219f50a918b90d2a155458c09c` |
| `libflagfft-nvidia-devel-0.2.0-2.oe2403sp5.aarch64.rpm` | `480d90a7f7f87e9b67c77fe4368bfe8e0a0d382457d46ba8eda989d39cc0bcf7` |
| `python3-flagtree-nvidia-0.7.0-2.oe2403sp5.aarch64.rpm` | `bc91097e8dedeeb66b269a6cb816bd921ada3b78c574afd1ac113d1436f16722` |
