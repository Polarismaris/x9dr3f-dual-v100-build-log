# 02 - 双 V100 PCIe 拆分定位、无 U 盘刷 BIOS 失败记录与 BIOS 3.4 锁死 S5 复盘

> 涉及硬件：Supermicro X9DR3/i-F（主板 #2，Rev 1.11A，原 BIOS `3.0a`，BMC `4.14`）、2× Tesla V100-SXM2 16 GB + 双卡 300 GB/s NVLink 转接底板。

---

## 一、零拆机定位双 V100 只认单卡

两张 Tesla V100-SXM2 16 GB 安装在同一块双卡 NVLink 底板上，仅占用主板一条 PCIe x16 插槽，需要 BIOS 将对应插槽拆分为 `x8x8`。实际装在 `Slot 4`（CPU2 `IOU3`，`80:03.*`）或 `Slot 2`（CPU1 `IOU2`，`00:02.*`）并设置 `x8x8` 后，系统始终只能枚举出 1 张 V100。用 `setpci` 读取 CPU IIO 寄存器确认 `BIF_CTRL (0x190)` 已生效为 `0003`（`x8x8`），主根端口（`00:02.0` / `80:03.0`）协商为 PCIe Gen3 `8 GT/s ×8`（`PresDet+`，0 AER），但第二个子根端口（`00:02.2` / `80:03.2`）配置空间始终全为 `ffffffff`。

![Codex 实测仅识别到一张 V100，ECC 全 0](./images/06-codex-v100-ecc-check.jpg)

在不碰机箱、不插拔硬件的前提下，仅通过 IPMI SOL 进 BIOS 将 `Slot 2 (CPU1 IOU2)` 在 `x16` 与 `x8x8` 之间切换重启，结果同一个 PCIe 地址（`06:00.0`）识别到的实体卡自动从 **卡 1 切换成了 卡 2**（两种模式下 Lane 编号映射顺序相反）。两张卡分别在线时均跑在 Gen3 ×8、待机约 30°C、ECC 0/0、0 AER、0 Xid。

这一步零拆机排除了显卡、转接底板两个底座和供电的硬件故障。结合超微 X9 社区记录与 FAQ 22573，根因指向主板 2013 年的 `3.0a` 老 BIOS：早期 X9 BIOS 存在“幽灵拆分菜单（Ghost Bifurcation Menu）”，菜单可选 `x8x8` 且能写入寄存器，但不会初始化第二个 Function 2 根端口。需要升级至官方最终版 BIOS `3.4`（`X9DRi0.630`，2020-06-30）。

*(插曲：切换 `x8x8` 导致在线 V100 的 UUID 变化后，初版硬编码单卡 UUID 的 `x9-fanctl` 报错并触发 100% 满速保护；已重构为动态轮询所有在线 NVIDIA GPU，刷 BIOS 期间临时停用服务并切回 BMC 原生 Optimal 模式。)*

---

## 二、刷前备份与无 U 盘刷 BIOS 的 5 条失败路径

刷写前先完成官方固件核验与只读备份。官方包 `X9DRi0_630.zip`（BIOS `3.4`）核对 SHA-256 与 MD5 一致，内含 16 MB `X9DRi0.630`、`AFUDOSU.SMC`（v2.39）、`ami.bat` 和 `Readme for AMI BIOS 3.0ME.txt`。Ubuntu 下用 `flashrom` 探测到物理 SPI 芯片为 16 MB `N25Q128..3E / MT25QL128`，其中 FD（64 KB）只读、BIOS（8 MB）可读写、**ME（~8 MB）被运行态 ME 锁死不可读**。执行 `flashrom --ifd -i fd -i bios -r` 备份出原版 `3.0a` 的 FD + 8 MB BIOS 区（ME 区为空），同时导出 BMC 配置 `bmc_save_config.bin` 与完整 `dmidecode` / `lspci` / `ipmi` 基线。二进制比对显示 `3.0a` 与 `3.4` 的 Flash Descriptor（`0x0000–0x1000`）、5 个 FREG 分区起止地址及 AMI `$FID`（`06280015`）完全一致。

当晚手边没有实体 U 盘，依次实测了 5 条无 U 盘远程刷写路径，全部受阻：

| 尝试路径 | 执行操作 | 实际报错 / 阻断原因 |
|---|---|---|
| 1. BMC Web `BIOS Update` | 检查网页升级入口 | 主板未激活超微付费 OOB License（`SFT-OOB-LIC`），不可用 |
| 2. Linux `flashrom` 直接写 | 尝试在 Ubuntu 下写入 SPI | 主板开启 `BIOS_CNTL=0x2b`（SMM 写保护），内核态禁止写入 |
| 3. 超微官方工具 `SUM 2.15.0` | 测试 In-Band 与 `--kcs` 通道 | `sum_bios.ko` 在 6.8 内核报 `Unable to map physical address 100000`（加 `iomem=relaxed` 仍被拦截）；`--kcs` 直接报 `X9_ATEN platform is no longer supported` |
| 4. GRUB2 + `memdisk` 引导 FreeDOS | 串口进入内存版 FreeDOS 执行 `AFUDOSU.EXE /?` | `memdisk` 钩住 INT 15h，与 `AFUDOSU v2.39` 保护模式冲突直接挂死 |
| 5. BMC 虚拟光驱挂载 ISO | Mac 安装 Homebrew Samba 4.25 开启 `NT1`（SMB1）挂载自制 FreeDOS ISO | 成功进 DOS 并跑出 `AFUDOSU /?`，但缺 `HIMEMX` 且受 El Torito 只读模拟限制，读取 16 MB 固件文件时挂死 |

