![avatar](../../images/openEuler.png)

版权所有 © 2026 openEuler社区
您对“本文档”的复制、使用、修改及分发受知识共享(Creative Commons)署名—相同方式共享4.0国际公共许可协议(以下简称“CC BY-SA 4.0”)的约束。为了方便用户理解，您可以通过访问https://creativecommons.org/licenses/by-sa/4.0/ 了解CC BY-SA 4.0的概要 (但不是替代)。CC BY-SA 4.0的完整协议内容您可以访问如下网址获取：https://creativecommons.org/licenses/by-sa/4.0/legalcode。

## 修订记录

| 日期 | 修订版本 | 修改描述 | 作者 |
| --- | --- | --- | --- |
| 2026-12-22 | V1.0 | 完成 | 朱涛 |


**关键词**：KASandbox，Sandbox-Shim，AgentENV，CubeSandbox，cri-multiplex，CRI，Kubernetes，生态接入

**摘要**：本报告针对openEuler 24.03 LTS-SP5环境下KASandbox Sandbox-runtime 统一适配层对接多沙箱生态需求开展测试，覆盖安装部署，资料测试，功能测试，性能测试等测试活动。基于Kungpeng 950-7592C硬件环境进行测试，全部问题均已解决，测试通过。

# 1 特性概述

(1) **统一生态适配层与多入口接入**：Sandbox-Shim 以 cri-multiplex 为统一入口，将 CRI 生命周期请求和管理面请求路由至 AgentENV、CubeSandbox 等后端，并把后端运行时、模板规格、策略与状态差异收敛在适配层。

(2) **AgentENV 生态接入**：对接 AgentENV 0.2.4 及其 CRI runtime。

(3) **CubeSandbox 生态接入**：对接 CubeSandbox 0.7.2 的 cubelet、Cube API、Cube Master。

# 2 特性测试信息

| 版本名称 | 测试起始时间 | 测试结束时间 |
| --- | --- | --- |
| KASandbox E2B 沙箱性能优化（KASandbox 1.1.6.1、cubesandbox-0.7.2-6、agentenv-0.2.4-12、openEuler 24.03 LTS-SP5） | 2026-11-23 | 2026-12-22 |

后端为 CubeSandbox 0.7.2、AgentENV 0.2.4


硬件环境信息如下：

| 硬件型号 | 硬件配置信息 | 备注 |
| --- | --- | --- |
| TaiShan 500 | Kunpeng 950 7592C，DDR5 6400MT/s *24, Nvme 3.5T *2 | openEuler 24.03 LTS-SP5，KASandbox K8S部署 |

# 3 测试结论概述

## 3.1 测试整体结论

本次测试验证了统一适配层连接 AgentENV 与 CubeSandbox 的可行性：两路后端的 CRI 生命周期、K8s 单节点 Pod 主路径、基础幂等、同步执行或 SDK 执行面以及暂停/检查点管理能力，及性能劣化百分比P95控制在5%左右。特性共识别70个问题，已全部完成闭环验收，综合评估，新增特性及性能质量良好，测试通过。


| 测试活动 | 测试子项 | 活动评价 |
| --- | --- | --- |
| 功能测试 | 继承特性测试 | 不涉及（新增 Shim 适配能力） |
| 功能测试 | 新增特性测试 | 质量良好 |
| 兼容性测试 | 多平台/多发行版兼容 | 不涉及 |
| DFX专项测试 | 性能测试 | 质量良好 |
| DFX专项测试 | 可靠性/韧性测试 | 质量良好|
| DFX专项测试 | 安全测试 | 质量良好 |
| 资料测试 | 文档有效性 | 质量良好 |
| 其他测试 | 安装部署、多入口与辅助测试 | 质量良好|

## 3.2 约束说明

**能力与入口约束**：AgentENV 的 CRI ExecSync 未实现，不涉及评估，不支持流式 Exec/Attach/PortForward/CRI logs；当前多容器逻辑投影共享 VM。

