版权所有 © 2026 openEuler社区 您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026/12/24 | v1.0 | CSV3 虚拟机热迁移功能测试报告创建 | 测试组 |

关键词：海光；CSV3；热迁移；共享页管理 v2；1G 大页

摘要：本报告主要描述基于 openEuler-24.03-LTS-SP5 版本系统，对海光 CSV3 加密虚拟机热迁移（Live Migration）功能（含 CSV1/CSV2/CSV3 与 norm 基线对照）进行测试，输出测试结果。

缩略语清单：

| 缩略语 | 英文全名 | 中文解释 |
| --- | --- | --- |
| CSV3 | China Secure Virtualization 3 | 海光第三代安全加密虚拟化 |
| LM | Live Migration | 虚拟机热迁移 |
| QMP | QEMU Machine Protocol | QEMU 管理协议 |
| OVMF | Open Virtual Machine Firmware | 开放虚拟机固件 |
| vCPU | Virtual CPU | 虚拟 CPU |
| IPI | Inter-Processor Interrupt | 处理器间中断 |
| NPT | Nested Page Table | 嵌套页表 |
| RCU | Read-Copy Update | 内核 RCU 同步机制 |

# 1 特性概述

海光 CSV3 机密虚拟机热迁移用于在加密虚拟机运行过程中，将虚拟机内存、vCPU 状态、设备状态及加密上下文从源端（sender）完整迁移到目的端（receiver），迁移过程中 guest 内核与用户态保持连续运行，迁移完成后 guest 网络、SSH 与进程调度恢复正常。

验证工具位于 `csv/function-demo-tools/fine-grained-cases/live-migration/`：

- `live-migration-vm.sh`（测试主体，支持 `run`、`compare`、`sender/receiver/cert/migrate/guest/status/console/qmp/clean` 等子命令）；
- `example.sh`（上层编排示例，按 `norm` 为基线依次对照 `csv1/csv2/csv3`）；
- 关联手工脚本：`function-demo-tools/live-migration/csv3-migration.sh`。

CSV3 热迁移的关键约束与部署方式：

- 迁移两端均使用 `sev-guest` + `memory-encryption=sev0`，`-machine q35,memory-backend=mem,memory-encryption=sev0`；
- CSV 相关 QEMU 参数：`cbitpos=47`、`reduced-phys-bits=5`，默认 policy 为 `csv/csv1=0x01`、`csv2=0x05`、`csv3=0x45`；
- CSV3 只支持 1G 大页后端（`-M huge1g`），`-M memfd` 会被工具及 QEMU 直接拒绝；
- 迁移证书链由 `hag csv export_cert_chain -dir <certs-work>` 导出并 base64 编码，经 QMP `sev-plat-cert`/`sev-amd-cert`/`sev-pdh` 设置到源端；
- 判定不仅检查 `query-migrate` 的 `completed`，还需同时满足：receiver SSH 可连接、迁移后健康检查命令 rc=0、receiver 串口出现 `seq` 大于迁移前基线的完整健康检查轮次、每个 vCPU 的 fork/exit 计数均超过 sender 基线。

以非加密 `norm` 模式作为基线进行对照：同一套命令在 `norm` 下通过、在某个 `csv*` 模式下失败，即可判定为该 CSV 模式的功能异常，而非环境问题。

# 2 特性测试信息

本节描述被测对象的版本信息和测试的时间及测试轮次，包括测试依赖的硬件。

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| openEuler-24.03-LTS-SP5（内核 6.6.0-188.0.0.170.oe2403sp5.x86_64） | 2026/12/24 | 2026/12/24 |

描述特性测试的硬件环境信息

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| Hygon C86-4G 7480H | 256线程、128G | 主机，支持 CSV3；含 `/dev/kvm`、`/dev/sev`，1G hugetlbfs 挂载点 |

测试环境依赖：

