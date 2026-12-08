# 01 - 硬件点亮、串口装机、换板排障与水冷温控标定

> 涉及硬件：Supermicro X9DR3-F（主板 #1、主板 #2）、双路 Xeon E5-2696 v2、128 GB DDR3-1866 ECC、长城 1250W（巨龙 GW-EPS1250DA）、Tesla V100-SXM2 16 GB、双 360 串联水冷。

---

## 一、二手电源铁丝短接能转，但带不起主板开机

首次组装通电后，风扇和水泵不转，主板电源指示灯也不亮。主板实际存在待机供电，心跳灯 `DM1` 正常闪烁，管理网口亮灯且浏览器可打开 IPMI 后台，但无论在网页点击开机、命令行发送 `power on`，还是用螺丝刀短接主板 `JF1` 1–2 开机针脚，主机都没有反应。

把二手长城 1250W 电源拆下来，用铁丝短接 24pin 的 `PS_ON#` 与 `GND`，电源风扇能够空载起转。随后拔除显卡、硬盘和多余内存，将主板移出机架放在纸箱上裸测（仅保留单 CPU、单条内存和 24pin 供电），反复短接 `JF1` 仅偶发点亮过一次，关机后再次彻底无响应，IPMI 远程开机始终无效。

![2013 年曙光定制版 IPMI 管理后台](./images/04-sugon-ipmi-2013.jpg)

![X9DR3-F 单 CPU 裸板最小测试标注图](./images/03-x9dr3f-bare-test-guide.png)

电源空载铁丝短接能转，并不能排除待机供电老化或开机触发异常的问题。为了交叉验证，购入一颗全新 500W 直出 ATX 电源替换测试。接上新电源后，螺丝刀轻碰 `JF1` 立即开机，IPMI 远程开机也秒级响应，确认故障源是第一颗二手 1250W 电源。后续换上第二颗长城 1250W 电源，IPMI 读取各路电压（12V、5V、3.3V、5VSB、VBAT）全部正常。

---

## 二、单 8pin 供电卡自检，与用 IPMI SOL 绕过老旧网页 KVM

换上 500W 测试电源插着双 CPU 开机，IPMI 读出 `CPU1 51°C`、`CPU2 Not Present`，网页 KVM 黑屏，自检卡死。排查线材发现，普通 500W 电源只有一根 CPU 8pin 供电线，`JPWR1`（CPU2 供电）空着；超微 X9DR3-F 双路开机必须插满两路 CPU 供电。

拆掉 CPU2 及其对应内存改为单 CPU 开机后，网页 KVM 依然提示 `No video signal from the host`，但主板蜂鸣器响了“1 短声，停顿，连响 3 短声”。查阅超微 X9 官方说明，这不是故障报警：主板过自检后每识别到一个 USB 设备会响一声，后面 3 声对应 BMC 虚拟出来的键鼠和光驱，说明主机已经正常亮机。

网页黑屏是因为这块 2013 年主板的 BMC 预览依赖已被现代浏览器淘汰的 Java Applet。绕过网页画面，直接改用 IPMI SOL 串口重定向（COM2，`115200 8N1`）：

```bash
ipmitool -I lanplus -H <BMC_IP> -U ADMIN -f ~/.config/x9-ipmi.pass sol activate
```

Mac 终端随即显示出完整的开机文字与 BIOS 菜单，读出主板 #1 的 BIOS 版本为 `3.2a`（2015-07-09）。

---

## 三、插双 V100 卡死与 Slot 6 物理干涉

单 CPU 亮机后，装入 4 条内存（64 GB）和双 V100-SXM2 转接底板，通电再次卡死且 SOL 无输出。同时装机时发现，原本计划使用的 `Slot 6`（最贴近 CPU）与内存条间隙不足（建模测算约 2.4 mm），实物直接顶到内存。

开机卡死是因为 V100 属于大 BAR 计算卡，BIOS 默认关闭了 `Above 4G Decoding`，直接插卡会卡死在 PCIe 资源分配阶段，连 BIOS 都进不去。

处理方式是将双卡位改规划到 `Slot 4`（CPU2，中间 x16），单 CPU 测试期间先借用 `Slot 2`（CPU1，外侧 x16）；拔掉 V100 底板并扣电池清 CMOS，单 CPU 进 BIOS 保存以下三项设置：

- `Above 4G Decoding` = `Enabled`
- `VGA Priority` = `Onboard`
- 对应计算卡槽 `OPROM` = `Disabled`

保存重启并插回 4 条内存后，64 GB DDR3-1866 与接在白色 `I-SATA0` 口上的 Intel S3610 200 GB 固态全部正常识别。

---

## 四、无显示器纯串口远程安装 Ubuntu 24.04

通过 IPMI 虚拟光驱挂载 Ubuntu Server 24.04.5 原版镜像，读取约 35 MiB 后 SOL 一直黑屏，因为原版镜像默认仅向 VGA 输出安装界面。在 Mac 端用 `xorriso` 重新封装 ISO，在引导参数中注入 `console=ttyS1,115200n8` 与 `nocloud autoinstall` 自动应答配置，同时将 IPMI 密码存放在 `600` 权限的本地文件 `~/.config/x9-ipmi.pass` 中供 `ipmitool -f` 调用。

![Codex 通过串口全自动装完 Ubuntu 24.04](./images/05-codex-ubuntu-install.jpg)

