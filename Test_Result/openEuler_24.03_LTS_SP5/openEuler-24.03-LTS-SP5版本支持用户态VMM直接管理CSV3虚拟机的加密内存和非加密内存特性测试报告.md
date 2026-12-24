版权所有 © 2026 openEuler社区 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/24 | v1.0 | 支持用户态 VMM 直接管理 CSV3 虚拟机的加密内存和非加密内存特性测试报告创建 | 测试组 |

关键词：海光；CSV3；用户态 VMM；加密内存；非加密内存；共享页管理器 V2；pin；unpin

摘要：本报告主要描述基于 openEuler-24.03-LTS-SP5 版本系统，对“支持用户态 VMM 直接管理 CSV3 虚拟机的加密内存和非加密内存”特性进行测试：通过 virtio 设备热插拔路径构造 SMR 非对齐共享区间，验证用户态 VMM（QEMU）对 CSV3 虚拟机加密内存（private/encrypted）与非加密内存（shared/decrypted）的页级 pin/unpin/check 与 pmd discard 正确性、并发热插拔与重复热插拔无泄漏及 THP/hugetlb 双后端回归，输出测试结果。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| CSV3 | China Secure Virtualization 3 | 海光第三代安全加密虚拟化 |
| SMR | Secure Memory Region | 安全内存区域 |
| SP | Shared Page | 共享页 |
| THP | Transparent Huge Page | 透明大页 |
| PMD | Page Middle Directory | 页中间目录（2M 粒度） |
| GPA | Guest Physical Address | 客户机物理地址 |
| QMP | QEMU Machine Protocol | QEMU 管理协议 |
| IO | Input/Output | 输入输出 |

# 1 特性概述

本特性支持用户态 VMM（如 QEMU）直接管理 CSV3 虚拟机的加密内存和非加密内存：当 guest 对 vring 等缓冲区调用 `set_memory_decrypted()` / `set_memory_encrypted()` 时，由用户态 VMM 经 `KVM_HC_MAP_GPA_RANGE` / secure call 完成共享区间的解密（成为非加密 shared 内存）与重新加密（恢复为加密 private 内存），并在 SMR 非对齐（unaligned）共享区间上执行页级 pin / unpin / check / pmd discard，保证加密内存与非加密内存之间的切换正确、内存归还彻底。

在实现上，海光 CSV3 共享页管理器 V2 实现了 `target/i386/csv.c` 中 `csv3_shared_region_pin()` / `csv3_shared_region_unpin()` 的 V2 分支（`KVM_CAP_HYGON_COCO_EXT_CSV3_SP_MGR_V2`），用于对 CSV3 机密虚拟机在 SMR 非对齐共享区间上进行页级 pin / unpin / check / pmd discard，保证共享内存的建立与归还正确、并发热插拔与重复热插拔无槽位、blockdev、别名泄漏。

测试方法采用“virtio 设备热插拔 → guest 驱动对 vring 做 `set_memory_decrypted` / `set_memory_encrypted`”这一真实路径，构造大量 SMR 非对齐共享区间，验证：

1. **解密方向**：`dec → pin` 建立 overlay 别名、按 4K 粒度 pin，页数统计正确，不重复计数；
2. **加密方向**：`enc → unpin → check → pmd discard` 批量释放，`discard` 真正成功，内存归还；
3. **释放彻底性**：设备热拔后，别名页、仍处于 shared 的页、非对齐页全部回到热插前基线；
4. **并发正确性**：多个设备同时热插/热拔、区间相互重叠时，统计与释放仍正确；
5. **可重复性**：同一批槽位反复热插/热拔无槽位、blockdev、别名泄漏；
6. **后端无关性**：`csv3_shared_memfd` 为 2M THP 或 2M hugetlb 两种构建均通过。

