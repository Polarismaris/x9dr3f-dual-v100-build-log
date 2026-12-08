# Supermicro X9DR3-F + Dual E5-2696 v2 + Dual Tesla V100-SXM2 水冷 AI 服务器装机与排障记录

> 纯事实技术实录，按实际排障顺序完整记录现象、根因、操作与实测结果。  
> English summary: Headless bring-up, IPMI SOL installation, water-cooling PWM calibration, PCIe `x8x8` bifurcation diagnostics, and BIOS `3.0a → 3.4` troubleshooting log on a Sugon OEM Supermicro X9DR3-F (`Rev 1.11A`) with Dual Xeon E5-2696 v2, 128 GB DDR3-1866 ECC, and Dual Tesla V100-SXM2 16 GB.

## 目录

1. [01 - 硬件点亮、串口装机、换板排障与水冷温控标定](./01-hardware-bringup-and-cooling.md)
2. [02 - 双 V100 PCIe 拆分定位、无 U 盘刷 BIOS 失败记录与 BIOS 3.4 锁死 S5 复盘](./02-dual-v100-bifurcation-and-bios-flash.md)

---

## 硬件与软件配置基线

| 组件 | 型号 / 规格 | 关键备注 |
|---|---|---|
| **主板（现用板 #2）** | Supermicro X9DR3/i-F（曙光 OEM，Rev 1.11A） | 原始 BIOS `3.0a` (2013-10-10)，BMC `4.14` (2014-03-03)；支持读取全部 8 条 DIMM 温度；SPI Flash 为 16 MB 3.3V SOP-8 208mil（`N25Q128A / MT25QL128`，贴纸 `X9DRi 3.731`） |
| **主板（淘汰板 #1）** | Supermicro X9DR3-F（曙光 OEM） | BIOS `3.2a` (2015-07-09)，BMC `04.06` (2013-04-03)；CPU2 内存通道 F/G/H 硬件故障 |
| **CPU** | 2× Intel Xeon E5-2696 v2 | 24 核 48 线程，支持 AVX，**不支持 AVX2**；`coretemp` 临界值 79°C |
| **内存** | 8× 16 GB = 128 GB DDR3-1866 ECC REG | Micron `MT36JSF2G72PZ-1G9`，系统可用约 125 GiB |
| **GPU** | 2× NVIDIA Tesla V100-SXM2 16 GB | Volta `sm_70`，双卡 300 GB/s NVLink 转接底板（占单条 PCIe x16，需 `x8x8` 拆分）；专有驱动最高 `R580`（实装 `580.196.07`），不兼容 `nvidia-open` |
| **系统盘** | Intel S3610 200 GB SATA SSD | HPE OEM `LK0200GEYMR`，接白色 `I-SATA0` 6Gb/s；GPT + Legacy BIOS 启动；SMART `PASSED`，0 重分配扇区 |
| **数据盘** | 2 TB M.2 NVMe（`SSSTC CA6-8D2048-Q11`） | PCIe 转接卡接入，按 UUID 挂载 `/data`；初始化前 SMART `0E=72`、`03=100%`、`critical_warning=0`，配每日增量告警 |
| **电源** | 长城 1250W 全模组（巨龙 GW-EPS1250DA） | 双 CPU 8pin；实测 12V/5V/3.3V/5VSB/VBAT 传感器全正常 |
| **散热与机箱** | CPU + 双 V100 全串联水冷 + 双 360 冷排 | 2020 欧标铝型材定制卧式机箱 |
| **系统与运维** | Ubuntu Server 24.04.5 LTS（内核 `6.8.0-139`） | 无本地显示器，全程 SSH + IPMI Web + IPMI SOL（COM2, `115200 8N1`） |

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
| 6 | 插满 8 条 128G 内存无法开机，单插 `E1` 8 条全正常 | 主板 #1 的 CPU2 内存通道 `F/G/H` 硬件故障 | 更换主板 #2，128G 一次点亮 | [01-五](./01-hardware-bringup-and-cooling.md#五双路-128g-内存卡自检与换板) |
| 7 | 换板改完 IPMI 密码后网页可登，`lanplus` 报 `RAKP 2 HMAC is invalid` | 前任机房残留隐藏 RMCP+ 安全配置 | IPMI 网页执行 `Maintenance → Factory Default` | [01-六](./01-hardware-bringup-and-cooling.md#六二手主板-bmc-清洗与-rakp-2-hmac-is-invalid) |
| 8 | X9 降速到 30% 时风扇反复拉满 100%，常用 `0x70 0x66` 命令返回 `0xcc` | X9 使用独立 raw 调速寄存器；默认 600 RPM 下限触发保护 | 改用 `raw 0x30 0x90/0x91 0x5a 0x03`，下调阈值至 `375/300/225 RPM` | [01-七](./01-hardware-bringup-and-cooling.md#七超微-x9-专用调速寄存器与水冷三档热标定) |
| 9 | 双 V100 底板设 `x8x8` 后仅识别单卡，切换 `x16 ↔ x8x8` 卡 1/卡 2 轮流出现 | 双卡与底板均健康；`3.0a` 早期 BIOS 存在幽灵拆分菜单，未初始化第二根端口 | 需升级至官方最终版 BIOS `3.4` | [02-一](./02-dual-v100-bifurcation-and-bios-flash.md#一零拆机定位双-v100-只认单卡) |
| 10 | 物理 U 盘执行 `AFUDOSU` 全项 `done` 刷入 BIOS `3.4`，冷重启后锁死 S5 不开机 | 跨 7 年刷写时省去 `/FDT /MER /OPR` 与 `JPME1/JPME2` 跳线（最终原因待外读芯片确认） | 使用 CH341A（3.3V）+ SOP8 免焊夹双读备份并写回 `3.0a` 恢复后，再评估整片烧写完整 `3.4` | [02-三](./02-dual-v100-bifurcation-and-bios-flash.md#三实体-u-盘全项-done-刷写-bios-34-后锁死-s5) |

---

## 当前状态

- 主板 #2 已断电拔除交流电源静置，等待 CH341A（3.3V）编程器与 SOP8 208mil 烧录夹到货后执行芯片级恢复与双 V100 验证。
- 恢复完成后将在本仓库补充 `03-ch341a-recovery-and-dual-v100.md`。
