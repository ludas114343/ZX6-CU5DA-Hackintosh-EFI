# 神舟 ZX6-CU5DA 黑苹果 OpenCore EFI

**机型 / Model:** 神舟 ZX6-CU5DA (Hasee ZX6-CU5DA)

本仓库收录神舟 ZX6-CU5DA 使用的 OpenCore EFI，包含 `BOOT`、`OC`、ACPI、Drivers、Kexts 和 Resources。

This repository contains the OpenCore EFI for the Hasee ZX6-CU5DA Hackintosh, including `BOOT`, `OC`, ACPI, Drivers, Kexts, and Resources.

## 下载 / Download

直接下载仓库中的 `EFI` 文件夹，或使用以下命令：

```bash
git clone https://github.com/ludas114343/ZX6-CU5DA-Hackintosh-EFI.git
```

Download the `EFI` directory from this repository or clone it with the command above.

## 使用前说明 / Before use

- 本 EFI 对应机型为神舟 ZX6-CU5DA。
- 用于其他机型前，请重新核对 ACPI、USB 映射、核显参数和 Kext 配置。
- SMBIOS 序列号、MLB、System UUID 与 ROM 是占位值，请不要直接用于需要 Apple 账号服务的环境。
- 写入 EFI 分区前请先备份原 EFI。

- This EFI targets the Hasee ZX6-CU5DA.
- For another model, re-check ACPI, USB mapping, iGPU settings, and kexts.
- SMBIOS serial, MLB, System UUID, and ROM are placeholders. Generate your own values before using Apple account services.
- Back up the existing EFI before writing this one to an EFI partition.

## 目录 / Layout

```text
EFI/
├── BOOT/
└── OC/
    ├── ACPI/
    ├── Drivers/
    ├── Kexts/
    ├── Resources/
    ├── OpenCore.efi
    └── config.plist
```

## 免责声明 / Disclaimer

黑苹果配置与硬件、BIOS 版本和 macOS 版本相关。请在写入前自行核对并保留可恢复的启动介质。

Hackintosh configurations depend on hardware, BIOS version, and macOS version. Verify the configuration and keep a recovery boot device before use.