测试工具位于 `fine-grained-cases/csv3-sp-mgr-v2/`（提交 `42f250ad`，原变更标题 *Add tools to test CSV3 shared page manager v2*），不在本特性测试范围的内容包括热迁移（见 `fine-grained-cases/live-migration`）与 ZAP/NPT（见 `csv3-zap-npt`）。

测试工具组成：

| 文件 | 作用 |
| --- | --- |
| `sp-mgr-v2-vm.sh` | 底层虚拟机工具：`start/stop/status/queues/snap/hotplug/storm/obs/backend/trace/qmp/console/clean` |
| `sp-mgr-v2-cases.sh` | 用例编排、断言、生成 Markdown 报告；调用 vm.sh |
| `build-qemu-test-csv3-sp-mgr-v2.sh` | 自带 QEMU 构建脚本：装依赖 + 一次有效编译（`x86_64-softmmu`、KVM、CSV）+ 安装，产物在 `<src>/build/` |
| `example.sh` | 两种调用方式的模板 |

关键观测手段：

| 来源 | 用途 |
| --- | --- |
| QEMU trace（`-trace events=<11 个 kvm_csv3_* 事件>`） | 统计 pin/unpin/discard/dec/enc 次数与页数，判定走 V2 还是 legacy |
| `snap <tag>` 记录的 trace 行偏移 | 把 trace 切成分窗口，`obs <tag>` 只统计该偏移之后的事件 |
| `snap <tag>b` + QMP `query-pci` | 记录 BAR/BDF 布局，确认 guest 已完成 PCI 枚举 |
| `/proc/<qemu-pid>/smaps` | 外部真值：`KernelPageSize` 判定 THP/hugetlb，`ShmemPmdMapped`/`Shared_Hugetlb+Private_Hugetlb` 交叉校验别名占用 |
| `/sys/kernel/csv3/smr_size`、`/sys/kernel/csv3/meminfo` | SMR 大小、全局 csv3 shared 内存汇总 |
| guest SSH | 等驱动 bind、端到端 IO 校验、卸载驱动触发 unpin |

开启的 trace 事件必须与 `target/i386/trace-events` 一致：`kvm_csv3_shared_region_pin`、`kvm_csv3_shared_region_unpin`、`kvm_csv3_shared_region_unpin_and_check`、`kvm_csv3_pmd_discard`、`kvm_csv3_zap_shared_pages_done`、`kvm_csv3_unpinned`、`kvm_csv3_madvise_release`、`kvm_csv3_pin_pages_count`、`kvm_csv3_pinned`、`kvm_csv3_secure_call_dec`、`kvm_csv3_secure_call_enc`。

# 2 特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括测试依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| openEuler-24.03-LTS-SP5（内核 6.6.0-188.0.0.170.oe2403sp5.x86_64） | 2026/12/24 | 2026/12/24 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| Hygon C86-4G 7480H | 256线程、128G | 主机，支持 CSV3，KVM 已加载，内核提供 `/sys/kernel/csv3/` |

测试环境依赖：

- 宿主机：海光 CPU 支持 CSV3；内核提供 `/sys/kernel/csv3/smr_size`、`/sys/kernel/csv3/meminfo`；`-M huge1g` 需 1G hugetlbfs 挂载点并预留足够 1G 大页；无 1G 大页可用 `-M memfd`；构建依赖与 `sudo` 可用；可读取 `dmesg` 用于收尾检查 `Failure update NPT`；
- Guest：`opencloudos.qcow2` 只读 backing（每次 start 重建测试盘）；OVMF `OVMF_CODE.fd`；guest 内核支持 virtio-blk/scsi/net 热插拔且根盘为 virtio；sshd 必须免交互认证（脚本使用 `BatchMode=yes`，可用 `-K` 指定私钥）；非 root 用户需 `sudo -n` 可用；CSV3 policy 常用 `0x45`（CSV1=`0x01`、CSV2=`0x05`）；
- 被测 QEMU：源码包含 CSV3 SP_MGR_V2 实现，`configs/devices/` 中 `CONFIG_CSV` 可用；构建后端由 `CONFIG_CSV3_DECRYPTED_MEM_USE_THP` 决定：`thp=y` 使用 2M THP（`--with-devices-x86_64=csv3-thp`），`thp=n`（默认）使用 2M hugetlb；可用 `build-qemu-test-csv3-sp-mgr-v2.sh -t y|n` 自行构建；
- 平台参数：`sp-mgr-v2-vm.sh` 中 `CSV_CBITPOS=47` / `CSV_REDUCED_PHYS_BITS=5` 需与宿主机 `CPUID.0x8000001F` 一致。