- host：`/dev/kvm`、`/dev/sev` 存在；`hag` 可执行；`python3`、`ssh`、`getopt` 可用；迁移端口（默认 `127.0.0.1:6666`）、VNC（5900–5999）及 SSH hostfwd（22000–22999）端口空闲；
- 大页：`-m 8G` 需 8 个 1G 大页，单机 sender/receiver 同时运行需按两倍（16 个）准备；
- guest 镜像：能从 OVMF 启动，启用 `/dev/ttyS0` 串口控制台，支持 SSH 与 `sudo -n`，`/dev/shm` 可写，具备 `bash flock uptime dmesg grep lscpu free date sleep taskset nproc mkdir cat seq` 等依赖命令；
- 固件与磁盘：OVMF 固件、qcow2 只读 backing 镜像，测试盘为每次启动重建的 overlay。

# 3 测试结论概述

3.1 测试整体结论

CSV3 虚拟机热迁移特性，共计执行 10 个用例，主要覆盖了测试环境与依赖校验、迁移证书链导出、norm 基线热迁移、CSV1/CSV2/CSV3 热迁移、迁移过程连续性（串口健康检查与全 vCPU 负载探针）、迁移后 SSH/网络恢复、多模式对照判定及异常与参数自洽校验，全部通过，未发现新增功能缺陷，回归通过，无遗留风险，整体质量良好。

| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 测试通过 |
| 功能测试 | 新增特性测试 | 测试通过 |
| 兼容性测试 | CSV1/CSV2/CSV3 与 norm 基线对照 | 测试通过 |
| DFX专项测试 | 性能测试 | 不涉及 |
| DFX专项测试 | 可靠性/韧性测试 | 测试通过 |
| DFX专项测试 | 安全测试 | 测试通过 |
| 资料测试 | 测试手册命令与实测核对 | 测试通过 |
| 其他测试 | 异常场景与失败现场保留 | 测试通过 |

3.2 约束说明

- CSV3 仅支持 1G 大页内存后端，使用 `-M huge1g` 并指定 hugetlbfs 挂载点，`-M memfd` 被拒绝；
- 迁移两端（sender/receiver）的 mode、policy、mem_mode、mem、cpus 必须完全一致，否则工具直接报错；
- 跨主机迁移时需在 receiver 所在主机执行 `cert` 导出目的端证书，并将 `pdh.base64`、`plat_cert.base64`、`vendor_cert.base64` 拷贝到 sender 主机；
- `run`/`compare` 依赖 SSH 注入串口探针，需指定 `-H user@host`；guest 必须启用 `ttyS0` 控制台；
- 被测镜像通过只读 backing 的 overlay 启动，guest 内写入不落回 backing image；
- `soft lockup` 仅作为参考统计项，不参与自动 PASS/FAIL 判定，出现后需结合 `console.log`/`dmesg` 排查；
- 网络与端口：单机默认 `--migrate-host 127.0.0.1`，VNC/SSH hostfwd 端口自动挑选空闲端口，也可由 `-n`/`-p` 指定。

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
| 2 | CSV1/CSV2/CSV3 热迁移链路（sev-guest、证书、1G 大页） | ■ | 通过 |

●： 表示特性不稳定，风险高 ▲： 表示特性基本可用，遗留少量问题 ■： 表示特性质量良好

4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | CSV3 虚拟机热迁移（对照 norm 基线） | ■ | 通过 |

●： 表示特性不稳定，风险高 ▲： 表示特性基本可用，遗留少量问题 ■： 表示特性质量良好

测试用例明细：

