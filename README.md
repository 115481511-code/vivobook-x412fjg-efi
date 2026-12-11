# ASUS VivoBook X412FJG — OpenCore EFI

适用于 **华硕 VivoBook X412FJG**（i5-8265U / Whiskey Lake）的黑苹果 OpenCore 引导配置，当前基于 **macOS Ventura 13.7.6** 调试完成。

## 硬件

| 项目 | 型号 |
|---|---|
| 机型 | ASUS VivoBook X412FJG |
| CPU | Intel Core i5-8265U（4 核 8 线程，1.6–3.9 GHz） |
| 核显 | Intel UHD Graphics 620 |
| 独显 | NVIDIA GeForce MX230（已通过 SSDT 禁用，macOS 无驱动） |
| 内存 | 8 GB |
| 声卡 | Realtek（AppleALC） |
| 无线 | Realtek RTL8821CE（rtw88 + AirportRTW-13） |
| 蓝牙 | Realtek（BlueToolFixup + RealtekBluetoothFirmware） |
| 触控板 | I2C HID（VoodooI2C + VoodooI2CSynaptics） |
| 读卡器 | Realtek（RealtekCardReader） |

## 系统

- macOS Ventura 13.7.6（22H625）
- OpenCore 1.0.8
- SMBIOS：`MacBookPro14,1`
- boot-args：`-igfxblr -vi2c-force-polling keepsyms=1`

## 目录结构

```text
EFI/
├── Boot/
│   └── bootx64.efi
└── OC/
    ├── ACPI/          # 13 个 SSDT（EC、PLUG、PNLF、USBX、禁用独显等）
    ├── Drivers/       # OpenCanopy / OpenRuntime / ResetNvramEntry
    ├── Kexts/         # 25 个 kext
    ├── Resources/     # OpenCanopy 主题资源
    ├── OpenCore.efi
    └── config.plist
```

## 更新记录

### 2026-12-11 — 适配 Ventura

- 无线驱动切换到 `AirportRTW-13.kext`（Ventura 专用版本），移除旧 `AirportRTW.kext` 与 `rtw88.kext`
- ACPI 精简：移除 `DSDT.aml`、`SSDT-ALSD.aml`，保留 13 个 SSDT
- 移除未使用的驱动：`CtlnaAHCIPort`、`HoRNDIS`、`UTBDefault`、`VoodooI2C` 的 AtmelMXT / ELAN / FTE 子驱动
- `config.plist` 中的 SMBIOS 三码已脱敏

### 2026-11-29 — 初次归档（Monterey 12.7.6）

## 使用前必须做的两件事

### 1. 生成你自己的 SMBIOS

本仓库的 `config.plist` 已**脱敏**以下字段，直接引导会失败：

```text
PlatformInfo → Generic → SystemSerialNumber = C02XXXXXXXXX
PlatformInfo → Generic → MLB                = C02XXXXXXXXXXXXXX
PlatformInfo → Generic → SystemUUID         = 00000000-0000-0000-0000-000000000000
PlatformInfo → Generic → ROM                = 00:00:00:00:00:00
```

用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 或 OCAuxiliaryTools 生成一组 `MacBookPro14,1` 的三码填入上述位置。`ROM` 填你网卡的 MAC 地址（6 字节）。

> ⚠️ 不要直接使用他人分享的序列号，会导致 iMessage / FaceTime / App Store 登录异常，也可能与他人设备冲突。

### 2. 补回 HfsPlus.efi

出于版权原因，仓库**未包含** `HfsPlus.efi`（Apple 固件中的文件系统驱动）。请自行从以下任一途径获取，放到 `EFI/OC/Drivers/`：

- 你原有 macOS 安装介质中的 `EFI/OC/Drivers/HfsPlus.efi`
- OpenCore 官方包的 `Utilities` 或第三方镜像
- 或改用开源的 `OpenHfsPlus.efi`（OpenCore 自带，功能等价，推荐）

然后在 `config.plist → UEFI → Drivers` 中确认对应条目已启用。

## 已知情况

- 独显 MX230 已禁用（`SSDT-Disable_GPU_RP05`），仅核显工作
- 无线网卡为 Realtek，需配合 `AirportRTW-13`（Ventura），稳定性不如原生 Broadcom 卡；隔空投送 / 随航不可用
- 睡眠唤醒、亮度调节、电池电量显示已配置，实际表现随 BIOS 版本可能略有差异
- BIOS 需关闭 Secure Boot、CFG Lock（或使用 `AppleCpuPmCfgLock` / `AppleXcpmCfgLock`）

## 免责声明

本项目仅用于学习与技术交流。黑苹果违反 Apple 最终用户许可协议，由此产生的一切后果由使用者自行承担。仓库中不含任何 Apple 版权文件。