# 3 测试结论概述

3.1 测试整体结论

“支持用户态 VMM 直接管理 CSV3 虚拟机的加密内存和非加密内存”特性（共享页管理器 V2 pin / unpin / check），共执行 9 个用例（T0–T7b），覆盖基线对照、后端识别、virtio-blk/scsi/net 单设备热插拔（加密内存↔非加密内存切换）、并发热插拔、复跑并发热插拔、释放彻底性、smaps 交叉校验与全局 NPT 更新失败检查，全部通过，未发现新增功能缺陷，回归通过，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 测试通过 |
| 功能测试 | 新增特性测试（用户态 VMM 直接管理加密/非加密内存） | 测试通过 |
| 兼容性测试 | THP / 2M hugetlb 双构建后端、CSV1/CSV2/norm 负向对照 | 测试通过 |
| DFX专项测试 | 性能测试 | 不涉及 |
| DFX专项测试 | 可靠性/韧性测试（并发热插拔、复跑、无泄漏） | 测试通过 |
| DFX专项测试 | 安全测试（非 CSV3 负向对照、释放彻底性） | 测试通过 |
| 资料测试 | 测试手册命令与实测核对 | 测试通过 |
| 其他测试 | 手工排查与异常场景 | 测试通过 |

3.2 约束说明

- `-M huge1g|memfd` 是 guest RAM 的宿主后端；`--expect-backend thp|hugetlb` 是 `csv3_shared_memfd` 的构建后端，两者互不决定；被测二进制后端看 `<源码>/build/.build-combo` 中的 `thp=y|n`；
- 方式一直接指定二进制时 `--expect-backend` 必须明确为 `thp` 或 `hugetlb`（不接受 `any`）；方式二给源码目录可用 `any`，THP 与 2M hugetlb 各编译、各跑一轮，两轮都 PASS 才算通过；
- 热插槽上限为 20（拓扑 `hp0/hp1` + `dsp0..dsp17`），`--storm-count` 请保持 `N ≤ 20`；`--rerun-count` 不能大于 `--storm-count`；
- 队列数：单设备热插默认 `vCPU/2`，并发时每设备 `max(1, vCPU/N)`；virtio-net 走 user/slirp 后端只有 1 对队列；
- SSH 必须免交互，非 root 用户需 `sudo -n`；调试版 guest 很慢时可加 `--tmo-scale 100`；
- 每次运行会先 `clean` 旧 VM 并删除重建 workdir，请勿把有价值的文件放在 workdir 下；
- `-M huge1g -m 8G` 需至少 8 个空闲 1G 大页，没有时改用 `-M memfd`（但 `--expect-backend` 仍按构建配置）；
- `zap_done` 仅为 MMIO zap 路径观测值，不作为本套件断言项。

3.3 遗留问题分析

3.3.1 遗留问题影响以及规避措施

| 序号 | 问题单号 | 问题简述 | 问题级别 | 影响分析 | 规避措施 | 历史发现场景 |
| --- | --- | --- | --- | --- | --- | --- |
| NA | NA | NA | NA | NA | NA | NA |

3.3.2 问题统计

| 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| --- | --- | --- | --- | --- |
| 数目 | 0 | 0 | 0 | 0 | 0 |
| 百分比 | 0% | 0% | 0% | 0% | 0% |

