# Milk-V Duo family resource index (Duo · Duo 256M · Duo S)

Everything we could find for the Milk-V Duo family is gathered on this page as far as possible: official documentation and datasheets, images you can download directly, SDKs and toolchains, open-source projects on GitHub and Gitee, and Bilibili and YouTube videos that genuinely feature this board.

This page does not copy or mirror any firmware or documentation — it only gives sources and maintainers. **Community images and projects have not been tested or endorsed by Milk-V**; before flashing, check the board model, SoC, memory, storage medium, and release notes yourself.

> **First, confirm which board you are holding.** The three generations are not the same thing: Duo uses CV1800B (64 MB RAM), Duo 256M uses SG2002 (256 MB, plus one more Cortex-A53), Duo S uses SG2000 (512 MB, optional Wi-Fi 6 / BT5 and optional eMMC). **The original Duo has been marked end-of-life (EOL) by the vendor**, so new projects should go straight to the 256M or the Duo S.

---

## 1. Boards and variants

| Model | SoC | Memory | Storage | Wireless | Ethernet | TPU | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Duo** | CVITEK CV1800B | 64 MB | microSD or onboard SD NAND | None | 100M (PHY) | 0.5 TOPS@INT8 | EOL |
| **Duo 256M** | SG2002 | 256 MB | microSD or onboard SD NAND | None | 100M (PHY) | 1.0 TOPS@INT8 | In production |
| **Duo S** | SG2000 | 512 MB | microSD + onboard eMMC footprint | **Optional** Wi-Fi 6 / BT5 | 100M (RJ45, PoE HAT supported) | 0.5 TOPS@INT8 | In production |
| **Duo Module 01** (core board + evaluation board) | SG2000 | 512 MB | 8 GB eMMC onboard | Wi-Fi 6 / BT5.4 onboard | 2× 100M | 0.5 TOPS@INT8 | In production |

**The four Duo S combinations**: eMMC soldered or not × Wi-Fi module soldered or not, four SKUs in total. When buying, check carefully which one the product page is selling.

Images are **split only by boot medium** (`-sd` / `-emmc`), not by Wi-Fi — none of the seven assets in official v2.0.2 has "wifi" in its name (see the table below). So:

- Duo S boards with and without Wi-Fi flash the same image; wireless works only if that module is physically on the board
- A board that has eMMC can flash `-sd` to boot from a TF card, or flash `-emmc` to write to onboard storage
- A board **without** eMMC can only use a TF card

---

## 2. Where to buy

The Kubuds Taobao store (苦芽企业店) carries these three (the listing needs a Taobao login before it shows details; the links themselves return 200):