## 3.3 问题分析

### 3.3.1 问题统计

本次统计验证了限定范围内 issue 的构成与闭环情况：共 70 项，KASandbox 59 项、CubeSandbox 11 项；严重 8 项、主要 16 项、次要 38 项、不重要 8 项。截至 2026-12-23，70 项已全部完成验收。下表列出全部问题。

| 问题单号 | 问题描述 | 问题级别 | 当前状态 |
| --- | --- | --- | --- |
| [KASandbox #131](https://atomgit.com/src-openeuler/KASandbox/issues/131) | [KASandbox][AgentENV][性能] mux 在 AgentENV stop/remove 与 create 的 P95 损耗超 5%：stop/remove 因状态持久化，create 因 GetRuntime 后仍有 state/route 残差（remove c100 最高 202.36%） | 主要 | 已验收 |
| [KASandbox #129](https://atomgit.com/src-openeuler/KASandbox/issues/129) | [KASandbox][AgentENV][性能] CRI 创建路径同步调用 GetRuntime 取网络，每次创建固定多付约 195 ms | 主要 | 已验收 |
| [KASandbox #128](https://atomgit.com/src-openeuler/KASandbox/issues/128) | [KASandbox][AgentENV][可靠性] 只读的网络投影刷新失败会销毁已创建沙箱，runtime 抖动被放大成创建失败循环 | 主要 | 已验收 |
| [KASandbox #127](https://atomgit.com/src-openeuler/KASandbox/issues/127) | [KASandbox][AgentENV][可靠性] PodSandboxStatus 在值拷贝上刷新网络且不回写，地址变化后 Pod 假 NotReady 无法自愈 | 次要 | 已验收 |
| [KASandbox #111](https://atomgit.com/src-openeuler/KASandbox/issues/111) | [一致性对齐或能力范围确认][Cube][AgentENV]Admin v2 / CRI Runtime 能力矩阵不完整且跨后端不一致：公共契约、后端 PRD、指南与实现四方偏差 | 次要 | 已验收 |
| [KASandbox #110](https://atomgit.com/src-openeuler/KASandbox/issues/110) | [Cube][K8S] 正常删除 Pod 后 route 永久残留，state/内存随 Pod 数无界增长 | 次要 | 已验收 |
| [KASandbox #109](https://atomgit.com/src-openeuler/KASandbox/issues/109) | [AgentENV][K8S]cri-multiplex 重启后同 Pod UID 重建永久 AlreadyExists（request_fingerprint 持久化损坏） | 次要 | 已验收 |
| [KASandbox #108](https://atomgit.com/src-openeuler/KASandbox/issues/108) | [Cube][K8S] native sandbox 消失后 CRI 仍报 SANDBOX_READY，Pod 假 Ready、数据面静默失联 | 次要 | 已验收 |
| [KASandbox #107](https://atomgit.com/src-openeuler/KASandbox/issues/107) | [AgentENV][P1] CRI ExecSync 未实现，K8s exec 探针恒失败；应按 PRD 实现并避免 Cube 的超时孤儿问题 | 次要 | 已验收|
| [KASandbox #106](https://atomgit.com/src-openeuler/KASandbox/issues/106) | [Cube]CRI ExecSync 超时后不终止 guest 进程，K8s exec 探针产生并累积孤儿进程 | 次要 | 已验收 |
| [KASandbox #105](https://atomgit.com/src-openeuler/KASandbox/issues/105) | [风险][Cube] Admin v2 GetSandboxRuntime.hostIp 可能返回 link-local 地址（当前无消费路径，未来有拼接风险） | 不重要 | 已验收 |
| [KASandbox #104](https://atomgit.com/src-openeuler/KASandbox/issues/104) | [易用性] [AgentENV] 安装/激活脚本健康检查应静默重试，避免每秒打印 curl 连接失败 | 不重要 | 已验收 |
| [KASandbox #103](https://atomgit.com/src-openeuler/KASandbox/issues/103) | [Webhook ][Cube][AgentENV]Webhook 注解契约实现不完整且两端不一致：公共 sandbox.cri/* 未落地，后端私有键与 PRD/指南冲突 | 严重 | 已验收 |
| [KASandbox #101](https://atomgit.com/src-openeuler/KASandbox/issues/101) | [AgentENV]CRI 客户端超时后创建继续，pending sandbox 无自动收敛，需人工清理 | 次要 | 已验收 |
| [KASandbox #100](https://atomgit.com/src-openeuler/KASandbox/issues/100) | [AgentENV][K8S]native sandbox 丢失后同 Pod UID 重建永久失败（operation_id 复用 + tombstone） | 次要 | 已验收 |
| [KASandbox #99](https://atomgit.com/src-openeuler/KASandbox/issues/99) | 【AgentEnv】KubeKey 建 K8S 时强制把 iptables 切到 legacy，导致 AgentENV 0.2.4 非 root 运行无法创建 Sandbox（首个 AgentENV Pod 必失败） | 次要 | 已验收 |
| [KASandbox #98](https://atomgit.com/src-openeuler/KASandbox/issues/98) | [AgentENV][K8S][P1] K8S 路径未提供 sandbox envd /proxy 鉴权能力，默认 secure=false 且无法开启 | 严重 | 已验收 |
| [KASandbox #97](https://atomgit.com/src-openeuler/KASandbox/issues/97) | [KASandbox][AgentENV] 删除 Pod 后 CRI/state 保留 tombstone，state 随删除次数无界增长并拖慢 Pod Ready | 次要 | 已验收 |
| [KASandbox #96](https://atomgit.com/src-openeuler/KASandbox/issues/96) | [AgentENV] K8S 路径 sandbox 固定 24h TTL 且 timeout 可提前删除，删除后 kubelet 无法重建 | 次要 | 已验收 |
| [KASandbox #95](https://atomgit.com/src-openeuler/KASandbox/issues/95) | [AgentENV][Admin] GetSandboxRuntime 的 Pod 归属字段恒为空，调用方无法关联 Pod | 次要 | 已验收 |
| [KASandbox #94](https://atomgit.com/src-openeuler/KASandbox/issues/94) | [AgentENV][K8S] Admin v2 PauseSandbox 成功后 kubelet 立即删除 sandbox，Pause 语义不可用，且影响可靠性场景 | 次要 | 已验收 |
| [KASandbox #93](https://atomgit.com/src-openeuler/KASandbox/issues/93) | [AgentENV&Cube][Docs] K8S 路径缺少能力边界说明：resources/env/command/多容器/exec 探针会静默失效 | 次要 | 已验收 |
| [KASandbox #92](https://atomgit.com/src-openeuler/KASandbox/issues/92) | [AgentENV&Cube][K8S] Pod resources/limits 不作用于 sandbox VM，实际规格恒为模板值，容量规划失真 | 次要 | 已验收 |
| [KASandbox #91](https://atomgit.com/src-openeuler/KASandbox/issues/91) | [AgentENV] CRI 能力边界报错不一致：kubectl logs 返回 0，exec/attach/cp/port-forward 仅 generic error | 次要 | 已验收 |
| [KASandbox #90](https://atomgit.com/src-openeuler/KASandbox/issues/90) | [AgentENV] §7.3 agentenv-verify 与 e2b-webhook 注解契约不一致，cri/webhook 验收在创建 Pod 前失败 | 次要 | 已验收 |
| [KASandbox #89](https://atomgit.com/src-openeuler/KASandbox/issues/89) | [AgentENV] e2b-webhook 对不存在的模板 fail-open，dry-run 仍放行且无准入命中日志 | 次要 | 已验收 |
| [KASandbox #88](https://atomgit.com/src-openeuler/KASandbox/issues/88) | [AgentENV] 删除 Pod 后 CRI Sandbox 残留 NotReady，Firecracker VM 进程不回收（D-13） | 主要 | 已验收 |
| [KASandbox #87](https://atomgit.com/src-openeuler/KASandbox/issues/87) | 【质量加固】admin pause 把运行中沙箱快照写进基础模板构建目录并写坏该模板，此后用该模板创建沙箱一律 500 | 次要 | 已验收 |
| [KASandbox #86](https://atomgit.com/src-openeuler/KASandbox/issues/86) | 【质量加固】cri-multiplex AdminPause/AdminCheckpoint 无条件返回 snapshot_persisted=true，orchestrator 侧却查不到暂停快照 | 主要 | 已验收 |
| [KASandbox #85](https://atomgit.com/src-openeuler/KASandbox/issues/85) | [文档] 《AgentENV 使用与部署指南》798 行版逐段复核：38 项问题汇总（P1 6 项） | 次要 | 已验收 |
| [KASandbox #84](https://atomgit.com/src-openeuler/KASandbox/issues/84) | 【文档缺陷】Cube 使用文档 15 组章节不可执行/缺前置与判据：安装主路径、K8S、webhook、压测、SDK 与附录 | 不重要 | 已验收 |
| [KASandbox #83](https://atomgit.com/src-openeuler/KASandbox/issues/83) | 【缺陷】run_stability 压测脚本等待/判据/清理不完整：90 秒固定等待、失败仍打印 ALL_STABILITY_OK 且残留模板快照 | 不重要 | 已验收 |
| [KASandbox #78](https://atomgit.com/src-openeuler/KASandbox/issues/78) | 【文档缺陷】§9.3 SandboxSched agent 章节不可执行：当前 main 已移除 flux-sandbox-agent，smoke 脚本两仓均不存在 | 不重要 | 已验收 |
| [KASandbox #77](https://atomgit.com/src-openeuler/KASandbox/issues/77) | 【缺陷】同机先部署 Cube/Harbor 再部署 KubeKey：firewalld 退出清理清空 Docker NAT/filter 链，Harbor 与镜像上传/拉取中断 | 严重 | 已验收 |
| [KASandbox #76](https://atomgit.com/src-openeuler/KASandbox/issues/76) | 【S2】POST /sandboxes/transform 用 AdminToken 认证必 panic（team not found in context）并返回 500 | 次要 | 已验收 |
| [KASandbox #75](https://atomgit.com/src-openeuler/KASandbox/issues/75) | 【文档】e2b-webhook 安装章节不可执行：§8.4 缺命令/验收/回退，§8.3 与 §8.4 能力口径矛盾，缺 Harbor CA 与 containerd 前置 | 主要 | 已验收 |
| [KASandbox #74](https://atomgit.com/src-openeuler/KASandbox/issues/74) | 【缺陷】e2b-webhook provider resolve 失败时静默放行：cube Pod 卡 ContainerCreating，错误指向 runtime 参数 | 主要 | 已验收 |
| [KASandbox #73](https://atomgit.com/src-openeuler/KASandbox/issues/73) | 【缺陷】e2b-webhook Helm chart 默认值不适配单节点 K8S：nodeAffinity 强制 api 标签且未注入 CUBE_API_URL | 严重 | 已验收 |
| [KASandbox #72](https://atomgit.com/src-openeuler/KASandbox/issues/72) | 【缺陷】e2b-webhook 部署脚本无法按文档完成首次安装：deploy.sh 无执行位、不建 e2b 命名空间、MWC 先于证书创建且改写 Helm 模板 | 次要 | 已验收 |
| [KASandbox #71](https://atomgit.com/src-openeuler/KASandbox/issues/71) | 【S3】cube 创建异步落盘且恢复不接管未知沙箱，崩溃或写盘失败后 Cubelet 沙箱永久孤儿 | 次要 | 已验收 |
| [KASandbox #70](https://atomgit.com/src-openeuler/KASandbox/issues/70) | 【S2】cube-verify/lib/common.sh 按陈旧 PID 文件盲杀并用 pkill -f 宽匹配，可误杀共享节点进程 | 次要 | 已验收 |
| [KASandbox #69](https://atomgit.com/src-openeuler/KASandbox/issues/69) | 【S2】Cube 引擎经未鉴权 envd 以 root 执行命令：节点内任意进程可直连沙箱 49983 取得 root shell | 次要 | 已验收 |
| [KASandbox #68](https://atomgit.com/src-openeuler/KASandbox/issues/68) | 【S2】cube-verify/run_stability.sh 无条件改写 cubelet 生产配额并重启服务，无备份无还原 | 次要 | 已验收 |
| [KASandbox #67](https://atomgit.com/src-openeuler/KASandbox/issues/67) | 【S2】cube ExecSync 把 envd stdout/stderr 无上限累积到内存，超大输出可 OOM cri-multiplex | 次要 | 已验收 |
| [KASandbox #66](https://atomgit.com/src-openeuler/KASandbox/issues/66) | 【S2】deploy/uninstall-nomad.sh 默认 dry-run 仍执行 nomad job stop -purge 与 rm -rf /data/nomad/alloc | 次要 | 已验收 |
| [KASandbox #55](https://atomgit.com/src-openeuler/KASandbox/issues/55) | 【缺陷】cri-multiplex 在 Cube-only 部署下删除 cube Pod 卡 Terminating：e2b 引擎恒失败导致 ListPodSandbox 整体报错 | 严重 | 已验收 |
| [KASandbox #54](https://atomgit.com/src-openeuler/KASandbox/issues/54) | 【S2】cri-multiplex e2b 引擎把 envd X-Access-Token、请求体与 streaming token 明文写入日志 | 次要 | 已验收 |
| [KASandbox #53](https://atomgit.com/src-openeuler/KASandbox/issues/53) | 【缺陷】KubeKey 部署 K8S 时静默覆盖 /usr/bin/containerd（Docker 25.0.5 静态包自带、无 rpm 属主）并新建 containerd.service，与既往 Docker 共用同一二进制路径 | 次要 | 已验收 |
| [KASandbox #52](https://atomgit.com/src-openeuler/KASandbox/issues/52) | 【缺陷】k8s-deploy.sh 未传 -cube-enabled/-cubelet-address、不建 cube RuntimeClass、不切 kubelet endpoint，与安装指南 §8.2 承诺不符（Cube 场景 K8S 部署不可用） | 次要 | 已验收 |
| [KASandbox #51](https://atomgit.com/src-openeuler/KASandbox/issues/51) | 【S2】API 创建沙箱时 Info 日志明文输出 envd_access_token 与 env_vars/metadata，泄漏令牌可直接通过 envd 鉴权 | 次要 | 已验收 |
| [KASandbox #37](https://atomgit.com/src-openeuler/KASandbox/issues/37) | 【文档缺陷】§6.3「HTTPS 自签 CA」两个方案都没有执行命令，照抄后服务正常但 create-from-image 仍 x509 失败 | 主要 | 已验收 |
| [KASandbox #36](https://atomgit.com/src-openeuler/KASandbox/issues/36) | 【缺陷】`harbor_wait_healthy()` 无超时上限，Harbor 起不来时 `--deploy harbor` 永久挂起且无任何诊断 | 次要 | 已验收 |
| [KASandbox #35](https://atomgit.com/src-openeuler/KASandbox/issues/35) | 【缺陷】Harbor 的 nginx 固定发布宿主 80，与 CubeProxy（host 网络）冲突，指南场景下 `--deploy harbor` 必然失败 | 主要 | 已验收 |
| [KASandbox #34](https://atomgit.com/src-openeuler/KASandbox/issues/34) | 【缺陷】`HARBOR_DATA_DIR` 默认 `/data`，卸载 Harbor 会 `rm -rf /data`，连带删除 cubesandbox 的全部数据（P0） | 次要 | 已验收 |
| [KASandbox #33](https://atomgit.com/src-openeuler/KASandbox/issues/33) | 【文档缺陷】文档三处 `cd /opt/e2b-infra && ./build.sh` 路径不存在，实际文件在 `/opt/e2b-infra/standard/build.sh`（实测 rc=127） | 主要 | 已验收 |
| [KASandbox #32](https://atomgit.com/src-openeuler/KASandbox/issues/32) | Harbor 部署缺少「下载 → 部署」的完整独立流程：无单独安装指引，`--download` 也无法只下 Harbor | 主要 | 已验收 |
| [KASandbox #31](https://atomgit.com/src-openeuler/KASandbox/issues/31) | 【文档缺陷】安装文档缺少面向用户的 openfuyao 对接指南（§5.4 仅为调试片段，共 10 个子项） | 不重要 | 已验收 |
| [KASandbox #19](https://atomgit.com/src-openeuler/KASandbox/issues/19) | 【缺陷】安装文档「最小自检」与「验证控制面」口径分裂：检查组件不同、判据缺失，且 §5.3 全部 \|\| true 会掩盖失败 | 次要 | 已验收 |
| [KASandbox #17](https://atomgit.com/src-openeuler/KASandbox/issues/17) | 【缺陷】安装文档缺少「依赖容器超时/半初始化」的排查与恢复指引，用户重跑必失败且无从自救 | 次要 | 已验收 |
| [CubeSandbox #11](https://atomgit.com/src-openeuler/CubeSandbox/issues/11) | 【缺陷】EPOL 重建 cubesandbox 时组件版本键退化为 release tag，同版本升级 install.sh 跳过 guest 镜像拷贝，建沙箱 100% 失败 | 不重要 | 已验收 |
| [CubeSandbox #10](https://atomgit.com/src-openeuler/CubeSandbox/issues/10) | 【缺陷】cubesandbox-0.7.2 RPM 的 guest 镜像缺陷库（4 个 soname 悬空）、缺基础目录（/run 等）、缺 libseccomp，cube-init 引导即 panic，模板创建全部失败（P0） | 严重 | 已验收 |
| [CubeSandbox #9](https://atomgit.com/src-openeuler/CubeSandbox/issues/9) | 【缺陷】install-internal-meta.sh 写出的 /etc/cube/cube-api.env 没有任何服务读取，按 §5.4 重启 cube-api 后 9 个 /internal 接口全部 401 | 主要 | 已验收 |
| [CubeSandbox #8](https://atomgit.com/src-openeuler/CubeSandbox/issues/8) | 【缺陷】MySQL 首次初始化被 80 秒健康检查预算打断，容器半初始化后进入崩溃循环，one-click 安装永久失败，不止 MySQL：minio-postcheck.sh、redis-postcheck.sh、cube-egress-postcheck.sh 都是 40 2，第 11 次执行时 minio 因此进入 9 次重启循环 | 次要 | 已验收 |
| [CubeSandbox #7](https://atomgit.com/src-openeuler/CubeSandbox/issues/7) | 【优化】PR#5 质量加固：空间预检 du 排除失效 + release-manifest 摘要与包内二进制不一致且无校验 | 不重要 | 已验收 |
| [CubeSandbox #6](https://atomgit.com/src-openeuler/CubeSandbox/issues/6) | 【缺陷】PR#4 暂存 tar 会把 cubeletmnt/mnt 的 nsfs 挂载点打进暂存树，非首次安装时 cp 回写报 Operation not permitted（阻断重装/升级） | 主要 | 已验收 |
| [CubeSandbox #5](https://atomgit.com/src-openeuler/CubeSandbox/issues/5) | 【缺陷】PR#4 补丁的 tar --exclude=one-click 过匹配，安装会删除 scripts/one-click 并 chmod 失败（阻断安装） | 主要 | 已验收 |
| [CubeSandbox #4](https://atomgit.com/src-openeuler/CubeSandbox/issues/4) | 【缺陷】cubesandbox-0.7.2 RPM 未携带 release-manifest.json / VERSION.txt，install.sh 在组件清点阶段静默退出（阻断安装） | 主要 | 已验收 |
| [CubeSandbox #3](https://atomgit.com/src-openeuler/CubeSandbox/issues/3) | 【缺陷】cubesandbox-0.7.2 RPM 打包了空的 CubeS3lvol 目录，install.sh 读取 VERSION 失败后静默退出 rc=2（阻断安装，无报错） | 主要 | 已验收 |
| [CubeSandbox #2](https://atomgit.com/src-openeuler/CubeSandbox/issues/2) | 【缺陷】cubesandbox-0.7.2 RPM 的 install.sh 依赖 sandbox-package.tar.gz，包内未提供，安装必然中断（P0） | 严重 | 已验收 |
| [CubeSandbox #1](https://atomgit.com/src-openeuler/CubeSandbox/issues/1) | cubesandbox的install.sh脚本执行100%失败，怀疑是RPM包构建的问题 | 严重 | 已验收 |

问题统计汇总如下（百分比按 70 项计算，四舍五入至小数点后一位）：

| 统计维度 | 问题总数 | 严重 | 主要 | 次要 | 不重要 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 数目 | 70 | 8 | 16 | 38 | 8 |
| 百分比 | 100% | 11.4% | 22.9% | 54.3% | 11.4% |

| 来源仓库 | 问题数 | 已验收 | 待办 | 严重 | 主要 | 次要 | 不重要 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| KASandbox（src-openeuler/KASandbox，排除 #139） | 59 | 59 | 0 | 5 | 11 | 37 | 6 |
| CubeSandbox（src-openeuler/CubeSandbox） | 11 | 11 | 0 | 3 | 5 | 1 | 2 |
| 合计 | 70 | 70 | 0 | 8 | 16 | 38 | 8 |

### 3.3.2 遗留问题影响以及规避措施

无

# 4 详细测试结论

## 4.1 功能测试

本节验证了 Shim 接入后的新增生态适配功能，包括统一入口、两个后端的主生命周期、幂等、暂停/检查点、资源回收等。
### 4.1.1 继承特性测试结论

不涉及。

### 4.1.2 新增特性测试结论

| 序号 | 组件/特性名称 | 特性质量评估 | 备注 |
| --- | --- | --- | --- |
| 1 | 统一适配入口与双后端路由（CRI、K8s、原生对照） | <font color=green>■</font> | 验证了 两后端 CRI 生命周期可用，K8s 单节点可创建 Pod 并达到 Ready，AgentENV与 Cube 原生能力可执行；|
| 2 | AgentENV CRI/K8s 生命周期| <font color=green>■</font>| 验证了 PodSandbox、Container 的创建/启动/停止/删除、Ready 主路径及正常同 UID 幂等复用； |
| 3 | CubeSandbox CRI/K8s 生命周期| <font color=green>■</font> | 验证了 CRI 与 K8s 主路径、ExecSync 正常同步调用返回真实输出；|
| 4| 模板、资源规格与策略注入契约 | <font color=green>■</font> | 验证了 Webhook、RuntimeClass、模板规格及策略注解可进入创建链路的范围与限制；|


## 4.2 兼容性测试结论

不涉及

## 4.3 DFX专项测试结论

### 4.3.1 性能测试结论

| runtime | 动作 | 并发 | 成功 trace n | loss P50 (ms) | work P50 (ms) | P50(loss)/P50(work) (%) | loss P95 (ms) | work P95 (ms) | P95(loss)/P95(work) (%) | 判定 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| cube | create | c100 | 300 | 39.179 | 872.395 | 4.49 | 57.721 | 1048.727 | 5.50 | ok |
| cube | exec | c100 | 300 | 0.031 | 54.705 | 0.06 | 0.355 | 94.897 | 0.37 | ok |
| cube | stop | c100 | 300 | 14.263 | 577.596 | 2.47 | 22.245 | 629.305 | 3.53 | ok |
| cube | remove | c100 | 300 | 14.269 | 564.910 | 2.53 | 20.982 | 633.748 | 3.31 | ok |
| cube | pause | c100 | 300 | 11.076 | 6798.615 | 0.16 | 17.919 | 15989.670 | 0.11 | ok |
| cube | checkpoint | c100 | 300 | 0.403 | 7281.475 | 0.01 | 2.273 | 16944.395 | 0.01 | ok |
| agentenv | create | c100 | 300 | 11.339 | 579.445 | 1.96 | 18.561 | 1092.407 | 1.70 | ok |
| agentenv | stop | c100 | 300 | 6.625 | 298.861 | 2.22 | 11.483 | 418.090 | 2.75 | ok |
| agentenv | remove | c100 | 300 | 13.207 | 307.679 | 4.29 | 20.725 | 400.724 | 5.17 | ok |
| agentenv | pause | c100 | 300 | 0.057 | 1397.334 | 0.00 | 0.174 | 2366.939 | 0.01 | ok |
| agentenv | checkpoint | c100 | 300 | 0.047 | 1446.623 | 0.00 | 0.098 | 1642.917 | 0.01 | ok |

说明：判断标准是通过shim层相对直接访问runtime，性能劣化百分位在5%左右，上下0.5%当作合理误差区间



### 4.3.2 可靠性/韧性测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 组件与节点重启、native 丢失、并发超时 | 采用进程 SIGKILL、mux/kubelet 重启、删除 native、并发创建超时等方式核对 CRI 状态、native、state 与 route；|<font color=green>■</font>
| 正常路径重复提交幂等 | 验证了正常重复提交可复用同一沙箱而不产生第二份 native；|<font color=green>■</font>
| 组删除回收与状态一致性 | 验证了正常删除后应回收 route、native、容器记录及状态文件；|<font color=green>■</font> 

### 4.3.3 安全测试结论

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 鉴权与策略参数 | 验证e2b token的配置和生效能力；|<font color=green>■</font>
| 敏感信息 | 验证组件日志，信息结构体无敏感信息暴露；|<font color=green>■</font>


## 4.4 资料测试结论

公开资料链接如下：

| 资料名称 | 内容说明 | 文档链接 | 测试结论 |
| --- | --- | --- |--- |
| AgentENV 使用与部署指南 | AgentENV 安装部署、模板、K8s /KASandbox 对接和能力边界说明 | [docs/zh/agentenv_user_guide.md](https://atomgit.com/openeuler/KASandbox/blob/master/docs/zh/agentenv_user_guide.md) |<font color=green>■</font> 
| Cube 使用文档  | CubeSandbox 安装、Cube 组件、Webhook、模板与沙箱使用说明 | [docs/zh/cube_user_guide.md](https://atomgit.com/openeuler/KASandbox/blob/master/docs/zh/cube_user_guide.md) |<font color=green>■</font> 


## 4.5 其他测试结论

本节验证了与部署、运维辅助脚本等内容

| 测试类型 | 测试内容 | 测试结论 |
| --- | --- | --- |
| 安装部署与升级卸载 | Cube/AgentEnv  RPM 安装/卸载、guest 镜像与依赖库完整性、Webhook 部署脚本及 K8s 部署参数等 | <font color=green>■</font>  


# 5 测试执行

## 5.1 测试执行统计数据

| 版本名称 | 测试用例数 | 用例执行结果 | 发现问题单数 |
| --- | --- | --- | --- |
| openEuler 24.03 LTS-SP5 | 353 | PASS | 70 |

## 5.2 后续测试建议

NA

# 6 附件

NA