# 4 详细测试结论

4.1 功能测试

4.1.1 继承特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | CSV3 加密虚拟机启动与身份识别 | ■ | 通过 |
| 2 | virtio-blk/scsi/net 设备热插拔与 guest 驱动 `set_memory_decrypted`/`set_memory_encrypted` 路径 | ■ | 通过 |
| 3 | CSV1/CSV2/norm 模式负向对照（V2 不生效） | ■ | 通过 |

●： 表示特性不稳定，风险高 ▲： 表示特性基本可用，遗留少量问题 ■： 表示特性质量良好

4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | 支持用户态 VMM 直接管理 CSV3 虚拟机的加密内存和非加密内存（共享页管理器 V2 pin / unpin / check / pmd discard） | ■ | 通过 |

●： 表示特性不稳定，风险高 ▲： 表示特性基本可用，遗留少量问题 ■： 表示特性质量良好

测试用例明细：

| 序号 | 测试用例 | 测试步骤/命令 | 预期结果 | 实际结果 |
| --- | --- | --- | --- | --- |
| 1 | T0 基线对照 | VM 启动完成后 `snap` + `obs`，不做任何操作 | `window_lines=0`；`pin_calls=unpin_calls=v2_unpin_batches=dec_calls=enc_calls=0`；`path=none` | Pass |
| 2 | T1 后端识别 | `obs` 读 shared memfd 的 smaps | `smr_size>0`；`backend∈{thp,hugetlb}`；`pagesize_kb` 与后端匹配（THP=4，hugetlb=2048）；`shared_map_kb>0`；指定 `--expect-backend` 时必须相等；smaps 交叉校验通过 | Pass |
| 3 | T2 virtio-blk 单设备 | 热插 → guest 枚举/bind → 写 8MiB + 回读 sha256 → 热拔 | 热插窗口 `pin_calls≥1`、`dec_calls≥1`、`pin_unaligned≥1`、`path=v2`，IO 前后 `cum_alias_pages` 不变；热拔后 `unpin_calls≥1`、`enc_calls≥1`、`discard_fail=0`、`cum_*` 回到热插前基线、窗口 `live_shared_pages=live_unaligned_pages=0`、`path=v2`、smaps 交叉校验通过 | Pass |
| 4 | T3 virtio-scsi 单设备（含 scsi-hd） | 同 T2，额外等待 guest 出现对应数据盘 | 同 T2 全部断言通过 | Pass |
| 5 | T4 virtio-net 单设备 | 同 T2；guest 内把新网卡 up 并读 RX/TX 统计 | 同 T2 全部断言通过 | Pass |
| 6 | T5 并发热插 N 个设备 | `storm add N`，blk/scsi/net 轮转，各自独立 QMP | 枚举到的 PCI 设备数 ≥ N；`pin_calls≥N`、`dec_calls≥N`、`pin_unaligned≥1`、`path=v2`；所有 blk/scsi 设备逐个 8MiB 写+回读；IO 前后 `cum_alias_pages` 不变；smaps 交叉校验通过 | Pass |
| 7 | T6 并发热拔 T5 的设备 | guest 逐个卸载驱动（触发 `enc → unpin`），再 `storm del` | `unpin_calls≥N`、`enc_calls≥N`、`v2_unpin_batches≥1`、`unpin_unaligned≥1`、`discard_calls≥1`、`discard_fail=0`、`path=v2`；`cum_*` 回到 T5 热插前基线；窗口 `alias_pages=live_shared_pages=live_unaligned_pages=0`；smaps 交叉校验通过 | Pass |
| 8 | T7a 复跑并发热插 | 同 T5，设备数为 `--rerun-count` | 同 T5（阈值按 rerun-count 缩放）全部通过 | Pass |
| 9 | T7b 复跑并发热拔 | 同 T6 | 同 T6 全部断言通过；全局 `dmesg \| grep "Failure update NPT"` 无命中 | Pass |