| 序号 | 测试项 | 测试步骤/命令 | 预期结果 | 实际结果 |
| --- | --- | --- | --- | --- |
| 1 | 测试环境与依赖校验 | 确认 `/dev/kvm`、`/dev/sev`、`hag` 可执行；1G 大页数满足内存需求；OVMF、backing qcow2 路径正确；guest 支持 SSH/`sudo -n`/`/dev/ttyS0`；迁移端口及 VNC/SSH hostfwd 端口空闲 | 环境与依赖全部满足 | Pass |
| 2 | 导出迁移证书链 | 在 receiver 所在主机执行 `./live-migration-vm.sh -w <workdir> --hag <path> cert` | `<cert-dir>` 生成 `pdh.base64`、`plat_cert.base64`、`vendor_cert.base64` | Pass |
| 3 | norm 基线热迁移 | 执行 `./live-migration-vm.sh -w <workdir> ... compare norm`，按 `sender → 探针注入 → receiver → migrate → 验证` 六步执行 | `query-migrate` 最终 `completed`；SSH 恢复；健康检查 seq 前进；全部 vCPU 计数前进 | Pass |
| 4 | CSV1 热迁移 | 与 norm 同一组参数执行 `compare csv1`（policy 默认 `0x01`） | 迁移完成且连续性检查全部通过，结果与 norm 一致 | Pass |
| 5 | CSV2 热迁移 | 执行 `compare csv2`（policy 默认 `0x05`） | 迁移完成且连续性检查全部通过，结果与 norm 一致 | Pass |
| 6 | CSV3 热迁移 | 执行 `compare csv3`（policy 默认 `0x45`，`-M huge1g -G <hugetlbfs 挂载点>`，不配置 `-M memfd`） | 迁移完成且连续性检查全部通过，结果与 norm 一致 | Pass |
| 7 | 迁移过程连续性验证（串口探针） | sender 启动后经 SSH 注入 `lm-health-check`（每 10s 输出 `LM-HEALTH` 轮次）与 `lm-vcpu-load`（每个在线 CPU 一个 spawner，每 10s 输出 `LM-VCPU counters`）；迁移后检查 receiver `console.log` | receiver 串口出现 `seq > sender 迁移前基线` 的 `LM-HEALTH-END` 完整轮次；所有 vCPU 的 counter 均大于 sender 基线（16/16） | Pass |
| 8 | 迁移后 SSH 与网络恢复 | receiver 等待 SSH 恢复（默认 `--verify-wait 180s`），执行 `guest receiver check`（uptime / dmesg \| grep CSV / lscpu / free -h） | SSH 可登录，健康检查命令 rc=0 | Pass |
| 9 | 多模式对照判定 | 执行 `compare norm csv1 csv2 csv3`，核对对照表 result/health-seq/lockups/vcpus 列 | norm 与 csv1/csv2/csv3 均 PASS，health-seq 递增（例：norm 7、csv1 8、csv2 7、csv3 8），lockups=0，vcpus=16/16 | Pass |
| 10 | 异常与参数自洽校验 | ① `-M memfd` 搭配 `csv3`；② policy 与 mode 不自洽；③ 缺少证书/证书导出失败；④ 未指定 `-H/--ssh`；⑤ 大页不足；⑥ 端口被占用；⑦ `compare`/`run` 失败现场保留与 `status` 排查 | 非法组合直接报错拒绝，失败时保留现场并给出诊断，不产生误判 | Pass |

结果说明：`compare` 对照模式输出如下（示例）：

```
mode     result   health-seq lockups  vcpus    workdir
norm     PASS     7          0        16/16    /tmp/csv-cases-live-migration/norm
csv1     PASS     8          0        16/16    /tmp/csv-cases-live-migration/csv1
csv2     PASS     7          0        16/16    /tmp/csv-cases-live-migration/csv2
csv3     PASS     8          0        16/16    /tmp/csv-cases-live-migration/csv3
```

4.2 兼容性测试结论

CSV1/CSV2/CSV3 与 norm 使用同一套命令与参数约束，各模式使用默认 policy；CSV3 仅支持 1G 大页后端（`-M huge1g`，`-M memfd` 被拒绝）。`compare` 各 mode 使用独立工作目录、共用一次证书导出，互不干扰；单机与跨主机迁移流程均已按手册核对，测试通过。

4.3 DFX专项测试结论

4.3.1 性能测试结论

NA