最终放弃无 U 盘路径，改用实体 U 盘。

---

## 三、实体 U 盘全项 `done` 刷写 BIOS `3.4` 后锁死 S5

次日在 Mac 上下载官方完整版 `FD13-LiteUSB.zip`（自带 `HIMEMX.EXE` 且不加载 `EMM386`），写入校验后的 `AFUDOSU.EXE` 与 `X9DRI0.630`，`dd` 写进 8 GB U 盘并插入服务器背面 USB 2.0 口。

通过 IPMI SOL 进 BIOS `Boot Override` 选中 U 盘，6 秒进入 DOS，执行 `AFUDOSU.EXE X9DRI0.630 /U` 预检全部通过（`Reading file done`、`FFS checksums ok`、`ROM ID = 00628001`）。串口一次发整行命令会撑爆 DOS 的 16 字节键盘缓冲，改为每 0.08 秒逐字符慢发，顺利执行：

```dos
AFUDOSU.EXE X9DRI0.630 /P /B /N /K /R
```

日志依次输出 `Main BIOS`、`NVRAM`、`BootBlock`、`NCBlock` 全部完成 `Erasing → Writing → Verifying → done`，零报错返回 `C:\>`。

执行冷重启（`power cycle`）后，SOL 全黑、SSH 不通、BMC 抓图为空、`ipmitool sdr` 全传感器 `no reading`。拔除交流电源线、拔 U 盘并抠纽扣电池 30 秒清 CMOS 后重新插电，BMC 仍正常在线（5VSB 正常、`SEL has no entries`），但无论 IPMI `power on` 还是短接 `JF1` 1–2 针，风扇完全不转，主机锁死在 S5 状态。按布局图将 `JPME1`（18a）与 `JPME2`（32a）调至 `2-3` 仍无反应（超微 FAQ 19764 说明两者同时 `2-3` 会卡 `2F`）；恢复 `1-2` 并拔除显卡供电线后依旧无反应。

![主板 JPME1 与 JPME2 跳线位置标注](./images/07-jpme-jumper-map.png)

复盘此次变砖的直接操作遗漏：原厂 `ami.bat` 完整命令为 `AFUDOSU.EXE %1 /P /B /N /K /R /FDT /MER /OPR`，且官方 `Readme for AMI BIOS 3.0ME.txt` 开头明确要求升级前拨动 `JPME1 / JPME2` 跳线禁用 ME。本次从 2013 年 `3.0a` 跨 7 年升至 2020 年 `3.4` 时，仅凭分区表和 ROM ID 一致而省略了 `/FDT /MER /OPR` 与跳线，只更新了 BIOS 区而保留了 2013 原版 ME 区。

此外在流程上存在两个失误：一是运行态 `flashrom` 读不出被锁的 8 MB ME 区，在缺少完整 16 MB 逃生备份和物理编程器的情况下进行了跨大版本写入；二是正式写入前 Codex 已基于只读预检给出明确阻断建议（*FD 相同与 ME 被锁不足以证明省略 ME 参数与跳线安全，建议停在只读预检*），实际操作时未采纳该暂停建议。底层具体原因是 2020 BIOS 与 2013 ME 握手失败锁死 PCH/ME，还是零售版 `3.4` 与曙光 OEM 硬件存在未暴露差异，待编程器外读芯片内容后最终确认。

---

## 四、BIOS 芯片确认与待执行恢复步骤

高清微距实拍确认，主板蜂鸣器 `SP1` 旁贴白标 `X9DRi 3.731` 的芯片为标准 **3.3V SOP-8 / SOIC-8 208mil 贴片芯片**（16 MB `N25Q128A / MT25QL128`），紧邻 `TI CBTLV3257` SPI 总线隔离开关，周边空间宽敞，支持断电在板免焊夹持读写。

![主板 BIOS 芯片高清微距实拍](./images/08-bios-chip-macro.jpg)

服务器现已拔除交流电源静置，待 CH341A（3.3V 电平版）编程器与 SOP8 免焊烧录夹到货后按以下三步恢复（严禁直接写入缺少 ME 区的不完整备份）：

1. **完整外读备份**：彻底断电夹持芯片，执行 `flashrom -p ch341a_spi` 读取完整 16 MB × 2 遍并核对 SHA-256 一致，归档原始读档并提取 2013 原版完整 ME 区。
2. **无损恢复 `3.0a`**：以现读出的完整 16 MB（含原板 FD + 原版 ME + PD）为底，仅将后 8 MB（`0x800000–0xFFFFFF`）替换为刷前备份的 `3.0a` BIOS 区，写回校验并验证恢复正常开机。
3. **完整重刷 `3.4`**：确认随时可用编程器回退 `3.0a` 后，整片烧写包含完整新版 ME 的官方 16 MB `X9DRi0.630`，重新验证双 V100 `x8x8` 拆分。
