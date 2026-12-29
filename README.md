# Awesome Flipper One [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![Awesome Flipper One](assets/banner.png)

[![Entries](https://img.shields.io/badge/entries-124-blue)](#contents) [![Last updated](https://img.shields.io/badge/last_updated-2026--12--29-brightgreen)](https://github.com/hypery11/awesome-flipper-one/commits/main/) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![Link check](https://github.com/hypery11/awesome-flipper-one/actions/workflows/links.yml/badge.svg)](https://github.com/hypery11/awesome-flipper-one/actions/workflows/links.yml)

English | [繁體中文](README.zh-TW.md)

> Curated resources for [Flipper One](https://blog.flipper.net/flipper-one-we-need-your-help/) — Flipper Devices' open-source portable Linux multi-tool, currently in active community-driven development.

Flipper One is **not the same device as Flipper Zero**. Where Flipper Zero focuses on offline radio protocols (NFC, RFID, Sub-1 GHz), Flipper One is a network-layer tool built around a Rockchip RK3576 SoC, a Raspberry Pi RP2350 co-processor, a 256×144 monochrome LCD, dual Gigabit Ethernet, Wi-Fi 6E, and an M.2 slot. The hardware isn't shipping yet and the team has called for community contributions across seven sub-projects.

This list tracks what's currently public, what's being worked on, and where to plug in.

## New this week

Added between 2026-12-23 and 2026-12-29 (derived from git history).

- [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576) - Community EDK2 UEFI firmware for RK3576 boards (ArmSoM CM5-IO, Radxa ROCK 4D, TaishanPi 3M) that boots Linux and Windows 11 on Arm. Flipper One is not among its supported boards; listed as a reference for the same SoC.
- [flipperone-lora](https://github.com/flipperdevices/flipperone-lora) - Official firmware and apps (GPL-3.0) for the Flipper One LoRa Module, an RP2350 + SX1262 USB LoRa module: runs MeshCore or Meshtastic on the second core with the matching app on Flipper One, plus a raw SX1262 mode for direct radio control, packet sniffing and diagnostics.
- [FlopaStore](https://github.com/aifadetri/FlopaStore) - Unofficial community app store for FlipCTL (Python): browse a GitHub-hosted catalog on the device screen, install and update Python apps, or add your own HTTPS catalog; some apps can be tried in a desktop browser. Also supports flopaNX.
- [flopaDrop](https://github.com/aifadetri/flopaDrop) - Unofficial Wi-Fi transfer app for FlipCTL (Python): scan a QR code to send files, paste scripts or install Python apps from a browser, with pairing and each save confirmed on the device. Screenshots come from an ARM64 test system.
- [Flipper One wallpaper for macOS](https://github.com/ssecsd/flipperone-macos-wallpaper) - Unofficial macOS wallpaper extension (Swift, MIT) that draws the Flipper One desktop dolphin and scrolling device menus live with Metal, in ten colours or your accent colour; not notarized by Apple.
- [Starter Kit for Flipper One](https://github.com/jaredwards/flipper-one-starter-kit) - Unofficial Bash recipes for Debian that already run on a Raspberry Pi or Linux laptop and are meant to move to Flipper One: travel router, WireGuard, ad blocking, network tests, Wi-Fi survey and more. The scripts are MIT; the author also sells a fuller paid version.
- [flipper-one-lte](https://github.com/ide/flipper-one-lte) - Research write-up (MIT) on whether Flipper One could run software-defined 4G LTE without a cellular modem, using its MT7921 Wi-Fi chip, the USB SDR add-on and the built-in eSIM. It is analysis only, not a working implementation.
- [flopaNX](https://github.com/aifadetri/flopaNX) - Experimental, unofficial port that runs Flipper One's FlipCTL interface on a first-generation Nintendo Switch with Switchroot Linux, with Python apps and a Linux desktop in your browser; it does not emulate Flipper One peripherals.
- [FlipperOneEmu](https://github.com/krisgr963/FlipperOneEmu) - Unofficial QEMU machine (C, BSD-3-Clause) that emulates both Flipper One chips, the RP2350 MCU and the RK3576, running unmodified firmware: the MCU firmware, the RP2350 boot ROM and published Flipper OS images. Sibling of FlipperZeroEmu; not made by Flipper Devices.
- [Flipper One Walkie-Talkie](https://github.com/mrseal392/Flipper-one-walkie-talkie) - Push-to-talk Codec2 voice radio and text messenger (MIT) for Linux and the Flipper One over Meshtastic LoRa, with jitter buffer, GPIO or keyboard PTT and locally saved contacts and threads.
- [TETRA Decoder for the Flipper One](https://github.com/Kryptoxic/flipperone-tetra-decoder) - Receive-only TETRA decoder (AGPL-3.0) for the Flipper One using an SDR on its USB-A port (RTL-SDR, Airspy, HackRF, SDRplay): finds carriers, identifies networks, follows calls and messages and plays unencrypted speech.

---

## Contents

- [At a glance](#at-a-glance)
- [Official resources](#official-resources)
- [Sub-projects](#sub-projects)
- [Hardware](#hardware)
- [Boot, kernel, and userspace](#boot-kernel-and-userspace)
- [Flipper OS and FlipCTL](#flipper-os-and-flipctl)
- [MCU firmware](#mcu-firmware)
- [Testing and developer tooling](#testing-and-developer-tooling)
- [Community tools](#community-tools)
- [Adjacent ecosystems](#adjacent-ecosystems)
- [Community](#community)
- [Articles and announcements](#articles-and-announcements)
- [Contributing to this list](#contributing-to-this-list)
- [License](#license)

## At a glance

How the entries split between official Flipper Devices sources, community projects, and third-party vendor references. Official means `flipper.net` sites, the `flipperdevices` GitHub org, and Flipper's own channels. Each link is counted once, in the first section where it appears.

| Section | Official | Community | Third-party reference |
|---|---:|---:|---:|
| [Official resources](#official-resources) | 9 | 0 | 0 |
| [Sub-projects](#sub-projects) | 7 | 0 | 0 |
| [Hardware](#hardware) | 10 | 0 | 2 |
| [Boot, kernel, and userspace](#boot-kernel-and-userspace) | 11 | 4 | 0 |
| [Flipper OS and FlipCTL](#flipper-os-and-flipctl) | 13 | 0 | 0 |
| [MCU firmware](#mcu-firmware) | 8 | 0 | 0 |
| [Testing and developer tooling](#testing-and-developer-tooling) | 3 | 2 | 1 |
| [Community tools](#community-tools) | 0 | 41 | 0 |
| [Adjacent ecosystems](#adjacent-ecosystems) | 3 | 1 | 0 |
| [Community](#community) | 3 | 0 | 0 |
| [Articles and announcements](#articles-and-announcements) | 4 | 0 | 2 |
| **Total** | **71** | **48** | **5** |

## Official resources

- [Developer portal](https://docs.flipper.net/one) - The canonical entry point. Start here.
- [Flipper One Pre-order](https://flipper.net/products/flipper-one-preorder) - Official $20 refundable reservation coupon that unlocks a $379 tier in the Kickstarter campaign, $20 below the $399 public tier; not a device purchase by itself.
- [Flipper One Kickstarter](https://www.kickstarter.com/projects/flipper-devices/flipper-one) - Official crowdfunding campaign for the first production run, open from November 17 to December 17, 2026, with a $399 public tier and shipping estimated for July 2027 (per launch coverage).
- [Open tasks](https://docs.flipper.net/one/open-tasks) - Auto-generated from `help wanted` issues across all sub-project repos. Refreshed by CI in the docs repo.
- [Tech specs](https://docs.flipper.net/one/general/tech-specs) - RK3576, RP2350, MT7921AUN, M.2 Key-B (S3), display, battery, ports.
- [How to join](https://docs.flipper.net/one/how-to-join) - Recommended reading before opening your first PR.
- [Project organisation on GitHub](https://github.com/orgs/flipperdevices/projects) - Each sub-project has its own Kanban.
- [Dev Log](https://docs.flipper.net/one/dev-log) - Regular progress reports covering each sub-project. Entry #10 explains how to run Flipper OS on a supported RK3576 board before Flipper One ships.
- [Community projects page](https://docs.flipper.net/one/community) - Official index of community-built Flipper One projects, added via PRs to `flipperone-docs`.

## Sub-projects

Development is split across seven GitHub repositories. Each has its own Kanban, contribution guide, and `help wanted` queue.

| Area | Repo | Kanban |
|---|---|---|
| 🔌 Hardware | [flipperone-hardware](https://github.com/flipperdevices/flipperone-hardware) | [board #9](https://github.com/orgs/flipperdevices/projects/9) |
| ⚙️ Mechanics | [flipperone-mechanics](https://github.com/flipperdevices/flipperone-mechanics) | [board #15](https://github.com/orgs/flipperdevices/projects/15) |
| 🐧 Linux (CPU software) | [flipperone-linux-build-scripts](https://github.com/flipperdevices/flipperone-linux-build-scripts) | [board #11](https://github.com/orgs/flipperdevices/projects/11) |
| 🕹️ MCU firmware | [flipperone-mcu-firmware](https://github.com/flipperdevices/flipperone-mcu-firmware) | [board #8](https://github.com/orgs/flipperdevices/projects/8) |
| 🎨 User interface | [flipperone-ui](https://github.com/flipperdevices/flipperone-ui) (archived, checked 2026-12-22) | [board #12](https://github.com/orgs/flipperdevices/projects/12) |
| 🧪 Testing | [flipperone-testing](https://github.com/flipperdevices/flipperone-testing) | [board #14](https://github.com/orgs/flipperdevices/projects/14) |
| 📚 Docs | [flipperone-docs](https://github.com/flipperdevices/flipperone-docs) | [board #10](https://github.com/orgs/flipperdevices/projects/10) |

## Hardware

### Application processor

- [Rockchip RK3576 brief datasheet (PDF)](https://cdn.flipper.net/RK3576-Brief-Datasheet-V1.2-20240311.pdf) - Hosted by Flipper. Use this as the working reference until something more complete is published.
- [Collabora RK3576 mainline status](https://gitlab.collabora.com/hardware-enablement/rockchip-3588/notes-for-rockchip-3576/-/blob/main/mainline-status.md) - Tracks which RK3576 subsystems are mainlined upstream. The single most useful file for anyone working on the Linux side.

### Co-processor

- [RP2350 datasheet (Raspberry Pi)](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) - Used for power management, display, buttons, touchpad, LEDs.

### Pinout and connectors

- [GPIO port docs](https://docs.flipper.net/one/hardware/gpio-port) - Pin-by-pin functions.
- [M.2 port docs](https://docs.flipper.net/one/hardware/m2-port) - Key-B (S3), USB 3.0 + PCIe 2.1 ×1, supports 30×52 and 30×42 modules.
- [M.2 modules](https://docs.flipper.net/one/hardware/m2-port/modules) - Categories of off-the-shelf M.2 modules that can extend Flipper One, with satellite modem and GNSS receiver subpages.
- [GPIO module examples](https://docs.flipper.net/one/hardware/gpio-port/modules) - Reference designs for community-built modules.

### Power and debugging

- [Power subsystem](https://docs.flipper.net/one/hardware/power-subsystem) - 2-cell Li-ion battery, USB PD charging on USB-C1, and DC/DC converters managed by the RP2350.
- [Debug Probe docs](https://docs.flipper.net/one/hardware/debug-probe) - RP2350-based probe that connects by ribbon cable to the debug port behind the back plate.
- [flipperone-debug-probe](https://github.com/flipperdevices/flipperone-debug-probe) - Firmware for the Debug Probe, with CI-built `.uf2` files for MCU and CPU debugging.

### Wireless

- MediaTek MT7921AUN - Wi-Fi 6E + Bluetooth combo. The team has noted they're still validating this choice and welcome alternative chip suggestions in the [help-wanted Wi-Fi testing thread](https://docs.flipper.net/one/hardware/wifi-bluetooth).
- [MeshCore (Flipper LoRa Module build)](https://github.com/flipperdevices/MeshCore) - Flipper Devices fork of MeshCore, the lightweight hybrid-routing mesh protocol for packet radios (MIT); its `flipperone-lora` branch adds a `flipper_lora_module` variant for the Flipper LoRa Module, a Flipper One accessory with an RP2354A and an SX1262 radio that links over USB CDC and has no display, button or battery of its own. [Dev Log #11](https://docs.flipper.net/one/dev-log/11) lists a Meshcore node (with external module) at 1.1 W.

## Boot, kernel, and userspace

- [RK3576 boot flow](https://docs.flipper.net/one/hardware/rk3576/boot-flow) - On-chip ROM → RKNS → FIT → U-Boot → Linux. Flash offsets and what lives where.
- [RK3576 mainlining](https://docs.flipper.net/one/cpu-software/rk3576-mainlining) - Why Flipper One targets mainline-first instead of vendor BSP, and what that means for component support.
- [Sending kernel and U-Boot patches](https://docs.flipper.net/one/cpu-software/rk3576-mainlining#sending-kernel-and-u-boot-patches) - Developer-portal guide (added December 2026) to contributing kernel and U-Boot changes: Flipper prefers patches sent to the upstream mailing lists over pull requests to its forks, tested on Flipper One or a supported RK3576 board and prepared and sent with b4, following the Linux and U-Boot submission rules.
- [Flipper One Linux kernel fork](https://github.com/flipperdevices/flipper-linux-kernel) - Flipper-specific patches on top of mainline.
- [Flipper One U-Boot fork](https://github.com/flipperdevices/u-boot) - Tracks mainline U-Boot with Flipper-specific board support.
- [uMTP-Responder fork](https://github.com/flipperdevices/uMTP-Responder) - Flipper's fork of the USB MTP responder daemon; its `flipper-devel` branch adds battery level, device-type and SuperSpeed descriptor changes, and `umtprd` is configured in the Flipper One build scripts and Flipper OS recovery image.
- [BirriaSDR (Flipper One build)](https://github.com/flipperdevices/BirriaSDR) - Flipper Devices fork of BirriaSDR, which turns an MT7921 Wi-Fi chip into an experimental receive-only SDR (14-bit I/Q up to 80 MSps, librtlsdr-style C library plus a SoapySDR module); its `flipper-devel` branch adds a Flipper One guide and install script for the onboard MT7921, with `flipperone-wifi-sdr-arm64` release builds; Wi-Fi and Bluetooth are off while the SDR holds the chip.
- [How to build the Linux image](https://docs.flipper.net/one/cpu-software/how-to-build-linux-image)
- [How to install a Linux image](https://docs.flipper.net/one/cpu-software/how-to-install-linux-image) - Install Flipper OS to microSD or UFS with the on-device installer or by flashing manually.
- [Supported boards](https://docs.flipper.net/one/cpu-software/supported-boards) - RK3576 boards that run official Flipper OS images, with target names, boot priority, and MaskROM instructions.
- [Rockchip MaskROM mode](https://docs.flipper.net/one/cpu-software/maskrom-mode) - How the RK3576 picks a boot device and how to flash it over USB.
- [linux-rockchip-npu (formerly linux-rk3576-npu)](https://github.com/gahingwoo/linux-rockchip-npu) - Community mainline bring-up of the RK3576 NPU (the `rocket` driver and Mesa Teflon work) on a Radxa ROCK 4D, with the companion [charsiu](https://github.com/gahingwoo/charsiu) open LLM runtime; not Flipper-specific, but it targets the same SoC Flipper One runs mainline Linux on.
- [DshanPi-FlipperOS-linux-scripts](https://github.com/UdalovIvanw/DshanPi-FlipperOS-linux-scripts) - Community helper scripts for running Flipper OS on the 100ASK DshanPi A1 (RK3576): they patch the board DTB and BLS boot entries to fix an xhci kernel panic and eMMC CQE errors, and install Realtek RTL8852CE Wi-Fi firmware into every Flipper OS profile; the companion [U-Boot defconfigs](https://github.com/UdalovIvanw/dshanpi-A1-defconfig) include a Flipper OS variant.
- [Flipper One Development (Morgoth-Operations)](https://github.com/Morgoth-Operations/Flipper-One-Development) - Community notes, build scripts and changes for running and building Flipper OS on a Banana Pi BPI-M5 Pro (the same hardware as the ArmSoM Sige5, Flipper OS target `sige5`) as a stand-in until Flipper One hardware is available: board bring-up from microSD, a Wi-Fi overlay and a working local image build.
- [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576) - Community EDK2 UEFI firmware for RK3576 boards (ArmSoM CM5-IO, Radxa ROCK 4D, TaishanPi 3M) that boots Linux and Windows 11 on Arm. Flipper One is not among its supported boards; listed as a reference for the same SoC.

## Flipper OS and FlipCTL

- [Flipper OS docs](https://docs.flipper.net/one/cpu-software/flipper-os) - The concept behind Flipper OS: switchable OS profiles on top of Debian.
- [FlipCTL docs](https://docs.flipper.net/one/cpu-software/flipctl) - The UI framework that drives the device screen, web browser, and SSH control interfaces.
- [flipctl-legacy (formerly flipctl)](https://github.com/flipperdevices/flipctl-legacy) - FlipCTL source: a backend that wraps systemd, networking, and CLI tools, plus an HTML/JS frontend. Archived (checked 2026-12-24).
- [flipctl](https://github.com/flipperdevices/flipctl) - Slint implementation of the Flipper One UI for the 256×144 SPI panel, shared by the installer and the boot menu.
- [flipctl-fonts](https://github.com/flipperdevices/flipctl-fonts) - Pixel fonts adapted for the FlipCTL UI.
- [flipctl-apps](https://github.com/flipperdevices/flipctl-apps) - Catalog (`apps.toml`) and release downloads for the apps a Flipper One can install from its app manager, such as test tools, a browser, and games.
- [5G Modem app](https://docs.flipper.net/one/cpu-software/flipctl/5g-modem-app) - Requirements and plan for FlipCTL's cellular modem screen, which reads ModemManager over D-Bus; screenshots come from a prototype running a Quectel RM520N-GL.
- [flipperos-installer](https://github.com/flipperdevices/flipperos-installer) - Rust installer that runs from an initramfs and installs Flipper OS on RK3576 boards, with TUI and on-screen GUI.
- [flipperos-installer-initramfs](https://github.com/flipperdevices/flipperos-installer-initramfs) - Buildroot recipe for the initramfs that runs the installer.
- [flipperos-boot-menu](https://github.com/flipperdevices/flipperos-boot-menu) - Buildroot initramfs that lists bootable profiles on the screen and kexecs into the chosen one.
- [flipperos-recovery](https://github.com/flipperdevices/flipperos-recovery) - Minimal immutable recovery initramfs that runs from RAM so it can reflash storage.
- [flipperos-btrfs-tools](https://github.com/flipperdevices/flipperos-btrfs-tools) - POSIX sh tools for btrfs-based OS profiles, snapshots, and BLS boot entries.
- [flipperone-web-recovery](https://github.com/flipperdevices/flipperone-web-recovery) - Official Chromium WebUSB/Web Serial firmware recovery app for Flipper One: flashes MCU recovery UF2 over PICOBOOT (RP2350), uploads `installer-falcon-loader.bin` over RK3576 MaskROM, and flashes Flipper OS with nothing to install.

## MCU firmware

- [MCU firmware architecture](https://docs.flipper.net/one/mcu-firmware/architecture)
- [MCU ↔ CPU interconnect](https://docs.flipper.net/one/mcu-firmware/mcu-cpu-interconnect)
- [How to build firmware](https://docs.flipper.net/one/mcu-firmware/how-to-build-firmware) - Build the MCU `.uf2` from source and upload it over USB.
- [flipperone-mcu-protobuf](https://github.com/flipperdevices/flipperone-mcu-protobuf) - Protobuf description of the MCU RPC protocol, used as a submodule by the MCU firmware.
- [fbtng-corelibs](https://github.com/flipperdevices/fbtng-corelibs) - Core libraries included in the MCU firmware as `lib/corelibs`.
- [flipperone-mcu-toolchain](https://github.com/flipperdevices/flipperone-mcu-toolchain) - Official, versioned and hash-verified bundle of everything needed to build, flash, debug and lint the RP2350 MCU firmware (Arm GCC with GDB, Pico SDK, picotool and pioasm, OpenOCD, CMake, Ninja, Python with protobuf tooling, clang-format and clang-tidy), shipped as archives for Linux, macOS and Windows and as a Docker image.
- [pico-kvstore (flipperdevices fork)](https://github.com/flipperdevices/pico-kvstore) - Flipper Devices fork (C, BSD-3-Clause) of `oyama/pico-kvstore`, a lightweight log-structured key-value store for Raspberry Pi Pico (RP2040) and Pico 2 (RP2350).
- [flipperone-lora](https://github.com/flipperdevices/flipperone-lora) - Official firmware and apps (GPL-3.0) for the Flipper One LoRa Module, an RP2350 + SX1262 USB LoRa module: runs MeshCore or Meshtastic on the second core with the matching app on Flipper One, plus a raw SX1262 mode for direct radio control, packet sniffing and diagnostics.

## Testing and developer tooling

- [flipperone-testing](https://github.com/flipperdevices/flipperone-testing) - Official test-bench scripts. The README is honest about the state: "Dirty vibe-coded tests scripts for Flipper One. To be completely rewrited." Useful entry points:
  - `fake-flipctl` / `fake-flipctl2` - In-browser device emulators (Node.js + websockets). Lets you develop and screenshot UI without real hardware.
  - `temperature/` - Continuous thermal monitoring with Plotly HTML reports. Works on any RK3576 SBC.
  - `cpu/sbc-bench.sh` - Bundled copy of [sbc-bench](https://github.com/ThomasKaiser/sbc-bench), the standard SBC benchmark tool.
- [flipperone-python](https://github.com/flipperdevices/flipperone-python) - Official Python libraries (`pip install flipperone`) for working with a Flipper One from a computer: the MCU's command-line interface, Linux on the main board over SSH, the Debug Probe, and the MCU's (`picotool`) and the CPU's MaskROM (`rockusb`) USB bootloaders.
- [Archbee starter](https://github.com/Archbee/starter) - Docs are built on Archbee. The official Flipper One developer portal is generated from `flipperone-docs` via Archbee's GitHub integration.
- [flipperone-profileguard](https://github.com/Avimuller1102/flipperone-profileguard) - Community, hardware-free security tests that run the real `flipper-accountdb.awk` from `flipperos-btrfs-tools` on synthetic scenarios to check how Flipper OS merges `passwd`, `shadow`, `group` and `gshadow` when a profile moves onto a newer build.
- [flipper-one-mcu-emulator](https://github.com/flipperdevices/flipper-one-mcu-emulator) - Official Flipper Devices fork of the m33mu Cortex-M33 (ARMv8-M) emulator, which runs firmware without hardware from a TUI, the command line or CI, with a GDB server; its default `flipper-one` branch adds RP2350 models for the Flipper One MCU, such as PIO and DMA, I2C, ADC inputs and the 3.5 mm jack, display frames, a USB host model with a CDC ACM console, and a host CPU model acting as the Linux `flipper-one-mcu` driver.
- [Flipper OpenOCD](https://github.com/flipperdevices/openocd) - Official Flipper Devices build of OpenOCD (`flipper` branch): mainline plus FreeRTOS thread support on Cortex-M33 and a fix that keeps RP2350 firmware from faulting after gdb probes the flash, checked on Flipper One with a CMSIS-DAP probe; release builds for five platforms, and the OpenOCD shipped in `flipperone-mcu-toolchain`.
- [Flipper One Field Validation Toolkit](https://github.com/cyxmedia/flipper-one-field-validation-toolkit) - Community, unofficial MIT Python scripts (README in English and Spanish) for checking a Flipper One (RK3576 / RP2350B): a `/proc/net` isolation and RNG health screen (NIST SP 800-90B), static checks of planned nftables bridge or tunnel rulesets, Welch t-test timing analysis of MCU samples, flow triage, and a CPU vs Mesa Teflon/Rocket NPU regression on a quantized MobileNet V1; ships hardware-free demos and SHA-256 hash-chained reports.

## Community tools

- [Flipper One Pinout](https://hypery11.github.io/flipper-one-pinout/) - Interactive viewer for the GPIO header and the M.2 port. Click a pin to see its functions and (on GPIO pins) the alternate-function mux configurations; filter by protocol (I²C, UART, SPI, SAI, PCIe, SIM, etc.). Source: [`hypery11/flipper-one-pinout`](https://github.com/hypery11/flipper-one-pinout). *(Disclosure: maintainer of this list.)*
- [Flipper One Lab](https://github.com/kalicyh/flipperone-lab) - Container images for running the public userspace and the `fake-flipctl2` UI harness in a desktop browser. Listed on the official community page.
- [QEMU Flipper OS](https://github.com/Gelules/qemu-flipperos) - Scripts that boot an official Flipper OS build in QEMU on a Linux PC, with FlipCTL in the browser.
- [Bad Apple!! on Flipper One](https://github.com/Gelules/flipperone-bad-apple) - Two Python FlipCTL apps that play Bad Apple!! on the 256×144 panel (greyscale and 1-bit), so far tested in QEMU.
- [Flipper One VM](https://github.com/plusmalias/flipper-one-vm) - Runs the official Flipper OS image on an Intel Mac under QEMU, with a live front-panel UI and SSH.
- [Flipper One Mac Demo](https://github.com/Nirbhik-Acharya-official/flipper-one-mac-demo) - Unofficial Apple Silicon app that boots Flipper OS in a local VM and shows FlipCTL in a macOS window.
- [flipper-profile](https://github.com/NetVar1337/flipper-profile) - btrfs + overlayfs OS profile manager, built as a working version of an RFC in `flipperone-linux-build-scripts`. Unavailable (404, checked 2026-12-29).
- [flipper-os-lab](https://github.com/xbizzybone/flipper-os-lab) - Local proof of concept for the Flipper OS storage architecture RFC (squashfs + dm-verity and an all-Btrfs alternative).
- [RK3576 Open LPDDR4X DDR Trainer](https://github.com/kendun555-svg/ddr-trainer) - Community attempt at an open DDR trainer to replace the closed RK3576 DDR blob in the boot chain. Unavailable (404, checked 2026-11-24).
- [Dolphone](https://github.com/isaacrowntree/dolphone) - Unofficial calls and texts for a Flipper One with a cellular modem in the M.2 slot: FlipCTL dialer and messages apps on the panel, a desktop app, and a `phonectl` shell tool, with Bluetooth headsets and SIP calling. Hobby software, not for emergencies.
- [Flipper One Simulator](https://github.com/kai9987kai/FLIPPER-ONE-SIMULATOR) - Standalone offline browser simulator of the Flipper One concept with a clickable handheld and a 256×144 framebuffer; an independent educational project that does not run the official firmware or Linux.
- [Flipper One KVM](https://github.com/thinkelastic/flipper-kvm) - KVM over IP app: a UVC HDMI capture dongle plus a USB-C cable let you see a computer's screen and drive its keyboard, absolute mouse and a virtual USB drive or CD-ROM (ISO upload) from a browser over HTTPS, with one-time pairing codes shown on the panel.
- [FlipperOne-OSINT](https://github.com/wasabicover258/FlipperOne-OSINT) - ARM64 AppImage for Flipper OS that maps the public infrastructure of a domain, IP, email address or handle (DNS, RDAP, TLS, subdomains, a live TCP port scan with banners, Shodan InternetDB data) with techniques reimplemented natively in Go; scoped to infrastructure recon, not people search.
- [FlipDeck](https://github.com/jplongley-prog/flipdeck) - Early cross-platform (Windows 11 and Linux) Tauri desktop companion that talks to Flipper One over SSH: saved connections, a command console and an SFTP file browser, with a FlipCTL control panel and btrfs profile snapshots planned.
- [FlipCTL for CardputerZero](https://github.com/whywilson/CardputerZeroFlipCtrl) - FlipCTL client for CardputerZero that mirrors the 256×144 grayscale Flipper One screen on its 320×170 LVGL display and sends key controls, over wired Ethernet or LAN Wi-Fi.
- [f1emu](https://github.com/VSHT3/flipper-one-emu) - Unofficial tool that runs the official Flipper One OS on a Linux PC in QEMU without root: it downloads an official Flipper OS image, boots its kernel with only the hardware emulated, and opens the device's remote view in a browser; ships no Flipper software itself.
- [DOOM on reComputer RK3576 with FlipCTL](https://github.com/inteintegrity/doom-rk3576) - One-script setup of FlipCTL plus a DOOM app (dsda-doom with Freedoom data, no commercial WAD needed) on a reComputer RK3576 running Debian Bookworm-based Armbian, played from a PC browser over an SSH tunnel.
- [FlipperOneISO](https://github.com/Armand220/FlipperOneISO) - Unofficial bootable x86_64 live ISO (Debian 13) of Flipper One OS for VirtualBox or VMware, built from unmodified official `flipperone-linux-build-scripts`, `flipctl-slint` and `flipctl-apps`: a handheld mode with FlipCTL alone on screen driven by keyboard and mouse, and a KDE Plasma desktop mode, with simulated Wi-Fi.
- [pocketfuzz](https://github.com/interfecto/pocketfuzz) - Network fuzzer for testing your own devices that replays a recorded session (JSON or pcap) with one message changed per case, probes the target and saves the cases before a failure; the Python engine and CLI work, while the Flipper One app has not run on hardware yet.
- [FlipperOneEmu](https://github.com/KaraZajac/FlipperOneEmu) - Unofficial single QEMU machine that emulates both Flipper One chips to run their unmodified firmware: the RP2350 boot ROM and MCU firmware (screen, buttons, touchpad, LEDs, haptics) alongside the RK3576 running Flipper OS with FlipCTL; sibling of the author's FlipperZeroEmu.
- [Wi-Fi Analyzer for reComputer RK3576](https://github.com/inteintegrity/rk3576-wifi-analyzer) - Read-only Wi-Fi access-point scanner app (Rust, `flipctl-app` and Slint, ARM64 AppImage) that runs inside the FlipCTL WebUI on a reComputer RK3576: network list, AP details and 2.4 / 5 GHz channel charts on the 256×144 canvas from real `nmcli` signal values, with no connecting, monitor mode or password attacks.
- [Zero-One](https://github.com/AverageCatUser/zero-one) - Unofficial Flipper One UI runner for the M5Stack CardputerZero, installed as a `.deb` app in the stock launcher: it stops the stock desktop and runs the Flipper One interface on the 320×170 screen, with the CardputerZero keys mapped to Flipper One controls; the status bar and network screens (Wi-Fi scan and connect, Ethernet) work without extra hardware.
- [FlopaLab](https://github.com/aifadetri/FlopaLab) - Unofficial Flipper One lab that runs in a desktop browser: FlipCTL from an official ospack build in a Debian ARM64 guest, an optional KDE Plasma desktop on a virtual external display, drag-and-drop testing of ARM64 AppImages and Flipper scripts, named virtual disks you can clone and export, and isolated virtual Wi-Fi, ETH1 and USB Ethernet test networks; Wi-Fi is modelled, so over-the-air capture still needs hardware.
- [Kali Linux Cyberdeck Edition for CardputerZero](https://github.com/on-my-machine-works/kali-on-cardputerzero) - Unofficial Kali Linux (arm64) image for the M5Stack CardputerZero that boots into a 320×170 Slint shell (`czctl`) built on Flipper One's `flipctl-slint` handheld UI foundation, with the Flipper App Store from `flipctl-apps`, a browser Web KVM on port 8899, Wayland cyberdeck apps and USB-C OTG BadUSB tools, while keeping the stock M5 launcher.
- [POMEGRANATE](https://github.com/KaraZajac/POMEGRANATE) - Unofficial, clean-room (BSD-3-Clause) Wi-Fi security platform built for the Flipper One on Linux's own wireless stack (nl80211/mac80211, `hostapd`, `wpa_supplicant`): reconnaissance, rogue-access-point and client attacks plus detection of all of them, run from the device's screen or a web UI, with each interface (5G modem, two Ethernet ports, Wi-Fi) given a role per engagement.
- [qFlipper Hub](https://github.com/ANTONiO-eagle/qflipper-hub) - Unofficial development-preview companion app (Rust, Linux ARM64, GPL-3.0-or-later OR MIT) that runs on the Flipper One and manages a connected Flipper Zero from the One's own screen and buttons: mirror and control the Zero's screen, browse its files and apps, check the connection and back up files to the One, and an experimental Zero firmware update menu; the panel, buttons, USB/BLE and use with a real Zero are still unverified on hardware, and it is not a FlipCTL plug-in.
- [FlipStation 1 (formerly Flipper PS1)](https://github.com/0xMartin/flipstation-1) - Unofficial PlayStation 1 game library and emulator frontend (Rust, MIT) for Flipper One, built on the PCSX-ReARMed libretro core (core, BIOS and games supplied separately): controls, display options, per-game saves, and casting gameplay to a TV or browser over WebRTC or WebSocket while the One shows controller diagnostics; so far tested only in the Docker-based preview, not on hardware.
- [Holding Pattern](https://github.com/b38tn1k/holding-pattern) - Standalone generative music and live-performance app (Rust, GPL-3.0) for Flipper One, with a gestural interface inspired by Propellerhead's Figure, a Rust port of the Plaits synth voice and generative algorithms from the Hemisphere Suite; not yet tested on hardware.
- [Flipper One Explorer](https://github.com/delovoyhomie/flipper-one-explorer) - Browser 3D model of Flipper One that you can take apart, rotating the boards and clicking chips, ports and connectors to see their specs; the enclosure uses Flipper's B.1 CAD files, while internal parts and their positions are approximate.
- [tsflipper](https://github.com/hiimtmac/tsflipper) - Prototype Tailscale app (Rust/Slint, MIT) for Flipper One that shows the system tailscaled's status and toggles a few preferences (Tailscale DNS, subnet routes, running as an exit node, LAN access) through its LocalAPI, with QR-code sign-in and a one-time setup step that installs tailscaled from Tailscale's apt repository.
- [Flipper One Demo](https://github.com/mkay489/flipper-one-demo) - Independent, interactive web-based Flipper One simulator (TypeScript, MIT) that simulates controls, screen, profiles and apps in one browser tab.
- [flipper-npu-ids](https://github.com/tjsooley/flipper-npu-ids) - Experimental NPU-assisted packet sniffer and basic intrusion detector (Python) for Flipper One using `rknn-toolkit-lite2` and `onnxruntime`.
- [FlopaStore](https://github.com/aifadetri/FlopaStore) - Unofficial community app store for FlipCTL (Python): browse a GitHub-hosted catalog on the device screen, install and update Python apps, or add your own HTTPS catalog; some apps can be tried in a desktop browser. Also supports flopaNX.
- [flopaDrop](https://github.com/aifadetri/flopaDrop) - Unofficial Wi-Fi transfer app for FlipCTL (Python): scan a QR code to send files, paste scripts or install Python apps from a browser, with pairing and each save confirmed on the device. Screenshots come from an ARM64 test system.
- [Flipper One wallpaper for macOS](https://github.com/ssecsd/flipperone-macos-wallpaper) - Unofficial macOS wallpaper extension (Swift, MIT) that draws the Flipper One desktop dolphin and scrolling device menus live with Metal, in ten colours or your accent colour; not notarized by Apple.
- [Starter Kit for Flipper One](https://github.com/jaredwards/flipper-one-starter-kit) - Unofficial Bash recipes for Debian that already run on a Raspberry Pi or Linux laptop and are meant to move to Flipper One: travel router, WireGuard, ad blocking, network tests, Wi-Fi survey and more. The scripts are MIT; the author also sells a fuller paid version.
- [flipper-one-lte](https://github.com/ide/flipper-one-lte) - Research write-up (MIT) on whether Flipper One could run software-defined 4G LTE without a cellular modem, using its MT7921 Wi-Fi chip, the USB SDR add-on and the built-in eSIM. It is analysis only, not a working implementation.
- [flopaNX](https://github.com/aifadetri/flopaNX) - Experimental, unofficial port that runs Flipper One's FlipCTL interface on a first-generation Nintendo Switch with Switchroot Linux, with Python apps and a Linux desktop in your browser; it does not emulate Flipper One peripherals.
- [FlipperOneEmu](https://github.com/krisgr963/FlipperOneEmu) - Unofficial QEMU machine (C, BSD-3-Clause) that emulates both Flipper One chips, the RP2350 MCU and the RK3576, running unmodified firmware: the MCU firmware, the RP2350 boot ROM and published Flipper OS images. Sibling of FlipperZeroEmu; not made by Flipper Devices.
- [Flipper One Walkie-Talkie](https://github.com/mrseal392/Flipper-one-walkie-talkie) - Push-to-talk Codec2 voice radio and text messenger (MIT) for Linux and the Flipper One over Meshtastic LoRa, with jitter buffer, GPIO or keyboard PTT and locally saved contacts and threads.
- [TETRA Decoder for the Flipper One](https://github.com/Kryptoxic/flipperone-tetra-decoder) - Receive-only TETRA decoder (AGPL-3.0) for the Flipper One using an SDR on its USB-A port (RTL-SDR, Airspy, HackRF, SDRplay): finds carriers, identifies networks, follows calls and messages and plays unencrypted speech.

## Adjacent ecosystems

The following aren't Flipper One specifically but are part of the wider Flipper Devices ecosystem and worth knowing about.

- [awesome-flipperzero](https://github.com/djsime1/awesome-flipperzero) - Sister list for Flipper Zero.
- [Flipper Zero firmware](https://github.com/flipperdevices/flipperzero-firmware) - The other Flipper. Shares the `fbt` build tooling that Flipper One inherits parts of.
- [Flipper Zero µFBT](https://github.com/flipperdevices/flipperzero-ufbt) - The micro-fbt CLI. Conceptually a sibling to whatever build tool Flipper One eventually settles on.
- [qFlipper](https://github.com/flipperdevices/qFlipper) - Desktop companion app for Flipper Zero. The Flipper One companion app, when it exists, is likely to share patterns.

## Community

- [Flipper Devices Discord](https://discord.com/invite/flipper) - The `#flipper-one` channel is where most live discussion happens.
- [@Flipper_RND on X](https://x.com/Flipper_RND) - R&D account; this is where Flipper One progress gets announced.
- [Flipper Devices blog](https://blog.flipper.net/) - Long-form posts. Casper-themed: [Casper-flipper-blog-theme](https://github.com/flipperdevices/Casper-flipper-blog-theme).

## Articles and announcements

- [Flipper Devices Drops the Flipper One's RAM to 4GB — But Offers Paid Upgrades to Kickstarter Backers](https://www.hackster.io/news/flipper-devices-drops-the-flipper-one-s-ram-to-4gb-but-offers-paid-upgrades-to-kickstarter-backers-c247b95fd95a) (December 2026) - Hackster.io report on the Kickstarter campaign update that finalized memory and storage: the base Flipper One ships with 4 GB LPDDR5 RAM and 64 GB UFS instead of the preliminary 8 GB, with paid upgrades to 8 GB (+$99) or 16 GB RAM and 128 GB UFS (+$349) likely exclusive to the campaign, plus Flipper's RAM-use figures for routing, SDR and desktop use.
- [Flipper One raises millions on Kickstarter: What does this $399 Linux gadget actually do?](https://thegadgetflow.com/blog/flipper-one-raises-millions-on-kickstarter/) (December 2026) - Gadget Flow explainer on the Kickstarter campaign: the three main uses (inline network monitoring with the two Gigabit ports and Wi-Fi monitor mode, travel router and VPN gateway, portable network testing), the main specs including the cut to 4 GB RAM + 64 GB base with paid upgrades, module bundle prices, how it differs from Flipper Zero, and the December 17, 2026 deadline and July 2027 target ship date.
- [Dev Log #11: Making Flipper One truly portable](https://docs.flipper.net/one/dev-log/11) (October 2026) - Power measurements: 0.96 W with Linux running and up to 24 hours on the 24 Wh battery, compared with a Raspberry Pi 5B.
- [Flipper OS — the operating system for Flipper One](https://blog.flipper.net/flipper-os-the-operating-system-for-flipper-one/) (August 2026) - Flipper OS as a layer on top of Debian that switches between preconfigured system profiles.
- [FlipCTL — Our GUI Framework for Embedded Linux Systems](https://blog.flipper.net/flipctl-our-gui-framework-for-embedded-linux-systems/) (June 2026) - Why Flipper One needs a built-in UI and how FlipCTL works.
- [Flipper One. We need your help](https://blog.flipper.net/flipper-one-we-need-your-help/) (May 2026) - The call for community contribution that effectively launched the public development phase. Worth reading in full if you want to understand what the team is asking for.

(Open a PR to add more as they're published.)

## Contributing to this list

This list is intentionally honest about gaps. If a section is short, that usually means there genuinely isn't a lot of public material yet — not that the section is "coming soon".

To add a resource:

1. Open a PR with the addition in the most appropriate section.
2. Format: `- [Name](URL) - One-line description.` (one sentence, period at the end).
3. Keep it about Flipper **One** specifically. Resources that are equally about Flipper Zero belong in [awesome-flipperzero](https://github.com/djsime1/awesome-flipperzero).
4. Prefer primary sources (official docs, vendor datasheets, repos) over secondary write-ups.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full rules, or [suggest a project](https://github.com/hypery11/awesome-flipper-one/issues/new?template=suggest-project.yml) with the issue form.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors to this list have waived all copyright and related or neighbouring rights to this work.