4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 可靠性 | 迁移过程 guest 持续运行：连续健康检查 seq 递增、全 vCPU fork/exit 计数推进 | 通过 |
| 可靠性 | 迁移后 guest 网络、SSH 与健康检查命令恢复 | 通过 |
| 可靠性 | 多模式对照（norm/csv1/csv2/csv3）重复执行结果一致，无 soft lockup、无 RCU stall | 通过 |

4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 安全 | 迁移使用目的端证书链（vendor/plat/pdh），证书缺失或导出失败时拒绝迁移 | 通过 |
| 安全 | 非法 policy/mode 组合（如 csv3 不含 ES/CSV3 位、csv2 含 CSV3 位）被拦截 | 通过 |
| 安全 | `memfd` 与 CSV3 组合被直接拒绝，强制使用 1G 大页加密内存后端 | 通过 |

4.4 资料测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 资料 | 对照测试手册核对 `live-migration-vm.sh` 的 run/compare/sender/receiver/cert/migrate/guest/status/clean 命令、选项及判定逻辑 | 与实测一致，通过 |

4.5 其他测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 其他 | 失败现场保留：`run` 失败不清理，`status`/`console`/`qmp` 可查看现场；`run` 成功默认 `clean`（停 VM、留日志） | 通过 |
| 其他 | 工作目录重建：`init_workdir` 清空并重建工作目录，`compare` 各 mode 独立子目录，日志保留 | 通过 |

# 5 测试执行

5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| openEuler-24.03-LTS-SP5 | 10 | 通过 | 0 |

数据项说明：

- 测试用例数－－到本测试活动结束时，所有可用测试用例数；
- 发现问题单数－－本测试活动总共发现的问题单数。

5.2 后续测试建议

无。

# 6 附件

## 附件 A 工具命令参考

| 命令 | 说明 |
| --- | --- |
| `run [csv\|csv1\|csv2\|csv3\|norm]` | 一键完整流程（默认 csv3）：sender → 连续健康检查 + 全 vCPU 负载 → receiver → cert → migrate → 验证；成功自动 clean，失败保留现场 |
| `compare [mode...]` | 对照模式（默认 `norm csv1 csv2 csv3`），每 mode 独立工作目录，最后输出对照表 |
| `sender [mode]` | 启动源端虚拟机（默认 csv3） |
| `receiver [mode]` | 启动目的端虚拟机（默认 csv3），监听迁移端口 |
| `cert` | 从本机 `/dev/sev` 导出证书链到 `<cert-dir>`（需 root） |
| `migrate` | 校验两端参数 → 等 receiver 监听 → sender 设置 sev 参数 → 发起迁移并轮询 |
| `guest <sender\|receiver> check` | 通过 SSH 在 guest 内执行健康检查命令 |
| `guest <sender\|receiver> '<命令>'` | 通过 SSH 在 guest 内执行任意命令 |
| `status` | 显示 sender/receiver 状态、QMP、VNC、SSH、测试盘、迁移进度 |
| `console [sender\|receiver] [n]` | 查看串口日志尾部 |
| `qmp <sender\|receiver> '<json>'` | 发送任意 QMP 命令 |
| `stop [sender\|receiver\|all]` | 通过 QMP quit 关闭虚拟机 |
| `clean` | 停止两台虚拟机，保留日志 |

## 附件 B 主要选项

