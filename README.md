# 🖥️ A320M-S2H Ryzentosh

**Gigabyte GA-A320M-S2H · Ryzen 3 3200G · Radeon Vega 8**

![Target: macOS Ventura 13](https://img.shields.io/badge/macOS-Ventura%2013-6d4aff?style=flat-square) ![Bootloader: OpenCore](https://img.shields.io/badge/Bootloader-OpenCore-007f91?style=flat-square) ![Status: Not boot-tested](https://img.shields.io/badge/Status-Not%20boot--tested-a66300?style=flat-square)

[📦 Browse EFI](EFI) · [⬇️ Download ZIP](https://github.com/TorabRamin/a320m-s2h-ryzentosh/archive/refs/heads/main.zip) · [📘 Dortania guide](https://dortania.github.io/OpenCore-Install-Guide/)

This OpenCore template targets macOS Ventura 13 (Darwin 22) on the hardware below. It does not include the macOS installer.

> [!IMPORTANT]
> The EFI files were checked, but this published copy has not been boot-tested. Generate your own SMBIOS identifiers before booting, and back up your existing EFI before replacing it.

## 🧩 Hardware

| Component | This system |
|---|---|
| Motherboard | Gigabyte GA-A320M-S2H (Windows reports A320M-S2H-CF; PCB revision unverified) |
| BIOS | F51 |
| CPU | AMD Ryzen 3 3200G, 4 cores, Picasso |
| GPU | Radeon Vega 8 integrated graphics; NootedRed 0.8.10 |
| RAM | 8 GB DDR4, configured at 2133 MHz |
| Storage | Samsung 870 EVO 500 GB SATA SSD |
| Onboard LAN | Realtek RTL8111/8168, PCI 10EC:8168 rev. 0C; RealtekRTL8111 2.4.2 |
| Onboard audio | Realtek ALC887; AppleALC 1.9.9 included, not verified |
| USB | USBToolBox 1.2.0 and board-specific UTBMap; verify ports on your own board |
| Optional USB Wi-Fi | D-Link DWA-131 rev. E (2001:3319); separate post-install driver, not native Wi-Fi |
| SMBIOS model | iMacPro1,1 |

## 🚀 Installation

1. Create an official Ventura installer using the [Dortania OpenCore guide](https://dortania.github.io/OpenCore-Install-Guide/). Back up the installer disk's existing EFI before replacing it.
2. Generate your own iMacPro1,1 identifiers using the guide. Set `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` in `PlatformInfo > Generic` before use. The public config intentionally does not contain this machine's identifiers. Never commit your populated config or backups.
3. Copy `EFI` to the root of the installer disk's EFI System Partition. The boot file must be `EFI/BOOT/BOOTx64.efi`, not `EFI/EFI/BOOT/BOOTx64.efi`. Keep a known-good EFI separately.
4. Boot the installer in UEFI mode. Check graphics, USB, disk visibility, and internet in Recovery before erasing any disk. This build is not verified for other macOS versions or motherboard revisions.

## 🌐 Networking

- **Onboard Ethernet:** the kext is enabled. Windows negotiated 1 Gbps on this machine, but the onboard port previously showed inactive in macOS. If Ventura Recovery has no network, run `ifconfig` to distinguish an inactive link from an active interface with no DHCP address. A USB Ethernet adapter or hub with its own NIC is a separate fallback; check that Recovery recognizes it.
- **Android USB tethering:** HoRNDIS 9.2 is enabled for Darwin 22 only. Connect a phone with an RNDIS USB tethering option using a data cable; enable USB tethering. It should appear as wired networking. This fallback has not been tested with this snapshot. It does not fix onboard Ethernet.
- **D-Link USB Wi-Fi:** after installation, [macOS-RTL-WIFI 1.1.3](https://github.com/chris1111/macOS-RTL-WIFI/releases/tag/1.1.3) includes the exact adapter ID and uses its own menu-bar app. It is not bundled and is not an installer Recovery fallback. Back up your EFI before running its OpenCore package.

## 🛠️ Maintenance and credits

Record the macOS build, matching OpenCore release, kext changes, and actual boot and device test results when updating. Use the `ocvalidate` shipped with the exact OpenCore build. The bundled bootloader build was not independently identified for this snapshot. Keep personal IDs, EFI backups, logs, and installer images out of commits.

Upstreams: [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), [AMD Vanilla patches](https://github.com/AMD-OSX/AMD_Vanilla), [NootedRed](https://github.com/ChefKissInc/NootedRed), [RealtekRTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X), [USBToolBox](https://github.com/USBToolBox/kext), [HoRNDIS](https://github.com/jwise/HoRNDIS), and [the same-hardware reference EFI](https://github.com/pipiskaMAC/EFI-for-Hackintosh-AMD-Ryzen-3-3200G-GA-A320M-S2H). Third-party software remains under its respective upstream terms.
