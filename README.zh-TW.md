# Awesome Flipper One [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![Awesome Flipper One](assets/banner.png)

[![Entries](https://img.shields.io/badge/entries-124-blue)](#目錄) [![Last updated](https://img.shields.io/badge/last_updated-2026--12--29-brightgreen)](https://github.com/hypery11/awesome-flipper-one/commits/main/) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![Link check](https://github.com/hypery11/awesome-flipper-one/actions/workflows/links.yml/badge.svg)](https://github.com/hypery11/awesome-flipper-one/actions/workflows/links.yml)

[English](README.md) | 繁體中文

> 精選 [Flipper One](https://blog.flipper.net/flipper-one-we-need-your-help/) 相關資源。Flipper One 是 Flipper Devices 推出的開源可攜式 Linux 多功能工具，目前正由社群積極參與開發中。

Flipper One **和 Flipper Zero 不是同一台裝置**。Flipper Zero 主打離線無線電協定（NFC、RFID、Sub-1 GHz），Flipper One 則是網路層工具，核心是 Rockchip RK3576 SoC，搭配 Raspberry Pi RP2350 協同處理器、256×144 單色 LCD、雙 Gigabit 乙太網路、Wi-Fi 6E 和 M.2 插槽。硬體還沒出貨，團隊已在七個子專案公開徵求社群貢獻。

這份清單整理目前已公開的內容、正在進行的工作，以及可以從哪裡加入。

## 本週新增

2026-12-23 至 2026-12-29 新增的條目（依 git 紀錄整理）。

- [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576) - 社群維護的 RK3576 開發板 EDK2 UEFI 韌體（ArmSoM CM5-IO、Radxa ROCK 4D、TaishanPi 3M），可啟動 Linux 與 Windows 11 on Arm。支援清單不含 Flipper One，列在這裡作為同款 SoC 的參考。
- [flipperone-lora](https://github.com/flipperdevices/flipperone-lora) - Flipper One LoRa 模組（RP2350 + SX1262 USB LoRa 模組）的官方韌體與應用程式（GPL-3.0）：在第二核心執行 MeshCore 或 Meshtastic，並搭配 Flipper One 上對應的應用程式；另有原始 SX1262 模式，可直接控制無線電、嗅探封包與診斷。
- [FlopaStore](https://github.com/aifadetri/FlopaStore) - 非官方的 FlipCTL 社群應用程式商店（Python）：在裝置螢幕上瀏覽託管於 GitHub 的目錄、安裝與更新 Python 應用程式，或加入自己的 HTTPS 目錄；部分應用程式可在桌面瀏覽器試用。也支援 flopaNX。
- [flopaDrop](https://github.com/aifadetri/flopaDrop) - 非官方的 FlipCTL Wi-Fi 傳輸應用程式（Python）：掃描 QR code 即可從瀏覽器傳送檔案、貼上腳本或安裝 Python 應用程式，配對與每次儲存都需在裝置上確認。截圖來自 ARM64 測試系統。
- [Flipper One wallpaper for macOS](https://github.com/ssecsd/flipperone-macos-wallpaper) - 非官方的 macOS 桌布延伸功能（Swift，MIT），以 Metal 即時繪製 Flipper One 桌面的海豚與捲動的裝置選單，提供十種顏色或系統強調色；未經 Apple 公證。
- [Starter Kit for Flipper One](https://github.com/jaredwards/flipper-one-starter-kit) - 非官方的 Debian Bash 腳本教學，現在就能在 Raspberry Pi 或 Linux 筆電上執行，並預計可直接搬到 Flipper One：旅行路由器、WireGuard、廣告阻擋、網路測試、Wi-Fi 勘測等。腳本採 MIT 授權；作者另售內容更完整的付費版。
- [flipper-one-lte](https://github.com/ide/flipper-one-lte) - 研究文章（MIT），探討 Flipper One 能否不靠行動網路數據機，改用 MT7921 Wi-Fi 晶片、USB SDR 擴充模組與內建 eSIM 執行軟體定義的 4G LTE。僅為分析，並非可運作的實作。
- [flopaNX](https://github.com/aifadetri/flopaNX) - 實驗性的非官方移植，在裝有 Switchroot Linux 的初代 Nintendo Switch 上執行 Flipper One 的 FlipCTL 介面，支援 Python 應用程式，並可在瀏覽器開啟 Linux 桌面；不會模擬 Flipper One 的周邊硬體。
- [FlipperOneEmu](https://github.com/krisgr963/FlipperOneEmu) - 非官方的 QEMU 機器（C，BSD-3-Clause），同時模擬 Flipper One 的兩顆晶片 RP2350 MCU 與 RK3576，並執行未修改的韌體：MCU 韌體、RP2350 開機 ROM 與已發布的 Flipper OS 映像。為 FlipperZeroEmu 的姊妹專案，並非 Flipper Devices 官方製作。
- [Flipper One Walkie-Talkie](https://github.com/mrseal392/Flipper-one-walkie-talkie) - 適用 Linux 與 Flipper One 的按鍵通話 Codec2 語音無線電與文字訊息工具（MIT），透過 Meshtastic LoRa 傳輸，具抖動緩衝、GPIO 或鍵盤 PTT，並在本機保存聯絡人與訊息串。
- [TETRA Decoder for the Flipper One](https://github.com/Kryptoxic/flipperone-tetra-decoder) - Flipper One 的純接收 TETRA 解碼器（AGPL-3.0），透過 USB-A 連接 SDR（RTL-SDR、Airspy、HackRF、SDRplay）：搜尋載波、辨識網路、追蹤通話與訊息，並播放未加密的語音。

---

## 目錄

- [一覽比較](#一覽比較)
- [官方資源](#官方資源)
- [子專案](#子專案)
- [硬體](#硬體)
- [開機、核心與使用者空間](#開機核心與使用者空間)
- [Flipper OS 與 FlipCTL](#flipper-os-與-flipctl)
- [MCU 韌體](#mcu-韌體)
- [測試與開發工具](#測試與開發工具)
- [社群工具](#社群工具)
- [相關生態系](#相關生態系)
- [社群](#社群)
- [文章與公告](#文章與公告)
- [如何貢獻這份清單](#如何貢獻這份清單)
- [授權](#授權)

## 一覽比較

條目在官方 Flipper Devices 來源、社群專案和第三方廠商參考資料之間的分布。官方指 `flipper.net` 網站、`flipperdevices` GitHub 組織和 Flipper 自己的頻道。每個連結只算一次，計在第一次出現的章節。

| 章節 | 官方 | 社群 | 第三方參考 |
|---|---:|---:|---:|
| [官方資源](#官方資源) | 9 | 0 | 0 |
| [子專案](#子專案) | 7 | 0 | 0 |
| [硬體](#硬體) | 10 | 0 | 2 |
| [開機、核心與使用者空間](#開機核心與使用者空間) | 11 | 4 | 0 |
| [Flipper OS 與 FlipCTL](#flipper-os-與-flipctl) | 13 | 0 | 0 |
| [MCU 韌體](#mcu-韌體) | 8 | 0 | 0 |
| [測試與開發工具](#測試與開發工具) | 3 | 2 | 1 |
| [社群工具](#社群工具) | 0 | 41 | 0 |
| [相關生態系](#相關生態系) | 3 | 1 | 0 |
| [社群](#社群) | 3 | 0 | 0 |
| [文章與公告](#文章與公告) | 4 | 0 | 2 |
| **合計** | **71** | **48** | **5** |

## 官方資源

- [Developer portal](https://docs.flipper.net/one) - 官方入口，從這裡開始。
- [Flipper One 預購](https://flipper.net/products/flipper-one-preorder) - 官方 20 美元可退款預約券，可解鎖 Kickstarter 募資中 379 美元的方案，比公開方案的 399 美元低 20 美元；本身並不是購買機器。
- [Flipper One Kickstarter](https://www.kickstarter.com/projects/flipper-devices/flipper-one) - 官方募資活動，用來資助第一批量產，募資期間為 2026 年 11 月 17 日至 12 月 17 日，公開方案 399 美元，預計 2027 年 7 月出貨（依開跑時的媒體報導）。
- [Open tasks](https://docs.flipper.net/one/open-tasks) - 從所有子專案 repo 的 `help wanted` issue 自動產生，由 docs repo 的 CI 定期更新。
- [Tech specs](https://docs.flipper.net/one/general/tech-specs) - RK3576、RP2350、MT7921AUN、M.2 Key-B（S3）、螢幕、電池、連接埠。
- [How to join](https://docs.flipper.net/one/how-to-join) - 送出第一個 PR 前建議先讀。
- [Project organisation on GitHub](https://github.com/orgs/flipperdevices/projects) - 每個子專案都有自己的看板。
- [Dev Log](https://docs.flipper.net/one/dev-log) - 定期的開發進度報告，涵蓋各子專案。第 10 篇說明如何在 Flipper One 出貨前，先在支援的 RK3576 開發板上跑 Flipper OS。
- [Community projects page](https://docs.flipper.net/one/community) - 官方的社群 Flipper One 專案索引，透過對 `flipperone-docs` 發 PR 加入。

## 子專案

開發分成七個 GitHub repo，各有自己的看板、貢獻指南和 `help wanted` 佇列。

| 領域 | Repo | 看板 |
|---|---|---|
| 🔌 硬體 | [flipperone-hardware](https://github.com/flipperdevices/flipperone-hardware) | [board #9](https://github.com/orgs/flipperdevices/projects/9) |
| ⚙️ 機構 | [flipperone-mechanics](https://github.com/flipperdevices/flipperone-mechanics) | [board #15](https://github.com/orgs/flipperdevices/projects/15) |
| 🐧 Linux（CPU 軟體） | [flipperone-linux-build-scripts](https://github.com/flipperdevices/flipperone-linux-build-scripts) | [board #11](https://github.com/orgs/flipperdevices/projects/11) |
| 🕹️ MCU 韌體 | [flipperone-mcu-firmware](https://github.com/flipperdevices/flipperone-mcu-firmware) | [board #8](https://github.com/orgs/flipperdevices/projects/8) |
| 🎨 使用者介面 | [flipperone-ui](https://github.com/flipperdevices/flipperone-ui)（已封存，檢查日期 2026-12-22） | [board #12](https://github.com/orgs/flipperdevices/projects/12) |
| 🧪 測試 | [flipperone-testing](https://github.com/flipperdevices/flipperone-testing) | [board #14](https://github.com/orgs/flipperdevices/projects/14) |
| 📚 文件 | [flipperone-docs](https://github.com/flipperdevices/flipperone-docs) | [board #10](https://github.com/orgs/flipperdevices/projects/10) |

## 硬體

### 應用處理器

- [Rockchip RK3576 brief datasheet (PDF)](https://cdn.flipper.net/RK3576-Brief-Datasheet-V1.2-20240311.pdf) - 由 Flipper 托管。在更完整的資料公開前，先以這份當作參考。
- [Collabora RK3576 mainline status](https://gitlab.collabora.com/hardware-enablement/rockchip-3588/notes-for-rockchip-3576/-/blob/main/mainline-status.md) - 追蹤 RK3576 哪些子系統已併入上游主線。做 Linux 端的人最實用的一份檔案。

### 協同處理器

- [RP2350 datasheet (Raspberry Pi)](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) - 負責電源管理、螢幕、按鍵、觸控板和 LED。

### 腳位與連接器

- [GPIO port docs](https://docs.flipper.net/one/hardware/gpio-port) - 每個腳位的功能。
- [M.2 port docs](https://docs.flipper.net/one/hardware/m2-port) - Key-B（S3），USB 3.0 + PCIe 2.1 ×1，支援 30×52 和 30×42 模組。
- [M.2 modules](https://docs.flipper.net/one/hardware/m2-port/modules) - 可擴充 Flipper One 的市售 M.2 模組類別，另有衛星數據機和 GNSS 接收器子頁面。
- [GPIO module examples](https://docs.flipper.net/one/hardware/gpio-port/modules) - 社群自製模組的參考設計。

### 電源與除錯

- [Power subsystem](https://docs.flipper.net/one/hardware/power-subsystem) - 2 芯鋰離子電池、USB-C1 的 USB PD 充電，以及由 RP2350 控制的 DC/DC 轉換器。
- [Debug Probe docs](https://docs.flipper.net/one/hardware/debug-probe) - 以 RP2350 為核心的除錯器，用排線接到背板後方的除錯埠。
- [flipperone-debug-probe](https://github.com/flipperdevices/flipperone-debug-probe) - Debug Probe 的韌體，CI 會產出 `.uf2` 檔，可用來除錯 MCU 和 CPU。

### 無線

- MediaTek MT7921AUN - Wi-Fi 6E + 藍牙二合一晶片。團隊表示仍在驗證這個選擇，歡迎在 [help-wanted Wi-Fi testing thread](https://docs.flipper.net/one/hardware/wifi-bluetooth) 提出其他晶片建議。
- [MeshCore (Flipper LoRa Module build)](https://github.com/flipperdevices/MeshCore) - Flipper Devices 的 MeshCore 分支：MeshCore 是給封包無線電使用的輕量混合路由網狀協定（MIT）；其 `flipperone-lora` 分支新增 `flipper_lora_module` variant，對象是 Flipper LoRa Module，一款採用 RP2354A 與 SX1262 無線電、透過 USB CDC 連線、本身沒有螢幕、按鈕或電池的 Flipper One 配件。[Dev Log #11](https://docs.flipper.net/one/dev-log/11) 列出 Meshcore 節點（搭配外接模組）功耗為 1.1 W。

## 開機、核心與使用者空間

- [RK3576 boot flow](https://docs.flipper.net/one/hardware/rk3576/boot-flow) - 晶片內 ROM → RKNS → FIT → U-Boot → Linux，以及 flash 偏移位址和各段內容。
- [RK3576 mainlining](https://docs.flipper.net/one/cpu-software/rk3576-mainlining) - 為什麼 Flipper One 優先走主線而不是原廠 BSP，以及這對元件支援的影響。
- [Sending kernel and U-Boot patches](https://docs.flipper.net/one/cpu-software/rk3576-mainlining#sending-kernel-and-u-boot-patches) - 開發者入口網站的指南（2026 年 12 月新增），說明如何貢獻核心與 U-Boot 修改：Flipper 偏好把修補寄到上游郵件列表，而不是對它的分支開 PR；修補需先在 Flipper One 或支援的 RK3576 開發板上測試，並用 b4 準備與寄送，遵守 Linux 與 U-Boot 的提交規則。
- [Flipper One Linux kernel fork](https://github.com/flipperdevices/flipper-linux-kernel) - 在主線之上加入 Flipper 專屬修補。
- [Flipper One U-Boot fork](https://github.com/flipperdevices/u-boot) - 追隨主線 U-Boot，並加入 Flipper 專屬的板級支援。
- [uMTP-Responder fork](https://github.com/flipperdevices/uMTP-Responder) - Flipper 分支的 USB MTP 回應常駐程式；`flipper-devel` 分支加入電量、裝置類型與 SuperSpeed 描述元等修改，Flipper One 建置腳本與 Flipper OS 復原映像都設定了 `umtprd`。
- [BirriaSDR (Flipper One build)](https://github.com/flipperdevices/BirriaSDR) - Flipper Devices 的 BirriaSDR 分支：BirriaSDR 把 MT7921 Wi-Fi 晶片變成實驗性、僅接收的 SDR（最高 80 MSps 的 14 位元 I/Q，提供類似 librtlsdr 的 C 函式庫與 SoapySDR 模組）；其 `flipper-devel` 分支加入針對 Flipper One 內建 MT7921 的指南與安裝腳本，並提供 `flipperone-wifi-sdr-arm64` 發行版建置；SDR 佔用晶片期間 Wi-Fi 與藍牙會關閉。
- [How to build the Linux image](https://docs.flipper.net/one/cpu-software/how-to-build-linux-image)
- [How to install a Linux image](https://docs.flipper.net/one/cpu-software/how-to-install-linux-image) - 用裝置上的安裝程式或手動燒錄，把 Flipper OS 裝到 microSD 或 UFS。
- [Supported boards](https://docs.flipper.net/one/cpu-software/supported-boards) - 可執行官方 Flipper OS 映像的 RK3576 開發板，附 target 名稱、開機優先順序和 MaskROM 操作說明。
- [Rockchip MaskROM mode](https://docs.flipper.net/one/cpu-software/maskrom-mode) - RK3576 如何選擇開機裝置，以及如何透過 USB 燒錄。
- [linux-rockchip-npu (formerly linux-rk3576-npu)](https://github.com/gahingwoo/linux-rockchip-npu) - 社群在 Radxa ROCK 4D 上進行的 RK3576 NPU 主線化工作（`rocket` 驅動與 Mesa Teflon），並附帶開源 LLM 執行環境 [charsiu](https://github.com/gahingwoo/charsiu)；並非 Flipper 專屬，但針對的正是 Flipper One 執行主線 Linux 的同一顆 SoC。
- [DshanPi-FlipperOS-linux-scripts](https://github.com/UdalovIvanw/DshanPi-FlipperOS-linux-scripts) - 社群輔助腳本，讓 Flipper OS 跑在 100ASK DshanPi A1（RK3576）上：修補開發板 DTB 與 BLS 開機項目以修正 xhci 核心崩潰與 eMMC CQE 錯誤，並把 Realtek RTL8852CE Wi-Fi 韌體裝進每個 Flipper OS profile；另附 [U-Boot defconfig](https://github.com/UdalovIvanw/dshanpi-A1-defconfig)，包含 Flipper OS 變體。
- [Flipper One Development (Morgoth-Operations)](https://github.com/Morgoth-Operations/Flipper-One-Development) - 社群的筆記、建置腳本與修改，在 Flipper One 硬體出貨前，以 Banana Pi BPI-M5 Pro（與 ArmSoM Sige5 相同硬體，Flipper OS 目標名稱 `sige5`）當替代板來執行與建置 Flipper OS：從 microSD 開機的板子 bring-up、Wi-Fi overlay，以及可用的本機映像建置。
- [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576) - 社群維護的 RK3576 開發板 EDK2 UEFI 韌體（ArmSoM CM5-IO、Radxa ROCK 4D、TaishanPi 3M），可啟動 Linux 與 Windows 11 on Arm。支援清單不含 Flipper One，列在這裡作為同款 SoC 的參考。

## Flipper OS 與 FlipCTL

- [Flipper OS docs](https://docs.flipper.net/one/cpu-software/flipper-os) - Flipper OS 的設計概念：在 Debian 之上可切換的 OS 設定檔（profile）。
- [FlipCTL docs](https://docs.flipper.net/one/cpu-software/flipctl) - 驅動裝置螢幕、網頁瀏覽器和 SSH 控制介面的 UI 框架。
- [flipctl-legacy（原 flipctl）](https://github.com/flipperdevices/flipctl-legacy) - FlipCTL 原始碼：後端包裝 systemd、網路設定和命令列工具，前端用 HTML/JS。已封存（2026-12-24 檢查）。
- [flipctl](https://github.com/flipperdevices/flipctl) - 用 Slint 實作的 Flipper One UI，給 256×144 SPI 面板使用，安裝程式和開機選單共用。
- [flipctl-fonts](https://github.com/flipperdevices/flipctl-fonts) - 為 FlipCTL UI 調整過的像素字型。
- [flipctl-apps](https://github.com/flipperdevices/flipctl-apps) - Flipper One 應用程式管理器可安裝之 App 的目錄（`apps.toml`）與發行下載，例如測試工具、瀏覽器與遊戲。
- [5G Modem app](https://docs.flipper.net/one/cpu-software/flipctl/5g-modem-app) - FlipCTL 行動網路數據機畫面的需求與規劃，透過 D-Bus 讀取 ModemManager；截圖來自搭載 Quectel RM520N-GL 的原型。
- [flipperos-installer](https://github.com/flipperdevices/flipperos-installer) - 從 initramfs 執行、把 Flipper OS 裝到 RK3576 開發板上的 Rust 安裝程式，有 TUI 和螢幕 GUI。
- [flipperos-installer-initramfs](https://github.com/flipperdevices/flipperos-installer-initramfs) - 產生執行安裝程式所需 initramfs 的 Buildroot 配方。
- [flipperos-boot-menu](https://github.com/flipperdevices/flipperos-boot-menu) - Buildroot initramfs，在螢幕上列出可開機的設定檔，再用 kexec 進入選中的那一個。
- [flipperos-recovery](https://github.com/flipperdevices/flipperos-recovery) - 最小化、不可變的救援 initramfs，完全在 RAM 中執行，因此可以重新燒錄儲存裝置。
- [flipperos-btrfs-tools](https://github.com/flipperdevices/flipperos-btrfs-tools) - 管理 btrfs OS 設定檔、快照和 BLS 開機項目的 POSIX sh 工具。
- [flipperone-web-recovery](https://github.com/flipperdevices/flipperone-web-recovery) - 官方 Chromium WebUSB／Web Serial 韌體救援網頁工具，無需安裝任何軟體即可為 Flipper One 恢復韌體：透過 PICOBOOT（RP2350）寫入 MCU 救援 UF2、透過 RK3576 MaskROM 載入 `installer-falcon-loader.bin`，以及刷寫 Flipper OS。

## MCU 韌體

- [MCU firmware architecture](https://docs.flipper.net/one/mcu-firmware/architecture)
- [MCU ↔ CPU interconnect](https://docs.flipper.net/one/mcu-firmware/mcu-cpu-interconnect)
- [How to build firmware](https://docs.flipper.net/one/mcu-firmware/how-to-build-firmware) - 從原始碼編出 MCU 的 `.uf2`，再透過 USB 上傳。
- [flipperone-mcu-protobuf](https://github.com/flipperdevices/flipperone-mcu-protobuf) - MCU RPC 協定的 protobuf 定義，MCU 韌體以 submodule 引用。
- [fbtng-corelibs](https://github.com/flipperdevices/fbtng-corelibs) - MCU 韌體中以 `lib/corelibs` 引入的核心函式庫。
- [flipperone-mcu-toolchain](https://github.com/flipperdevices/flipperone-mcu-toolchain) - 官方提供、有版本且經雜湊驗證的工具包，包含建置、燒錄、除錯與檢查 RP2350 MCU 韌體所需的一切（Arm GCC 與 GDB、Pico SDK、picotool 與 pioasm、OpenOCD、CMake、Ninja、附 protobuf 工具的 Python、clang-format 與 clang-tidy），提供 Linux、macOS、Windows 壓縮檔與 Docker 映像。
- [pico-kvstore（flipperdevices 分支）](https://github.com/flipperdevices/pico-kvstore) - Flipper Devices 維護的 `oyama/pico-kvstore` 分支（C，BSD-3-Clause），針對 Raspberry Pi Pico（RP2040）與 Pico 2（RP2350）設計的輕量級日誌結構鍵值儲存庫。
- [flipperone-lora](https://github.com/flipperdevices/flipperone-lora) - Flipper One LoRa 模組（RP2350 + SX1262 USB LoRa 模組）的官方韌體與應用程式（GPL-3.0）：在第二核心執行 MeshCore 或 Meshtastic，並搭配 Flipper One 上對應的應用程式；另有原始 SX1262 模式，可直接控制無線電、嗅探封包與診斷。

## 測試與開發工具

- [flipperone-testing](https://github.com/flipperdevices/flipperone-testing) - 官方測試腳本。README 對現況很坦白：「Dirty vibe-coded tests scripts for Flipper One. To be completely rewrited.」實用入口：
  - `fake-flipctl` / `fake-flipctl2` - 瀏覽器內的裝置模擬器（Node.js + websockets），沒有實機也能開發 UI 和截圖。
  - `temperature/` - 持續監測溫度並輸出 Plotly HTML 報告，任何 RK3576 開發板都能用。
  - `cpu/sbc-bench.sh` - 內附 [sbc-bench](https://github.com/ThomasKaiser/sbc-bench)，常用的開發板效能測試工具。
- [flipperone-python](https://github.com/flipperdevices/flipperone-python) - 官方 Python 函式庫（`pip install flipperone`），可從電腦操作 Flipper One：MCU 的命令列介面、透過 SSH 連到主板上的 Linux、Debug Probe，以及 MCU（`picotool`）和 CPU MaskROM（`rockusb`）的 USB 開機載入程式。
- [Archbee starter](https://github.com/Archbee/starter) - 文件建置在 Archbee 上。官方 Flipper One 開發者入口網站是透過 Archbee 的 GitHub 整合，從 `flipperone-docs` 產生。
- [flipperone-profileguard](https://github.com/Avimuller1102/flipperone-profileguard) - 社群製作、不需硬體的安全測試，以合成情境執行 `flipperos-btrfs-tools` 裡真正的 `flipper-accountdb.awk`，檢查 Flipper OS 把設定檔移到較新版本時如何合併 `passwd`、`shadow`、`group` 與 `gshadow`。
- [flipper-one-mcu-emulator](https://github.com/flipperdevices/flipper-one-mcu-emulator) - Flipper Devices 官方 fork 的 m33mu Cortex-M33（ARMv8-M）模擬器，不需硬體即可從 TUI、命令列或 CI 執行韌體，並內建 GDB 伺服器；預設的 `flipper-one` 分支加入 Flipper One MCU 用的 RP2350 模型，例如 PIO 與 DMA、I2C、ADC 輸入與 3.5 mm 耳機孔、顯示畫面、附 CDC ACM 主控台的 USB 主機模型，以及扮演 Linux `flipper-one-mcu` 驅動程式的主機 CPU 模型。
- [Flipper OpenOCD](https://github.com/flipperdevices/openocd) - Flipper Devices 官方的 OpenOCD 建置（`flipper` 分支）：以主線為基礎，加入 Cortex-M33 的 FreeRTOS 執行緒支援，並修正 gdb 探測快閃記憶體後 RP2350 韌體出錯的問題，已在 Flipper One 上以 CMSIS-DAP 探針驗證；提供五個平台的發行版，也是 `flipperone-mcu-toolchain` 內附的 OpenOCD。
- [Flipper One Field Validation Toolkit](https://github.com/cyxmedia/flipper-one-field-validation-toolkit) - 社群製作的非官方 MIT 授權 Python 腳本（README 有英文與西班牙文），用來檢查 Flipper One（RK3576／RP2350B）：`/proc/net` 隔離與亂數產生器健康檢查（NIST SP 800-90B）、預定 nftables 橋接或通道規則的靜態檢查、MCU 時序樣本的 Welch t 檢定、流量分流排查，以及以量化 MobileNet V1 比對 CPU 與 Mesa Teflon/Rocket NPU 的回歸測試；附不需硬體的示範與 SHA-256 雜湊鏈報告。

## 社群工具

- [Flipper One Pinout](https://hypery11.github.io/flipper-one-pinout/) - GPIO 排針和 M.2 埠的互動式檢視器。點選腳位可看功能，GPIO 腳位還能看替代功能的 mux 設定；可依協定篩選（I²C、UART、SPI、SAI、PCIe、SIM 等）。原始碼：[`hypery11/flipper-one-pinout`](https://github.com/hypery11/flipper-one-pinout)。*（揭露：本清單維護者的作品。）*
- [Flipper One Lab](https://github.com/kalicyh/flipperone-lab) - 容器映像，可在桌機瀏覽器中執行公開的使用者空間和 `fake-flipctl2` UI 測試環境。已列在官方社群頁面。
- [QEMU Flipper OS](https://github.com/Gelules/qemu-flipperos) - 在 Linux PC 上用 QEMU 開機官方 Flipper OS 建置的腳本，FlipCTL 在瀏覽器中顯示。
- [Bad Apple!! on Flipper One](https://github.com/Gelules/flipperone-bad-apple) - 兩個在 256×144 面板上播放 Bad Apple!! 的 Python FlipCTL App（灰階與 1-bit），目前在 QEMU 中測試。
- [Flipper One VM](https://github.com/plusmalias/flipper-one-vm) - 在 Intel Mac 上用 QEMU 執行官方 Flipper OS 映像，附即時前面板 UI 和 SSH。
- [Flipper One Mac Demo](https://github.com/Nirbhik-Acharya-official/flipper-one-mac-demo) - 非官方 Apple Silicon App，在本機 VM 開機 Flipper OS，並在 macOS 視窗中顯示 FlipCTL。
- [flipper-profile](https://github.com/NetVar1337/flipper-profile) - btrfs + overlayfs 的 OS 設定檔管理工具，是 `flipperone-linux-build-scripts` 一項 RFC 的實作版本。已失效（404，檢查日期 2026-12-29）。
- [flipper-os-lab](https://github.com/xbizzybone/flipper-os-lab) - Flipper OS 儲存架構 RFC 的本機概念驗證（squashfs + dm-verity，以及全 Btrfs 的替代方案）。
- [RK3576 Open LPDDR4X DDR Trainer](https://github.com/kendun555-svg/ddr-trainer) - 社群嘗試做出開源 DDR trainer，取代開機流程中封閉的 RK3576 DDR blob。已失效（404，檢查日期 2026-11-24）。
- [Dolphone](https://github.com/isaacrowntree/dolphone) - 非官方的 Flipper One 通話與簡訊套件，需在 M.2 槽裝行動數據機：面板上的 FlipCTL 撥號與簡訊 App、桌面 App 和 `phonectl` 命令列工具，支援藍牙耳機與 SIP 通話。屬業餘軟體，不可用於緊急求救。
- [Flipper One Simulator](https://github.com/kai9987kai/FLIPPER-ONE-SIMULATOR) - 獨立、可離線使用的瀏覽器版 Flipper One 概念模擬器，有可點擊的機身與 256×144 畫面緩衝區；屬獨立教育專案，不會執行官方韌體或 Linux。
- [Flipper One KVM](https://github.com/thinkelastic/flipper-kvm) - KVM over IP App：搭配 UVC HDMI 擷取棒與一條 USB-C 線，就能在瀏覽器透過 HTTPS 看到電腦畫面，並操作它的鍵盤、絕對座標滑鼠，以及虛擬 USB 隨身碟或光碟（可上傳 ISO），配對用的一次性代碼顯示在面板上。
- [FlipperOne-OSINT](https://github.com/wasabicover258/FlipperOne-OSINT) - 給 Flipper OS 用的 ARM64 AppImage，可針對網域、IP、電子郵件或公開帳號描繪其公開基礎設施（DNS、RDAP、TLS、子網域、即時 TCP 埠掃描與服務 banner、Shodan InternetDB 資料），相關技術皆以 Go 原生重寫；定位是基礎設施偵察，不做找人。
- [FlipDeck](https://github.com/jplongley-prog/flipdeck) - 早期的跨平台（Windows 11 與 Linux）Tauri 桌面輔助程式，透過 SSH 連線 Flipper One：可儲存連線，提供命令主控台與 SFTP 檔案瀏覽器，FlipCTL 控制面板與 btrfs 設定檔快照仍在規劃中。
- [FlipCTL for CardputerZero](https://github.com/whywilson/CardputerZeroFlipCtrl) - 給 CardputerZero 用的 FlipCTL 用戶端，透過有線乙太網路或區網 Wi-Fi，把 Flipper One 的 256×144 灰階畫面顯示在 320×170 的 LVGL 螢幕上，並可送出按鍵操作。
- [f1emu](https://github.com/VSHT3/flipper-one-emu) - 非官方工具，不需 root 就能在 Linux PC 上用 QEMU 執行官方 Flipper One OS：下載官方 Flipper OS 映像、只模擬硬體來開機其核心，並在瀏覽器開啟裝置的遠端畫面；本身不包含任何 Flipper 軟體。
- [DOOM on reComputer RK3576 with FlipCTL](https://github.com/inteintegrity/doom-rk3576) - 用一個腳本在執行 Debian Bookworm 版 Armbian 的 reComputer RK3576 上裝好 FlipCTL 與 DOOM App（dsda-doom 搭配 Freedoom 資料，不需商業版 WAD），再透過 SSH 通道從電腦瀏覽器遊玩。
- [FlipperOneISO](https://github.com/Armand220/FlipperOneISO) - 非官方的 Flipper One OS x86_64 可開機 Live ISO（Debian 13），供 VirtualBox 或 VMware 使用，以未修改的官方 `flipperone-linux-build-scripts`、`flipctl-slint` 與 `flipctl-apps` 建置：掌機模式只顯示 FlipCTL，用鍵盤與滑鼠操作；另有 KDE Plasma 桌面模式，Wi-Fi 為模擬。
- [pocketfuzz](https://github.com/interfecto/pocketfuzz) - 用來測試自己裝置的網路模糊測試工具，重播錄下的連線（JSON 或 pcap），每個案例只改一則訊息，探測目標並保存故障前的案例；Python 引擎與命令列已可使用，Flipper One App 尚未在實機上執行過。
- [FlipperOneEmu](https://github.com/KaraZajac/FlipperOneEmu) - 非官方的單一 QEMU 機器，同時模擬 Flipper One 的兩顆晶片並執行未經修改的韌體：RP2350 的開機 ROM 與 MCU 韌體（螢幕、按鍵、觸控板、LED、震動），以及執行 Flipper OS 與 FlipCTL 的 RK3576；是作者 FlipperZeroEmu 的姊妹專案。
- [Wi-Fi Analyzer for reComputer RK3576](https://github.com/inteintegrity/rk3576-wifi-analyzer) - 唯讀的 Wi-Fi 基地台掃描 App（Rust、`flipctl-app` 與 Slint，ARM64 AppImage），在 reComputer RK3576 上的 FlipCTL WebUI 內執行：在 256×144 畫布上以真實的 `nmcli` 訊號值顯示網路清單、基地台詳細資料與 2.4／5 GHz 頻道圖，不連線、不開監聽模式，也不做密碼攻擊。
- [Zero-One](https://github.com/AverageCatUser/zero-one) - 非官方的 M5Stack CardputerZero 用 Flipper One 介面執行器，以 `.deb` App 安裝在原廠啟動器中：開啟後會停掉原廠桌面，在 320×170 螢幕上執行 Flipper One 介面，並把 CardputerZero 的按鍵對應到 Flipper One 的操作；狀態列與網路畫面（Wi-Fi 掃描與連線、乙太網路）不需額外硬體即可使用。
- [FlopaLab](https://github.com/aifadetri/FlopaLab) - 非官方、在桌面瀏覽器中執行的 Flipper One 實驗環境：在 Debian ARM64 客體系統裡跑官方 ospack 建置的 FlipCTL，可選擇在虛擬外接螢幕開 KDE Plasma 桌面，拖放測試 ARM64 AppImage 與 Flipper 腳本，具名虛擬磁碟可複製與匯出，並提供隔離的虛擬 Wi-Fi、ETH1 與 USB 乙太網路測試網路；Wi-Fi 為模擬，空中封包擷取仍需實機。
- [Kali Linux Cyberdeck Edition for CardputerZero](https://github.com/on-my-machine-works/kali-on-cardputerzero) - 非官方的 M5Stack CardputerZero 用 Kali Linux（arm64）映像檔：開機直接進入以 Flipper One `flipctl-slint` 掌機介面為基礎打造的 320×170 Slint 殼層（`czctl`），內建來自 `flipctl-apps` 的 Flipper App Store、8899 埠瀏覽器 Web KVM、Wayland cyberdeck 應用與 USB-C OTG BadUSB 工具，同時保留原廠 M5 啟動器。
- [POMEGRANATE](https://github.com/KaraZajac/POMEGRANATE) - 非官方、clean-room 實作（BSD-3-Clause）的 Wi-Fi 資安平台，專為 Flipper One 打造，建立在 Linux 原生無線堆疊（nl80211／mac80211、`hostapd`、`wpa_supplicant`）上：偵察、偽冒基地台與用戶端攻擊，以及對這些攻擊的偵測，可從裝置螢幕或網頁介面操作，並依每次任務為各介面（5G 數據機、兩個乙太網路埠、Wi-Fi）指派角色。
- [qFlipper Hub](https://github.com/ANTONiO-eagle/qflipper-hub) - 非官方、開發預覽階段的配套 App（Rust，Linux ARM64，GPL-3.0-or-later 或 MIT），在 Flipper One 上執行，用 One 本身的螢幕與按鍵管理連接的 Flipper Zero：鏡像並操作 Zero 的畫面、瀏覽它的檔案與 App、檢查連線並把檔案備份到 One，以及實驗性的 Zero 韌體更新選單；面板、按鍵、USB／BLE 與實際 Zero 的搭配都還沒在硬體上驗證，也不是 FlipCTL 外掛。
- [FlipStation 1 (formerly Flipper PS1)](https://github.com/0xMartin/flipstation-1) - 非官方的 Flipper One PlayStation 1 遊戲庫與模擬器前端（Rust，MIT），以 PCSX-ReARMed libretro 核心為基礎（核心、BIOS 與遊戲需另外準備）：按鍵設定、顯示選項、每款遊戲各自存檔，並可透過 WebRTC 或 WebSocket 把畫面投到電視或瀏覽器，同時 One 本身顯示控制器診斷；目前只在 Docker 預覽環境測試過，尚未在實機上測試。
- [Holding Pattern](https://github.com/b38tn1k/holding-pattern) - 給 Flipper One 的獨立生成式音樂與現場演出 App（Rust，GPL-3.0），手勢介面靈感來自 Propellerhead 的 Figure，使用 Plaits 合成音色的 Rust 移植與 Hemisphere Suite 的生成演算法；尚未在實機上測試。
- [Flipper One Explorer](https://github.com/delovoyhomie/flipper-one-explorer) - 瀏覽器中的 Flipper One 3D 模型，可以拆開、旋轉電路板，點擊晶片、連接埠與連接器查看規格；外殼使用 Flipper 的 B.1 CAD 檔，內部零件與位置為近似值。
- [tsflipper](https://github.com/hiimtmac/tsflipper) - Flipper One 的 Tailscale App 原型（Rust/Slint，MIT），透過 LocalAPI 顯示系統 tailscaled 的狀態並切換幾項偏好設定（Tailscale DNS、子網路由、作為 exit node、區網存取），提供 QR code 登入，以及從 Tailscale apt 套件庫安裝 tailscaled 的一次性設定步驟。
- [Flipper One Demo](https://github.com/mkay489/flipper-one-demo) - 獨立開發的瀏覽器互動式 Flipper One 模擬器（TypeScript，MIT），可在單一分頁中模擬按鍵控制、螢幕、設定檔與應用程式。
- [flipper-npu-ids](https://github.com/tjsooley/flipper-npu-ids) - 實驗性的 Flipper One NPU 輔助封包嗅探與基礎入侵偵測工具（Python），使用 `rknn-toolkit-lite2` 與 `onnxruntime`。
- [FlopaStore](https://github.com/aifadetri/FlopaStore) - 非官方的 FlipCTL 社群應用程式商店（Python）：在裝置螢幕上瀏覽託管於 GitHub 的目錄、安裝與更新 Python 應用程式，或加入自己的 HTTPS 目錄；部分應用程式可在桌面瀏覽器試用。也支援 flopaNX。
- [flopaDrop](https://github.com/aifadetri/flopaDrop) - 非官方的 FlipCTL Wi-Fi 傳輸應用程式（Python）：掃描 QR code 即可從瀏覽器傳送檔案、貼上腳本或安裝 Python 應用程式，配對與每次儲存都需在裝置上確認。截圖來自 ARM64 測試系統。
- [Flipper One wallpaper for macOS](https://github.com/ssecsd/flipperone-macos-wallpaper) - 非官方的 macOS 桌布延伸功能（Swift，MIT），以 Metal 即時繪製 Flipper One 桌面的海豚與捲動的裝置選單，提供十種顏色或系統強調色；未經 Apple 公證。
- [Starter Kit for Flipper One](https://github.com/jaredwards/flipper-one-starter-kit) - 非官方的 Debian Bash 腳本教學，現在就能在 Raspberry Pi 或 Linux 筆電上執行，並預計可直接搬到 Flipper One：旅行路由器、WireGuard、廣告阻擋、網路測試、Wi-Fi 勘測等。腳本採 MIT 授權；作者另售內容更完整的付費版。
- [flipper-one-lte](https://github.com/ide/flipper-one-lte) - 研究文章（MIT），探討 Flipper One 能否不靠行動網路數據機，改用 MT7921 Wi-Fi 晶片、USB SDR 擴充模組與內建 eSIM 執行軟體定義的 4G LTE。僅為分析，並非可運作的實作。
- [flopaNX](https://github.com/aifadetri/flopaNX) - 實驗性的非官方移植，在裝有 Switchroot Linux 的初代 Nintendo Switch 上執行 Flipper One 的 FlipCTL 介面，支援 Python 應用程式，並可在瀏覽器開啟 Linux 桌面；不會模擬 Flipper One 的周邊硬體。
- [FlipperOneEmu](https://github.com/krisgr963/FlipperOneEmu) - 非官方的 QEMU 機器（C，BSD-3-Clause），同時模擬 Flipper One 的兩顆晶片 RP2350 MCU 與 RK3576，並執行未修改的韌體：MCU 韌體、RP2350 開機 ROM 與已發布的 Flipper OS 映像。為 FlipperZeroEmu 的姊妹專案，並非 Flipper Devices 官方製作。
- [Flipper One Walkie-Talkie](https://github.com/mrseal392/Flipper-one-walkie-talkie) - 適用 Linux 與 Flipper One 的按鍵通話 Codec2 語音無線電與文字訊息工具（MIT），透過 Meshtastic LoRa 傳輸，具抖動緩衝、GPIO 或鍵盤 PTT，並在本機保存聯絡人與訊息串。
- [TETRA Decoder for the Flipper One](https://github.com/Kryptoxic/flipperone-tetra-decoder) - Flipper One 的純接收 TETRA 解碼器（AGPL-3.0），透過 USB-A 連接 SDR（RTL-SDR、Airspy、HackRF、SDRplay）：搜尋載波、辨識網路、追蹤通話與訊息，並播放未加密的語音。

## 相關生態系

以下不是 Flipper One 專屬，但屬於更廣的 Flipper Devices 生態系，值得認識。

- [awesome-flipperzero](https://github.com/djsime1/awesome-flipperzero) - Flipper Zero 的姊妹清單。
- [Flipper Zero firmware](https://github.com/flipperdevices/flipperzero-firmware) - 另一台 Flipper。共用 `fbt` 建置工具，Flipper One 沿用了其中一部分。
- [Flipper Zero µFBT](https://github.com/flipperdevices/flipperzero-ufbt) - micro-fbt 命令列工具。概念上和 Flipper One 未來採用的建置工具是同一類。
- [qFlipper](https://github.com/flipperdevices/qFlipper) - Flipper Zero 的桌面配套 App。Flipper One 的配套 App 推出時，很可能會沿用類似模式。

## 社群

- [Flipper Devices Discord](https://discord.com/invite/flipper) - 大部分即時討論都在 `#flipper-one` 頻道。
- [@Flipper_RND on X](https://x.com/Flipper_RND) - 研發帳號，Flipper One 的進度會在這裡公布。
- [Flipper Devices blog](https://blog.flipper.net/) - 長篇文章。佈景主題基於 Casper：[Casper-flipper-blog-theme](https://github.com/flipperdevices/Casper-flipper-blog-theme)。

## 文章與公告

- [Flipper Devices Drops the Flipper One's RAM to 4GB — But Offers Paid Upgrades to Kickstarter Backers](https://www.hackster.io/news/flipper-devices-drops-the-flipper-one-s-ram-to-4gb-but-offers-paid-upgrades-to-kickstarter-backers-c247b95fd95a)（2026 年 12 月） - Hackster.io 報導 Kickstarter 募資更新中定案的記憶體與儲存規格：基本款 Flipper One 改為 4 GB LPDDR5 RAM 與 64 GB UFS，而非先前暫定的 8 GB；可付費升級為 8 GB（加 99 美元）或 16 GB RAM 加 128 GB UFS（加 349 美元），升級選項大概只在募資期間提供；並附 Flipper 公布的路由、SDR 與桌面使用時的記憶體用量。
- [Flipper One raises millions on Kickstarter: What does this $399 Linux gadget actually do?](https://thegadgetflow.com/blog/flipper-one-raises-millions-on-kickstarter/)（2026 年 12 月） - Gadget Flow 對 Kickstarter 募資的解說文：三大用途（以兩個 Gigabit 埠與 Wi-Fi 監聽模式做串接式網路監看、旅行路由器與 VPN 閘道、隨身網路測試）、主要規格（包括基本款改為 4 GB RAM + 64 GB 與付費升級）、模組組合價格、與 Flipper Zero 的差異，以及 2026 年 12 月 17 日截止與 2027 年 7 月預定出貨時間。
- [Dev Log #11：讓 Flipper One 真正可攜](https://docs.flipper.net/one/dev-log/11)（2026 年 10 月） - 耗電實測：執行 Linux 時 0.96 W，24 Wh 電池最長可用 24 小時，並與 Raspberry Pi 5B 比較。
- [Flipper OS — the operating system for Flipper One](https://blog.flipper.net/flipper-os-the-operating-system-for-flipper-one/)（2026 年 8 月） - Flipper OS 是 Debian 之上的一層，可在預先設定好的系統設定檔之間切換。
- [FlipCTL — Our GUI Framework for Embedded Linux Systems](https://blog.flipper.net/flipctl-our-gui-framework-for-embedded-linux-systems/)（2026 年 6 月） - 為什麼 Flipper One 需要內建 UI，以及 FlipCTL 的運作方式。
- [Flipper One. We need your help](https://blog.flipper.net/flipper-one-we-need-your-help/)（2026 年 5 月） - 號召社群參與的文章，實質上開啟了公開開發階段。想了解團隊需要什麼幫助，值得從頭讀完。

（有新文章發布時，歡迎發 PR 補上。）

## 如何貢獻這份清單

這份清單會老實呈現缺口。某個章節內容少，通常代表公開資料真的不多，而不是「即將推出」。

新增資源的方式：

1. 發 PR，把資源加到最合適的章節。
2. 格式：`- [Name](URL) - One-line description.`（一句話，句尾加句號）。
3. 只收 Flipper **One** 專屬的資源。同樣適用 Flipper Zero 的資源請放到 [awesome-flipperzero](https://github.com/djsime1/awesome-flipperzero)。
4. 優先收第一手來源（官方文件、廠商 datasheet、repo），而不是二手整理。

完整規則見 [CONTRIBUTING.md](CONTRIBUTING.md)，也可以用 issue 表單[推薦專案](https://github.com/hypery11/awesome-flipper-one/issues/new?template=suggest-project.yml)。

## 授權

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允許的範圍內，本清單的貢獻者已放棄對本作品的所有著作權及相關權利。