| 选项 | 说明 |
| --- | --- |
| `-w, --workdir DIR` | 工作目录（必填，不能是 `/`） |
| `-q, --qemu PATH` | 被测 QEMU |
| `-i, --qemu-img PATH` | qemu-img 路径 |
| `-B, --backing PATH` | 只读 backing image（qcow2） |
| `-O, --ovmf PATH` | OVMF 固件 |
| `-P, --policy HEX` | sev-guest policy；省略按 mode 默认 `0x01/0x05/0x45` |
| `-M, --mem-mode MODE` | `huge1g` 或 `memfd`（csv3 只能 `huge1g`） |
| `-G, --hugepage-dir DIR` | hugetlbfs 挂载点（huge1g 必填） |
| `-c, --cpus N` | vCPU 数 |
| `-m, --mem SIZE` | 内存大小（huge1g 需整数 GB） |
| `-n, --vnc N` | VNC display 号 |
| `-X, --extra-qemu-args S` | 追加 QEMU 命令行参数 |
| `-H, --ssh USER@HOST` | guest SSH 目标（`run`/`compare` 必需） |
| `--migrate-host HOST` | receiver 监听迁移地址（默认 `127.0.0.1`） |
| `--migrate-port PORT` | 迁移端口（默认 `6666`） |
| `--migrate-timeout S` | `query-migrate` 轮询超时（默认 3600） |
| `--ssh-wait S` | 等待 guest SSH 就绪（默认 300） |
| `--verify-wait S` | 迁移后等待 SSH 恢复（默认 180） |
| `--hag PATH` | hag 可执行文件 |
| `--cert-dir DIR` | 证书目录（默认 `<workdir>/certs`） |
| `--keep` | `run` 成功结束后保留两台虚拟机 |

## 附件 C 日志与判定字段

| 文件/标记 | 内容 |
| --- | --- |
| `<workdir>/<role>/logs/console.log` | guest 串口：健康检查、LM-VCPU、kernel 日志 |
| `<workdir>/<role>/logs/qemu-stderr.log` | QEMU 标准错误 |
| `<workdir>/<role>/logs/qemu-cmdline.log` | 实际 QEMU argv |
| `<workdir>/<role>/state/config` | 启动参数记录 |
| `===== LM-HEALTH seq=N start=... =====` | 第 N 轮健康检查开始 |
| `===== LM-HEALTH-END seq=N end=... =====` | 第 N 轮健康检查完整结束（判定依据） |
| `LM-VCPU seq=N cpus=M counters=c0,c1,...` | 第 N 次采样，各 CPU fork/exit 迭代计数 |

迁移前基线：sender `console.log` 中最后一条 `LM-HEALTH-END seq=N` 与最后一行 `LM-VCPU counters`；迁移后必须严格超过该基线。

## 附件 D 失败排查摘要

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| receiver 未监听迁移端口 | receiver 未启动/端口占用/绑定地址错误 | 查看 `receiver/logs/qemu-stderr.log`，`ss -ltnp` 查端口，核对 `--migrate-host` |
| 缺少证书文件/证书导出失败 | 未执行 `cert`、证书目录不一致、非 root 或无 `/dev/sev`、hag 路径错误 | 重新 `cert`，确认 root/`sudo -n` 与 `--hag` |
| 两端参数不一致 | mode/policy/mem_mode/mem/cpus 不同 | 使用同一组参数启动 sender/receiver |
| 热迁移 failed/cancelled 或超时 | 证书/固件/策略/内存后端不匹配、QEMU 不支持、带宽低 | 查看两端日志，确认 norm 同参数可迁移，增大 `--migrate-timeout` |
| 迁移 completed 但 guest 卡死 | 目的端复位态挂死、timer/LAPIC 迁移时序问题 | 新工作目录复跑并记录复现性，对比 norm 是否同样发生 |
| SSH 不通但 receiver 串口 seq 仍在递进 | 网络/网卡/SSH 未恢复 | 查看 guest `dmesg` 网卡日志，确认 hostfwd 端口空闲 |
| 部分 vCPU 计数不推进 | vCPU 卡在 fork/exit 或等待 TLB shootdown IPI | 用 `vcpus` 列定位 CPU，查看 `vcpu_load_diag`，复跑 |
| `csv3 模式要求 -M huge1g` | CSV3 NPT 扩展不支持 memfd | 使用 `-M huge1g -G <hugetlbfs 挂载点>` |
| 1G 大页不足 | 空闲大页数小于内存 GB 数 | 调整 `nr_hugepages` 或减小 `-m` |