挂载定制 ISO 后自动写入约 2.3 GB 基础系统。安装末段 `apt` 下载卡住，排查发现只插了 `IPMI_LAN` 管理口、漏插业务网口 `LAN1`；补插网线并将软件源切换为阿里云 Ubuntu 24.04 镜像源后快速跑完。由于自动应答未写明文密码导致临时账号 `server` 无法 `sudo`，通过恢复模式在 GRUB 引导项追加 `init=/bin/bash`，创建唯一管理员 `cserverone`，配好 SSH 公钥与免密 `sudo` 后删除 `server`。登录检查水冷 CPU 待机 25°C，S3610 固态 SMART `PASSED`、重分配扇区为 0。

---

## 五、双路 128G 内存卡自检与换板

第二颗长城 1250W（双 CPU 8pin）主力电源到货后，一次性装入第二颗 E5-2696 v2、8 条 16 GB 内存（128 GB）和 2 TB M.2 转接卡，通电无法过自检。

退回单 CPU + 64 GB 逐项二分排查：新电源带单 `CPU1` + 原 4 条内存正常进系统（排除电源）；将第二颗 E5-2696 v2 单独换上 `CPU1` 正常进系统（排除 CPU）；双 CPU 各插 1 条内存（`A1 + E1`）正常进系统并识别出 24 核 48 线程（排除双路供电）。插满 8 条蓝槽再次卡死后，将 8 条内存逐条单插在 CPU2 的 `E1` 槽测试，全部能够触发自检蜂鸣，但只要往 CPU2 的 `F1 / G1 / H1` 任一通道插任意一条内存就无法开机，由此定位主板 #1 的 CPU2 内存通道存在硬件故障。

将全部配件迁移到备用的第二块 X9DR3/i-F（Rev 1.11A，BIOS `3.0a`，BMC `4.14`），通电一次点亮，完整识别 **24 核 48 线程 + 128 GB DDR3-1866**，直接进入原有 Ubuntu 无需重装。这块板的 BMC `4.14` 还支持读取全部 8 条内存的逐条实时温度（待机 34–38°C）。

---

## 六、二手主板 BMC 清洗与 `RAKP 2 HMAC is invalid`

主板 #2 来自退役机房，BMC 写死了静态 IP `10.204.148.206` 且残留 8 个旧运维账号（ID 3–10）。在 Ubuntu 本机用 `sudo ipmitool -I open` 改回 DHCP、清空旧账号并重设 `ADMIN` 密码后，网页后台可以正常登录，本机 `user test 2 16` 返回 `Success`，`K_g` 密钥也为全零，但远程执行 `ipmitool -I lanplus` 始终报 `RAKP 2 HMAC is invalid`（新建纯字母测试账号同样报错）。

这是前任机房残留的隐藏 RMCP+ 安全策略导致的。直接登录 IPMI 网页后台执行 `Maintenance → Factory Default → Restore`，等待约 1 分钟 BMC 重启后，远程 `ipmitool -I lanplus` 与 SOL 串口全部恢复正常。随后通过 SOL 补齐了主板 #2 的 BIOS 基础配置（`Above 4G = Enabled`、`VGA Priority = Onboard`、`Slot 4 OPROM = Disabled`）。

---

## 七、超微 X9 专用调速寄存器与水冷三档热标定

超微主板默认风扇策略激进，常用在 X10/X11 上的手动 PWM 命令 `raw 0x30 0x70 0x66` 在 X9 上直接返回 `0xcc`。实测 X9 平台有效指令为：

```bash
ipmitool raw 0x30 0x90 0x5a 0x03 <0x10|0x11> <0..255>
```

主板硬件仅有 2 组独立调速通道：`0x10`（`FAN1–6`）和 `0x11`（`FANA / FANB`），该命令在 BMC `04.06` 和 `4.14` 上均生效。由于新主板默认风扇低速告警下限为 `600 RPM`，降速至 30% 时 `FAN3` 触线报 `nc` 会触发保护拉满 100%，用 `ipmitool sensor thresh` 将 `FAN1 / FAN3` 的告警下限调低至 `375 / 300 / 225 RPM` 后消除了反冲。

插上先点亮的一张 V100-SXM2（安装 Volta 兼容的官方专有驱动 `580.196.07`），执行低速摸底与三档阶梯热标定，实测数据如下：

| 负载档位 | 测试条件 | 最高温度 | 水泵与风扇表现 |
|---|---|---|---|
| **待机** | 连续观察 6 分钟，GPU ~55W | CPU 30–42°C，V100 33–37°C，内存 42°C | `0x10` 占空比 **12.2%**，水泵 675–750 RPM，FAN3 750 RPM，近乎无声 |
| **中载** | 50% CPU + GPU ~122W，7 分钟 | CPU 50°C，V100 45°C，HBM 43°C | 末段水泵约 900 RPM，0 降频 |
| **高载** | **48 线程 CPU 满载 + V100 225W**（瞬时 238W），7 分钟 | **CPU 49/51°C，V100 核心 52°C，HBM 52°C**，内存 45°C，PCH 56°C | 末段水泵仅 1500 RPM，0 降频、0 Xid |

根据标定结果落地常驻服务 `x9-fanctl.service`：动态轮询双 CPU 和全部在线 NVIDIA GPU 的核心与 HBM 最高温；50°C 以下 `0x10` 维持 12.2%；升速确认延迟 7 秒，降速延迟 10 秒并设 3°C 迟滞，单步变化不超过 4%；任一温度达到 75°C 或 `FAN1` 水泵低于 600 RPM 立即拉满 100% 保护。

同步完成数据盘与推理冒烟：2 TB M.2 NVMe（`SSSTC CA6-8D2048-Q11`）格式化后按 UUID 挂载至 `/data`（初始化前 SMART `0E=72`、`03=100%`，启用 `nvme-smart-monitor.timer` 每日记录增量）；PyTorch `2.7.1+cu126` 下 V100 FP16 前向推理耗时 `0.306s`，进程退出后显存归零。