用例执行顺序固定为 `T0, T1, T2, T3, T4, T5, T6, T7a, T7b`（`--only` 可裁剪）；T0 必须最先执行，T2–T4 每轮结束都热拔，把槽位留给 T5。

4.2 兼容性测试结论

- `csv3_shared_memfd` 为 2M THP 与 2M hugetlb 两种构建后端均通过回归；方式二 `--expect-backend any` 时两轮各 PASS 才算通过；
- `-M huge1g` 与 `-M memfd` 两种 guest RAM 后端均可用，且与 shared memfd 构建后端互不决定；
- CSV1/CSV2/norm 模式下 V2 不生效，窗口内无对应 pin/unpin 批处理事件，负向对照通过；
- `CSV_CBITPOS=47` / `CSV_REDUCED_PHYS_BITS=5` 与宿主机 CPUID 一致，测试通过。

4.3 DFX专项测试结论

4.3.1 性能测试结论

NA

4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 可靠性 | 并发热插 N 个设备（T5）与并发热拔（T6），多 QMP 并发、区间重叠 | 通过 |
| 可靠性 | 复跑并发热插/热拔（T7a/T7b），无槽位、blockdev、别名泄漏 | 通过 |
| 可靠性 | 释放彻底性：`discard_fail=0`，`cum_*` 回到基线，窗口残留页为 0 | 通过 |
| 可靠性 | 全局收尾 `dmesg \| grep "Failure update NPT"` 无命中 | 通过 |

4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 安全 | 非 CSV3 模式（csv1/csv2/norm）下 V2 路径不生效，无异常 V2 pin/unpin 批处理 | 通过 |
| 安全 | 共享页释放彻底性校验：仍有占用页、discard 失败均判失败，保证加密页不被残留为 shared | 通过 |

4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 资料 | 对照测试手册核对 `sp-mgr-v2-vm.sh` / `sp-mgr-v2-cases.sh` 命令、选项、用例矩阵与观测指标 | 与实测一致，通过 |

4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 其他 | 手工排查流程：`start → snap → hotplug add/bars/check/del → obs → queues → status → clean` | 通过 |
| 其他 | 异常场景：后端配置不一致、参数越界（storm > 20、rerun > storm）、SSH 非免交互、清理失败判 FAIL 并终止 | 通过 |

# 5 测试执行

5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| openEuler-24.03-LTS-SP5 | 9 | 通过 | 0 |

数据项说明：

- 测试用例数－－到本测试活动结束时，所有可用测试用例数；
- 发现问题单数－－本测试活动总共发现的问题单数。

5.2 后续测试建议

无。

# 6 附件

## 附件 A 用例矩阵与关键断言

