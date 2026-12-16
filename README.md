# Supermicro X9DR3-F + Dual E5-2696 v2 + Dual Tesla V100-SXM2 水冷 AI 服务器装机与排障记录

> 纯事实技术实录，按实际排障顺序完整记录现象、根因、操作与实测结果（已更新至第 3 块主板对称八通道 128 GB DDR3-1866 满血上线、八通道本地大模型复测及 7×24 生产落地阶段）。  
> English summary: Headless bring-up, IPMI SOL installation, CH341B 3.3V mod & SPI recovery, Supermicro X9DR3-F BIOS `3.4` + symmetric 8-channel 128 GB DDR3-1866 ECC, dual-V100 NVLink (`290.53 GB/s`, `206.91 TFLOPS` FP16), RTX 2060M 12GB KVM/VFIO passthrough (daytime media search + overnight NVENC transcode), Commander PRO cooling, 512K + BF16 Vision Strata local LLM benchmarks (`Qwen4 UD-Q4_K_M` at `120 tok/s`), and Gemini + Codex dual-AI ops.

## 目录

1. [01 - 硬件点亮、串口装机、换板排障与水冷温控标定](./01-hardware-bringup-and-cooling.md)
2. [02 - 双 V100 PCIe 拆分定位、无 U 盘刷 BIOS 失败记录与 BIOS 3.4 锁死 S5 复盘](./02-dual-v100-bifurcation-and-bios-flash.md)
3. [03 - CH341B 3.3V 改造、双 V100 点亮压测、三卡直通与本地大模型实测](./03-ch341a-recovery-dual-v100-and-llm.md)
4. [04 - 本地 Strata 大模型实测：多档量化、512K 视觉、工具调用、上下文压缩与八通道复测](./04-strata-local-llm-benchmarks.md)
5. [05 - 生产落地与双 AI 运维实录：7×24 业务闭环、八通道满血收官与自动接力换板](./05-production-services-and-dual-ai-ops.md)

---

## 当前线上硬件与软件配置基线（2026-12-16）

| 组件 | 型号 / 规格 | 关键备注 |
|---|---|---|
| **主板（现役板 #3）** | Supermicro X9DR3-F（曙光 OEM） | 3.3V CH341B 16 MB 留底后由 `3.0b` 刷通官方零售 **BIOS `3.4`**（2020-06-30），**BMC `4.28`**（支持 8 条 DIMM 原生测温）；`Above 4G=Enabled`、`CPU2 IOU3=x8x8`、`Slot 4 OPROM=Disabled`、`Intel VT-d=Enabled`、`Boot Mode=Legacy` |
| **退役主板（#1 / #2）** | X9DR3-F（#1 BIOS `3.4` / #2 `3.0a` 料板） | #1 仅 CPU2 内存通道 F/G/H 故障其余完好；#2 确认开机触发电路硬件故障；均已退役 |
| **CPU** | 2× Intel Xeon E5-2696 v2 | 24 核 48 线程，支持 AVX，**不支持 AVX2 / FMA** |
| **内存** | 8× 16 GB = **128 GB DDR3-1866 ECC REG** | Micron `MT36JSF2G72PZ`，**对称 8 通道满插**（`CPU1 A1–D1` 64 GB + `CPU2 E1–H1` 64 GB，待机 `34–39°C`）；单页弱单元（`4 kB`）自动软隔离，0 UE |
| **主力算力 GPU** | 2× NVIDIA Tesla V100-SXM2 16 GB | Volta `sm_70`，双卡 300 GB/s NVLink 底板插 `Slot 4`（双路 Gen3 ×8、NVLink `NV6` 实测双向 **`290.53 GB/s`**、FP16 **`206.91 TFLOPS`**）；专有驱动 `580.196.07` |
| **常驻副卡 GPU** | 1× RTX 2060M 12 GB 魔改卡（`TU106M [10de:1f15]`） | 宿主机绑定 `vfio-pci` 独占 IOMMU 组，KVM + VFIO 直通至独立 Ubuntu 虚拟机（6 vCPU / 16 GiB RAM），白天常驻 MediaDemo Search，夜间借卡跑 HEVC NVENC 转码 |
| **系统盘** | Intel S3610 200 GB SATA SSD | HPE OEM `LK0200GEYMR`，接白色 `I-SATA0` 6Gb/s；GPT + Legacy BIOS；SMART `PASSED`，0 重分配扇区 |
| **数据盘** | 2 TB M.2 NVMe（`SSSTC CA6-8D2048-Q11`） | PCIe 转接卡接入 `Slot 6`（Gen3 ×4），挂载 `/data`；配每日 SMART 增量监控 |
| **电源** | 长城 1250W 全模组（巨龙 GW-EPS1250DA） | 双 CPU 8pin；双卡 ~585W + 双 U 满载期间 12V 最低 `12.084V` |
| **散热与机箱** | CPU + 双 V100 串联水冷 + 双 360 冷排 + Commander PRO | 2020 欧标铝型材卧式机箱（530×495×210 mm）；`x9-fanctl.service` 联合控速，12038 永久上限 50%，双卡满载核心/HBM 仅 **48°C**，日常 `32–36°C` |
| **系统与服务** | Ubuntu Server 24.04.5 LTS（内核 `6.8.0-155`，人工更新模式） | 全程无显示器运维（SSH + IPMI SOL + Tailscale）；双 V100 常驻 Strata `Qwen4 UD-Q4_K_M`（**512K + BF16 视觉**），2060M 常驻 32.6 万照片检索 + 夜间转码，配套自研 Basalt 监控大屏 |