- **Milk-V Duo 256M** (SG2002, 256 MB, no Wi-Fi): https://item.taobao.com/item.htm?id=842972320584&skuId=5661357677549
- **Milk-V Duo S base version** (SG2000, 512 MB, no Wi-Fi, no eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544644
- **Milk-V Duo S Wi-Fi version** (SG2000, 512 MB, Wi-Fi 6 / BT, no eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544645

The two Duo S entries are **two SKUs of the same listing** (same `id`, different `skuId`) — check the SKU name for Wi-Fi when ordering. Neither has eMMC, so onboard storage means finding an eMMC variant elsewhere. The original Duo (CV1800B) is end-of-life, so there is no purchase link for it.

This is the only commercial part of the page; everything else points at upstream sources.

---

## 3. Official documentation, datasheets, and hardware files

**Documentation site: a page-by-page index**

- Start here: [Duo family overview and specification comparison](https://milkv.io/docs/duo/overview) (full specification table for all four products, and also where the EOL statement comes from) · [documentation site home](https://milkv.io/docs/duo/getting-started)
- Per-board guides: [Duo](https://milkv.io/docs/duo/getting-started/duo) · [Duo 256M](https://milkv.io/docs/duo/getting-started/duo256m) · [Duo S](https://milkv.io/docs/duo/getting-started/duos) · [Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- Power-on and flashing: [Booting the system](https://milkv.io/docs/duo/getting-started/boot) · [First connection and USB networking](https://milkv.io/docs/duo/getting-started/setup) · [Image download catalog](https://milkv.io/docs/duo/getting-started/download) · [Buildroot SDK build](https://milkv.io/docs/duo/getting-started/buildroot-sdk) · [Windows RNDIS driver install](https://milkv.io/docs/duo/getting-started/windows-rndis-dirver)
- Dual core and low level: [8051 auxiliary core development](https://milkv.io/docs/duo/getting-started/8051core) · [RTOS small-core development](https://milkv.io/docs/duo/getting-started/rtoscore) · [Arduino support](https://milkv.io/docs/duo/getting-started/arduino) · [Low-level development](https://milkv.io/docs/duo/low-level-dev) ([MIPI DSI](https://milkv.io/docs/duo/low-level-dev/mipi-dsi))
- Application development: [Overview](https://milkv.io/docs/duo/application-development) · [GPIO sysfs](https://milkv.io/docs/duo/application-development/gpio-sysfs) · [Pin multiplexing](https://milkv.io/docs/duo/application-development/pinmux) · [wiringX](https://milkv.io/docs/duo/application-development/wiringx) · [pinpong](https://milkv.io/docs/duo/application-development/pinpong) · [Multimedia framework](https://milkv.io/docs/duo/application-development/multimedia)
- Cameras: [USB camera](https://milkv.io/docs/duo/camera/usb) · [GC2083 sensor](https://milkv.io/docs/duo/camera/gc2083) · [ISP tuning](https://milkv.io/docs/duo/camera/tuning)
- TPU and TDL: [TPU introduction](https://milkv.io/docs/duo/application-development/tpu/tpu-introduction) · [TDL SDK introduction](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-introduction) · YOLO: [v5](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov5) · [v8](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov8) · [v11](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo11) · [v12](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo12) · [Face detection](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-face-detection) · [Pedestrian detection](https://milkv.io/docs/duo/application-development/tdl-sdk/pedestrian-detection) · [Person and pet detection](https://milkv.io/docs/duo/application-development/tdl-sdk/yolov8-person-pets-detection)
- TPU model tests (set up the Docker environment as the official steps describe): [Docker environment](https://milkv.io/docs/duo/application-development/tpu/tpu-docker) · [ResNet18](https://milkv.io/docs/duo/application-development/tpu/tpu-resnet18) · [MobileNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-mobilenetv2) · [GoogleNet](https://milkv.io/docs/duo/application-development/tpu/tpu-googlenet) · [DenseNet](https://milkv.io/docs/duo/application-development/tpu/tpu-densenet) · [SqueezeNet](https://milkv.io/docs/duo/application-development/tpu/tpu-squeezenet) · [ShuffleNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-shufflenetv2) · [YOLOv5](https://milkv.io/docs/duo/application-development/tpu/tpu-yolov5) — the TPU chapter itself notes that real development should use the TDL SDK
- IO expansion boards: [IO Board overview](https://milkv.io/docs/duo/io-board) · [Duo S PoE HAT](https://milkv.io/docs/duo/io-board/duos-poe-hat) · [USB Ethernet IO board](https://milkv.io/docs/duo/io-board/usb-ethernet-iob)
- Accessories (official Accessories docs, all using the Duo S as the example): [Pico-8SEG-LED segment display](https://milkv.io/docs/duo/Accessories/Pico-8SEG-LED) · [Pico-ePaper-2.13 e-paper](https://milkv.io/docs/duo/Accessories/Pico-ePaper-2.13) · [TFT-ST7789 display](https://milkv.io/docs/duo/Accessories/ST7789)
- [DF9GMS 180° micro servo](https://milkv.io/docs/duo/Accessories/df9gms180) · [DHT22 temperature-humidity sensor](https://milkv.io/docs/duo/Accessories/dht22)
- Officially curated resources and ecosystem progress: [Useful resources index](https://milkv.io/docs/duo/useful-resources) · [Mainline kernel support status](https://milkv.io/docs/duo/resources/mainline) · [Upstream support status](https://milkv.io/docs/duo/resources/upstream-status) · [MMF multimedia framework](https://milkv.io/docs/duo/resources/mmf) · [OpenCV Mobile](https://milkv.io/docs/duo/resources/opencv-mobile) · [SPILVGL](https://milkv.io/docs/duo/resources/spilvgl) · [Visuino](https://milkv.io/docs/duo/resources/visuino) · [xyzdims notes](https://milkv.io/docs/duo/resources/xyzdims)
- [Documentation site source](https://github.com/milk-v/milkv.io) — if the docs are wrong or you want to add a translation, send a PR here

**Product pages**

- [Duo (family page)](https://milkv.io/duo) · [Duo S](https://milkv.io/duo-s) · [Duo Module 01](https://milkv.io/duo-module-01)
- Duo 256M has no standalone product page; for specifications see the family page and the [documentation](https://milkv.io/docs/duo/getting-started/duo256m)

**Hardware files and chip manuals**

- [duo-files](https://github.com/milkv-duo/duo-files) — the official board-file repository: schematics, datasheets, mechanical drawings, silkscreen
- Schematics: [Duo](https://github.com/milkv-duo/duo-files/blob/main/duo/hardware/duo-schematic-v1.2.pdf) · [Duo 256M](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/hardware/duo-256m-v1.01-schematic.pdf) · [Duo S](https://github.com/milkv-duo/duo-files/blob/main/duo-s/hardware/duo_s_SCH_v1.1.pdf)
- Datasheets: [CV1800B/CV1801B English](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-en.pdf) ([Chinese](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-zh.pdf)) · [SG2002 Chinese](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/datasheet/SG2002_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 Chinese](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 TRM English](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_TRM_V1.0-alpha.pdf)
- [Sophgo documentation releases](https://github.com/sophgo/sophgo-doc/releases) — the official outlet for upstream chip documentation

---

## 4. Official images and flashing

All official images are Buildroot-based and come in two lines, V1 and V2. **For the 64 MB Duo, use V1** (V2's AI samples will not run on 64 MB); Duo 256M and Duo S use V2.

### V2 (recommended for Duo 256M / Duo S) · [v2.0.2, 2026-12-25](https://github.com/milkv-duo/duo-buildroot-sdk-v2/releases)

| Asset file | Board | Boot medium | C library / architecture |
| --- | --- | --- | --- |
| `milkv-duo-musl-riscv64-sd_v2.0.2.img.zip` | Duo | TF card | musl / riscv64 |
| `milkv-duo256m-musl-riscv64-sd_v2.0.2.img.zip` | Duo 256M | TF card | musl / riscv64 |
| `milkv-duo256m-glibc-arm64-sd_v2.0.2.img.zip` | Duo 256M | TF card | glibc / arm64 (via the A53) |
| `milkv-duos-musl-riscv64-sd_v2.0.2.img.zip` | Duo S | TF card | musl / riscv64 |
| `milkv-duos-glibc-arm64-sd_v2.0.2.img.zip` | Duo S | TF card | glibc / arm64 (via the A53) |
| `milkv-duos-musl-riscv64-emmc_v2.0.2.zip` | Duo S (eMMC required) | Onboard eMMC | musl / riscv64 |
| `milkv-duos-glibc-arm64-emmc_v2.0.2.zip` | Duo S (eMMC required) | Onboard eMMC | glibc / arm64 |

The seven assets of v2.0.2 (2026-12-25) match v2.0.1 one for one — only the version in the file names changed to `v2.0.2`; the Change log and Known Issues sections of the official release notes are still placeholders (`...`).

### V1 · [v1.1.4, 2024-11-22](https://github.com/milkv-duo/duo-buildroot-sdk/releases)

| Asset file | Board | Boot medium |
| --- | --- | --- |
| `milkv-duo-sd-v1.1.4.img.zip` | Duo | TF card |
| `milkv-duo256m-sd-v1.1.4.img.zip` | Duo 256M | TF card |
| `milkv-duos-sd-v1.1.4.img.zip` | Duo S | TF card |
| `milkv-duos-emmc-v1.1.4.zip` | Duo S (eMMC required) | Onboard eMMC |
| `arduino-milkv-duo-sd-v1.1.4.img.zip` and 3 others | All three boards | Same naming rule, Arduino-preinstalled images |

### Flashing notes

- TF card images: unzip and write with balenaEtcher / `dd`, insert the card and power on; **SSH is on by default, the USB-NCM network interface is on by default, and the root password is `milkv`**
- eMMC images: **not** written the same way as TF card images. On the Duo S, hold the Recovery button, connect to a computer with a Type-C data cable, then flash over USB with CVITEK's `usb_dl.exe` (Windows) or the `CviBurn` tool; always remove the TF card first
- The Duo S has an **ARM / RISC-V boot selector switch**; it will not come up if the firmware and the switch disagree; the first character of the serial log is `C` when booting from RISC-V and `B` when booting from ARM
- On the Duo S, Type-C (USB-NCM) and Type-A (USB HOST) **cannot be used at the same time**; switch between them with the `/mnt/system/usb.sh` symlink

---

## 5. Third-party images (community-maintained, by board)

The official download page has a [third-party image table](https://milkv.io/docs/duo/getting-started/download); here it is flattened out by board so you can click straight through.

### Duo (CV1800B, 64 MB)

- [Fedora 41 image mirror](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo/images/latest/) — maintained by Fedora-V Force, tracks upstream
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) — image build scripts; can also build for the Duo 256M
- [Debian / Ubuntu image builder](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — use this one to produce your own images
- [Debian 13 (trixie, 64 MB only, TechnoTUT build)](https://github.com/TechnoTUT/milkv-duo-debian) — an image builder with prebuilt images: since v0.2.0 the default is mainline Linux 6.12 LTS (about 20 MB used after boot, 33 MB usable), ION at zero, USB-C as an NCM adapter; `KERNEL=vendor ./build.sh` switches to the vendor 5.10 kernel, no camera or TPU
- [Arch Linux](https://community.milkv.io/t/arch-linux-on-milkv-duo-milkv-duo-arch-linux/329) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1) · [Full Debian image](https://community.milkv.io/t/milkv-duo-duo-debian-full-7z-519m-download/862)
- [OpenWrt / VizOS](https://github.com/Pillar1989/VizOS) · [Zephyr (secondary core)](https://github.com/kinsamanka/milkv-zephyros) · [Yocto layer](https://github.com/kinsamanka/meta-milkv)
- [RT-Thread cvitek BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/cvitek) ([RISC-V RT-Thread programming guide](https://riscv-rtthread-programming-manual.readthedocs.io/zh-cn/latest/)) · [ThreadX port](https://github.com/saicogn/ThreadX-to-RISC-V64)

### Duo 256M (SG2002)

- [Fedora 41 image mirror](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo256M/images/latest/)
- [Debian (Fishwaldo / sophgo-sg200x-debian)](https://github.com/Fishwaldo/sophgo-sg200x-debian/releases/tag/v1.4.0) — latest v1.4.0 (2024-06-01), which adds eMMC support for the Duo S
- [Debian sid (scpcom / sophgo-sg200x-debian)](https://github.com/scpcom/sophgo-sg200x-debian/releases) — covers the Duo 256M as well as the Duo S (SD-card and eMMC images); current v1.9.36 (2026-12-30): no kernel changes, the target image package list gains openssh-client, BSP bumped to adca27c; v1.9.35 (2026-12-28): no kernel changes, the sg200x apt sources gain the updates repo, dependencies are reinstalled after apt autoremove so libraries are not swept away, builds work without qemu-*-static via qemu-user-binfmt, board-support python3 version updated, ttyd gets a cmake_minimum_required 3.6 patch, tinyalsa now cross-compiles with the SDK toolchain, new python3-zipp addon, BSP bumped to 52960e7, and forky added to the distro list; v1.9.34 (2026-12-21): no kernel changes, ustreamer bumped to 70aad35, the ttyd addon is now built only when enabled, and nanokvmpro's maixcam2-python3 and nodesource-npm are installed only on jammy / noble; v1.9.33 (2026-12-20): no kernel changes, the python3 addon now includes python3-installer, and the ax620e family (MaixCAM2 / NanoKVM Pro) BSP was bumped to 35562d8; v1.9.32 (2026-12-19): no kernel changes, PiKVM's kvmd updated to v4.234 and ustreamer to v6.67, BSP version 1.0.90, plus a nanokvm-pro variant of kvmd; v1.9.31 (2026-12-15) updated addons (nanokvm-pro 1.2.16, ustreamer, maixcam2); v1.9.30 (2026-12-04) bumped the 5.10 kernel git ref to a5ca71a, and v1.9.29 (2026-12-04) added the 6.6 / 6.18 kernel options and enabled the RISC-V V extension on the Duo 256M, Duo S and LicheeRV Nano
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) · [Arch Linux](https://community.milkv.io/t/debian-arch-linux-on-milkv-duo-256m-milkv-duo-256m-debian-arch-linux/1110) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1)

### Duo S (SG2000)

- [Fedora 41 image mirror](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/DuoS/images/latest/) — default account `root` / password `riscv`
- [Debian (scpcom)](https://github.com/scpcom/sophgo-sg200x-debian/releases) — two account sets, `root`/`rv` and `debian`/`rv`; current v1.9.36 (2026-12-30)
- [Debian 13 (CorBian)](https://github.com/corcor-org/CorBian) — Duo S only: Debian 13 (Trixie) riscv64 on Linux 7.3.10 with the C906 running Linux and the C906L running an RTOS in parallel; GPG-signed APT repo, `corbian-doctor`, `corbian-update` (pre-update backup, package-level rollback) and `corbian-boot-config`; latest v0.3.1 (2027-01-01): fixes the locked root account shipped in the v0.3.0 images (initial account root, password corcor, forced change on first login), enables AIC8800 Bluetooth by default (bluez 5.82 + `corbian-btattach` service), `corbian-c906l` 0.1.3 uses the `/run/corbian-c906l` lock path, and the APT repo has been live at corbian.corcor.org/apt since 2027-01-01; SD image `CorBian-DuoS-riscv64-sd.img.xz`, eMMC USB flashing bundle and `SHA256SUMS`
- [NuttX (lupyuen)](https://github.com/lupyuen/nuttx-sg2000/releases) — ready-made images for running NuttX on the Duo S
- [Armbian](https://www.armbian.com/milkv-duos-arm/) · [RISC-V version](https://www.armbian.com/milkv-duos-riscv/) — promoted from community (CSC) to official Standard support in 26.11.3 on 2026-11-25: separate ARM and RISC-V images on the edge 7.3.6 kernel, Ubuntu 26.04 / Debian 13 Minimal

---

## 6. SDKs, toolchains, and examples

- SDK sources: [Buildroot SDK V1](https://github.com/milkv-duo/duo-buildroot-sdk) · [Buildroot SDK V2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) · [Host-side toolchain](https://github.com/milkv-duo/host-tools)
- [duo-examples](https://github.com/milkv-duo/duo-examples) — official C/C++ examples: [GPIO blink](https://github.com/milkv-duo/duo-examples/tree/main/blink) · [I²C](https://github.com/milkv-duo/duo-examples/tree/main/i2c) · [SPI](https://github.com/milkv-duo/duo-examples/tree/main/spi) · [Peripheral driver operation guide (PDF)](https://github.com/milkv-duo/duo-examples/blob/main/adc/PeripheralDriverOperationGuide_en.pdf)
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) (pin multiplexing) · [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) (wiringX port) · [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) (LVGL framebuffer) · [duo-accessories](https://github.com/milkv-duo/accessories) (official accessories)
- Arduino: [archived official core library](https://github.com/milkv-duo/duo-arduino) (the repository now points to [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · [Duo Arduino examples](https://github.com/milkv-duo/duo-arduino-examples)
- SoC-side tools: [CV180X TPU SDK](https://github.com/milkv-duo/tpu-sdk-cv180x) · [SG200X TPU SDK](https://github.com/milkv-duo/tpu-sdk-sg200x) · [TPU-MLIR model conversion](https://github.com/milkv-duo/tpu-mlir)
- TDL (deep-learning examples): [CV180X / Duo](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) · [SG200X / Duo 256M & Duo S](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) · [SDK V2 TDL examples](https://github.com/milkv-duo/duo-tdl-examples) · [YOLO deployment](https://github.com/milkv-duo/duo-yolo-deployment)
- Multimedia: [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples)

---

## 7. Official organization, community, and discussion

- [milkv-duo GitHub organization](https://github.com/milkv-duo) — official SDKs, examples, and hardware files all live here
- [Milk-V community Duo category](https://community.milkv.io/c/duo/5) — the main venue for questions and experience reports
- [Duo Module 01 evaluation board documentation](https://milkv.io/docs/duo/getting-started/duo-module-01)
- The former `forum.sophgo.com` can no longer be reached (connection failed when tested in 2026-10); chip-side material now comes from [sophgo-doc](https://github.com/sophgo/sophgo-doc/releases)

---

## 8. Videos: Bilibili (73)

Every page was checked individually to confirm it exists (HTTP 200) and that its title/description really points to the Duo family; view counts are a snapshot from the day each entry was added (2026-10-31 for the earlier ones) and serve only as an indication of popularity.

**The eastdong series — the best place to start from zero**

- 《零压力上手 RISC-V：东东老师带你玩转 milk-v duo》01. RVOS on Duo — [BV1vm421E7R6](https://www.bilibili.com/video/BV1vm421E7R6/) · 9578
- 02. RT-Thread on Duo — [BV1ym411z7Qo](https://www.bilibili.com/video/BV1ym411z7Qo/) · 3558
- 04. Camera 和 YOLOv5 图像识别 — [BV1mt421A7tL](https://www.bilibili.com/video/BV1mt421A7tL/) · 2972
- 05. TPU 使用 — [BV1Wi421Q7b4](https://www.bilibili.com/video/BV1Wi421Q7b4/) · 2171
- 06. 完结（补讲 Duo 256M 的新变化）— [BV1Fx4y1W7x9](https://www.bilibili.com/video/BV1Fx4y1W7x9/) · 2212

**Kubuds — the complete official Duo S course**

- 00. 认识 Milk-V Duo S — [BV1PNDoYeEpT](https://www.bilibili.com/video/BV1PNDoYeEpT/) · 2307
- 01. Windows 下安装及启动 — [BV1u3DYYGES7](https://www.bilibili.com/video/BV1u3DYYGES7/) · 376
- macOS 下安装及启动 — [BV1U5qqYUEAm](https://www.bilibili.com/video/BV1U5qqYUEAm/) · 233
- 02. SPI 演示 — [BV1vYqHYnE8G](https://www.bilibili.com/video/BV1vYqHYnE8G/) · 186

**Getting started and reviews**

- 35 块带 TPU、1GHz 的 Linux 开发板，还玩啥树莓派（科学中国）— [BV19h4y1t7Ct](https://www.bilibili.com/video/BV19h4y1t7Ct/) · 1.9 万
- 镜像烧写教程：带 TPU 的 RISC-V Linux 板（斑梨电子）— [BV1uM4y1n763](https://www.bilibili.com/video/BV1uM4y1n763/) · 9098
- 能跑轻量 AI 的最便宜 RISC-V Linux 开发板？Duo 64M（捡个肥仔上战场）— [BV11w411j71u](https://www.bilibili.com/video/BV11w411j71u/) · 9365
- RISC-V 峰会现场 Duo 开箱（半导体都市隶人 Ayla）— [BV1oh4y1K724](https://www.bilibili.com/video/BV1oh4y1K724/) · 8415
- 野生的开发板性能再强又有何用，软件适配稀烂：Duo 256M 尝试 Arduino 彻底失败（沈洁 Eacc）— [BV1sZZHYdEPP](https://www.bilibili.com/video/BV1sZZHYdEPP/) · 8026 ← **negative review, worth watching**
- 35 元的 milkv-duo Linux 单片机还要啥自行车（开源社区的二掌柜）— [BV1tM4y1Y7kh](https://www.bilibili.com/video/BV1tM4y1Y7kh/) · 2792
- 学习 RISC-V 能跑 Debian & Linux 的最便宜开发板之一（蘭雅 sRGB）— [BV1XQ4y1E7Tj](https://www.bilibili.com/video/BV1XQ4y1E7Tj/) · 3054
- 好玩！RISC-V duo256M 开发板测玩（蘭雅 sRGB）— [BV1Zw411V7bK](https://www.bilibili.com/video/BV1Zw411V7bK/) · 2257
- 麻雀虽小五脏俱全：超高性价比开发板 Milk-V Duo S（qinyunti）— [BV1hyKmzJEw5](https://www.bilibili.com/video/BV1hyKmzJEw5/) · 664
- 刷机教程：Milk-V Duo S 512MB（斑梨电子）— [BV1ez421z7r2](https://www.bilibili.com/video/BV1ez421z7r2/) · 938

**Environment setup and flashing**

- Linux 下开发环境搭建（future 待续）— [BV1B8411m7jR](https://www.bilibili.com/video/BV1B8411m7jR/) · 3192
- 烧写 Linux 系统 + USB 虚拟 RNDIS 网卡登录（蘭雅 sRGB）— [BV1G14y1k7V4](https://www.bilibili.com/video/BV1G14y1k7V4/) · 1062
- Duo-debian 初体验（蘭雅 sRGB）— [BV11c411o76T](https://www.bilibili.com/video/BV11c411o76T/) · 3416
- Duo 简介和开发环境搭建（谁说现在是冬天呢）— [BV1PF411S7To](https://www.bilibili.com/video/BV1PF411S7To/) · 1959
- Buildroot SDK 简介和编译镜像的方法（谁说现在是冬天呢）— [BV1xc411s7qk](https://www.bilibili.com/video/BV1xc411s7qk/) · 462
- 安装 Hyper-V & 配置 Docker 开发环境（_1dentity）— [BV1nC4y117WS](https://www.bilibili.com/video/BV1nC4y117WS/) · 1826
- 【Milk-V Duo】新手入门环境配置（谁说现在是冬天呢）— [BV12AE9zREWE](https://www.bilibili.com/video/BV12AE9zREWE/) · 908
- 【Milk-V Duo】使用 RuyiSDK 给 Milk-V Duo S 刷写镜像（谁说现在是冬天呢）— [BV1VMtweWEkZ](https://www.bilibili.com/video/BV1VMtweWEkZ/) · 210
- Ruyi 包管理器构建 milkv-duo-examples 示例程序（郝可爱111）— [BV1WyrEB8EWi](https://www.bilibili.com/video/BV1WyrEB8EWi/) · 116
- 仝嘉成：RuyiSDK 下 GCC 和 LLVM 对 Milk-V Duo 256M 的支持（PLCT 内部报告）— [BV1SxWqzYEbA](https://www.bilibili.com/video/BV1SxWqzYEbA/) · 630
- milkv duo 编译 buildroot，安装配置 opkg 包管理器（跟随时间的脚步）— [BV1hW4y1A7UX](https://www.bilibili.com/video/BV1hW4y1A7UX/) · 396
- Arduino+Milk-VDuo 入门教程 1.2：GPIO 高低电平测试和 LED 控制（谁说现在是冬天呢）— [BV1DVYde7EAZ](https://www.bilibili.com/video/BV1DVYde7EAZ/) · 381
- Arduino+Milk-VDuo 入门教程 2.1：UART 测试（谁说现在是冬天呢）— [BV1wWWzePEW1](https://www.bilibili.com/video/BV1wWWzePEW1/) · 293
- Arduino+Milk-VDuo 入门教程 2.3：SPI 测试（谁说现在是冬天呢）— [BV1R1pveBETH](https://www.bilibili.com/video/BV1R1pveBETH/) · 328

**Peripherals, displays, and dual core**

- LVGL 库实战教程 — 刘文涛（群芯闪耀），lazyparser 频道 — [BV1Mp421m7qJ](https://www.bilibili.com/video/BV1Mp421m7qJ/) · 966
- 通过 SPI 驱动 ST7789V 跑 LVGL（谁说现在是冬天呢）— [BV1gLeueWEWr](https://www.bilibili.com/video/BV1gLeueWEWr/) · 2239
- Duo 256M 基于 TinyDRM 驱动 ST7796s 4.0 寸屏并移植 LVGL 8.3（二掌柜）— [BV1Tv421k71W](https://www.bilibili.com/video/BV1Tv421k71W/) · 1230
- USB & Ethernet IO-Board 简介和使用方法（谁说现在是冬天呢）— [BV1Ga4y1Z7oM](https://www.bilibili.com/video/BV1Ga4y1Z7oM/) · 1096
- 通过大核控制小核点亮 LED（谁说现在是冬天呢）— [BV1nH4y1y7CM](https://www.bilibili.com/video/BV1nH4y1y7CM/) · 1057
- 用 Duo 驱动 DF9GMS 微型舵机（谁说现在是冬天呢）— [BV1Dj411E7yD](https://www.bilibili.com/video/BV1Dj411E7yD/) · 571
- Duo S 硬件解码 MP4 并在 LCD 上播放（一只御坂美琴）— [BV1ktvseWEhr](https://www.bilibili.com/video/BV1ktvseWEhr/) · 519
- 【Milk-V Duo】用 Duo 驱动 DHT22 温湿度传感器（谁说现在是冬天呢）— [BV1uG411S7cz](https://www.bilibili.com/video/BV1uG411S7cz/) · 444
- 【Milk-V Duo】在 Duo 上运行 opencv-mobile（谁说现在是冬天呢）— [BV1WEvCeVEbQ](https://www.bilibili.com/video/BV1WEvCeVEbQ/) · 478
- 【Milk-V Duo】在 Duo 上运行 opencv-mobile：硬件加速实现方法（谁说现在是冬天呢）— [BV1MJeueDEBT](https://www.bilibili.com/video/BV1MJeueDEBT/) · 344
- milkv_duo256 libjpeg 显示图片（人世難逢開口笑）— [BV1F37ezREX5](https://www.bilibili.com/video/BV1F37ezREX5/) · 40

**OS ports**

- 在 Duo 上运行 ThreadX（谁说现在是冬天呢）— [BV1yi421C7SK](https://www.bilibili.com/video/BV1yi421C7SK/) · 419
- 在小核上运行 Zephyr OS（谁说现在是冬天呢）— [BV1uK421Y7x9](https://www.bilibili.com/video/BV1uK421Y7x9/) · 435
- 在 Duo 256M 上运行 Arch Linux（谁说现在是冬天呢）— [BV1j8yyYTEp2](https://www.bilibili.com/video/BV1j8yyYTEp2/) · 1274
- 在 Duo S 上启动 NuttX（悲伤的黑山羊）— [BV1RMUeYjELe](https://www.bilibili.com/video/BV1RMUeYjELe/) · 75
- 罗君：Duo 的 UniProton 适配（PLCT 内部报告）（lazyparser）— [BV1RD421G773](https://www.bilibili.com/video/BV1RD421G773/) · 903
- Duo S 启动！（谁说现在是冬天呢）— [BV1Bm421N72y](https://www.bilibili.com/video/BV1Bm421N72y/) · 564
- 使用 Wi-Fi 连接 Duo S（谁说现在是冬天呢）— [BV11r421T7Sk](https://www.bilibili.com/video/BV11r421T7Sk/) · 318
- 在 Duo S 上部署 Caddy 服务器（谁说现在是冬天呢）— [BV1poBzYQEoC](https://www.bilibili.com/video/BV1poBzYQEoC/) · 214
- Duo 256M 部署相册文件管理器和博客笔记（蘭雅 sRGB）— [BV1cC4y1e7uk](https://www.bilibili.com/video/BV1cC4y1e7uk/) · 1455
- GameOS devlog: a homebrew OS running Doom and playing Bilibili clips by BV id through a built-in “little TV” client (我的大可乐呢; the author does not name the board) — [BV1iZx46BEV7](https://www.bilibili.com/video/BV1iZx46BEV7/) · 38
- 【Milk-V Duo】Milk-V Duo u-boot 支持 tftp 下载 kernel（谁说现在是冬天呢）— [BV1SWHGehE4c](https://www.bilibili.com/video/BV1SWHGehE4c/) · 146
- 【Milk-V Duo】创建自定义 BL33 镜像并引导 RISC-V 操作系统（谁说现在是冬天呢）— [BV1umbweDEnK](https://www.bilibili.com/video/BV1umbweDEnK/) · 228
- 【Milk-V Duo】为 Duo256M 编写一个最简单的内核模块（驱动）（谁说现在是冬天呢）— [BV1kPW7eqEGu](https://www.bilibili.com/video/BV1kPW7eqEGu/) · 546
- 【Milk-V Duo】在 Duo 上运行 OpenWrt 系统（谁说现在是冬天呢）— [BV1z9YRecEVk](https://www.bilibili.com/video/BV1z9YRecEVk/) · 329
- milkv-duo 支持的 simple_http_server_python 简单文件服务器（蘭雅 sRGB）— [BV1KF411r7no](https://www.bilibili.com/video/BV1KF411r7no/) · 608

**AI / vision**

- Duo 256M 锁头测试：官方脚本跑人脸检测并拉流到电脑（Judehahh）— [BV1w4421A7A2](https://www.bilibili.com/video/BV1w4421A7A2/) · 3.6 万
- 基于 Duo 和 YOLOv5 的目标检测（谁说现在是冬天呢）— [BV1iG41197qa](https://www.bilibili.com/video/BV1iG41197qa/) · 1211
- 基于 TDL SDK 实现 YOLOv5 目标检测（谁说现在是冬天呢）— [BV1Vw4m1U71C](https://www.bilibili.com/video/BV1Vw4m1U71C/) · 446
- YOLOv8 目标检测（谁说现在是冬天呢）— [BV1AWqUYGEaS](https://www.bilibili.com/video/BV1AWqUYGEaS/) · 269
- 测试通过 VLC 显示 CAM-GC2083 摄像头画面（谁说现在是冬天呢）— [BV188411v7tc](https://www.bilibili.com/video/BV188411v7tc/) · 1159
- Duo S 运行故事机 baby llama2（谁说现在是冬天呢）— [BV1dn4y197UW](https://www.bilibili.com/video/BV1dn4y197UW/) · 621
- Duo S 上用 TDL SDK 部署人脸检测（谁说现在是冬天呢）— [BV1AM4m1m7fe](https://www.bilibili.com/video/BV1AM4m1m7fe/) · 522
- YOLO 实战：车牌识别效果展示（谁说现在是冬天呢）— [BV1uYAHerEbL](https://www.bilibili.com/video/BV1uYAHerEbL/) · 1272
- 【软硬件开源】TideSense双目VIO（单三拍）— [BV1EcnG6XESF](https://www.bilibili.com/video/BV1EcnG6XESF/) · 15376
- 【Milk-V Duo】基于 Milk-V Duo 和 ResNet18 的图像分类（谁说现在是冬天呢）— [BV1zj411a7Ka](https://www.bilibili.com/video/BV1zj411a7Ka/) · 408
- 【Milk-V Duo】基于 Milk-V Duo 和 SqueezeNet 的图像分类（谁说现在是冬天呢）— [BV1sN41137ot](https://www.bilibili.com/video/BV1sN41137ot/) · 450
- 【Milk-V Duo】基于 Milk-V Duo 和 DenseNet 的图像分类（谁说现在是冬天呢）— [BV1BN4y1k7Z1](https://www.bilibili.com/video/BV1BN4y1k7Z1/) · 514
- 【Milk-V Duo】基于 Milk-V Duo 和 ShuffleNetV2 的图像分类（谁说现在是冬天呢）— [BV1bu4y1j7yG](https://www.bilibili.com/video/BV1bu4y1j7yG/) · 423
- Milk-V Duo S 人脸检测（qinyunti）— [BV1ETuGzzEdT](https://www.bilibili.com/video/BV1ETuGzzEdT/) · 226

---

## 9. Videos: YouTube (54)

An overseas site that requires a proxy to open; every page here was likewise checked to confirm it exists and really covers the Duo.

**Reviews and first looks**

- Platima Tinkers — Testing out the Milk-V Duo: the new $9 RISC-V eSBC that runs Linux — [YqUtGk0DHbQ](https://www.youtube.com/watch?v=YqUtGk0DHbQ) · Duo
- Platima Tinkers — Duo 256M: the SBC stick that can dual boot RISC-V and ARM — [wmmTYOXtESg](https://www.youtube.com/watch?v=wmmTYOXtESg) · Duo 256M
- Platima Tinkers — Duo 256 running Arduino code and Linux at the same time — [QOdZkn0MmYk](https://www.youtube.com/watch?v=QOdZkn0MmYk) · Duo 256M
- Platima Tinkers — Duo S: dual boot RISC-V or ARM, dual camera, Wi-Fi and RTOS — [k98xevAmmp8](https://www.youtube.com/watch?v=k98xevAmmp8) · Duo S
- Platima Tinkers — This $9 board solves the Duo's biggest problem (camera options) — [KivoIjkQZVY](https://www.youtube.com/watch?v=KivoIjkQZVY) · Duo
- Platima Tinkers — SBC showdown: Milk-V Duo vs Luckfox Pico — [0R1MH5Gcmmo](https://www.youtube.com/watch?v=0R1MH5Gcmmo) · Duo
- Andreas Spiess — (485) $8 MilkV Duo: Arduino on one core and Linux on the other — [SeExddxWdNs](https://www.youtube.com/watch?v=SeExddxWdNs) · Duo
- Biblioman09 — Review Milk-V Duo S — [GiNb60_oEDk](https://www.youtube.com/watch?v=GiNb60_oEDk) · Duo S
- Biblioman09 — Review Milk-V Duo — [4pejiKvLW_U](https://www.youtube.com/watch?v=4pejiKvLW_U) · Duo
- Simon Vannarath — Quick unboxing and testing of Duo S (WiFi/SD) — [vG5xVpvK2bI](https://www.youtube.com/watch?v=vG5xVpvK2bI) · Duo S
- Technically Unsure — Unleashing the $10 tech revolution: Duo S rocks the Linux world — [rby8a_DsSYc](https://www.youtube.com/watch?v=rby8a_DsSYc) · Duo S
- StableCore PC — Duo 256M: a RISC-V mini SBC — [c5FCJgvBkN8](https://www.youtube.com/watch?v=c5FCJgvBkN8) · Duo 256M
- Hotel Foxtrot Tango Echo — Extremely small Linux computer, 1 GHz Duo 256M — [2MMSqUrZ0kk](https://www.youtube.com/watch?v=2MMSqUrZ0kk) · Duo 256M
- Platima Tinkers — Duo Module 01 EvalBoard (briefly): RISC-V + ARM + 8051, 8GB eMMC on-board, dual LAN, Wi-Fi 6 — [klMoXcsrh20](https://www.youtube.com/watch?v=klMoXcsrh20) · Duo Module 01
- Anh cốt đơ Review — Vietnamese review: unboxing, ports and first hands-on (the title claims 50x the performance of an Arduino for about VND 200,000) — [BNv4HiiqCZ8](https://www.youtube.com/watch?v=BNv4HiiqCZ8) · Duo

**Getting started, flashing, and networking**

- R&V world — What? Flash Milk-V Duo S within 2 minutes! — [N9xfqDrpNTU](https://www.youtube.com/watch?v=N9xfqDrpNTU) · Duo S
- Thao Le Thach — Getting started, SDK build, IDE config for C, LED blinking with Zig — [Xh_NMALphgs](https://www.youtube.com/watch?v=Xh_NMALphgs) · Duo
- Technology Kinestronics — Build an embedded Linux computer with Milk-V Duo — [UYgq4qOaZnk](https://www.youtube.com/watch?v=UYgq4qOaZnk) · Duo
- CanHobby Explorations — Milk-V Duo for Linux users — [g-yl8UscCbI](https://www.youtube.com/watch?v=g-yl8UscCbI) · Duo
- CanHobby Explorations — Mastering wiringX on Milk-V Duo — [lolPJnM13Ys](https://www.youtube.com/watch?v=lolPJnM13Ys) · Duo
- CanHobby Explorations — MilkV Duo Linux bash scripting — [UT-4jspCWwU](https://www.youtube.com/watch?v=UT-4jspCWwU) · Duo
- spotpear — Image burning tutorial, $9.9 Linux board Duo RISC-V 1 GHz TPU — [N-t344wXcJU](https://www.youtube.com/watch?v=N-t344wXcJU) · Duo
- spotpear — Enter terminal via UART tutorial — [j-X0wyDSirw](https://www.youtube.com/watch?v=j-X0wyDSirw) · Duo
- spotpear — GPIO LED tutorial — [YJ_iXxWPhbo](https://www.youtube.com/watch?v=YJ_iXxWPhbo) · Duo
- spotpear — Linux kernel compilation — [_KwRw36hA4U](https://www.youtube.com/watch?v=_KwRw36hA4U) · Duo
- 蘭雅 sRGB — Burning Linux and USB virtual RNDIS network card — [fCE62HeDFP8](https://www.youtube.com/watch?v=fCE62HeDFP8) · Duo
- 蘭雅 sRGB — Build the compilation environment, Hello World and blink LED — [Fe7IWqkbFFU](https://www.youtube.com/watch?v=Fe7IWqkbFFU) · Duo
- spotpear — Duo S 512MB SG2000 RISC-V Linux board, top version with Wi-Fi / 8GB eMMC / PoE options — [LV1BDpGVqJw](https://www.youtube.com/watch?v=LV1BDpGVqJw) · Duo S
- Biblioman09 — Tinkering with the Milk-V Duo (1): main core + auxiliary core — [5KZCQrnWpwg](https://www.youtube.com/watch?v=5KZCQrnWpwg) · Duo
- Biblioman09 — Tinkering with the Milk-V Duo (2): inter-core communication — [2sAWq0tHEQ4](https://www.youtube.com/watch?v=2sAWq0tHEQ4) · Duo
- Biblioman09 — Tinkering with the Milk-V Duo (3): passing data from the secondary core to the main core — [rRLpFgnZ2kw](https://www.youtube.com/watch?v=rRLpFgnZ2kw) · Duo
- Biblioman09 — Tinkering with the Milk-V Duo 256M (4): Ethernet connection — [O2bxdHN7nog](https://www.youtube.com/watch?v=O2bxdHN7nog) · Duo 256M
- Biblioman09 — Tinkering with the Milk-V Duo 256M (5): 8051 MCU — [55JqqV7xPfk](https://www.youtube.com/watch?v=55JqqV7xPfk) · Duo 256M
- Biblioman09 — Milk-V Duo with Arduino IDE 2.x: C and Python — [5TTUmC5YKqo](https://www.youtube.com/watch?v=5TTUmC5YKqo) · Duo
- Longdilo — Portuguese walkthrough: blinking the on-board LED in C once Linux is set up — [lVJ-aOWjy44](https://www.youtube.com/watch?v=lVJ-aOWjy44) · Duo

**Peripherals and AI**

- Anton Maltsev — Is it good for computer vision? How to start a neural network on it — [dkIVDOd_Fa4](https://www.youtube.com/watch?v=dkIVDOd_Fa4) · Duo
- Mark Birss — Milk-V Duo USB input ST7789 240×240 SPI display — [Swo-zJ6brQI](https://www.youtube.com/watch?v=Swo-zJ6brQI) · Duo
- Sonny Cruz — I²C demo, source in the description — [85uglOz48Pg](https://www.youtube.com/watch?v=85uglOz48Pg) · Duo
- Sonny Cruz — RC servo demo using PWM — [1u2LZJWPtNU](https://www.youtube.com/watch?v=1u2LZJWPtNU) · Duo
- Leigh — Duo + CAM-GC2083: fix RTSP streaming to VLC — [PjiUDsoWCvo](https://www.youtube.com/watch?v=PjiUDsoWCvo) · Duo
- Muhammad Yunus — YOLOX inference on Duo S using TDL SDK + VPSS — [wzUTGK4TuqA](https://www.youtube.com/watch?v=wzUTGK4TuqA) · Duo S
- RISC-V Developers — S1E3 Enjoy RISC-V with Milk-V Duo: LED, DHT22 and DF9GMS — [IGVcgQISmaw](https://www.youtube.com/watch?v=IGVcgQISmaw) · Duo

**OS ports and complete projects**

- Muhammad Yunus — RT-Thread on Duo S: the best RTOS for cheap RISC-V? — [WjWM5YoAq-c](https://www.youtube.com/watch?v=WjWM5YoAq-c) · Duo S
- RISC-V Developers — S1E2 Enjoy RISC-V with Milk-V Duo: RT-Thread — [B7EXWE6l9xE](https://www.youtube.com/watch?v=B7EXWE6l9xE) · Duo
- Chris McDonough — NixOS 71: NixOS on RISC-V (Milk-V Duo / Duo 256M) — [-ydXjEWUlGE](https://www.youtube.com/watch?v=-ydXjEWUlGE) · Duo family
- admin ka — Running Ubuntu glibc 24.04.4 on the Duo 256M — [0Dqbdtjt8Ro](https://www.youtube.com/watch?v=0Dqbdtjt8Ro) · Duo 256M
- 福田重夫 — Running Linux on the Duo 256M (RISC-V + ARM) — [Ga3HX-d8GHQ](https://www.youtube.com/watch?v=Ga3HX-d8GHQ) · Duo 256M
- Nch-Lab — Milk-V Duo 256M を買ったので Linux を動かしてみる — [tcAqYCwbqeU](https://www.youtube.com/watch?v=tcAqYCwbqeU) · Duo 256M
- Mark Birss — Duo 256 CyberDeck LoRa communicator (TLMVC) — [9qOJ3fKwfC0](https://www.youtube.com/watch?v=9qOJ3fKwfC0) · Duo 256M
- Lup Yuen Lee — #RISCV #Sophgo SG2000 Debian CoreMark: 2,470 (#MilkV Duo S) — [ql8hauB3Cyo](https://www.youtube.com/watch?v=ql8hauB3Cyo) · Duo S
- Trey Dahlberg — Doom on the Duo S — [ZidiVE5-7M4](https://www.youtube.com/watch?v=ZidiVE5-7M4) · Duo S
- Julian DeVante — Project Blue OS Alpha 1.5 update (Duo S) — [5p_DkVa_BQE](https://www.youtube.com/watch?v=5p_DkVa_BQE) · Duo S
- hgfullspec — Duo 256M driving a 16×10 WS2812 matrix as an RSS news ticker: the Linux core pulls the headlines, the FreeRTOS core drives 160 LEDs — [X6sXmO1LhgM](https://www.youtube.com/watch?v=X6sXmO1LhgM) · Duo 256M
- Julian DeVante — Project Blue OS V1.7 update (Duo S) — [Zqdmpxj7mmo](https://www.youtube.com/watch?v=Zqdmpxj7mmo) · Duo S

---

## 10. GitHub open-source projects

Grouped by use. Star counts and last-commit dates are a snapshot from 2026-10-31 and will change; entries described as official are repositories under the milkv-duo organization.

**Official SDKs, firmware, and tools**

- [duo-buildroot-sdk](https://github.com/milkv-duo/duo-buildroot-sdk) — official Buildroot SDK V1 (Duo/CV1800B) · 495★
- [duo-buildroot-sdk-v2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) — official SDK V2 (Duo 256M / Duo S, SG200x) · 154★
- [duo-examples](https://github.com/milkv-duo/duo-examples) — official C/C++ peripheral examples · 159★
- [duo-sdk](https://github.com/milkv-duo/duo-sdk) — host-side cross-compilation SDK (duo-app-sdk) · 5★
- [host-tools](https://github.com/milkv-duo/host-tools) — prebuilt host gcc toolchain · 9★
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) — pin multiplexing configuration tool · 7★
- [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) — Duo port of wiringX · 11★
- [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples) — multimedia pipeline examples · 6★
- [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) — LVGL on framebuffer · 10★
- [duo-arduino](https://github.com/milkv-duo/duo-arduino) — official Arduino support (archived, now points to [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · 20★
- [duo-arduino-examples](https://github.com/milkv-duo/duo-arduino-examples) — Arduino examples
- [duo-tdl-examples](https://github.com/milkv-duo/duo-tdl-examples) — TDL samples for SDK V2 · 13★
- [cvitek-tdl-sdk-sg200x](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) — SG200x TDL-SDK samples · 30★
- [cvitek-tdl-sdk-cv180x](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) — CV180x TDL-SDK samples
- [tpu-sdk-sg200x](https://github.com/milkv-duo/tpu-sdk-sg200x) — SG200x TPU SDK · 5★
- [tpu-sdk-cv180x](https://github.com/milkv-duo/tpu-sdk-cv180x) — CV180x TPU SDK
- [tpu-mlir](https://github.com/milkv-duo/tpu-mlir) — TPU-MLIR model conversion · 9★
- [duo-yolo-deployment](https://github.com/milkv-duo/duo-yolo-deployment) — YOLO deployment examples
- [milkv-duo-linux](https://github.com/milkv-duo/milkv-duo-linux) — official kernel tree · 1★
- [milkv-duo-u-boot](https://github.com/milkv-duo/milkv-duo-u-boot) — official U-Boot tree · 4★
- [milkv-duo-opensbi](https://github.com/milkv-duo/milkv-duo-opensbi) — official OpenSBI port · 2★
- [milkv-duo-smallcore-freertos](https://github.com/milkv-duo/milkv-duo-smallcore-freertos) — FreeRTOS on the C906 small core · 17★
- [duo-8051](https://github.com/milkv-duo/duo-8051) — examples for the built-in 8051 core · 8★

**Official documentation and hardware files**

- [duo-files](https://github.com/milkv-duo/duo-files) — central repository of schematics, datasheets, and mechanical drawings · 203★
- [accessories](https://github.com/milkv-duo/accessories) — official accessory files · 14★
- [milkv.io](https://github.com/milk-v/milkv.io) — website and documentation site source · 4★
- [sophgo-doc](https://github.com/sophgo/sophgo-doc) — upstream chip documentation outlet
- [datasheet-en](https://github.com/taspenwall/datasheet-en) — English translation of the SG2002 datasheet · 5★
- [riscv-rtthread-programming-manual](https://github.com/flyingcys/riscv-rtthread-programming-manual) — companion code for the book "RISC-V Programming Guide: Based on RT-Thread and Milk-V Duo" · 10★
- [MilkV-Duo-Resources](https://github.com/robtech21/MilkV-Duo-Resources) — resource collection
- [johandevlabs/milk-v-duo-s-notes](https://github.com/johandevlabs/milk-v-duo-s-notes) — Duo S tinkering notes · 5★
- [Mirrorium227/MilkvDuo_Basic](https://github.com/Mirrorium227/MilkvDuo_Basic) — CV1800B troubleshooting and examples
- [imagineeeinc/things-on-milkv-duo](https://github.com/imagineeeinc/things-on-milkv-duo) — playing with the Duo in Nim
- [NatTuck/sg2000-hints](https://github.com/NatTuck/sg2000-hints) — teaching notes and slides for the SG2000 (Milk-V Duo S): from flashing the Fishwaldo image and running Arduino on the second core to GPIO / I2C / TPU / NPU / FreeRTOS, physical memory and power, plus notes on porting to the Oz64 · 1★

**Boot and firmware**

- [u-boot/u-boot](https://github.com/u-boot/u-boot) — mainline already includes `board/sophgo/milkv_duo` · 5309★
- [sg_boot](https://github.com/platform-system-interface/sg_boot) — bootloader for CV1800B/SG200x written in Rust · 12★
- [gtxzsxxk/milkv-duo-firmware-fsbl](https://github.com/gtxzsxxk/milkv-duo-firmware-fsbl) — FSBL implementation · 6★
- [Taumille/uboot-milkv](https://github.com/Taumille/uboot-milkv) — community fork of the official u-boot repository that has disappeared
- [NixVegas/sophgone](https://github.com/NixVegas/sophgone) — mask-ROM secure-boot bypass for SG2000/SG200x: one polyglot `fip.bin` hijacks both the A53 and the C906 BootROM, gains EL3 / M-mode execution before verification, then chainloads NixOS on whichever core the GPIO strap selects; the advisory names the Milk-V Duo S and Duo Module 01 as affected, and the ROM itself cannot be patched · 4★
- [slopization/u-boot-cv181x](https://github.com/slopization/u-boot-cv181x) — one vendored U-Boot v2026.04 + OpenSBI v1.8.1 tree for SG2002 (Duo 256M / Duo S): board DTS inputs, the FIP assembly tool and the vendor firmware blobs all sit under `firmware/`, shipped as a Debian 3.0 (quilt) recipe; all eight former quilt patches became source commits, so the recipe currently carries none · 0★

**Distributions and system images**

- [armbian/build](https://github.com/armbian/build) — already includes `milkv-duos-riscv` / `milkv-duos-arm` board targets · 5499★
- [Fishwaldo/sophgo-sg200x-debian](https://github.com/Fishwaldo/sophgo-sg200x-debian) — the original SG200x Debian build (Duo 256M / Duo S / LicheeRV Nano), last updated in November 2024; the actively maintained fork is scpcom's · 219★
- [ambraglow/milkv-duo-ubuntu](https://github.com/ambraglow/milkv-duo-ubuntu) — Duo Ubuntu · 68★
- [olivaw448/milkv-duo-s-512mb-debian](https://github.com/olivaw448/milkv-duo-s-512mb-debian) — Duo S 512MB Debian (with WiFi/Bluetooth/USB host/camera) · 11★
- [eznix86/milkv-duo-s-alpine-linux](https://github.com/eznix86/milkv-duo-s-alpine-linux) — Duo S Alpine · 9★
- [BiaoZyx/Alpenglow](https://github.com/BiaoZyx/Alpenglow) — Alpine Linux port for the Duo S: keeps the official kernel, device tree and bootloader and swaps the user space for Alpine aarch64 (musl) with apk / OpenRC / wpa_supplicant / Dropbear; images are published up to v1.1.2 (2026-12-13: boot fixes, a reworked shell prompt and eight POSIX tools from zv-shkit; no kernel changes, a drop-in from v1.1.1; about 12 MB, with a `.sha256` checksum file), the rootfs is a fixed 768 MB and expands in place with the single `all growfs` command; since v1.1 `build.sh` is interactive by default and requires picking a board profile (`--list-boards` lists them, `--board` skips the prompt) · 0★
- [hkcfs/alpine-milk-v](https://github.com/hkcfs/alpine-milk-v) — Alpine images for the Duo 256M (SG2002), built with Docker: one run produces both the RISC-V (C906) and ARM64 (A53) variants and tracks the latest Alpine release · 0★
- [CrocNet/duo-docker-builder](https://github.com/CrocNet/duo-docker-builder) — build Ubuntu images with Docker · 9★
- [logicethos/Milk-V_Duo_Linux2SD](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — build and write straight to the card · 21★
- [RawFish69/ubuntu-milkv-duos](https://github.com/RawFish69/ubuntu-milkv-duos) — Duo S Ubuntu 22.04
- [draftbottle/Milkv-duo-openwrt](https://github.com/draftbottle/Milkv-duo-openwrt) — OpenWrt based on VizOS
- [draftbottle/milkv-duos-feeds](https://github.com/draftbottle/milkv-duos-feeds) — third-party OpenWrt feed for the Duo S (SG2000 / CV1813H), one build per core: ARM64 (Cortex-A53, target `sophgo/cv1813h_arm64`) and RISC-V (C906, `sophgo/cv1813h`); based on OpenWrt 25.12.7 and mainline Linux 7.3, with LuCI, dnsmasq, firewall4 and AIC8800 SDIO WiFi firmware; kernel 7.3 is not the kernel shipped with 25.12.7, so the `generic/` kernel config and the `patches/` packaging patches must be installed as well; the SD layout is 128 MiB FAT boot plus 320 MiB ext4 rootfs, producing `milkv-duo-arm64.img` and `milkv-duo-riscv64.img`; v1.0 images released (2026-12-31, `milkv-duos-openwrt-arm64.img` and `milkv-duos-openwrt-riscv64.img`, ~450 MB each), built locally on WSL Ubuntu 22.04 because the GitHub Actions build fails and still needs fixing; not an official OpenWrt feed · 0★
- [Pillar1989/VizOS](https://github.com/Pillar1989/VizOS) — OpenWrt / VizOS project
- [georgewhewell/nixos-nanokvm](https://github.com/georgewhewell/nixos-nanokvm) — NixOS configuration for SG2000/SG2002
- [kinsamanka/meta-milkv](https://github.com/kinsamanka/meta-milkv) — Yocto / OpenEmbedded layer
- [cybersyn-stm/milkv_duo_sdk](https://github.com/cybersyn-stm/milkv_duo_sdk) — customised SDK V2 for the Duo 256M (SG2002): the big core C906B runs Linux and the little core C906L runs RT-Thread, each started independently by the FSBL; adds an RTL8188FU WiFi driver with hostapd AP mode, DS3231 RTC (I2C1) clock sync, a built-in web service and a YOLOv5 gesture-recognition overlay, and fixes the rootfs ownership problem when building as a non-root user · 0★
- [beitlab-inc/beitlab-os-milkv-duo-sdk](https://github.com/beitlab-inc/beitlab-os-milkv-duo-sdk) — robotics image and toolchain for the Duo S (MIT, 0.4.1): ten patches on top of the official SDK add the C906L `remoteproc` driver, reserved memory, a DTS fragment and a rootfs overlay; the image ships a serial Wi-Fi wizard on J22 (115200 8N1), a regular `beitlab` user with sudo and SSH public-key login, plus PlatformIO examples — cross-compile a C906 ELF on the PC and only the small core restarts, so Linux and the SSH session stay up; the 0.4.1 SD image is built locally and passed acceptance tests on a Duo S (2026-11-19), but no GitHub Release is published yet · 0★
- [queenkjuul/milkv-duo-snap](https://github.com/queenkjuul/milkv-duo-snap) — "classic" gadget snaps for building Ubuntu cards with `ubuntu-image`: separate `-src` and prebuilt branches for the Duo S (`duos`) and the Duo 256M (`duo256m`), referenced from the image definition as `type: prebuilt`; the base image recipe is the same author's `milkv-duo-ubuntu` · 0★
- [slopization/linux-cv181x-sodoport-debian](https://github.com/slopization/linux-cv181x-sodoport-debian) — Debian kernel packaging recipe for Linux 7.1 on the Duo 256M (SG2002 family, NanoKVM PCIe included): the kernel source lives in the same author's `linux-cv181x-sodoport` repo, branch `cv181x` (based on v7.3, with eight hardware commits for camera, pinctrl, Ethernet, the CV1800B watchdog node and Wave420L grouped into stacked topic branches); the NanoKVM PCIe board DTS and its watchdog enablement stay out of the source branch and ride in `debian/patches` instead · 0★
- [TechnoTUT/milkv-duo-debian](https://github.com/TechnoTUT/milkv-duo-debian) — Debian 13 (trixie, riscv64) SD-card builder and prebuilt images for the 64 MB Duo (CV1800B): since v0.2.0 the default is mainline Linux 6.12 LTS (OpenWrt CV18xx patches plus its own: USB PHY driver backported from 6.18, dwc2 in peripheral mode with the internal DMA, user LED as `gpio-leds`), with FSBL / OpenSBI / U-Boot from the vendor SDK and the root filesystem built by `mmdebstrap`; ION at zero leaves about 33 MB of the 64 MB usable and about 20 MB used after boot, Dropbear started per connection (ed25519 host key only), root password stored as a SHA-512 hash (the Debian default yescrypt took over a minute per check on this board), USB-C as an NCM adapter (board at `192.168.42.1`, RNDIS on Windows 10), zram swap; the mainline kernel is built for one CPU, no camera or TPU, and `DMX_CORE=small` frees UART2 for a C906L TOPPERS/ASP3 DMX512 program (see the same author's dmx-gateway); prebuilt `.img.xz` + `SHA256SUMS` (about 1.2 GB) for both v0.1.0 (2026-12-13) and v0.2.0 (2026-12-14), boot-verified on real hardware · 0★
- [corcor-org/CorBian](https://github.com/corcor-org/CorBian) — Debian 13 (Trixie) distribution for the Duo S (SG2000): on Linux 7.3.10 the C906 runs Linux while the C906L runs an RTOS in parallel (CMDQU mailbox verified at 1000/1000 round trips and 5000/5000 replies under load, 0 errors); TPU kernel integration (`cv181x_tpu`, DMA-BUF/CMA) and an experimental opt-in XTheadVector kernel channel (VLEN 128, 24/24 board checks, 32/32 benchmarks); the userland comes from pinned official Debian snapshots and only Duo S-specific kernel, device tree, initramfs, boot and recovery components are added; GPG-signed APT repo and reproducible base packages, plus `corbian-doctor`, `corbian-update` (pre-update backup, file and package rollback), `corbian-stock-rollback` and `corbian-boot-config`; v0.3.1 (2027-01-01, build final-20261231d; the images boot the experimental XTheadVector kernel 7.3.10-corevo-xtheadvector-exp 1.0.0~exp2) fixes the v0.3.0 root lockout: the build now requires a root password file, sets root / corcor with a forced change on first login (`chage -d 0`) and verifies `etc/shadow`; `corbian-doctor` reads `/boot/corbian.env` instead of the removed armbianEnv.txt (17/17 board checks pass), `corbian-c906l` 0.1.3 locks `/run/corbian-c906l`, `corbian-platform` 0.1.15 installs `corbian-mailbox-ping` and `corbian-hw-smoke.sh`, and AIC8800 Bluetooth is enabled (bluez 5.82 + `corbian-bluetooth` 0.1.1); the APT repo is deployed at corbian.corcor.org/apt since 2027-01-01; v0.3.0 (2026-12-31) is withdrawn because of the locked root account, do not use it; v0.2.0-rc2 (2026-12-29, build final-20261229c) includes the C906L heartbeat eMMC FIP fix and `corbian-platform` 0.1.10 (preserves WiFi config across upgrades); the release provides the SD image `CorBian-DuoS-riscv64-sd.img.xz` (~100 MB), an eMMC USB bundle (~134 MB) and `SHA256SUMS` · 0★

**RTOS and bare metal**

- [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) — `bsp/cvitek` covers milkv-duo / duo256m / duos · 12318★
- [lupyuen/nuttx-sg2000](https://github.com/lupyuen/nuttx-sg2000) — NuttX on the Duo S · 45★
- [kinsamanka/milkv-zephyros](https://github.com/kinsamanka/milkv-zephyros) — Zephyr on the small core · 35★
- [saicogn/ThreadX-to-RISC-V64](https://github.com/saicogn/ThreadX-to-RISC-V64) — ThreadX port · 8★
- [Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK](https://github.com/Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK) — dual-core bare metal without the SDK · 11★
- [zuki/xv6-milkv-duo](https://github.com/zuki/xv6-milkv-duo) — xv6 on Duo · 7★
- [jiegegena/milkv-sg2002-xv6](https://github.com/jiegegena/milkv-sg2002-xv6) — xv6 on SG2002
- [Lam920/xv6-cv1800b](https://github.com/Lam920/xv6-cv1800b) — xv6 on CV1800B
- [Velcaen/Myxv6-milkvduo-riscv](https://github.com/Velcaen/Myxv6-milkvduo-riscv) — xv6-riscv ported to the Duo 256M (SG2002 / C906), with a 15 KB Chinese porting guide (four stages: UART → interrupts → filesystem) and a diffs write-up · 0★
- [rota1001/milkv-baremetal-toolkit](https://github.com/rota1001/milkv-baremetal-toolkit) — one-command bare-metal image generation · 8★
- [PeterForth/MILKV-FORTH](https://github.com/PeterForth/MILKV-FORTH) — Forth on the Duo · 8★
- [xingrz/milkv-duo-zephyr-mailbox-example](https://github.com/xingrz/milkv-duo-zephyr-mailbox-example) — mailbox communication between Zephyr and Linux
- [DivByDiamond/OnyxOS](https://github.com/DivByDiamond/OnyxOS) — monolithic RISC-V kernel in Rust (~272 KB in total, including a C++ bootloader and a self-hosting C compiler); ships SG2000 platform drivers and lists Duo S as a target board · 0★
- [iceice666/slime_os](https://github.com/iceice666/slime_os) — Rust `no_std` userspace on upstream seL4; the `riscv64-sel4-milkv-duo` target ships an seL4 config for cv1800b-duo, a script that wraps the payload into a bootable Duo FIT, and on-board boot logs from S-mode, while most other validation still runs on QEMU aarch64 · 3★
- [allegro0132/vibeos](https://github.com/allegro0132/vibeos) — capability-secure single-address-space kernel written in Rust, with the Milk-V Duo (CV1800B) among its target boards: fixed memory layout, Sv39, UART0/PLIC, a 25 MHz timebase, native microSD/DWMAC and DWC2 USB host (HID, CDC-ECM), packaged as FIT/SD images on top of the official Buildroot SDK; base acceptance passed on a CV1800B board on 2026-08-11 (self-test 388/388, USB NIC DHCP plus eight TCP streams, 11 SSH gates); single-core C906B only, C906L and SMP unsupported, no images released yet — work in progress, not a usable release · 1★
- [Czzqq/ziggurat](https://github.com/Czzqq/ziggurat) — ZigguratOS, a RISC-V operating system for learning system design with a Zig kernel and Rust `no_std` userland; the Duo S is a first-class target: `make duos` builds a C906 S-mode, Sv39, single-hart payload (replacing the FIP `LOADER_2ND` on top of the SDK FSBL + OpenSBI, no U-Boot) with DW APB UART and embedded initramfs, `make duos-smallcore` builds the C906L native M-mode kernel (UART shell, tmpfs/devfs) with no MMU, sharing the same kernel code as the QEMU virt target. Physical page and heap allocation, fork/exec/wait, timer scheduling, VFS, device registry and basic SMP are in; the shell handles `<`, `>` and `|` plus streaming `wc -c`, and `tools/run_syscheck.py` runs syscall, clock and persistence regressions · 2★
- [neri/poe](https://github.com/neri/poe) — POE ("POE is Not an Operating System"), an early-OS experiment that runs only in S-mode with no multitasking and minimal memory protection and stops on any exception; its platform table marks boot, SBI serial console, USB keyboard, timer, panic handler and USB/SD block device as implemented on both the Milk-V Duo and Duo 256M, with SD block I/O verified on Duo 64M/256M hardware — a compact read for how a minimal RISC-V S-mode runtime is put together · 3★
- [pengzechen/avatar-next](https://github.com/pengzechen/avatar-next) — Avatar OS: a 64-bit freestanding kernel for AArch64 / RISC-V 64 / x86_64 that speaks the Linux syscall ABI; supported boards include SG2002 (LicheeRV Nano / Milk-V Duo S) — `PLATFORM=sg2002-riscv64` is running on real hardware, with an SD-card rootfs over sdblk, a single core and no H extension. The same kernel runs busybox and dynamically linked musl userland, ext4/FAT and lwIP, its own RT scheduling classes (FIFO/RR 1..99, nested PI chains, RT throttling), and virtualization (RISC-V H extension) under QEMU; board docs cover serial console, card creation, power-up and expected output, MIT · 9★
- [riscv-vela-os/vela](https://github.com/riscv-vela-os/vela) — Vela: a small monolithic RISC-V operating system written in Zig, based on the xv6 architecture and interfaces, targeting the Duo 64M (CV1800B), the Duo 256M (SG2002, C906 RV64GC, 256 MiB DRAM) and QEMU virt; the kernel includes Sv39 virtual memory, process scheduling, PLIC/SBI timers, a log-structured filesystem, a compact built-in TCP/IP stack (with a DHCP server) and a userland sshd (password login, exec and pty sessions), and on the Duo side USB networking defaults to CDC-NCM + DHCP (RNDIS optional); v1.0.0 (2026-12-26) was the first release, v1.1.0 (2026-12-27) adds an SDHCI PIO driver with a 768 MiB persistent microSD p2 root filesystem baked into the Duo 64M full-card image, a 6-worker concurrent sshd (rekey, port forwarding, SFTP, legacy SCP) and a bash-style shell, bundles `vela-top` and `vela-ed` and ships a `vela-httpd` example; Releases provide full-card images and `boot.sd` for the Duo 64M and Duo 256M, and `zig build duo-image` still produces a FIT `boot.sd` for the official boot chain; MIT; verified on real Duo 64M hardware, Duo 256M not yet tested · 0★

**Toolchains and build environments**

- [aidancrowther/Milk-V-Duo-Docker-Compile](https://github.com/aidancrowther/Milk-V-Duo-Docker-Compile) — Docker image with the toolchain preinstalled · 24★
- [ejortega/milkv-host-tools](https://github.com/ejortega/milkv-host-tools) — builds a riscv64 musl cross toolchain from the SDK V2 source with crosstool-ng inside Docker and ships amd64 / arm64 tarballs in Releases; pinned to SDK V2 v2.0.0, handy when the prebuilt host-tools binaries no longer run on newer distros · 1★
- [Tosainu/docker-milkv-duo-linux](https://github.com/Tosainu/docker-milkv-duo-linux) — containerized Linux builds
- [boberace/milkv_duo_dc](https://github.com/boberace/milkv_duo_dc) — VS Code Dev Container
- [kitnerboy/milkv-duo-buildroot](https://github.com/kitnerboy/milkv-duo-buildroot) — mainline-style Buildroot BSP
- [jorgencorrea/milkv-duos-v2](https://github.com/jorgencorrea/milkv-duos-v2) — brings Arduino support back to SDK V2: what the v1 `arduino` branch had and V2 lacked — the `cvitek_remoteproc` driver, the reserved-memory region and `c906l_rproc` device-tree node, and the `burnd` daemon — is packaged as three patches applied with `git am`, checked on a real Duo S (SSH, serial console, sketch upload); pinpong support is still in progress · 0★
- [prejudicing/triton2tpu](https://github.com/prejudicing/triton2tpu) — Triton2TPU (v0.2.0rc1), a C++/MLIR compiler from supported static Triton programs to CV181X / Duo S deployment packages: the Python frontend exports real TTIR, invocation contracts and frozen weights, C++/MLIR analyses SSA, memory indices, masks, loops and reductions to emit Top IR, then reuses the official TPU-MLIR backend for a BF16 `.cvimodel` — no ONNX import required. An adapted Triton ResNet18 is verified on hardware, and on 2026-12-05 a 1000-image on-board comparison matched the official ONNX route at Top-1 57.4% with 99.8% prediction agreement, keeping TTIR/Top/TPU/backend IR and build logs · 0★
- [Muhammad-Yunus/DuoS_Vision_Studio](https://github.com/Muhammad-Yunus/DuoS_Vision_Studio) — visual embedded IDE for the Duo S: build heterogeneous OV5647 → VI → ISP → VPSS → TPU/NMS → OSD → VENC → RTSP → Mailbox/IPC and FreeRTOS/8051 pipelines on a React Flow canvas, with live DRC (bus compatibility, big-core / little-core / 8051 domain isolation, J3/J4 pinmux conflicts, the 256 MB ION budget), multi-core code generation (`main.c`, `CMakeLists.txt`, `pinmux_setup.sh`, `freertos_app.c`, `mcu8051_main.c`, keeping manual edits in Monaco), TPU model management (`.cvimodel`/`.onnx`/`.pt` upload and TPU-MLIR conversion scripts), a Web Serial UART terminal, RTSP probing and SSH/SCP deploy; host is Linux or Windows + WSL 2 · 1★

**Drivers and peripherals**

- [hexdump0815/linux-cvitek-cv18xx-kernel](https://github.com/hexdump0815/linux-cvitek-cv18xx-kernel) — community kernel tree (the kernel source for several images)
- [leafpmpmp/sg200x-camera-dkms](https://github.com/leafpmpmp/sg200x-camera-dkms) — DKMS packaging of the mainline SG200x camera drivers (`cv1800-csi2`, `cv1800-vi`); Armbian builds them into its kernels. Tested on the Duo S with Linux 7.2 on both cores: Camera Module 3 / v1 on J2, Milk-V CAM-GC2083 on J1 (riscv64 only) · 0★
- [ret7020/CVI_HW_OpenCV](https://github.com/ret7020/CVI_HW_OpenCV) — OpenCV port accelerated with the NPU · 7★
- [pavelanni/gpiod-milkvduo](https://github.com/pavelanni/gpiod-milkvduo) — libgpiod usage · 3★
- [Satharus/I2C-WiringX-Milk-V](https://github.com/Satharus/I2C-WiringX-Milk-V) — I²C through wiringX · 2★
- [KuLvo/milk-v_duo_oled_driver](https://github.com/KuLvo/milk-v_duo_oled_driver) — 0.96-inch OLED driver · 3★
- [queenkjuul/aic8800-milkv-duos](https://github.com/queenkjuul/aic8800-milkv-duos) — AIC8800 WiFi+BT support
- [GrootLiu/milkv-duo-rtl8723du](https://github.com/GrootLiu/milkv-duo-rtl8723du) — RTL8723DU WiFi port
- [harshareddy1611/milkv-duo-s-baremetal-drivers](https://github.com/harshareddy1611/milkv-duo-s-baremetal-drivers) — Duo S bare-metal GPIO/UART
- [wanghengZzz/Milkv-Duo-FreeRTOS-DMA](https://github.com/wanghengZzz/Milkv-Duo-FreeRTOS-DMA) — FreeRTOS DMA HAL
- [qtopie/mt7603u](https://github.com/qtopie/mt7603u) — mac80211 driver for the MediaTek MT7603U (USB 802.11n 2T2R), a C skeleton plus `no_std` Rust logic; verified on the Duo S (SG2000, Linux 5.10.4 musl) for USB enumeration, firmware load, scan and RSSI, AP mode and monitor mode, with README steps for cross-compiling against the Duo SDK kernel tree · 4★
- [open-ep/PIXPAPER-213-M](https://github.com/open-ep/PIXPAPER-213-M) — 2.13-inch mono (4-grayscale) e-paper module with an SPI interface and partial refresh, GPL-3.0; the repository ships a Duo 256M wiring and driver guide alongside notes for Pico, Zephyr and Arduino boards · 2★

**Projects in practice**
- [tidesense](https://github.com/HumpbackLab/tidesense) — stereo visual-inertial odometry on SG2002 (custom board, not a Duo 256M): dual OV9281 global-shutter cameras plus an SC7U22 IMU, SchurVINS at 20 Hz visual correction / 200 Hz prediction, with OpenVINS comparison, calibration and dataset tooling; the VIO runs on the Cortex-A53 and boots from SD only. Hardware is open under CC BY-NC-SA 4.0 (link in the repository README) · 142★

- [pavelanni/milkv-duo-experiments](https://github.com/pavelanni/milkv-duo-experiments) — collection of experiments written in Go · 27★
- [driver1998/DiscEmu](https://github.com/driver1998/DiscEmu) — using the Duo as a CD-ROM emulator · 11★
- [0x1iii1ii/Pwn-V-Duo](https://github.com/0x1iii1ii/Pwn-V-Duo) — PPPwn exploit port · 6★
- [aceraoc/MilkV-Duo_TPU](https://github.com/aceraoc/MilkV-Duo_TPU) — TPU inference examples · 8★
- [xmdjy/milkv-car](https://github.com/xmdjy/milkv-car) — smart car based on the Duo
- [Arielfoever/milkv-duo-yolo11](https://github.com/Arielfoever/milkv-duo-yolo11) — YOLO11 deployment
- [Basicname/SG200x_GC2083_Yolov8_11](https://github.com/Basicname/SG200x_GC2083_Yolov8_11) — single-file YOLOv8/11 + GC2083 deployment
- [chius-cc/globi-v](https://github.com/chius-cc/globi-v) — assistive vision system for the visually impaired on the Duo S
- [f3jry/milkv-duo-xmrsigner](https://github.com/f3jry/milkv-duo-xmrsigner) — Monero cold wallet ported to the Duo
- [sdwood68/MilkV_Duo_S_Camera](https://github.com/sdwood68/MilkV_Duo_S_Camera) — camera node that works with Frigate / Home Assistant
- [ar90n/ptp-server-milkv-duos](https://github.com/ar90n/ptp-server-milkv-duos) — PTP grandmaster clock server
- [avalitan/MilkV-Duo-S-NTP-UPS-Server](https://github.com/avalitan/MilkV-Duo-S-NTP-UPS-Server) — NTP + NUT UPS monitoring
- [vojinvukcevic/boot-time-optimization-milkv](https://github.com/vojinvukcevic/boot-time-optimization-milkv) — full write-up of cold boot going from 14.1 s to 3.2 s
- [manio/milkv-duos-hwcodec-test](https://github.com/manio/milkv-duos-hwcodec-test) — the smallest hardware H.264 codec self-test on Duo S: it calls cvi_mpi's libsys / libvenc / libvdec directly, skipping VI/VPSS/VO, encodes synthetic frames and decodes them back to compare PSNR (1280×720, 60 frames by default), measured on a Buildroot image (kernel 5.10.4) · 0★
- [Tom-game-project/MilkV-DuoS-rust-tpu-example](https://github.com/Tom-game-project/MilkV-DuoS-rust-tpu-example) — TPU matrix multiplication from Rust on Duo S: the Makefile pulls host-tools, tpu-sdk-sg200x and tpu-mlir, compiles ONNX into .cvimodel, cross-builds Rust for riscv64 musl and deploys over scp · 0★
- [lukaszsobala/duos-camera](https://github.com/lukaszsobala/duos-camera) — Full write-up of driving the CAM-GC2083 on the Duo S: 1080p at 29.7 fps on J1, with the drivers merged into Armbian main (PR #10936); H.265 still in progress · 0★
- [leafpmpmp/duos-detect](https://github.com/leafpmpmp/duos-detect) — YOLO11 person detection on the Duo S with a Camera Module 3: 60 fps, 35 ms end to end, JSON API / SSE / MJPEG preview, Debian packages and a systemd service · 0★
- [wsdmzz/SG2000-Hand-Gesture-Recognition](https://github.com/wsdmzz/SG2000-Hand-Gesture-Recognition) — a full write-up of hand-gesture recognition on the Duo S (SG2000, 512 MB): GC2083 capture → hand detection → 21 keypoints → gesture classification → MJPEG/RTSP streaming, covering the official keypoint route in the TDL SDK and the ONNX→cvimodel conversion for a self-trained YOLOv8-pose model; the pitfall log carries two hard findings — TDL's `convertPixelFormat` accepts only INT8/UINT8 (custom FP32 models need raw cviruntime), and `CONFIG_PWM_CVITEK` shares `clk_fpll` with the TPU so enabling PWM collapses keypoint inference (boot a PWM-free kernel); ships a #0-#128 validation log, a working `boot.sd` baseline and one-shot SSH scripts, MIT · 0★
- [cybersyn-stm/milkv-duo-256-yolov5_s-gesture](https://github.com/cybersyn-stm/milkv-duo-256-yolov5_s-gesture) — full pipeline for five-class hand-gesture recognition (one/two/three/four/five) on the Duo 256M / Duo S (SG200x, CV181x TPU): a self-collected set of 1645 training / 554 validation images (empty-background negatives included to suppress false positives), YOLOv5s exported to a 9-output ONNX and quantised to INT8 symmetric with TPU-MLIR v1.28.1 — conversion must reorder the outputs to `[obj,cls,bbox]` via `--output_names` to match the older `CVI_TDL_Detection`; two board-side C programs (batch single-image and live GC2083 camera), measured at 73.8 ms/image (13.6 fps including decode and NMS), Top-1 100% and zero background false positives on the 200-image val set (an in-distribution ceiling), with TDL SDK manuals, confusion matrix and a one-shot evaluation script · 0★
- [ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S](https://github.com/ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S) — native ROS 2 Humble on a Crazyflie 2.1 nano-UAV through a custom deck (BT-MV Duo 01 Deck) carrying a Duo Module 01 (SG2000): the Crazyflie streams attitude over UART2 at 100 Hz, an rclpy bridge on the single C906 core publishes `/joint_states` over DDS at a measured 35–45 Hz (510 mW for the whole board), and a remote RViz2 mirrors the orientation live; the same image also runs on a standalone Duo S, with schematic / layout / BOM, a from-scratch build guide and a prebuilt Zenodo image · 1★
- [brolando1/auto-uav-milkv](https://github.com/brolando1/auto-uav-milkv) — complete setup for autonomous gate flight with a Crazyflie 2.x (AI-deck + ToF deck): inference, flight control, crash detection and retraining all run on the Duo S, while the PC only bridges the Crazyradio, shows the viewer and forwards keys. JPEG from the GAP8 and ToF frames from the STM32 reach the Duo S over the AI-deck's WiFi (the board is the only client), with a 33 Hz control loop and obstacle avoidance; after a crash it dumps the last 90 frames of the ring buffer as a dataset, fine-tunes the classifier and hot-swaps the new weights, dropping inference to about 1 Hz while training. A stale stream, a dead key stream and a dead PC each have their own failsafe (hover after 0.3–1 s, land after 2–3 s, the Crazyflie's own watchdog cuts the motors in about 500 ms). On the board it uses scpcom's Debian 13 riscv64 image (vendor 5.10 kernel); torch / onnxruntime must come from apt because there are no riscv64 pip wheels · 0★
- [aa-proxy/aa-proxy-rs](https://github.com/aa-proxy/aa-proxy-rs) — wired and wireless Android Auto proxy (Rust) whose supported-board list includes the Milk-V Duo S: on the Duo S it uses the vendor `cvi_mpi` hardware H.264 codec (`overlay_hw_accel = "cvi"`, needs the `cvi_vc_driver` modules and the `/usr/share/fw_vcodec` firmware), which the Buildroot image already provides; falls back to software encoding when the hardware is unavailable · 525★
- [Laikulo/milkv-ups](https://github.com/Laikulo/milkv-ups) — Buildroot external tree that builds a NUT-enabled image for the Duo (CV1800B, SD-card boot), putting UPS monitoring into a minimal system: buildroot 2025.02 LTS plus a containerised build workspace (ccache, separate dl directory, UID mapping), with config snippets merged by `confload` · 1★
- [vooon/odin-os](https://github.com/vooon/odin-os) — Buildroot external tree for the Odin flight controller: builds the boot chain, kernel, root filesystem and USB A/B update system for CV1800B / SG2002 boards; currently boots on the Milk-V Duo (CV1800B) from its own boot chain, updates itself over USB, and the camera-to-encoder path works, while the small-core firmware is not started yet · 0★
- [hitsan/duo-lab](https://github.com/hitsan/duo-lab) — two experiments on the Duo (CV1800B, 64 MB): `vcamera` turns the board into a USB UVC webcam whose illustrated mouth moves when you talk into the microphone; `sobel` splits image edge detection between the Linux core and the RTOS core; built with the duo-examples toolchain · 0★
- [xuyifeng77/dianzi-shixun-digital-twin](https://github.com/xuyifeng77/dianzi-shixun-digital-twin) — a course project from an electronics-training class, "Four-Eye Edge": two Duo 256M boards (SG2002, 256 MB, expandable to four) act as edge vision nodes while an Arduino UNO is the hard-real-time layer, comparing inference at the edge against inference in the centre; the Duo side runs TDL face detection (`scrfd_768_432_int8_1x.cvimodel`) and the `duo_bridge` v1.5.2 script posts results to a PC dashboard over HTTP using a JSON schema, with 29 offline unit tests and an evidence library · 0★
- [Lam920/ghibi_music_player](https://github.com/Lam920/ghibi_music_player) — a Ghibli-themed music box on the Duo (CV1800B): GIFs on a 1.56-inch 240×320 ST7789 SPI panel, audio through a PCM5102 (I2S) DAC and time from a DS3231 (I2C) RTC, with three daemons on a Unix-domain-socket event bus — `event_bus` is an epoll pub/sub broker, `display_manager` blits pre-converted `.bin` frames straight to `/dev/fb0` (and can switch to a clock/calendar view), `music_player` follows GIF changes over TinyALSA and adjusts volume through the CV1800B ADC gain; ships a GIF→`.bin` converter plus notes on the ST7789 framebuffer and DS3231 kernel patches · 0★
- [RetroCoreLabs/nd100x](https://github.com/RetroCoreLabs/nd100x) — a Norsk Data ND-100 minicomputer emulator written in C, with a full terminal, debugger and SINTRAN OS inspection tools; Releases include `nd100x-linux-riscv64.tar.gz` built for RISC-V 64 musl with Milk-V's `host-tools` toolchain and smoke-tested under `qemu-user-static`, targeting the Duo (CV1800B / C906); the RISC-V build leaves the ND-500 secondary CPU off by default because the board is too small for both · 2★
- [Shmeeeh/CS4250-Project](https://github.com/Shmeeeh/CS4250-Project) — a course project, a "mini arcade cabinet": the plan was to run everything on the Duo S, but the board has no HDMI and a high-resolution display plus emulation was too heavy, so the Duo S became the controller encoder board — the Arduino core (`remoteproc0`) polls the ten arcade inputs on the J3 header (`INPUT_PULLUP`, 5 ms debounce) and, whenever the state changes, sends a 3-byte `[0xAA, high, low]` packet over `UART1_TX` (pin 18) to a Raspberry Pi 3, where a Python `uinput` bridge turns it into a virtual gamepad; later the Linux core was also made to emulate a USB gamepad over USB-C, which responded better and became the final path · 0★
- [lspecian/milkv-duo-experimentations](https://github.com/lspecian/milkv-duo-experimentations) — hands-on notes and experiments on the Duo (CV1800B, 64 MB), from a blank SD card to SSH: the std-only Rust Prometheus metrics dashboard `duo-metrics` (CPU temperature, memory, top, room sensor, FreeRTOS, on `:8080`), the Linux ↔ FreeRTOS mailbox tool `duo-mbox`, RVV 0.7.1 vector tests in `duo-vector`, and a tape-drive emulator that treats a microSD card on SPI as tape — the FreeRTOS core is the drive and a Rust host on Linux is the virtual tape library (SIMH `.tap` format, terminal and browser front ends); every Rust tool cross-compiles with `cargo build --release` for `riscv64gc-unknown-linux-musl`; `fip/` holds SDK FreeRTOS patches applied in order with `git am` (the repo ships no vendor `fip.bin`; rebuild it from the public SDK v1.1.4); code MIT · 0★
- [TechnoTUT/dmx-gateway](https://github.com/TechnoTUT/dmx-gateway) — Art-Net → DMX512 gateway prototype for the Duo (CV1800B, 64 MB): `artnet2dmx` takes Art-Net on UDP 6454 and drives a DMX512 line through UART2 (`/dev/ttyS2`) and an LTC485CN8 RS-485 transceiver; the 7 pseudo-terminal tests in `make test` pass, and it has been cross-built for riscv64 and started on a Duo, including the error paths; wiring and BOM are designed against datasheets but not built or tested on hardware, and UART2 pin mux plus real DMX timing remain unverified (the Duo's UART clock cannot hit an exact 250000 baud, see `docs/design.md`) — design plus working software, not a finished product; MIT · 0★
- [weilinfox/a7r5-milkv-duo-bridge](https://github.com/weilinfox/a7r5-milkv-duo-bridge) — offline boot and read-only backup kit for a Sony A7R V on a Duo (CV1800B / Duo 256M): the 40-pin header drives the camera's 15-pin Multi serial port through a 1.8 V level-isolation circuit for BootROM serial RAM injection, and USB Host reaches the camera's side USB-C port (can be rebuilt for the Multi front-row USB 2.0) for 480 Mbps Fastboot; the boot service defaults to read-only, then flushes the page cache and cold re-reads to verify SHA-256 + SHA-512 double hashes into `SHA256SUMS.txt` / `SHA512SUMS.txt`, with blue-LED blink codes for status. Four parts: `uart-boot` (Linux core + exact timing on the C906 RTOS core), `usb-fastboot` (host-side pure-C tool), `camera-payload` (AArch64 bare-metal `fastboot.bin`, about 24.8 KiB) and `system` (Buildroot autostart and one-shot SSH deployment), plus 4,338 host unit assertions; the 32-bit BootROM unlock code is not bundled and must be filled in from the upstream repo; host side MIT, payload GPL-2.0-only · 0★
- [chuckyemsys/duos-eldercare-ai](https://github.com/chuckyemsys/duos-eldercare-ai) — elderly-care sleep radio and Gemini voice companion on the Duo S (Thai/English): on Debian 13 it runs a Flask web UI on :8080 and a systemd service, plays offline MP3s or YouTube audio over Bluetooth A2DP via PulseAudio 17, and has a 30-minute to 6-hour fade-out sleep timer; the README records four traps verified on hardware and their fixes — Debian 13's PipeWire emits RVV 1.0 instructions on the C906 and dies with SIGILL (switch to PulseAudio), AIC8800 debug logs flood the serial port and pin the SBC Bitpool at 2 (quieten it and it returns to 53), journald eats 30% of RAM (cut to about 9 MB), and the built-in mic returns 0 bytes over HFP (use a USB mic); MIT · 0★

**Hardware and enclosures**

- [iyegoroff/milkv-duo-s-case](https://github.com/iyegoroff/milkv-duo-s-case) — parametric 3D-printed case for the Duo S · 12★
- [pauleffect90/MilkVDuoKicad](https://github.com/pauleffect90/MilkVDuoKicad) — KiCad symbols and footprints · 4★
- [Tosainu/milkv-duo-iob](https://github.com/Tosainu/milkv-duo-iob) — IO expansion board design files
- [ambraglow/milkv-pi-template](https://github.com/ambraglow/milkv-pi-template) — KiCad template for a Raspberry Pi Zero HAT-sized board on the Milk-V Duo: Duo symbols and footprints (`MilkV_Duo.kicad_sym` / `MilkV_Duo.pretty`) plus a carrier project laid out to the Pi Zero v1.3 HAT mounting holes · 0★

---

## 11. Gitee projects and Chinese-language tutorials

**Gitee (21)**

- [tinylab/milkv-buildroot](https://gitee.com/tinylab/milkv-buildroot) — Buildroot build project for the TinyLab community images
- [tinylab/duo-buildroot-sdk](https://gitee.com/tinylab/duo-buildroot-sdk) — domestic mirror of the official V1 SDK
- [tinylab/duo-examples](https://gitee.com/tinylab/duo-examples) — domestic mirror of the official examples
- [tinylab/i2c-lsm6dsr](https://gitee.com/tinylab/i2c-lsm6dsr) — I²C LSM6DSR sensor example
- [weilinfox/pinpong-milkv-duo-doc](https://gitee.com/weilinfox/pinpong-milkv-duo-doc) — running pinpong on the Duo · 3★
- [lan-ruixin/duo-buildroot-sdk](https://gitee.com/lan-ruixin/duo-buildroot-sdk) — personally maintained V1 branch with Chinese build notes added
- [lan-ruixin/milkv-duo-rtl8723du](https://gitee.com/lan-ruixin/milkv-duo-rtl8723du) — RTL8723DU WiFi/Bluetooth support
- [qhw136/milkv_duo_sdk](https://gitee.com/qhw136/milkv_duo_sdk) — enhanced SDK with LCD/touch/WiFi/Bluetooth added
- [zhidao101/Milkv_duo_Ubuntu_image](https://gitee.com/zhidao101/Milkv_duo_Ubuntu_image) — Ubuntu 22.04 images for the 256M and 512MB variants
- [tiberium/duosdk2yocto](https://gitee.com/tiberium/duosdk2yocto) — turns the SDK into a Yocto build
- [tiberium/meta-milkv-duo-sdk](https://gitee.com/tiberium/meta-milkv-duo-sdk) — the matching meta layer
- [fixxer2020/duo-multimedia-examples](https://gitee.com/fixxer2020/duo-multimedia-examples) — mirror of the multimedia examples
- [dongshan-community/DongShanPiExtboard](https://gitee.com/dongshan-community/DongShanPiExtboard) — mini-ITX expansion board for the Duo 256M
- [linux-proj/Milkv-duo_Cross_Compile_software](https://gitee.com/linux-proj/Milkv-duo_Cross_Compile_software) — prebuilt cross-compilation dependency packages
- [atari/opencv-mobile](https://gitee.com/atari/opencv-mobile) — opencv-mobile sync repository (riscv64-musl, hardware JPEG decoding, MIPI CSI) · 5★
- [unicornx/riscv-operating-system-mooc](https://gitee.com/unicornx/riscv-operating-system-mooc) — RVOS course code (already ported to the Duo) · 541★
- [openeuler/UniProton](https://gitee.com/openeuler/UniProton) — includes big/little-core examples in `demos/milkv-duo` · 73★ (repository has moved to AtomGit)
- [k0059/duo-buildroot-sdk-v2](https://gitee.com/k0059/duo-buildroot-sdk-v2) — sg200x-evb branch of SDK V2
- [xju_kjc/duo-buildroot-sdk](https://gitee.com/xju_kjc/duo-buildroot-sdk) — complete mirror of the V1 SDK (Chinese/Japanese/English README)
- [jinghang/hos](https://gitee.com/jinghang/hos) — HOS: a minimal bare-metal system for the Duo 256M (SG2002) that reuses the SDK's FSBL/OpenSBI/U-Boot, with U-Boot loading an S-mode kernel to `0x80200000` via FIT and the kernel printing `Hello Hos` on the UART. It ships an ST7789V (240×320, SPI2) polling driver and a 16×32 bitmap font, and the docs describe JTAG debugging (GP0~GP3 muxed to 4-wire JTAG, used with CKLink + T-Head DebugServer) plus updating `boot.sd` through U-Boot `fatload`; the toolchain is a trimmed [host-tools](https://gitee.com/jinghang/host-tools)
- [adrian-tobar/duos-buildroot-arm](https://gitee.com/adrian-tobar/duos-buildroot-arm) — SDK V2 branch `ap_img` for the Duo S: drops multimedia/Bluetooth modules and extra user tools to shrink the image, configures IPv6 and udhcpc, then adds hostapd/dnsmasq configs and an `S99zz-ap-network` init script to produce a Wi-Fi AP image directly; the repo says it builds on ARM hosts

**Chinese-language tutorials and articles (23)**

- Cnblogs [milkv-duo 启动流程分析：手动构建 fip.bin [1/2]](https://www.cnblogs.com/maomaotou-thu/p/17765721.html) · [2/2](https://www.cnblogs.com/maomaotou-thu/p/17766024.html) · [手动构建 boot.sd](https://www.cnblogs.com/maomaotou-thu/p/17767315.html) — essential reading if you want to understand the boot chain
- Cnblogs [Milk-V Duo S 使用报告](https://www.cnblogs.com/BiaoZyx/p/18956632) — from unboxing to trying the peripherals, pitfalls included
- Cnblogs [大作业：milkv-duo 小车设计工作日志](https://www.cnblogs.com/Cybersites/p/18859275)
- Cnblogs [小核引导 RTOS —— RISC-V C906](https://www.cnblogs.com/gaoyang3513/articles/18854508)
- Cnblogs [集成构建流程之根文件系统 Buildroot](https://www.cnblogs.com/gaoyang3513/p/18854502) · [网络升级固件](https://www.cnblogs.com/gaoyang3513/p/18854509) · [以太网使用与配置](https://www.cnblogs.com/gaoyang3513/p/18854518) · [Docker 开发环境搭建](https://www.cnblogs.com/gaoyang3513/p/18854511)
- Cnblogs [milkv duo 256M 使用 Debian 系统](https://www.cnblogs.com/GrootStudy/p/18225934)
- Cnblogs [milkV-duo 的 Linux 开发环境搭建](https://www.cnblogs.com/yzh0526/p/18098794)
- Cnblogs [milk-v duo 开机引导进入 rust 程序](https://www.cnblogs.com/longxiangam/p/19640491)
- Juejin [milkv-duo 开发环境搭建 & 烧录](https://juejin.cn/post/7269416466314821668) · [打包 SDK 时遇到的问题及解决](https://juejin.cn/post/7269417409370505235) · [小奶板点灯 & sensor bring up](https://juejin.cn/post/7269644295588659261) · [image burn](https://juejin.cn/post/7269424598260334648) · [milkv 256duo 初品](https://juejin.cn/post/7355829021311238182) · [Turning the Duo S into a Wi-Fi AP](https://juejin.cn/post/7712110170349027391)
- Bilibili articles [Milk-v Duo：35 块带 TPU 1GHz 的 Linux 开发板](https://www.bilibili.com/read/cv24253633) · [Linux 与 RTOS 双核开发实践](https://www.bilibili.com/read/cv27449966) · [Duo S 部署 PicoClaw 完整教程](https://www.bilibili.com/read/cv46804507) · [Ubuntu 20.04 详细编译环境搭建指南](https://www.bilibili.com/read/cv24743710)

> **CSDN and Zhihu are still missing**: on this machine's network both sites return 521 / 403 (direct browser visits are blocked as well), so a link cannot pass the check that the page really exists, and unverified links are therefore not included. The RT-Thread Q&A community `club.rt-thread.org` is likewise blocked by a WAF. They will be added once they can be reached directly.

---

## 12. How this index is maintained

- An incremental full-web scan runs automatically once a day at 14:00 (official releases, new documentation pages, new videos, new repositories), and any change is committed as an update
- Only links that **open** are included; every update runs a full link check, and dead links are dropped or replaced with a new address
- Videos must actually use the Duo family; projects must genuinely support these boards in the repository (not just mention them in passing)
- Inclusion is not endorsement. Please judge the safety, licensing, and maintenance status of third-party images and projects yourself
- If you find a missing resource, an issue or PR is welcome; when you send a PR, put it in the existing section and note the applicable board (Duo / Duo 256M / Duo S)

[Back to the language index](README.md)