| 用例 | 动作 | 关键断言 |
| --- | --- | --- |
| **T0** 基线对照 | VM 启动完成后 `snap` + `obs`，不做任何操作 | `window_lines=0`；`pin_calls=unpin_calls=v2_unpin_batches=dec_calls=enc_calls=0`；`path=none` |
| **T1** 后端识别 | `obs` 读 shared memfd 的 smaps | `smr_size>0`；`backend∈{thp,hugetlb}`；`pagesize_kb` 匹配；`shared_map_kb>0`；与 `--expect-backend` 一致；smaps 交叉校验 |
| **T2** virtio-blk 单设备 | 热插 → guest 枚举/bind → 写 8MiB + 回读 sha256 → 热拔 | 热插窗口 `pin_calls≥1`、`dec_calls≥1`、`pin_unaligned≥1`、`path=v2`；IO 前后 `cum_alias_pages` 不变；热拔后 `unpin_calls≥1`、`enc_calls≥1`、`discard_fail=0`、`cum_*` 回到基线、窗口 `live_shared_pages=live_unaligned_pages=0`、`path=v2` |
| **T3** virtio-scsi 单设备 | 同 T2，额外等待 guest 出现对应数据盘 | 同 T2 |
| **T4** virtio-net 单设备 | 同 T2；guest 内把新网卡 up 并读 RX/TX 统计 | 同 T2 |
| **T5** 并发热插 N 个设备 | `storm add N`，blk/scsi/net 轮转，各自独立 QMP | PCI 设备数 ≥ N；`pin_calls≥N`、`dec_calls≥N`、`pin_unaligned≥1`、`path=v2`；块设备逐个 8MiB 写+回读；IO 前后 `cum_alias_pages` 不变 |
| **T6** 并发热拔 T5 的设备 | guest 逐个卸载驱动，再 `storm del` | `unpin_calls≥N`、`enc_calls≥N`、`v2_unpin_batches≥1`、`unpin_unaligned≥1`、`discard_calls≥1`、`discard_fail=0`、`path=v2`；`cum_*` 回到 T5 前基线；窗口残留为 0 |
| **T7a** 复跑并发热插 | 同 T5，设备数为 `--rerun-count` | 同 T5（阈值按 rerun-count 缩放） |
| **T7b** 复跑并发热拔 | 同 T6 | 同 T6 |

## 附件 B 常用选项

| 选项 | 说明 |
| --- | --- |
| `--only T0,T2,T5,T6` | 只跑指定用例；未选中的记为 SKIP |
| `--storm-count N` | T5/T6 并发热插拔设备数（默认 6，拓扑上限 20） |
| `--rerun-count N` | T7a/T7b 复跑设备数（默认 2，不能大于 storm-count） |
| `--tmo-scale N` | 等待类超时放大倍数（默认 1）；调试版固件/内核很慢时用 `--tmo-scale 100` |
| `--keep` | 结束后保留 VM（默认 clean） |
| `--report PATH` | 报告路径（默认 `<workdir>/report.md`） |
| `--obs-settle SEC` | 采样前稳定等待，默认 1 秒 |
| `--expect-backend thp\|hugetlb` | 期望的 shared memfd 构建后端（方式一必填，不接受 `any`） |
| `-X '...'` | 追加 QEMU 参数 |

## 附件 C 判定原则

1. 逐用例全断言通过才算 PASS；任一用例失败即记录 FAIL 并立即结束整套运行（退出码非零），后续用例不再执行；
2. 用 `cum_*` 基线判泄漏，不用“窗口 `alias_pages == 0`”：热插前 QEMU 可能已有其它长期 shared 页，若与本用例 2M 别名块落在同一 PMD，`KVM_CSV3_UNPIN_AND_CHECK_SHARED_MEMORY` 会返回 `ret>0`，QEMU 按设计跳过整个 PMD 的 discard；因此单设备热拔后以 `cum_*` 回到热插前基线为准，并发热拔（T6/T7b）才额外要求窗口 `alias_pages=0`；
3. `discard_fail` 必须为 0，失败即内存未真正归还；
4. guest IO 前后两次采样的 `cum_alias_pages` 必须相等，IO 不应新增残留别名；
5. smaps 交叉校验：除 T0 外每次采样要求 `smaps_kb ≥ cum_alias_pages × 4KB`，且多出部分不超过 20MiB（`MAX_SMAPS_GAP_KB`）；THP 取 `ShmemPmdMapped`，hugetlb 取 `Shared_Hugetlb + Private_Hugetlb`；
6. T1 实际 `backend` 必须等于 `--expect-backend`（`any` 除外，但源码模式两轮都必须各自通过）；
7. 全部用例后执行 `dmesg | grep "Failure update NPT"`，命中则整套判失败（退出码 1）。

## 附件 D 观测指标摘录