![C17 铝型材水冷机箱外观](./images/01-c17-rack-render.png)

![C17 内部双 360 冷排与水路布局](./images/02-c17-internal-layout.png)

*(更多机箱多角度与爆炸视图见 [`./images/rack-renders/`](./images/rack-renders/)。)*

---

## 问题速查索引

| # | 现象 | 根因 | 解法 | 章节 |
|---|---|---|---|---|
| 1 | 有待机供电、能进 IPMI，但短接与远程均不开机；电源铁丝短接可转 | 二手电源待机/开机触发异常 | 换全新 ATX 电源交叉验证并更换主力电源 | [01-一](./01-hardware-bringup-and-cooling.md#一二手电源铁丝短接能转但带不起主板开机) |
| 2 | 500W 测试电源插双 CPU 卡自检，CPU2 显示 `Not Present` | 单 8pin 电源未给 `JPWR1`（CPU2）供电 | 拆下 CPU2 单路点亮，或使用双 CPU 8pin 电源 | [01-二](./01-hardware-bringup-and-cooling.md#二单-8pin-供电卡自检与用-ipmi-sol-绕过老旧网页-kvm) |
| 3 | Chrome 打开 IPMI 网页 KVM 黑屏，主板响“1 短 + 3 短” | 2013 BMC 仅支持 Java Applet；3 短声为虚拟 USB 枚举正常音 | 放弃网页 KVM，改用 `ipmitool ... sol activate` 纯文本串口 | [01-二](./01-hardware-bringup-and-cooling.md#二单-8pin-供电卡自检与用-ipmi-sol-绕过老旧网页-kvm) |
| 4 | 插入双 V100 底板后卡自检、SOL 无输出 | `Slot 6` 物理顶内存；BIOS 默认关闭 `Above 4G Decoding` | 改插 `Slot 4`/`Slot 2`；先拔卡清 CMOS，进 BIOS 开启 `Above 4G` | [01-三](./01-hardware-bringup-and-cooling.md#三插双-v100-卡死与-slot-6-物理干涉) |
| 5 | 挂载 Ubuntu 原版 ISO 串口黑屏 | 原版镜像未开启串口控制台输出 | `xorriso` 重打包镜像注入 `console=ttyS1,115200n8` + `autoinstall` | [01-四](./01-hardware-bringup-and-cooling.md#四无显示器纯串口远程安装-ubuntu-2404) |
| 6 | 插满 8 条 128G 内存无法开机，单插 `E1` 8 条全正常 | 主板 #1 的 CPU2 内存通道 `F/G/H` 硬件故障 | 换板，或在主板 #1 上采用 CPU1 6 条 + CPU2 `E1/E2` 2 条非对称插法跑满 128 GB | [01-五](./01-hardware-bringup-and-cooling.md#五双路-128g-内存卡自检与换板) / [03-四](./03-ch341a-recovery-dual-v100-and-llm.md#四非对称-128-gb-内存rtx-2060m-12g-直通与单页-ecc-追踪) |
| 7 | 换板改完 IPMI 密码后网页可登，`lanplus` 报 `RAKP 2 HMAC is invalid` | 前任机房残留隐藏 RMCP+ 安全配置 | IPMI 网页执行 `Maintenance → Factory Default` | [01-六](./01-hardware-bringup-and-cooling.md#六二手主板-bmc-清洗与-rakp-2-hmac-is-invalid) |
| 8 | X9 降速到 30% 时风扇反复拉满 100%，常用 `0x70 0x66` 命令返回 `0xcc` | X9 使用独立 raw 调速寄存器；默认 600 RPM 下限触发保护 | 改用 `raw 0x30 0x90 0x5a 0x03`，下调阈值并接入 Commander PRO 分路控速 | [01-七](./01-hardware-bringup-and-cooling.md#七超微-x9-专用调速寄存器与水冷三档热标定) / [03-三](./03-ch341a-recovery-dual-v100-and-llm.md#三双-v100-满血压测与-commander-pro-分路静音定型) |
| 9 | 双 V100 底板设 `x8x8` 后仅识别单卡，切换 `x16 ↔ x8x8` 卡 1/卡 2 轮流出现 | 双卡与底板均健康；早期 BIOS 存在幽灵拆分或 MMIO 不足 | 升级至官方最终版 BIOS `3.4`（`X9DRi0.630`） | [02-一](./02-dual-v100-bifurcation-and-bios-flash.md#一零拆机定位双-v100-只认单卡) / [03-二](./03-ch341a-recovery-dual-v100-and-llm.md#二主板-1-刷通-bios-34mc-reset-cold-救回串口点亮双-v100) |
| 10 | 黑金版 CH341B 编程器实测夹爪电压 `4.8–5.0V` | 黑板批次 SPI I/O 仍走 5V，直夹 3.3V BIOS 有烧板风险 | 挑起 28 脚隔离原焊盘，从 `1117-3.3` 飞线至 28/9 脚并空载复测 `≤3.3V` | [03-一](./03-ch341a-recovery-dual-v100-and-llm.md#一黑金-ch341b-5v-电平改造-33v夹片回退-30a-查明主板-2-死因) |
| 11 | 刷完 BIOS `3.4` 热复位后 SOL 黑屏、BMC 传感器全 `no reading`，但水泵在转 | 刷写独占总线致旧 BMC 轮询假死，主机已停在 BIOS Setup | 切勿拔电，执行 `ipmitool mc reset cold` 重启 BMC 后连 SOL 按方向键唤醒 | [03-二](./03-ch341a-recovery-dual-v100-and-llm.md#二主板-1-刷通-bios-34mc-reset-cold-救回串口点亮双-v100) |
| 12 | 双 V100 锁死旧驱动栈，如何与 RTX 2060M 12G 魔改卡共存 | Linux 容器共享宿主内核无法隔离两套驱动/工作负载 | 宿主机 `vfio-pci` 隔离 2060M，KVM + VFIO 直通独立 Ubuntu 虚拟机运行业务 | [03-四](./03-ch341a-recovery-dual-v100-and-llm.md#四非对称-128-gb-内存rtx-2060m-12g-直通与单页-ecc-追踪) |
| 13 | 128 GB 内存连续运行出现 34 次 CE，全锁死在同一 4 KB 页 `0xc8d23f000` | 单颗 DRAM 固定弱单元，换板重排后再次精准定位并自动软隔离，0 UE 未扩散 | 依赖内核 `HWPoison` 单页软隔离并持续监控 EDAC，重压复测新增 CE/UE 均为 0 | [03-四](./03-ch341a-recovery-dual-v100-and-llm.md#四非对称-128-gb-内存rtx-2060m-12g-直通与单页-ecc-追踪) / [05-二](./05-production-services-and-dual-ai-ops.md#二第-3-块主板满血收官对称八通道-128-gb-ddr3-1866-与单页-ecc-实录) |
| 14 | 换板开机出现 NAS 晚于挂载、2060M VFIO 被监控进程抢占、同步早于客机 SSH | 多服务冷启动竞态（DHCP、监控 `nvidia-smi`、KVM 客机就绪时序冲突） | 为 NAS 挂载加 IPv4 就绪等待、调正 systemd 顺序让 VM 先接管 2060M、为同步加 90s SSH 就绪等待 | [05-三](./05-production-services-and-dual-ai-ops.md#三双-ai-自动接力运维人拧螺丝gemini--codex-跑通全链路) |

---

## 当前状态与下一步

- **生产运行**：3 号主板对称 8 通道 128 GB DDR3-1866 满血上线（systemd 失败单元为 `0`），双 V100 常驻 `Strata + Qwen4 UD-Q4_K_M`（512K + 视觉），2060M 虚拟机白天常驻 32.6 万照片检索、夜间自动借卡跑 HEVC 硬压转码，全链路接入 Basalt 监控大屏与人工更新模式。
- **后续计划**：
  1. 持续跟踪 3 号板长期运行稳定性与夜间自动转码验收表现；
  2. 退役旧主板（#1 瑕疵活板、#2 触发故障料板）二手回血；
  3. 持续迭代本地 Strata + Qwen4 在日常工作流中的长会话工具调度体验。
