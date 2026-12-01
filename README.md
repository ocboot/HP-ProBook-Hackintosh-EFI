# HP ProBook — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP ProBook** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP ProBook 430 440 450 470 G1** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases/download/latest/HP-ProBook-430-440-450-470-G1-EFI.7z) · [Details](https://ocboot.com/hp-probook-430-440-450-470-g1-efi/) |
| **HP ProBook 430 440 450 470 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases/download/latest/HP-ProBook-430-440-450-470-G2-EFI.7z) · [Details](https://ocboot.com/hp-probook-430-440-450-470-g2-efi/) |
| **HP ProBook 430 440 450 470 G3** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases/download/latest/HP-ProBook-430-440-450-470-G3-EFI.7z) · [Details](https://ocboot.com/hp-probook-430-440-450-470-g3-efi/) |
| **HP ProBook 640 650 G1** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases/download/latest/HP-ProBook-640-650-G1-EFI.7z) · [Details](https://ocboot.com/hp-probook-640-650-g1-efi/) |
| **HP ProBook 640 650 G4** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases/download/latest/HP-ProBook-640-650-G4-EFI.7z) · [Details](https://ocboot.com/hp-probook-640-650-g4-efi/) |
| **HP ProBook 640 650 G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases/download/latest/HP-ProBook-640-650-G5-EFI.7z) · [Details](https://ocboot.com/hp-probook-640-650-g5-efi/) |

## Model Notes & BIOS Settings

### HP ProBook 430 440 450 470 G1

Compatible with HP ProBook 430/440/450/470 G1 4th-gen laptops.

### HP ProBook 430 440 450 470 G3

Notes: The stock Broadcom BCM943228HMB wireless card is not supported for Wi-Fi in macOS, though Bluetooth works. It is recommended to swap it for another supported Broadcom card or an Intel wireless card (note that Intel Wi-Fi kexts are not included in this EFI).

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-ProBook-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