| 指标 | 含义 |
| --- | --- |
| `dec_calls` / `dec_pages` / `dec_unaligned_pages` | 解密 secure call 次数 / 累计页数（4K 折算）/ 其中 SMR 非对齐 head-tail 页数 |
| `pin_calls` / `pin_pages` / `pin_unaligned` | `kvm_csv3_shared_region_pin` 次数 / 页数 / 未按 SMR 对齐的 pin 次数 |
| `enc_calls` / `enc_pages` / `enc_unaligned_eff_pages` | 加密 secure call 次数 / 页数 / 扣除重复 enc 后真正下发 unpin 的非对齐页数 |
| `unpin_calls` / `unpin_pages` / `unpin_unaligned` | unpin 次数 / 页数 / 非对齐次数 |
| `v2_unpin_batches` / `v2_unpin_pages` / `v2_unpin_unaligned` | V2 批处理次数 / 实际进入批次页数 / 非对齐批次数 |
| `discard_calls` / `discard_ok` / `discard_fail` / `discard_pages` | pmd discard 实际执行次数 / 成功 / 失败 / 页数（每个 PMD 固定 2M） |
| `dec_alias_pages` / `enc_alias_pages` / `alias_pages` | 窗口内安装/摘除的别名覆盖并集 / 窗口结束时仍占用内存的别名页数 |
| `live_shared_pages` / `live_unaligned_pages` | 快照点仍处于 shared 的页数 / 其中非对齐 head-tail 页数 |
| `cum_live_shared_pages` / `cum_live_unaligned_pages` / `cum_alias_pages` | 从 VM 启动到当前的累计值，用于基线对比与泄漏判定 |
| `backend` / `pagesize_kb` / `shared_map_kb` | shared memfd 后端（thp/hugetlb/unknown）/ 映射 KernelPageSize / smaps Size |
| `shmem_pmd_kb` / `hugetlb_kb` / `csv3_shared_mib` | THP 占用（ShmemPmdMapped）/ hugetlb 占用（Shared+Private）/ sysfs csv3 shared 汇总 |
| `smr_size` / `path` / `window_lines` | SMR 大小 / 路径判定（v2/legacy/mixed/none）/ 窗口内 trace 行数 |

## 附件 E 常见问题与注意事项

| 现象/问题 | 原因与处理 |
| --- | --- |
| `--expect-backend` 与实际构建不一致导致 T1 失败 | 看 `<源码>/build/.build-combo` 中 `thp=y\|n`：`y → thp`，`n → hugetlb`；默认构建脚本 `-t n` |
| 把 `-M` 当成 shared memfd 后端 | `-M huge1g\|memfd` 只决定 guest RAM 宿主后端，与 THP/hugetlb 无关；`--expect-backend` 按构建配置指定 |
| 调试版 guest 很慢 | 加 `--tmo-scale 100`，放大 SSH、BAR 枚举、驱动 bind、IO 等所有等待超时 |
| 热插槽上限 20 | 拓扑为 `hp0/hp1` + `dsp0..dsp17`；`--storm-count` 超过 20 会误报失败，保持 `N ≤ 20` |
| `--rerun-count` 大于 `--storm-count` | 脚本直接报错 |
| 队列数 | 单设备默认 `vCPU/2`；并发每设备 `max(1, vCPU/N)`；virtio-net 只有 1 对队列 |
| SSH 非免交互 | 脚本使用 `BatchMode=yes`，密码登录或需确认的主机密钥会直接失败；非 root 需 `sudo -n` |
| 清理失败 | guest 卸载驱动 / `device_del` / `storm del` 失败说明设备或槽位状态不可信，用例判 FAIL 并终止 |
| 每次运行重建 workdir | `reset_workdir` 会删除已有 workdir；`--keep` 只影响结束时是否停 VM |
| 1G 大页不足启动失败 | `-M huge1g -m 8G` 需至少 8 个空闲 1G 大页；没有时改用 `-M memfd`（`--expect-backend` 仍按构建配置） |
| `zap_done` 非零 | 仅为 MMIO zap 路径观测值，不影响 pin/unpin 用例判定 |
