# Milk-V Duo 系列资源总汇（Duo · Duo 256M · Duo S）

Milk-V Duo 系列所有能找到的资源，尽量都收在这一页：官方文档与数据手册、可直接下载的镜像、SDK 与工具链、GitHub 与 Gitee 上的开源项目，以及 B 站和 YouTube 上真的用了这块板子的视频。

这一页不复制、不镜像任何固件和文档本体，只给出处和维护者。**社区镜像与项目未经 Milk-V 测试或背书**，烧录前请自己核对板型、SoC、内存、存储介质与发行说明。

> **先确认你手里是哪块板。** 三代产品并不是同一个东西：Duo 用 CV1800B（64 MB 内存），Duo 256M 用 SG2002（256 MB，多一个 Cortex-A53），Duo S 用 SG2000（512 MB，可选 Wi-Fi 6 / BT5 与可选 eMMC）。**原版 Duo 已被官方标记为停产（EOL）**，新项目建议直接上 256M 或 Duo S。

---

## 1. 板型与变体

| 型号 | SoC | 内存 | 存储 | 无线 | 以太网 | TPU | 状态 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Duo** | CVITEK CV1800B | 64 MB | microSD 或板载 SD NAND | 无 | 100M（PHY） | 0.5 TOPS@INT8 | 停产 EOL |
| **Duo 256M** | SG2002 | 256 MB | microSD 或板载 SD NAND | 无 | 100M（PHY） | 1.0 TOPS@INT8 | 在售 |
| **Duo S** | SG2000 | 512 MB | microSD + 板上 eMMC 位 | **可选** Wi-Fi 6 / BT5 | 100M（RJ45，支持 PoE HAT） | 0.5 TOPS@INT8 | 在售 |
| **Duo Module 01**（核心板 + 评估板） | SG2000 | 512 MB | 8 GB eMMC 板载 | Wi-Fi 6 / BT5.4 板载 | 2× 100M | 0.5 TOPS@INT8 | 在售 |

**Duo S 的四种组合**：eMMC 焊不焊 × Wi-Fi 模块焊不焊，共四种 SKU。买的时候看清楚商品页写的是哪一种。

镜像**只按启动介质区分**（`-sd` / `-emmc`），不按 Wi-Fi 区分 —— 官方 v2.0.2 的七个资产里没有任何带 wifi 字样的镜像（见下表）。所以：

- 有 / 无 Wi-Fi 的 Duo S 刷同一份镜像，无线功能靠的是板上有没有那颗模块
- 有 eMMC 的板子既可以刷 `-sd` 从 TF 卡启动，也可以刷 `-emmc` 烧到板载存储
- **没有** eMMC 的板子只能走 TF 卡

---

## 2. 购买渠道

淘宝「苦芽企业店」在售以下三款（商品页需登录淘宝才能看到详情，链接本身实测返回 200）：

- **Milk-V Duo 256M**（SG2002，256 MB，无 Wi-Fi）：https://item.taobao.com/item.htm?id=842972320584&skuId=5661357677549
- **Milk-V Duo S 基础版**（SG2000，512 MB，无 Wi-Fi、无 eMMC）：https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544644
- **Milk-V Duo S Wi-Fi 版**（SG2000，512 MB，带 Wi-Fi 6 / BT，无 eMMC）：https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544645

Duo S 那两个是**同一个商品的两个 SKU**（`id` 相同、`skuId` 不同），下单时看清 SKU 名称里有没有 Wi-Fi；两款都没有 eMMC，要板载存储得另找带 eMMC 的版本。原版 Duo（CV1800B）已停产，不放购买链接。

这是全页唯一带商业性质的部分，其余内容只指向上游出处。

---

## 3. 官方文档、数据手册与硬件资料

**文档站：挨页索引**

- 起点：[Duo 系列概览与规格对比](https://milkv.io/docs/duo/overview)（四款产品完整规格表，也是 EOL 声明的出处） · [文档站首页](https://milkv.io/docs/duo/getting-started)
- 各板指南：[Duo](https://milkv.io/docs/duo/getting-started/duo) · [Duo 256M](https://milkv.io/docs/duo/getting-started/duo256m) · [Duo S](https://milkv.io/docs/duo/getting-started/duos) · [Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- 上电与烧录：[启动系统](https://milkv.io/docs/duo/getting-started/boot) · [首次连接与 USB 网络](https://milkv.io/docs/duo/getting-started/setup) · [镜像下载总表](https://milkv.io/docs/duo/getting-started/download) · [Buildroot SDK 构建](https://milkv.io/docs/duo/getting-started/buildroot-sdk) · [Windows RNDIS 驱动安装](https://milkv.io/docs/duo/getting-started/windows-rndis-dirver)
- 双核与低层：[辅助核 8051 开发](https://milkv.io/docs/duo/getting-started/8051core) · [RTOS 小核开发](https://milkv.io/docs/duo/getting-started/rtoscore) · [Arduino 支持](https://milkv.io/docs/duo/getting-started/arduino) · [低层开发](https://milkv.io/docs/duo/low-level-dev)（[MIPI DSI](https://milkv.io/docs/duo/low-level-dev/mipi-dsi)）
- 应用开发：[总览](https://milkv.io/docs/duo/application-development) · [GPIO sysfs](https://milkv.io/docs/duo/application-development/gpio-sysfs) · [引脚复用](https://milkv.io/docs/duo/application-development/pinmux) · [wiringX](https://milkv.io/docs/duo/application-development/wiringx) · [pinpong](https://milkv.io/docs/duo/application-development/pinpong) · [多媒体框架](https://milkv.io/docs/duo/application-development/multimedia)
- 摄像头：[USB 摄像头](https://milkv.io/docs/duo/camera/usb) · [GC2083 传感器](https://milkv.io/docs/duo/camera/gc2083) · [ISP tuning](https://milkv.io/docs/duo/camera/tuning)
- TPU 与 TDL：[TPU 简介](https://milkv.io/docs/duo/application-development/tpu/tpu-introduction) · [TDL SDK 简介](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-introduction) · YOLO：[v5](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov5) · [v8](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov8) · [v11](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo11) · [v12](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo12) · [人脸检测](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-face-detection) · [行人检测](https://milkv.io/docs/duo/application-development/tdl-sdk/pedestrian-detection) · [人宠检测](https://milkv.io/docs/duo/application-development/tdl-sdk/yolov8-person-pets-detection)
- TPU 模型实测（按官方步骤配好 Docker 环境）：[Docker 环境](https://milkv.io/docs/duo/application-development/tpu/tpu-docker) · [ResNet18](https://milkv.io/docs/duo/application-development/tpu/tpu-resnet18) · [MobileNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-mobilenetv2) · [GoogleNet](https://milkv.io/docs/duo/application-development/tpu/tpu-googlenet) · [DenseNet](https://milkv.io/docs/duo/application-development/tpu/tpu-densenet) · [SqueezeNet](https://milkv.io/docs/duo/application-development/tpu/tpu-squeezenet) · [ShuffleNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-shufflenetv2) · [YOLOv5](https://milkv.io/docs/duo/application-development/tpu/tpu-yolov5) —— TPU 章节自己注明：正式开发请改用 TDL SDK
- IO 扩展板：[IO Board 总览](https://milkv.io/docs/duo/io-board) · [Duo S PoE HAT](https://milkv.io/docs/duo/io-board/duos-poe-hat) · [USB 以太网 IO 板](https://milkv.io/docs/duo/io-board/usb-ethernet-iob)
- 配件接入（官方 Accessories 文档，均以 Duo S 为例）：[Pico-8SEG-LED 数码管](https://milkv.io/docs/duo/Accessories/Pico-8SEG-LED) · [Pico-ePaper-2.13 墨水屏](https://milkv.io/docs/duo/Accessories/Pico-ePaper-2.13) · [TFT-ST7789 屏](https://milkv.io/docs/duo/Accessories/ST7789)
- [DF9GMS 180° 微型舵机](https://milkv.io/docs/duo/Accessories/df9gms180) · [DHT22 温湿度传感器](https://milkv.io/docs/duo/Accessories/dht22)
- 官方整理的资源与生态进展：[有用资源总表](https://milkv.io/docs/duo/useful-resources) · [主线内核支持状态](https://milkv.io/docs/duo/resources/mainline) · [上游支持现状](https://milkv.io/docs/duo/resources/upstream-status) · [MMF 多媒体框架](https://milkv.io/docs/duo/resources/mmf) · [OpenCV Mobile](https://milkv.io/docs/duo/resources/opencv-mobile) · [SPILVGL](https://milkv.io/docs/duo/resources/spilvgl) · [Visuino](https://milkv.io/docs/duo/resources/visuino) · [xyzdims 笔记](https://milkv.io/docs/duo/resources/xyzdims)
- [文档站源码](https://github.com/milk-v/milkv.io) —— 文档有错或想补翻译，往这里提 PR

**产品页**

- [Duo（系列页）](https://milkv.io/duo) · [Duo S](https://milkv.io/duo-s) · [Duo Module 01](https://milkv.io/duo-module-01)
- Duo 256M 没有独立的商品页，规格见系列页与[文档](https://milkv.io/docs/duo/getting-started/duo256m)

**硬件文件与芯片手册**

- [duo-files](https://github.com/milkv-duo/duo-files) —— 官方板级文件总库：原理图、数据手册、机械图、丝印
- 原理图：[Duo](https://github.com/milkv-duo/duo-files/blob/main/duo/hardware/duo-schematic-v1.2.pdf) · [Duo 256M](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/hardware/duo-256m-v1.01-schematic.pdf) · [Duo S](https://github.com/milkv-duo/duo-files/blob/main/duo-s/hardware/duo_s_SCH_v1.1.pdf)
- 数据手册：[CV1800B/CV1801B 英文](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-en.pdf)（[中文](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-zh.pdf)） · [SG2002 中文](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/datasheet/SG2002_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 中文](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 TRM 英文](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_TRM_V1.0-alpha.pdf)
- [Sophgo 文档发布页](https://github.com/sophgo/sophgo-doc/releases) —— 上游芯片文档的正式出口

---

## 4. 官方镜像与烧录

官方镜像全部基于 Buildroot，分 V1 / V2 两条线。**64 MB 的 Duo 建议用 V1**（V2 的 AI 示例在 64 MB 上跑不动）；Duo 256M 与 Duo S 用 V2。

### V2（推荐给 Duo 256M / Duo S）· [v2.0.2，2026-12-25](https://github.com/milkv-duo/duo-buildroot-sdk-v2/releases)

| 资产文件 | 板型 | 启动介质 | C 库 / 架构 |
| --- | --- | --- | --- |
| `milkv-duo-musl-riscv64-sd_v2.0.2.img.zip` | Duo | TF 卡 | musl / riscv64 |
| `milkv-duo256m-musl-riscv64-sd_v2.0.2.img.zip` | Duo 256M | TF 卡 | musl / riscv64 |
| `milkv-duo256m-glibc-arm64-sd_v2.0.2.img.zip` | Duo 256M | TF 卡 | glibc / arm64（走 A53） |
| `milkv-duos-musl-riscv64-sd_v2.0.2.img.zip` | Duo S | TF 卡 | musl / riscv64 |
| `milkv-duos-glibc-arm64-sd_v2.0.2.img.zip` | Duo S | TF 卡 | glibc / arm64（走 A53） |
| `milkv-duos-musl-riscv64-emmc_v2.0.2.zip` | Duo S（需 eMMC） | 板载 eMMC | musl / riscv64 |
| `milkv-duos-glibc-arm64-emmc_v2.0.2.zip` | Duo S（需 eMMC） | 板载 eMMC | glibc / arm64 |

v2.0.2（2026-12-25）的七个资产与 v2.0.1 一一对应，只是文件名里的版本号换成了 `v2.0.2`；官方 release notes 的 Change log 与 Known Issues 两节仍只有占位符 `...`。

### V1 · [v1.1.4，2024-11-22](https://github.com/milkv-duo/duo-buildroot-sdk/releases)

| 资产文件 | 板型 | 启动介质 |
| --- | --- | --- |
| `milkv-duo-sd-v1.1.4.img.zip` | Duo | TF 卡 |
| `milkv-duo256m-sd-v1.1.4.img.zip` | Duo 256M | TF 卡 |
| `milkv-duos-sd-v1.1.4.img.zip` | Duo S | TF 卡 |
| `milkv-duos-emmc-v1.1.4.zip` | Duo S（需 eMMC） | 板载 eMMC |
| `arduino-milkv-duo-sd-v1.1.4.img.zip` 等 4 个 | 三款板 | 同名规则，Arduino 预置镜像 |

### 烧录要点

- TF 卡镜像：解压后用 balenaEtcher / `dd` 写入，插卡上电即可；**默认开 ssh、默认开 USB-NCM 网卡，root 密码 `milkv`**
- eMMC 镜像：**不是** TF 卡镜像的写法。Duo S 要按住 Recovery 键、用 Type-C 数据线连电脑，再用 CVITEK 的 `usb_dl.exe`（Windows）或 `CviBurn` 工具从 USB 烧写；烧前务必拔掉 TF 卡
- Duo S 有 **ARM / RISC-V 启动切换开关**，固件与开关不一致时起不来；串口日志首字符 `C` 是从 RISC-V 启动、`B` 是从 ARM 启动
- Duo S 的 Type-C（USB-NCM）与 Type-A（USB HOST）**不能同时用**，靠 `/mnt/system/usb.sh` 软链接切换

---

## 5. 第三方镜像（社区维护，按板型分）

官方下载页有一份[第三方镜像表](https://milkv.io/docs/duo/getting-started/download)，这里按板型摊平，方便直接点。

### Duo（CV1800B，64 MB）

- [Fedora 41 镜像站](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo/images/latest/) —— Fedora-V Force 维护，跟着上游滚动
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) —— 镜像构建脚本，也能编 Duo 256M 的
- [Debian / Ubuntu 镜像构建器](https://github.com/logicethos/Milk-V_Duo_Linux2SD) —— 自己出镜像用这个
- [Debian 13（trixie，64MB 专用，TechnoTUT 版）](https://github.com/TechnoTUT/milkv-duo-debian) —— 出卡脚本与预构建镜像：v0.2.0（2026-12-14）起默认主线 Linux 6.12 LTS（开机约 20MB 占用、33MB 可用），ION 归零，USB-C 作 NCM 网卡；`KERNEL=vendor ./build.sh` 可切厂商 5.10 版，相机与 TPU 不可用
- [Arch Linux](https://community.milkv.io/t/arch-linux-on-milkv-duo-milkv-duo-arch-linux/329) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1) · [Debian 全量镜像](https://community.milkv.io/t/milkv-duo-duo-debian-full-7z-519m-download/862)
- [OpenWrt / VizOS](https://github.com/Pillar1989/VizOS) · [Zephyr（辅助核）](https://github.com/kinsamanka/milkv-zephyros) · [Yocto 层](https://github.com/kinsamanka/meta-milkv)
- [RT-Thread cvitek BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/cvitek)（[RISC-V RT-Thread 编程指南](https://riscv-rtthread-programming-manual.readthedocs.io/zh-cn/latest/)） · [ThreadX 移植](https://github.com/saicogn/ThreadX-to-RISC-V64)

### Duo 256M（SG2002）

- [Fedora 41 镜像站](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo256M/images/latest/)
- [Debian（Fishwaldo / sophgo-sg200x-debian）](https://github.com/Fishwaldo/sophgo-sg200x-debian/releases/tag/v1.4.0) —— 最新 v1.4.0（2024-06-01），新增 Duo S eMMC 支持
- [Debian sid（scpcom / sophgo-sg200x-debian）](https://github.com/scpcom/sophgo-sg200x-debian/releases) —— 同时覆盖 Duo 256M 与 Duo S（SD 卡与 eMMC 镜像），当前 v1.9.36（2026-12-30）：内核未动，目标镜像预装包新增 openssh-client，BSP 升到 adca27c；v1.9.35（2026-12-28）：内核未动，sg200x 的 apt 源补上 updates 仓、apt autoremove 后再装一遍依赖库避免被误删、没有 qemu-*-static 时也能用 qemu-user-binfmt 构建，board-support 的 python3 版本更新，ttyd 补上 cmake_minimum_required 3.6 的补丁、tinyalsa 改用 SDK 工具链交叉编译，新增 python3-zipp addon，BSP 升到 52960e7，发行版列表新增 forky；v1.9.34（2026-12-21）：内核未动，ustreamer 升到 70aad35，ttyd addon 改为仅在启用时构建，nanokvmpro 的 maixcam2-python3 与 nodesource-npm 只在 jammy / noble 上安装；v1.9.33（2026-12-20）：内核未动，python3 addon 补上 python3-installer，ax620e 家族（MaixCAM2 / NanoKVM Pro）的 BSP 升到 35562d8；v1.9.32（2026-12-19）：内核未动，PiKVM 的 kvmd 升到 v4.234、ustreamer 升到 v6.67，BSP 版本 1.0.90，并新增 nanokvm-pro 的 kvmd 变体；v1.9.31（2026-12-15）更新 nanokvm-pro 1.2.16、ustreamer、maixcam2 等 addon；v1.9.30（2026-12-04）把 5.10 内核的 git ref 升到 a5ca71a，v1.9.29（2026-12-04）起新增 6.6 / 6.18 可选内核，并在 Duo 256M、Duo S 与 LicheeRV Nano 三个板型启用 RISC-V V 扩展
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) · [Arch Linux](https://community.milkv.io/t/debian-arch-linux-on-milkv-duo-256m-milkv-duo-256m-debian-arch-linux/1110) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1)

### Duo S（SG2000）

- [Fedora 41 镜像站](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/DuoS/images/latest/) —— 默认账号 `root` / 密码 `riscv`
- [Debian（scpcom）](https://github.com/scpcom/sophgo-sg200x-debian/releases) —— `root`/`rv` 与 `debian`/`rv` 两套账号；当前 v1.9.36（2026-12-30）
- [Debian 13（CorBian）](https://github.com/corcor-org/CorBian) —— Duo S 专用，Debian 13（Trixie）riscv64，内核 7.3.10 上大核 Linux 与小核 C906L RTOS 双核并行；带 GPG 签名 APT 源、`corbian-doctor` / `corbian-update`（升级前备份、包级回滚）与 `corbian-boot-config`；最新 v0.3.1（2027-01-01）：修掉 v0.3.0 镜像 root 账号被锁的问题（初始账号 root、密码 corcor，首次登录强制改密），默认启用 AIC8800 蓝牙（bluez 5.82 + `corbian-btattach` 服务），`corbian-c906l` 0.1.3 改用 `/run/corbian-c906l` 锁路径，APT 源 2027-01-01 起在 corbian.corcor.org/apt 上线；SD 镜像 `CorBian-DuoS-riscv64-sd.img.xz`、eMMC USB 刷写包与 `SHA256SUMS`
- [NuttX（lupyuen）](https://github.com/lupyuen/nuttx-sg2000/releases) —— 在 Duo S 上跑 NuttX 的现成镜像
- [Armbian](https://www.armbian.com/milkv-duos-arm/) · [RISC-V 版](https://www.armbian.com/milkv-duos-riscv/) —— 2026-11-25 的 26.11.3 起从社区支持（CSC）升为官方 Standard：ARM 与 RISC-V 两套镜像，edge 内核 7.3.6，Ubuntu 26.04 / Debian 13 Minimal

---

## 6. SDK、工具链与示例

- SDK 源码：[Buildroot SDK V1](https://github.com/milkv-duo/duo-buildroot-sdk) · [Buildroot SDK V2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) · [主机侧工具链](https://github.com/milkv-duo/host-tools)
- [duo-examples](https://github.com/milkv-duo/duo-examples) —— 官方 C/C++ 示例： [GPIO 闪灯](https://github.com/milkv-duo/duo-examples/tree/main/blink) · [I²C](https://github.com/milkv-duo/duo-examples/tree/main/i2c) · [SPI](https://github.com/milkv-duo/duo-examples/tree/main/spi) · [外设驱动操作指南（PDF）](https://github.com/milkv-duo/duo-examples/blob/main/adc/PeripheralDriverOperationGuide_en.pdf)
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux)（引脚复用） · [duo-wiringx](https://github.com/milkv-duo/duo-wiringx)（wiringX 移植） · [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo)（LVGL framebuffer） · [duo-accessories](https://github.com/milkv-duo/accessories)（官方配件）
- Arduino：[已归档的官方核心库](https://github.com/milkv-duo/duo-arduino)（仓库已指向 [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)） · [Duo Arduino 示例](https://github.com/milkv-duo/duo-arduino-examples)
- SoC 侧工具：[CV180X TPU SDK](https://github.com/milkv-duo/tpu-sdk-cv180x) · [SG200X TPU SDK](https://github.com/milkv-duo/tpu-sdk-sg200x) · [TPU-MLIR 模型转换](https://github.com/milkv-duo/tpu-mlir)
- TDL（深度学习示例）：[CV180X / Duo](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) · [SG200X / Duo 256M & Duo S](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) · [SDK V2 版 TDL 示例](https://github.com/milkv-duo/duo-tdl-examples) · [YOLO 部署](https://github.com/milkv-duo/duo-yolo-deployment)
- 多媒体：[duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples)

---

## 7. 官方组织、社区与交流

- [milkv-duo GitHub 组织](https://github.com/milkv-duo) —— 官方 SDK、示例、硬件文件都在这里
- [Milk-V 社区 Duo 分类](https://community.milkv.io/c/duo/5) —— 提问与经验贴的主场
- [Duo Module 01 评估板文档](https://milkv.io/docs/duo/getting-started/duo-module-01)
- 原 `forum.sophgo.com` 已不可访问（2026-10 实测连接失败），芯片侧资料改从 [sophgo-doc](https://github.com/sophgo/sophgo-doc/releases) 取

---

## 8. 视频：哔哩哔哩（73 支）

全部逐条核过页面存在（HTTP 200）且标题/简介确实指向 Duo 系列；播放量是各条目收录当日的快照（早期条目为 2026-10-31），只作热度参考。个别条目作者没写板卡型号，已在条目内注明。

**东东老师系列（eastdong）—— 最适合从零开始**

- 《零压力上手 RISC-V：东东老师带你玩转 milk-v duo》01. RVOS on Duo — [BV1vm421E7R6](https://www.bilibili.com/video/BV1vm421E7R6/) · 9578
- 02. RT-Thread on Duo — [BV1ym411z7Qo](https://www.bilibili.com/video/BV1ym411z7Qo/) · 3558
- 04. Camera 和 YOLOv5 图像识别 — [BV1mt421A7tL](https://www.bilibili.com/video/BV1mt421A7tL/) · 2972
- 05. TPU 使用 — [BV1Wi421Q7b4](https://www.bilibili.com/video/BV1Wi421Q7b4/) · 2171
- 06. 完结（补讲 Duo 256M 的新变化）— [BV1Fx4y1W7x9](https://www.bilibili.com/video/BV1Fx4y1W7x9/) · 2212

**苦芽科技 —— Duo S 官方课程的完整链路**

- 00. 认识 Milk-V Duo S — [BV1PNDoYeEpT](https://www.bilibili.com/video/BV1PNDoYeEpT/) · 2307
- 01. Windows 下安装及启动 — [BV1u3DYYGES7](https://www.bilibili.com/video/BV1u3DYYGES7/) · 376
- macOS 下安装及启动 — [BV1U5qqYUEAm](https://www.bilibili.com/video/BV1U5qqYUEAm/) · 233
- 02. SPI 演示 — [BV1vYqHYnE8G](https://www.bilibili.com/video/BV1vYqHYnE8G/) · 186

**入门与评测**

- 35 块带 TPU、1GHz 的 Linux 开发板，还玩啥树莓派（科学中国）— [BV19h4y1t7Ct](https://www.bilibili.com/video/BV19h4y1t7Ct/) · 1.9 万
- 镜像烧写教程：带 TPU 的 RISC-V Linux 板（斑梨电子）— [BV1uM4y1n763](https://www.bilibili.com/video/BV1uM4y1n763/) · 9098
- 能跑轻量 AI 的最便宜 RISC-V Linux 开发板？Duo 64M（捡个肥仔上战场）— [BV11w411j71u](https://www.bilibili.com/video/BV11w411j71u/) · 9365
- RISC-V 峰会现场 Duo 开箱（半导体都市隶人 Ayla）— [BV1oh4y1K724](https://www.bilibili.com/video/BV1oh4y1K724/) · 8415
- 野生的开发板性能再强又有何用，软件适配稀烂：Duo 256M 尝试 Arduino 彻底失败（沈洁 Eacc）— [BV1sZZHYdEPP](https://www.bilibili.com/video/BV1sZZHYdEPP/) · 8026 ← **负面评测，值得看**
- 35 元的 milkv-duo Linux 单片机还要啥自行车（开源社区的二掌柜）— [BV1tM4y1Y7kh](https://www.bilibili.com/video/BV1tM4y1Y7kh/) · 2792
- 学习 RISC-V 能跑 Debian & Linux 的最便宜开发板之一（蘭雅 sRGB）— [BV1XQ4y1E7Tj](https://www.bilibili.com/video/BV1XQ4y1E7Tj/) · 3054
- 好玩！RISC-V duo256M 开发板测玩（蘭雅 sRGB）— [BV1Zw411V7bK](https://www.bilibili.com/video/BV1Zw411V7bK/) · 2257
- 麻雀虽小五脏俱全：超高性价比开发板 Milk-V Duo S（qinyunti）— [BV1hyKmzJEw5](https://www.bilibili.com/video/BV1hyKmzJEw5/) · 664
- 刷机教程：Milk-V Duo S 512MB（斑梨电子）— [BV1ez421z7r2](https://www.bilibili.com/video/BV1ez421z7r2/) · 938

**环境搭建与烧录**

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

**外设、显示与双核**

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

**系统移植**

- 在 Duo 上运行 ThreadX（谁说现在是冬天呢）— [BV1yi421C7SK](https://www.bilibili.com/video/BV1yi421C7SK/) · 419
- 在小核上运行 Zephyr OS（谁说现在是冬天呢）— [BV1uK421Y7x9](https://www.bilibili.com/video/BV1uK421Y7x9/) · 435
- 在 Duo 256M 上运行 Arch Linux（谁说现在是冬天呢）— [BV1j8yyYTEp2](https://www.bilibili.com/video/BV1j8yyYTEp2/) · 1274
- 在 Duo S 上启动 NuttX（悲伤的黑山羊）— [BV1RMUeYjELe](https://www.bilibili.com/video/BV1RMUeYjELe/) · 75
- 罗君：Duo 的 UniProton 适配（PLCT 内部报告）（lazyparser）— [BV1RD421G773](https://www.bilibili.com/video/BV1RD421G773/) · 903
- Duo S 启动！（谁说现在是冬天呢）— [BV1Bm421N72y](https://www.bilibili.com/video/BV1Bm421N72y/) · 564
- 使用 Wi-Fi 连接 Duo S（谁说现在是冬天呢）— [BV11r421T7Sk](https://www.bilibili.com/video/BV11r421T7Sk/) · 318
- 在 Duo S 上部署 Caddy 服务器（谁说现在是冬天呢）— [BV1poBzYQEoC](https://www.bilibili.com/video/BV1poBzYQEoC/) · 214
- Duo 256M 部署相册文件管理器和博客笔记（蘭雅 sRGB）— [BV1cC4y1e7uk](https://www.bilibili.com/video/BV1cC4y1e7uk/) · 1455
- GameOS 开发日常：自制系统上跑 Doom、用「小电视」按 BV 号播放 B 站视频（我的大可乐呢；作者未标板卡型号）— [BV1iZx46BEV7](https://www.bilibili.com/video/BV1iZx46BEV7/) · 38
- 【Milk-V Duo】Milk-V Duo u-boot 支持 tftp 下载 kernel（谁说现在是冬天呢）— [BV1SWHGehE4c](https://www.bilibili.com/video/BV1SWHGehE4c/) · 146
- 【Milk-V Duo】创建自定义 BL33 镜像并引导 RISC-V 操作系统（谁说现在是冬天呢）— [BV1umbweDEnK](https://www.bilibili.com/video/BV1umbweDEnK/) · 228
- 【Milk-V Duo】为 Duo256M 编写一个最简单的内核模块（驱动）（谁说现在是冬天呢）— [BV1kPW7eqEGu](https://www.bilibili.com/video/BV1kPW7eqEGu/) · 546
- 【Milk-V Duo】在 Duo 上运行 OpenWrt 系统（谁说现在是冬天呢）— [BV1z9YRecEVk](https://www.bilibili.com/video/BV1z9YRecEVk/) · 329
- milkv-duo 支持的 simple_http_server_python 简单文件服务器（蘭雅 sRGB）— [BV1KF411r7no](https://www.bilibili.com/video/BV1KF411r7no/) · 608

**AI / 视觉**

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

## 9. 视频：YouTube（54 支）

国外站点，走代理才能打开；同样逐条核过页面存在且内容真的涉及 Duo。

**评测与上手**

- Platima Tinkers — Testing out the Milk-V Duo: the new $9 RISC-V eSBC that runs Linux — [YqUtGk0DHbQ](https://www.youtube.com/watch?v=YqUtGk0DHbQ) · Duo
- Platima Tinkers — Duo 256M: the SBC stick that can dual boot RISC-V and ARM — [wmmTYOXtESg](https://www.youtube.com/watch?v=wmmTYOXtESg) · Duo 256M
- Platima Tinkers — Duo 256 running Arduino code and Linux at the same time — [QOdZkn0MmYk](https://www.youtube.com/watch?v=QOdZkn0MmYk) · Duo 256M
- Platima Tinkers — Duo S: dual boot RISC-V or ARM, dual camera, Wi-Fi and RTOS — [k98xevAmmp8](https://www.youtube.com/watch?v=k98xevAmmp8) · Duo S
- Platima Tinkers — This $9 board solves the Duo's biggest problem (camera options) — [KivoIjkQZVY](https://www.youtube.com/watch?v=KivoIjkQZVY) · Duo
- Platima Tinkers — SBC showdown: Milk-V Duo vs Luckfox Pico — [0R1MH5Gcmmo](https://www.youtube.com/watch?v=0R1MH5Gcmmo) · Duo
- Andreas Spiess — (485) $8 MilkV Duo: Arduino on one core and Linux on the other — [SeExddxWdNs](https://www.youtube.com/watch?v=SeExddxWdNs) · Duo
- Biblioman09 — Review Milk-V Duo S — [GiNb60_oEDk](https://www.youtube.com/watch?v=GiNb60_oEDk) · Duo S
- Biblioman09 — Review Milk-V Duo — [4pejiKvLW_U](https://www.youtube.com/watch?v=4pejiKvLW_U) · Duo
- Simon Vannarath — Duo S（WiFi/SD 版）快速开箱与测试 — [vG5xVpvK2bI](https://www.youtube.com/watch?v=vG5xVpvK2bI) · Duo S
- Technically Unsure — Unleashing the $10 tech revolution: Duo S rocks the Linux world — [rby8a_DsSYc](https://www.youtube.com/watch?v=rby8a_DsSYc) · Duo S
- StableCore PC — Duo 256M: a RISC-V mini SBC — [c5FCJgvBkN8](https://www.youtube.com/watch?v=c5FCJgvBkN8) · Duo 256M
- Hotel Foxtrot Tango Echo — Extremely small Linux computer, 1 GHz Duo 256M — [2MMSqUrZ0kk](https://www.youtube.com/watch?v=2MMSqUrZ0kk) · Duo 256M
- Platima Tinkers — Duo Module 01 EvalBoard (briefly): RISC-V + ARM + 8051, 8GB eMMC on-board, dual LAN, Wi-Fi 6 — [klMoXcsrh20](https://www.youtube.com/watch?v=klMoXcsrh20) · Duo Module 01
- Anh cốt đơ Review — 越南语评测：Duo 开箱、接口与上手（标题称性能是 Arduino 的 50 倍、售价约 20 万越南盾）— [BNv4HiiqCZ8](https://www.youtube.com/watch?v=BNv4HiiqCZ8) · Duo

**入门、烧录与网络**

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
- Biblioman09 — 折腾 Milk-V Duo（1）：主核与小核 — [5KZCQrnWpwg](https://www.youtube.com/watch?v=5KZCQrnWpwg) · Duo
- Biblioman09 — 折腾 Milk-V Duo（2）：核间通信 — [2sAWq0tHEQ4](https://www.youtube.com/watch?v=2sAWq0tHEQ4) · Duo
- Biblioman09 — 折腾 Milk-V Duo（3）：小核把数据传给主核 — [rRLpFgnZ2kw](https://www.youtube.com/watch?v=rRLpFgnZ2kw) · Duo
- Biblioman09 — 折腾 Milk-V Duo 256M（4）：以太网连接 — [O2bxdHN7nog](https://www.youtube.com/watch?v=O2bxdHN7nog) · Duo 256M
- Biblioman09 — 折腾 Milk-V Duo 256M（5）：8051 小核 — [55JqqV7xPfk](https://www.youtube.com/watch?v=55JqqV7xPfk) · Duo 256M
- Biblioman09 — Milk-V Duo 与 Arduino IDE 2.x：C 和 Python — [5TTUmC5YKqo](https://www.youtube.com/watch?v=5TTUmC5YKqo) · Duo
- Longdilo — 葡萄牙语入门：Linux 配好之后用 C 让板载 LED 闪烁 — [lVJ-aOWjy44](https://www.youtube.com/watch?v=lVJ-aOWjy44) · Duo

**外设与 AI**

- Anton Maltsev — Is it good for computer vision? How to start a neural network on it — [dkIVDOd_Fa4](https://www.youtube.com/watch?v=dkIVDOd_Fa4) · Duo
- Mark Birss — Milk-V Duo USB input ST7789 240×240 SPI display — [Swo-zJ6brQI](https://www.youtube.com/watch?v=Swo-zJ6brQI) · Duo
- Sonny Cruz — I²C demo, source in the description — [85uglOz48Pg](https://www.youtube.com/watch?v=85uglOz48Pg) · Duo
- Sonny Cruz — RC servo demo using PWM — [1u2LZJWPtNU](https://www.youtube.com/watch?v=1u2LZJWPtNU) · Duo
- Leigh — Duo + CAM-GC2083: fix RTSP streaming to VLC — [PjiUDsoWCvo](https://www.youtube.com/watch?v=PjiUDsoWCvo) · Duo
- Muhammad Yunus — YOLOX inference on Duo S using TDL SDK + VPSS — [wzUTGK4TuqA](https://www.youtube.com/watch?v=wzUTGK4TuqA) · Duo S
- RISC-V Developers — S1E3 Enjoy RISC-V with Milk-V Duo: LED, DHT22 and DF9GMS — [IGVcgQISmaw](https://www.youtube.com/watch?v=IGVcgQISmaw) · Duo

**系统移植与整机项目**

- Muhammad Yunus — RT-Thread on Duo S: the best RTOS for cheap RISC-V? — [WjWM5YoAq-c](https://www.youtube.com/watch?v=WjWM5YoAq-c) · Duo S
- RISC-V Developers — S1E2 Enjoy RISC-V with Milk-V Duo: RT-Thread — [B7EXWE6l9xE](https://www.youtube.com/watch?v=B7EXWE6l9xE) · Duo
- Chris McDonough — NixOS 71: NixOS on RISC-V (Milk-V Duo / Duo 256M) — [-ydXjEWUlGE](https://www.youtube.com/watch?v=-ydXjEWUlGE) · Duo 系列
- admin ka — Running Ubuntu glibc 24.04.4 on the Duo 256M — [0Dqbdtjt8Ro](https://www.youtube.com/watch?v=0Dqbdtjt8Ro) · Duo 256M
- 福田重夫 — Running Linux on the Duo 256M (RISC-V + ARM) — [Ga3HX-d8GHQ](https://www.youtube.com/watch?v=Ga3HX-d8GHQ) · Duo 256M
- Nch-Lab — Milk-V Duo 256M を買ったので Linux を動かしてみる — [tcAqYCwbqeU](https://www.youtube.com/watch?v=tcAqYCwbqeU) · Duo 256M
- Mark Birss — Duo 256 CyberDeck LoRa communicator (TLMVC) — [9qOJ3fKwfC0](https://www.youtube.com/watch?v=9qOJ3fKwfC0) · Duo 256M
- Lup Yuen Lee — #RISCV #Sophgo SG2000 Debian CoreMark: 2,470 (#MilkV Duo S) — [ql8hauB3Cyo](https://www.youtube.com/watch?v=ql8hauB3Cyo) · Duo S
- Trey Dahlberg — 在 Duo S 上跑 Doom — [ZidiVE5-7M4](https://www.youtube.com/watch?v=ZidiVE5-7M4) · Duo S
- Julian DeVante — Project Blue OS Alpha 1.5 更新（Duo S） — [5p_DkVa_BQE](https://www.youtube.com/watch?v=5p_DkVa_BQE) · Duo S
- hgfullspec — Duo 256M 驱动 16×10 WS2812 矩阵做 RSS 新闻滚动条：Linux 核拉取头条、FreeRTOS 核刷 160 颗灯 — [X6sXmO1LhgM](https://www.youtube.com/watch?v=X6sXmO1LhgM) · Duo 256M
- Julian DeVante — Project Blue OS V1.7 更新（Duo S） — [Zqdmpxj7mmo](https://www.youtube.com/watch?v=Zqdmpxj7mmo) · Duo S

---

## 10. GitHub 开源项目

按用途分类。star 数与最后提交日期是 2026-10-31 的快照，会变；带「官方」的是 milkv-duo 组织下的仓库。

**官方 SDK、固件与工具**

- [duo-buildroot-sdk](https://github.com/milkv-duo/duo-buildroot-sdk) — 官方 Buildroot SDK V1（Duo/CV1800B）· 495★
- [duo-buildroot-sdk-v2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) — 官方 SDK V2（Duo 256M / Duo S，SG200x）· 154★
- [duo-examples](https://github.com/milkv-duo/duo-examples) — 官方 C/C++ 外设示例 · 159★
- [duo-sdk](https://github.com/milkv-duo/duo-sdk) — 宿主机侧交叉编译 SDK（duo-app-sdk）· 5★
- [host-tools](https://github.com/milkv-duo/host-tools) — 预编译主机 gcc 工具链 · 9★
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) — 引脚复用配置工具 · 7★
- [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) — wiringX 的 Duo 移植 · 11★
- [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples) — 多媒体链路示例 · 6★
- [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) — LVGL on framebuffer · 10★
- [duo-arduino](https://github.com/milkv-duo/duo-arduino) — 官方 Arduino 支持（已归档，指向 [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)）· 20★
- [duo-arduino-examples](https://github.com/milkv-duo/duo-arduino-examples) — Arduino 示例
- [duo-tdl-examples](https://github.com/milkv-duo/duo-tdl-examples) — SDK V2 的 TDL 样例 · 13★
- [cvitek-tdl-sdk-sg200x](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) — SG200x TDL-SDK 样例 · 30★
- [cvitek-tdl-sdk-cv180x](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) — CV180x TDL-SDK 样例
- [tpu-sdk-sg200x](https://github.com/milkv-duo/tpu-sdk-sg200x) — SG200x TPU SDK · 5★
- [tpu-sdk-cv180x](https://github.com/milkv-duo/tpu-sdk-cv180x) — CV180x TPU SDK
- [tpu-mlir](https://github.com/milkv-duo/tpu-mlir) — TPU-MLIR 模型转换 · 9★
- [duo-yolo-deployment](https://github.com/milkv-duo/duo-yolo-deployment) — YOLO 部署示例
- [milkv-duo-linux](https://github.com/milkv-duo/milkv-duo-linux) — 官方内核树 · 1★
- [milkv-duo-u-boot](https://github.com/milkv-duo/milkv-duo-u-boot) — 官方 U-Boot 树 · 4★
- [milkv-duo-opensbi](https://github.com/milkv-duo/milkv-duo-opensbi) — 官方 OpenSBI 移植 · 2★
- [milkv-duo-smallcore-freertos](https://github.com/milkv-duo/milkv-duo-smallcore-freertos) — 小核 C906 跑 FreeRTOS · 17★
- [duo-8051](https://github.com/milkv-duo/duo-8051) — 内置 8051 核示例 · 8★

**官方文档与硬件资料**

- [duo-files](https://github.com/milkv-duo/duo-files) — 原理图、数据手册、机械图总库 · 203★
- [accessories](https://github.com/milkv-duo/accessories) — 官方配件资料 · 14★
- [milkv.io](https://github.com/milk-v/milkv.io) — 官网与文档站源码 · 4★
- [sophgo-doc](https://github.com/sophgo/sophgo-doc) — 上游芯片文档发布口
- [datasheet-en](https://github.com/taspenwall/datasheet-en) — SG2002 数据手册英译 · 5★
- [riscv-rtthread-programming-manual](https://github.com/flyingcys/riscv-rtthread-programming-manual) — 《RISC-V 编程指南：基于 RT-Thread 与 Milk-V Duo》配套代码 · 10★
- [MilkV-Duo-Resources](https://github.com/robtech21/MilkV-Duo-Resources) — 资源合集
- [johandevlabs/milk-v-duo-s-notes](https://github.com/johandevlabs/milk-v-duo-s-notes) — Duo S 折腾笔记 · 5★
- [Mirrorium227/MilkvDuo_Basic](https://github.com/Mirrorium227/MilkvDuo_Basic) — CV1800B 排障与例程
- [imagineeeinc/things-on-milkv-duo](https://github.com/imagineeeinc/things-on-milkv-duo) — 用 Nim 玩 Duo
- [NatTuck/sg2000-hints](https://github.com/NatTuck/sg2000-hints) — 面向 SG2000（Milk-V Duo S）的教学笔记与课件：从烧 Fishwaldo 镜像、在第二个核上跑 Arduino，到 GPIO / I2C / TPU / NPU / FreeRTOS、物理内存与功耗，另附 Oz64 移植笔记 · 1★

**引导与固件**

- [u-boot/u-boot](https://github.com/u-boot/u-boot) — 主线已含 `board/sophgo/milkv_duo` · 5309★
- [sg_boot](https://github.com/platform-system-interface/sg_boot) — Rust 写的 CV1800B/SG200x 引导器 · 12★
- [gtxzsxxk/milkv-duo-firmware-fsbl](https://github.com/gtxzsxxk/milkv-duo-firmware-fsbl) — FSBL 实现 · 6★
- [Taumille/uboot-milkv](https://github.com/Taumille/uboot-milkv) — 已消失的官方 u-boot 仓库的社区 fork
- [NixVegas/sophgone](https://github.com/NixVegas/sophgone) — SG2000/SG200x 掩膜 ROM 安全启动绕过：一个 polyglot `fip.bin` 同时劫持 A53 与 C906 的 BootROM，在校验前拿到 EL3 / M 态执行权，再按 GPIO strap 链式加载 NixOS；安全公告点名 Milk-V Duo S 与 Duo Module 01 受影响，ROM 本身无法修补 · 4★
- [slopization/u-boot-cv181x](https://github.com/slopization/u-boot-cv181x) — SG2002（Duo 256M / Duo S）的 U-Boot v2026.04 + OpenSBI v1.8.1 单棵源码树：板级 DTS 输入、FIP 组装工具与原厂固件 blob 都放在 `firmware/` 下，配 Debian 3.0 (quilt) 打包配方；原先的八条 quilt 补丁已全部提成源码提交，配方目前不带任何补丁 · 0★

**发行版与系统镜像**

- [armbian/build](https://github.com/armbian/build) — 已含 `milkv-duos-riscv` / `milkv-duos-arm` 板型 · 5499★
- [Fishwaldo/sophgo-sg200x-debian](https://github.com/Fishwaldo/sophgo-sg200x-debian) — SG200x Debian 的原始构建（Duo 256M / Duo S / LicheeRV Nano），2024-11 后未再更新；活跃维护的是 scpcom 的分支 · 219★
- [ambraglow/milkv-duo-ubuntu](https://github.com/ambraglow/milkv-duo-ubuntu) — Duo Ubuntu · 68★
- [olivaw448/milkv-duo-s-512mb-debian](https://github.com/olivaw448/milkv-duo-s-512mb-debian) — Duo S 512MB Debian（含 WiFi/蓝牙/USB host/摄像头）· 11★
- [eznix86/milkv-duo-s-alpine-linux](https://github.com/eznix86/milkv-duo-s-alpine-linux) — Duo S Alpine · 9★
- [BiaoZyx/Alpenglow](https://github.com/BiaoZyx/Alpenglow) — Duo S 的 Alpine Linux 移植：保留官方内核、设备树与引导器，用户空间换成 Alpine aarch64（musl）+ apk / OpenRC / wpa_supplicant / Dropbear；镜像已发到 v1.1.2（2026-12-13：启动修复、shell 提示符重做、内置 zv-shkit 的 8 个 POSIX 工具；无内核改动，可从 v1.1.1 直接升；约 12 MB，附 `.sha256` 校验文件），根文件系统固定 768 MB、扩容用 `all growfs` 一条命令在线完成；v1.1 起 `build.sh` 默认交互式、必须选板型（`--list-boards` 列出，`--board` 跳过）· 0★
- [hkcfs/alpine-milk-v](https://github.com/hkcfs/alpine-milk-v) — Duo 256M（SG2002）的 Alpine 镜像：Docker 构建，一次产出 RISC-V（C906）与 ARM64（A53）两版，自动跟随 Alpine 最新版本 · 0★
- [CrocNet/duo-docker-builder](https://github.com/CrocNet/duo-docker-builder) — Docker 构建 Ubuntu 镜像 · 9★
- [logicethos/Milk-V_Duo_Linux2SD](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — 构建并直接写卡 · 21★
- [RawFish69/ubuntu-milkv-duos](https://github.com/RawFish69/ubuntu-milkv-duos) — Duo S Ubuntu 22.04
- [draftbottle/Milkv-duo-openwrt](https://github.com/draftbottle/Milkv-duo-openwrt) — 基于 VizOS 的 OpenWrt
- [draftbottle/milkv-duos-feeds](https://github.com/draftbottle/milkv-duos-feeds) — Duo S（SG2000 / CV1813H）的第三方 OpenWrt feed，ARM64（Cortex-A53，target `sophgo/cv1813h_arm64`）与 RISC-V（C906，`sophgo/cv1813h`）两核各出一版：基于 OpenWrt 25.12.7 与 mainline Linux 7.3，带 LuCI、dnsmasq、firewall4 与 AIC8800 SDIO WiFi 固件；内核 7.3 不在 25.12.7 自带版本里，需另装 `generic/` 的内核配置与 `patches/` 打包补丁；SD 卡布局为 128 MiB FAT boot + 320 MiB ext4 rootfs，分别产出 `milkv-duo-arm64.img` 与 `milkv-duo-riscv64.img`；已发 v1.0 镜像（2026-12-31，`milkv-duos-openwrt-arm64.img` 与 `milkv-duos-openwrt-riscv64.img`，各约 450 MB）：在本地 WSL Ubuntu 22.04 构建，GitHub 自动构建失败待修；非 OpenWrt 官方 feed · 0★
- [Pillar1989/VizOS](https://github.com/Pillar1989/VizOS) — OpenWrt / VizOS 项目
- [georgewhewell/nixos-nanokvm](https://github.com/georgewhewell/nixos-nanokvm) — SG2000/SG2002 的 NixOS 配置
- [kinsamanka/meta-milkv](https://github.com/kinsamanka/meta-milkv) — Yocto / OpenEmbedded 层
- [cybersyn-stm/milkv_duo_sdk](https://github.com/cybersyn-stm/milkv_duo_sdk) — Duo 256M（SG2002）的定制 SDK V2：大核 C906B 跑 Linux、小核 C906L 跑 RT-Thread，由 FSBL 分别启动、互不依赖；另带 RTL8188FU WiFi 驱动与 hostapd AP 模式、DS3231 RTC（I2C1）时钟同步、内置 Web 服务与 YOLOv5 手势识别 overlay，并修掉非 root 用户构建时根文件系统的属主问题 · 0★
- [beitlab-inc/beitlab-os-milkv-duo-sdk](https://github.com/beitlab-inc/beitlab-os-milkv-duo-sdk) — Duo S 的机器人镜像与工具链（MIT，0.4.1）：在官方 SDK 上打 10 个补丁，补上 C906L 的 `remoteproc` 驱动、保留内存与 DTS 片段、根文件系统 overlay；镜像内置串口配网向导（J22，115200 8N1）、普通用户 `beitlab` + sudo + SSH 公钥登录，并附 PlatformIO 示例——PC 侧把 C906 ELF 传上去后只重启小核，Linux 与 SSH 会话不断；0.4.1 的 SD 镜像已在本地构建并在 Duo S 上跑过验收（2026-11-19），GitHub Release 尚未发布 · 0★
- [queenkjuul/milkv-duo-snap](https://github.com/queenkjuul/milkv-duo-snap) — 用 `ubuntu-image classic` 出 Ubuntu 卡的 gadget snap：Duo S 与 Duo 256M 各有一套 `-src`（构建用）和预构建分支（`duos` / `duo256m`，在 YAML 里按 `type: prebuilt` 引用即可直接出卡），底包是同作者的 `milkv-duo-ubuntu` · 0★
- [slopization/linux-cv181x-sodoport-debian](https://github.com/slopization/linux-cv181x-sodoport-debian) — Duo 256M（SG2002 家族，含 NanoKVM PCIe）的 Linux 7.1 Debian 内核打包配方：内核源码在同作者的 `linux-cv181x-sodoport` 仓库 `cv181x` 分支（基于 v7.3，摄像头、pinctrl、以太网、CV1800B 看门狗节点与 Wave420L 等八个硬件提交按主题分支堆叠），NanoKVM PCIe 的板级设备树与看门狗使能不进源码分支、改由 `debian/patches` 携带 · 0★
- [TechnoTUT/milkv-duo-debian](https://github.com/TechnoTUT/milkv-duo-debian) — Duo 64MB（CV1800B）的 Debian 13（trixie，riscv64）出卡脚本与预构建镜像：v0.2.0（2026-12-14）起默认主线 Linux 6.12 LTS（OpenWrt CV18xx 补丁 + 从 6.18 回合的 USB PHY 驱动、dwc2 外设模式与内部 DMA、`gpio-leds` 用户 LED），引导链用厂商 SDK 出 FSBL / OpenSBI / U-Boot，根文件系统由 `mmdebstrap` 生成；ION 归零让 64MB 中约 33MB 可用、开机约 20MB 占用，Dropbear 按连接启动（仅 ed25519 主机密钥），root 密码存 SHA-512 哈希（默认 yescrypt 在这块板上校验一次要一分多钟），USB-C 作 NCM 网卡（板子 `192.168.42.1`，Windows 10 用 RNDIS），配 zram swap；主线内核按单核编译、相机 / TPU 不可用，另可 `DMX_CORE=small` 把 UART2 留给 C906L 跑 TOPPERS/ASP3 的 DMX512（见同作者 dmx-gateway）；v0.1.0（2026-12-13）与 v0.2.0（2026-12-14）均有约 1.2GB 的预构建 `.img.xz` + `SHA256SUMS`，真机验过启动 · 0★
- [corcor-org/CorBian](https://github.com/corcor-org/CorBian) — Duo S（SG2000）的 Debian 13（Trixie）发行版：内核 7.3.10 上 C906 跑 Linux、C906L 跑 RTOS 双核并行（CMDQU mailbox 1000/1000 往返、负载下 5000/5000 应答均 0 错），集成 TPU 内核（`cv181x_tpu`，DMA-BUF/CMA）与实验性可选 XTheadVector 内核通道（VLEN 128，24/24 项板级检查、32/32 项基准），用户空间取自锁定版本的官方 Debian 快照、只补 Duo S 专属内核/设备树/initramfs/引导与恢复组件；GPG 签名 APT 源、可复现基础包，附 `corbian-doctor`、`corbian-update`（升级前备份、文件与包级回滚）、`corbian-stock-rollback`、`corbian-boot-config`；v0.3.1（2027-01-01，build final-20261231d，镜像引导 XTheadVector 实验内核 7.3.10-corevo-xtheadvector-exp 1.0.0~exp2）修掉 v0.3.0 的 root 锁定：构建强制要求 root 密码文件、初始账号 root / corcor 且首次登录强制改密（`chage -d 0`）并校验 `etc/shadow`；`corbian-doctor` 改用 `/boot/corbian.env`（板级 17/17 通过），`corbian-c906l` 0.1.3 锁路径改到 `/run/corbian-c906l`，`corbian-platform` 0.1.15 补装 `corbian-mailbox-ping` 与 `corbian-hw-smoke.sh`，镜像默认启用 AIC8800 蓝牙（bluez 5.82 + `corbian-bluetooth` 0.1.1）；APT 源 2027-01-01 起部署在 corbian.corcor.org/apt；v0.3.0（2026-12-31）因 root 账号被锁已作废，别用；v0.2.0-rc2（2026-12-29，build final-20261229c）带了 C906L heartbeat 的 eMMC FIP 修复与 `corbian-platform` 0.1.10（升级保留 WiFi 配置），Release 给 SD 镜像 `CorBian-DuoS-riscv64-sd.img.xz`（约 100 MB）、eMMC USB 刷写包（约 134 MB）与 `SHA256SUMS` · 0★

**RTOS 与裸机**

- [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) — `bsp/cvitek` 含 milkv-duo / duo256m / duos · 12318★
- [lupyuen/nuttx-sg2000](https://github.com/lupyuen/nuttx-sg2000) — Duo S 上的 NuttX · 45★
- [kinsamanka/milkv-zephyros](https://github.com/kinsamanka/milkv-zephyros) — 小核 Zephyr · 35★
- [saicogn/ThreadX-to-RISC-V64](https://github.com/saicogn/ThreadX-to-RISC-V64) — ThreadX 移植 · 8★
- [Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK](https://github.com/Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK) — 不用 SDK 的双核裸机 · 11★
- [zuki/xv6-milkv-duo](https://github.com/zuki/xv6-milkv-duo) — xv6 on Duo · 7★
- [jiegegena/milkv-sg2002-xv6](https://github.com/jiegegena/milkv-sg2002-xv6) — xv6 on SG2002
- [Lam920/xv6-cv1800b](https://github.com/Lam920/xv6-cv1800b) — xv6 on CV1800B
- [Velcaen/Myxv6-milkvduo-riscv](https://github.com/Velcaen/Myxv6-milkvduo-riscv) — 把 xv6-riscv 移植到 Duo 256M（SG2002 / C906），附 15 KB 中文移植指南（串口 → 中断 → 文件系统分四阶段）与差异对比 · 0★
- [rota1001/milkv-baremetal-toolkit](https://github.com/rota1001/milkv-baremetal-toolkit) — 一键生成裸机镜像 · 8★
- [PeterForth/MILKV-FORTH](https://github.com/PeterForth/MILKV-FORTH) — Duo 上的 Forth · 8★
- [xingrz/milkv-duo-zephyr-mailbox-example](https://github.com/xingrz/milkv-duo-zephyr-mailbox-example) — Zephyr 与 Linux 的 mailbox 通信
- [DivByDiamond/OnyxOS](https://github.com/DivByDiamond/OnyxOS) — Rust 写的 RISC-V 单体内核（整机约 272 KB，含 C++ 引导器与自举 C 编译器），内核带 SG2000 平台驱动，目标板包括 Duo S · 0★
- [iceice666/slime_os](https://github.com/iceice666/slime_os) — 跑在 upstream seL4 上的 Rust `no_std` 用户态系统；`riscv64-sel4-milkv-duo` 目标带 cv1800b-duo 的 seL4 配置、把载荷封装成 Duo 可启动 FIT 的脚本，以及 S 模式实机启动日志，其余验证以 QEMU aarch64 为主 · 3★
- [allegro0132/vibeos](https://github.com/allegro0132/vibeos) — Rust 写的 capability-secure 单地址空间内核，目标板含 Milk-V Duo（CV1800B）：固定内存布局、Sv39、UART0/PLIC、25 MHz 时基、原生 microSD/DWMAC 与 DWC2 USB host（HID、CDC-ECM），按官方 Buildroot SDK 打 FIT/SD 镜像；2026-08-11 在 CV1800B 实机通过基础验收（自检 388 项全过、USB 网卡 DHCP 加 8 条 TCP、SSH 11 项）；只支持单核 C906B，C906L 与 SMP 未支持，尚未发镜像，属在做不等可用 · 1★
- [Czzqq/ziggurat](https://github.com/Czzqq/ziggurat) — ZigguratOS：Zig 写内核、Rust `no_std` 写用户态的 RISC-V 学习型操作系统，目标含 Duo S 大核与小核——`make duos` 出 C906 S-mode、Sv39、单 hart、DW APB UART、嵌入 initramfs 的 S 模式载荷（替换 FIP 的 `LOADER_2ND`，走 SDK FSBL + OpenSBI，不用 U-Boot），`make duos-smallcore` 出 C906L 原生 M-mode、无 MMU 的内核（UART shell、tmpfs/devfs），与 QEMU virt 共用同一套内核；已实现物理页与堆分配、fork/exec/wait、定时调度、VFS、设备注册与基本 SMP，shell 支持 `<` `>` `|` 与流式 `wc -c`，另有 `tools/run_syscheck.py` 做 syscall、时钟与持久化回归 · 2★
- [neri/poe](https://github.com/neri/poe) — POE（「POE is Not an Operating System」）：只跑 S 模式、无多任务、内存保护最小化的早期 OS 实验项目，异常即停机；平台表里 Milk-V Duo 与 Duo 256M 的启动、SBI 串口、USB 键盘、定时器、panic handler 与 USB/SD 块设备全部标为已实现，SD 块 I/O 在 Duo 64M/256M 实机验过，适合当最小 RISC-V S 模式运行时的阅读材料 · 3★
- [pengzechen/avatar-next](https://github.com/pengzechen/avatar-next) — Avatar OS：64 位 freestanding 内核，AArch64 / RISC-V 64 / x86_64 三架构走 Linux 系统调用 ABI；目标板含 SG2002（LicheeRV Nano / Milk-V Duo S），`PLATFORM=sg2002-riscv64` 已上板，SD 卡 rootfs 走 sdblk、单核、无 H 扩展。同一内核带 busybox 与动态 musl 用户态、ext4/FAT、lwIP，自己的 RT 调度类（FIFO/RR 1..99、嵌套 PI 链、RT throttling），虚拟化（RISC-V H 扩展）在 QEMU 上跑；板级文档给了串口、造卡、上电与预期输出，MIT · 9★
- [riscv-vela-os/vela](https://github.com/riscv-vela-os/vela) — Vela：用 Zig 写的 RISC-V 单内核操作系统，基于 xv6 架构与接口，目标板 Duo 64M（CV1800B）、Duo 256M（SG2002，C906 RV64GC，256 MiB DRAM）与 QEMU virt；内核带 Sv39 虚拟内存、进程调度、PLIC/SBI 定时器、日志文件系统、内置精简 TCP/IP（含 DHCP 服务端）与用户态 sshd（密码登录、exec 与 pty 会话），Duo 侧 USB 网络默认 CDC-NCM + DHCP（可切 RNDIS）；v1.0.0（2026-12-26）首发，v1.1.0（2026-12-27）把 SDHCI PIO 驱动与 768 MiB 的 microSD p2 持久根盘做进 Duo 64M 整卡镜像，另加 6-worker 并发 sshd（rekey、端口转发、SFTP、legacy SCP）、bash 风格 shell，默认打包 `vela-top` 与 `vela-ed`，另有 `vela-httpd` 示例；Release 直接给 Duo 64M 与 Duo 256M 的整卡镜像和 `boot.sd`，`zig build duo-image` 仍可按官方启动链自行产出 FIT 的 `boot.sd`；MIT；Duo 64M 已实机验证，Duo 256M 尚未上板 · 0★

**工具链与构建环境**

- [aidancrowther/Milk-V-Duo-Docker-Compile](https://github.com/aidancrowther/Milk-V-Duo-Docker-Compile) — 预装工具链的 Docker 镜像 · 24★
- [ejortega/milkv-host-tools](https://github.com/ejortega/milkv-host-tools) — 在 Docker 里用 crosstool-ng 从 SDK V2 源码打出 riscv64 musl 交叉工具链，Release 直接给 amd64 / arm64 两个平台的 tarball；工具链固定在 SDK V2 v2.0.0，host-tools 的预编译二进制在新发行版上跑不起来时可作替代 · 1★
- [Tosainu/docker-milkv-duo-linux](https://github.com/Tosainu/docker-milkv-duo-linux) — 容器化构建 Linux
- [boberace/milkv_duo_dc](https://github.com/boberace/milkv_duo_dc) — VS Code Dev Container
- [kitnerboy/milkv-duo-buildroot](https://github.com/kitnerboy/milkv-duo-buildroot) — 主线风格 Buildroot BSP
- [jorgencorrea/milkv-duos-v2](https://github.com/jorgencorrea/milkv-duos-v2) — 把 Arduino 支持补回 SDK V2：v1 的 `arduino` 分支缺的就是 `cvitek_remoteproc` 驱动、保留内存与 `c906l_rproc` 设备树节点、`burnd` 守护进程，这里做成 3 个可用 `git am` 套用的 patch，已在 Duo S 实机验证 SSH / 串口 / sketch 上传；pinpong 适配仍在进行 · 0★
- [prejudicing/triton2tpu](https://github.com/prejudicing/triton2tpu) — Triton2TPU（v0.2.0rc1）：把受支持的静态 Triton 程序编译到 CV181X / Duo S 的 C++/MLIR 编译器——Python 前端导出 TTIR、调用契约与冻结权重，C++/MLIR 做 SSA、访存索引、Mask、循环与归约分析后生成 Top IR，再复用官方 TPU-MLIR 后端出 BF16 `.cvimodel`，不经过 ONNX 导入；已完成适配后的 Triton ResNet18 实板验证，2026-12-05 用 1000 张实板对照把官方 ONNX 与自研路线的 Top-1（均 57.4%）与预测一致率（99.8%）跑通，附 TTIR/Top/TPU/后端 IR 与编译日志 · 0★
- [Muhammad-Yunus/DuoS_Vision_Studio](https://github.com/Muhammad-Yunus/DuoS_Vision_Studio) — Duo S 的可视化嵌入式 IDE：在 React Flow 画布上搭 OV5647 → VI → ISP → VPSS → TPU/NMS → OSD → VENC → RTSP → Mailbox/IPC 与 FreeRTOS/8051 的异构流水线，带实时 DRC（总线兼容、大核/小核/8051 域隔离、J3/J4 pinmux 冲突、256 MB ION 预算）、多核代码生成（`main.c`、`CMakeLists.txt`、`pinmux_setup.sh`、`freertos_app.c`、`mcu8051_main.c`，Monaco 编辑器保留手改）、TPU 模型管理（`.cvimodel`/`.onnx`/`.pt` 上传与 TPU-MLIR 转换脚本）、Web Serial 串口终端、RTSP 探测与 SSH/SCP 部署；宿主机 Linux 或 Windows + WSL 2 · 1★

**驱动与外设**

- [hexdump0815/linux-cvitek-cv18xx-kernel](https://github.com/hexdump0815/linux-cvitek-cv18xx-kernel) — 社区内核树（多个镜像的内核来源）
- [leafpmpmp/sg200x-camera-dkms](https://github.com/leafpmpmp/sg200x-camera-dkms) — SG200x 主线相机驱动的 DKMS 打包（`cv1800-csi2` / `cv1800-vi` 等），Armbian 直接编进内核；在 Duo S + Linux 7.2 上双核实测：J2 接 Camera Module 3 / v1，J1 接 Milk-V CAM-GC2083（仅 riscv64）· 0★
- [ret7020/CVI_HW_OpenCV](https://github.com/ret7020/CVI_HW_OpenCV) — 用 NPU 加速的 OpenCV 移植 · 7★
- [pavelanni/gpiod-milkvduo](https://github.com/pavelanni/gpiod-milkvduo) — libgpiod 用法 · 3★
- [Satharus/I2C-WiringX-Milk-V](https://github.com/Satharus/I2C-WiringX-Milk-V) — wiringX 操作 I²C · 2★
- [KuLvo/milk-v_duo_oled_driver](https://github.com/KuLvo/milk-v_duo_oled_driver) — 0.96 寸 OLED 驱动 · 3★
- [queenkjuul/aic8800-milkv-duos](https://github.com/queenkjuul/aic8800-milkv-duos) — AIC8800 WiFi+BT 适配
- [GrootLiu/milkv-duo-rtl8723du](https://github.com/GrootLiu/milkv-duo-rtl8723du) — RTL8723DU WiFi 移植
- [harshareddy1611/milkv-duo-s-baremetal-drivers](https://github.com/harshareddy1611/milkv-duo-s-baremetal-drivers) — Duo S 裸机 GPIO/UART
- [wanghengZzz/Milkv-Duo-FreeRTOS-DMA](https://github.com/wanghengZzz/Milkv-Duo-FreeRTOS-DMA) — FreeRTOS DMA HAL
- [qtopie/mt7603u](https://github.com/qtopie/mt7603u) — MediaTek MT7603U（USB 802.11n 2T2R）的 mac80211 驱动，C 骨架加 `no_std` Rust 逻辑；在 Duo S（SG2000，Linux 5.10.4 musl）上实测 USB 枚举、固件加载、扫描与 RSSI、AP 模式、monitor 模式，README 给出对着 Duo SDK 内核树交叉编译的步骤 · 4★
- [open-ep/PIXPAPER-213-M](https://github.com/open-ep/PIXPAPER-213-M) — 2.13 寸单色（4 灰阶）电子纸模块，SPI 接口、支持局部刷新，GPL-3.0；仓库带 Duo 256M 的接线与驱动指南，另有 Pico、Zephyr、Arduino 各板说明 · 2★

**项目实战**
- [tidesense](https://github.com/HumpbackLab/tidesense) — 基于 SG2002 的双目视觉惯性里程计（自研板，不是 Duo 256M）：OV9281 全局快门双目 + SC7U22 IMU，SchurVINS 做 20 Hz 视觉校正 / 200 Hz 预测，附 OpenVINS 对比、标定与数据集工具；VIO 跑在 Cortex-A53 上，纯 SD 启动。硬件按 CC BY-NC-SA 4.0 开源（链接见仓库 README）· 142★

- [pavelanni/milkv-duo-experiments](https://github.com/pavelanni/milkv-duo-experiments) — Go 写的实验集 · 27★
- [driver1998/DiscEmu](https://github.com/driver1998/DiscEmu) — 用 Duo 做 CD-ROM 模拟器 · 11★
- [0x1iii1ii/Pwn-V-Duo](https://github.com/0x1iii1ii/Pwn-V-Duo) — PPPwn 漏洞利用移植 · 6★
- [aceraoc/MilkV-Duo_TPU](https://github.com/aceraoc/MilkV-Duo_TPU) — TPU 推理实例 · 8★
- [xmdjy/milkv-car](https://github.com/xmdjy/milkv-car) — 基于 Duo 的智能小车
- [Arielfoever/milkv-duo-yolo11](https://github.com/Arielfoever/milkv-duo-yolo11) — YOLO11 部署
- [Basicname/SG200x_GC2083_Yolov8_11](https://github.com/Basicname/SG200x_GC2083_Yolov8_11) — 单文件部署 YOLOv8/11 + GC2083
- [chius-cc/globi-v](https://github.com/chius-cc/globi-v) — Duo S 上的视障辅助视觉系统
- [f3jry/milkv-duo-xmrsigner](https://github.com/f3jry/milkv-duo-xmrsigner) — Monero 冷钱包移植到 Duo
- [sdwood68/MilkV_Duo_S_Camera](https://github.com/sdwood68/MilkV_Duo_S_Camera) — 可接 Frigate / Home Assistant 的摄像头节点
- [ar90n/ptp-server-milkv-duos](https://github.com/ar90n/ptp-server-milkv-duos) — PTP 主时钟服务器
- [avalitan/MilkV-Duo-S-NTP-UPS-Server](https://github.com/avalitan/MilkV-Duo-S-NTP-UPS-Server) — NTP + NUT UPS 监控
- [vojinvukcevic/boot-time-optimization-milkv](https://github.com/vojinvukcevic/boot-time-optimization-milkv) — 冷启动 14.1 s → 3.2 s 的完整记录
- [manio/milkv-duos-hwcodec-test](https://github.com/manio/milkv-duos-hwcodec-test) — Duo S 上最小的硬件 H.264 编解码自检：直接调 cvi_mpi 的 libsys / libvenc / libvdec，跳过 VI/VPSS/VO，编码合成帧再解码回来比对 PSNR（默认 1280×720、60 帧），在 Buildroot 镜像（内核 5.10.4）上实测 · 0★
- [Tom-game-project/MilkV-DuoS-rust-tpu-example](https://github.com/Tom-game-project/MilkV-DuoS-rust-tpu-example) — Duo S 上用 Rust 跑 TPU 矩阵乘法：Makefile 自动拉 host-tools、tpu-sdk-sg200x 与 tpu-mlir，把 ONNX 编成 .cvimodel，Rust 交叉编译到 riscv64 musl 后 scp 部署 · 0★
- [lukaszsobala/duos-camera](https://github.com/lukaszsobala/duos-camera) — Duo S 上驱动 CAM-GC2083 的完整记录：J1 接出 1080p 29.7 fps，相关驱动已并入 Armbian 主线（PR #10936），H.265 仍在做 · 0★
- [leafpmpmp/duos-detect](https://github.com/leafpmpmp/duos-detect) — Duo S + Camera Module 3 的 YOLO11 人体检测：60 fps、端到端 35 ms，JSON API / SSE / MJPEG 预览，带 Debian 包与 systemd 服务 · 0★
- [wsdmzz/SG2000-Hand-Gesture-Recognition](https://github.com/wsdmzz/SG2000-Hand-Gesture-Recognition) — 在 Duo S（SG2000，512 MB）上做手势识别的完整实录：GC2083 取帧 → 手部检测 → 21 个关键点 → 手势分类 → MJPEG/RTSP 推流，含 TDL SDK 官方关键点方案与自训 YOLOv8-pose 模型的 ONNX→cvimodel 转换；踩坑记录里有两个硬结论——TDL 的 `convertPixelFormat` 只认 INT8/UINT8（自定义 FP32 模型要用裸 cviruntime 绕过），以及 `CONFIG_PWM_CVITEK` 与 TPU 共享 `clk_fpll`、开 PWM 后关键点推理会坍缩（只能用无 PWM 的内核启动）；附 #0-#128 验证日志、可用的 `boot.sd` 基线与一键 SSH 脚本，MIT · 0★
- [cybersyn-stm/milkv-duo-256-yolov5_s-gesture](https://github.com/cybersyn-stm/milkv-duo-256-yolov5_s-gesture) — 在 Duo 256M / Duo S（SG200x，CV181x TPU）上跑 YOLOv5s 五类手势识别（one/two/three/four/five）的完整流水线：自建 1645 张训练 / 554 张验证集（含空背景负样本压假阳性），YOLOv5s 导出 9 输出 ONNX 后用 TPU-MLIR v1.28.1 做 INT8 对称量化，转换时必须用 `--output_names` 把输出重排成 `[obj,cls,bbox]` 才能适配旧版 `CVI_TDL_Detection`；板端 C 程序分单图批量与 GC2083 实时两套，实测 73.8 ms/图（13.6 fps，含解码与 NMS），val 200 张 Top-1 100%、背景误检 0（同分布上限），附 TDL SDK 手册、混淆矩阵与一键评测脚本 · 0★
- [ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S](https://github.com/ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S) — 在 Crazyflie 2.1 微型无人机上挂自研扩展板（BT-MV Duo 01 Deck，载 Duo Module 01 / SG2000）跑原生 ROS 2 Humble：Crazyflie 侧以 100 Hz 经 UART2 送出姿态，板端 C906 单核上的 rclpy 桥接节点用 DDS 发布 `/joint_states`（实测 35–45 Hz，整板 510 mW），远端 RViz2 实时跟着转；同一镜像也能在独立 Duo S 上跑，附原理图 / 布局 / BOM、从零构建指南与 Zenodo 预编译镜像 · 1★
- [brolando1/auto-uav-milkv](https://github.com/brolando1/auto-uav-milkv) — 让 Crazyflie 2.x（AI-deck + ToF deck）自主穿门的整机方案：推理、飞行控制、撞机检测与在线再训练全部跑在 Duo S 上，PC 只负责桥接 Crazyradio、显示画面与转发按键。GAP8 的 JPEG 与 STM32 的 ToF 经 AI-deck 的 WiFi 送进 Duo S（板子是唯一的 WiFi 客户端），控制环 33 Hz 并带避障；撞机后自动把最近 90 帧环形缓冲落成数据集、微调分类器并热切换新权重，训练期间推理降到约 1 Hz。丢流、失键、PC 掉线各有分级 failsafe（悬停 0.3–1 s、降落 2–3 s，Crazyflie 自身看门狗约 500 ms 切电机）。板端用 scpcom 的 Debian 13 riscv64 镜像（5.10 厂商内核），torch / onnxruntime 只能走 apt（riscv64 无 pip wheel）· 0★
- [aa-proxy/aa-proxy-rs](https://github.com/aa-proxy/aa-proxy-rs) — Android Auto 有线与无线转发代理（Rust），支持板卡列表含 Milk-V Duo S：在 Duo S 上走厂商 `cvi_mpi` 的硬件 H.264 编解码（`overlay_hw_accel = "cvi"`，需 `cvi_vc_driver` 模块与 `/usr/share/fw_vcodec` 固件），Buildroot 镜像已自带；硬件不可用时回落软件编解码 · 525★
- [Laikulo/milkv-ups](https://github.com/Laikulo/milkv-ups) — 用 Buildroot 外置树给 Duo（CV1800B，SD 卡启动）做带 NUT 的镜像，把 UPS 监控放进最小系统：buildroot 2025.02 LTS 加容器化构建环境（ccache、独立 dl 目录、UID 映射），配置片段由 `confload` 合并 · 1★
- [vooon/odin-os](https://github.com/vooon/odin-os) — 给 Odin 飞控做的 Buildroot 外置树：为 CV1800B / SG2002 板子构建引导链、内核、根文件系统与 USB A/B 分区更新；目前在 Milk-V Duo（CV1800B）上用自己的引导链启动、经 USB 自更新，摄像头到编码器的链路已跑通，小核固件尚未启动 · 0★
- [hitsan/duo-lab](https://github.com/hitsan/duo-lab) — Duo（CV1800B，64 MB）上的两个实验：`vcamera` 把板子做成 USB UVC 摄像头，对着麦克风说话时画面里插画的嘴型跟着动；`sobel` 把图像边缘检测拆给 Linux 核与 RTOS 核分担；构建用 duo-examples 的工具链 · 0★
- [xuyifeng77/dianzi-shixun-digital-twin](https://github.com/xuyifeng77/dianzi-shixun-digital-twin) — 电子实训课程项目「四目边缘」：2 块 Duo 256M（SG2002，256 MB，可扩到 4 块）作边缘视觉节点、Arduino UNO 作硬实时执行层，比较「推理放边缘还是中心」两种架构；Duo 侧跑 TDL 人脸检测（`scrfd_768_432_int8_1x.cvimodel`），桥接脚本 `duo_bridge` v1.5.2 按 JSON schema 经 HTTP 把结果送 PC 看板，带 29 项离线单测与证据库 · 0★
- [Lam920/ghibi_music_player](https://github.com/Lam920/ghibi_music_player) — 在 Duo（CV1800B）上做的吉卜力主题音乐盒：ST7789 1.56 寸 240×320 SPI 屏放 GIF、PCM5102（I2S）出声、DS3231（I2C）走时，三个守护进程靠 Unix 域套接字事件总线联动——`event_bus` 用 epoll 做发布订阅，`display_manager` 把预转的 `.bin` 帧直接写 `/dev/fb0`（可切时钟日历模式），`music_player` 走 TinyALSA 按 GIF 切曲并调 CV1800B ADC 增益控音量；附 GIF→`.bin` 转换脚本与 ST7789 framebuffer、DS3231 驱动的内核补丁说明 · 0★
- [RetroCoreLabs/nd100x](https://github.com/RetroCoreLabs/nd100x) — 用 C 写的 Norsk Data ND-100 小型机模拟器，带完整终端、调试器与 SINTRAN OS 检查工具；Release 直接提供 RISC-V 64 musl 的 `nd100x-linux-riscv64.tar.gz`，用 Milk-V `host-tools` 工具链交叉编译、经 `qemu-user-static` 冒烟测试，面向 Duo（CV1800B / C906）；RISC-V 版为省内存默认关掉 ND-500 副 CPU · 2★
- [Shmeeeh/CS4250-Project](https://github.com/Shmeeeh/CS4250-Project) — 课程项目「迷你街机柜」：原打算整机跑在 Duo S 上，因板子没有 HDMI、高分屏加模拟器又太吃力，改成 Duo S 只当控制器编码板——在 Arduino 核（`remoteproc0`）上轮询 J3 排针的 10 个街机输入（`INPUT_PULLUP`，5 ms 消抖），状态一变就经 `UART1_TX`（Pin 18）向树莓派 3 发 3 字节 `[0xAA, 高字节, 低字节]`，对端用 Python `uinput` 桥接成虚拟手柄；后来还试成让 Duo S 的 Linux 核直接经 USB-C 模拟 USB 手柄，响应更好，最终采用这条路线 · 0★
- [lspecian/milkv-duo-experimentations](https://github.com/lspecian/milkv-duo-experimentations) — Duo（CV1800B，64 MB）从空 SD 卡到 SSH 的实操记录与实验集：Rust 标准库写的 Prometheus 指标面板 `duo-metrics`（CPU 温度/内存/top 等，`:8080`）、Linux 与 FreeRTOS 小核的 mailbox 工具 `duo-mbox`、RVV 0.7.1 向量测试 `duo-vector`，以及把 SPI microSD 当磁带的磁带机模拟器——FreeRTOS 核当驱动器、Linux 上的 Rust 主机当磁带库（SIMH `.tap` 格式，终端与浏览器两个前端）；所有 Rust 工具 `cargo build --release` 交叉编译到 `riscv64gc-unknown-linux-musl`，`fip/` 是按顺序 `git am` 的 SDK FreeRTOS 补丁（仓库不带厂商 `fip.bin`，需用公开 SDK v1.1.4 自行重建）；代码 MIT · 0★
- [TechnoTUT/dmx-gateway](https://github.com/TechnoTUT/dmx-gateway) — Duo（CV1800B，64 MB）的 Art-Net → DMX512 网关原型：`artnet2dmx` 从 UDP 6454 收 Art-Net，经 UART2（`/dev/ttyS2`）与 LTC485CN8 收发器输出 DMX512 帧，`make test` 的 7 项伪终端测试通过、已交叉编译 riscv64 并在 Duo 上跑过启动与错误路径；接线/BOM 按数据手册设计但尚未搭板验证，UART2 引脚复用与实机 DMX 时序未测（Duo 的 UART 时钟凑不出精确 250000 波特率，见 `docs/design.md`），属「设计 + 可用软件」、非成品；MIT · 0★
- [weilinfox/a7r5-milkv-duo-bridge](https://github.com/weilinfox/a7r5-milkv-duo-bridge) — Duo（CV1800B / Duo 256M）配 Sony A7R V 相机的脱机引导与只读备份套件：40-pin 排针经 1.8V 电平隔离接相机 Multi 15 针串口做 BootROM 串口 RAM 注入，USB Host 接相机侧面 Type-C（可编译切回 Multi 前排 USB 2.0）跑 480 Mbps Fastboot；开机自启动默认只读，传完清页缓存冷重读复算 SHA-256 + SHA-512 双哈希并落 `SHA256SUMS.txt` / `SHA512SUMS.txt`，蓝灯用闪烁码报状态。分 `uart-boot`（Linux 大核 + C906 小核精确时序）、`usb-fastboot`（宿主侧纯 C 工具）、`camera-payload`（AArch64 裸机载荷 `fastboot.bin`，约 24.8 KiB）与 `system`（Buildroot 自启动与一键 SSH 部署）四块，附 4,338 项主机单测；32 位 BootROM 解锁码不内置、需按上游仓库自填；主机侧 MIT，载荷 GPL-2.0-only · 0★
- [chuckyemsys/duos-eldercare-ai](https://github.com/chuckyemsys/duos-eldercare-ai) — Duo S 上的助老睡眠收音机与 Gemini 语音伴侣（泰语 / 英语）：Debian 13 上跑 Flask 网页（:8080）与 systemd 服务，经 PulseAudio 17 走蓝牙 A2DP 播放离线 MP3 或 YouTube 音频，带 30 分钟到 6 小时渐弱睡眠定时；README 记了四个实测坑与修法——Debian 13 的 PipeWire 在 C906 上发 RVV 1.0 指令 SIGILL（换 PulseAudio）、AIC8800 调试日志刷爆串口导致 SBC Bitpool 卡在 2（静默后回到 53）、journald 吃 30% 内存（压到约 9 MB）、内置麦走 HFP 返回 0 字节（改用 USB 麦）；MIT · 0★

**硬件与外壳**

- [iyegoroff/milkv-duo-s-case](https://github.com/iyegoroff/milkv-duo-s-case) — Duo S 参数化 3D 打印外壳 · 12★
- [pauleffect90/MilkVDuoKicad](https://github.com/pauleffect90/MilkVDuoKicad) — KiCad 符号与封装 · 4★
- [Tosainu/milkv-duo-iob](https://github.com/Tosainu/milkv-duo-iob) — IO 扩展板设计文件
- [ambraglow/milkv-pi-template](https://github.com/ambraglow/milkv-pi-template) — Milk-V Duo 的树莓派 Zero HAT 尺寸 KiCad 模板：Duo 原理图符号与封装库（`MilkV_Duo.kicad_sym` / `MilkV_Duo.pretty`），加上一块按 Pi Zero v1.3 HAT 定位孔画好的底板工程 · 0★

---

## 11. Gitee 项目与中文教程

**Gitee（21 个）**

- [tinylab/milkv-buildroot](https://gitee.com/tinylab/milkv-buildroot) — 泰晓社区镜像的 Buildroot 构建工程
- [tinylab/duo-buildroot-sdk](https://gitee.com/tinylab/duo-buildroot-sdk) — 官方 V1 SDK 国内镜像
- [tinylab/duo-examples](https://gitee.com/tinylab/duo-examples) — 官方示例国内镜像
- [tinylab/i2c-lsm6dsr](https://gitee.com/tinylab/i2c-lsm6dsr) — I²C LSM6DSR 传感器示例
- [weilinfox/pinpong-milkv-duo-doc](https://gitee.com/weilinfox/pinpong-milkv-duo-doc) — 在 Duo 上跑 pinpong · 3★
- [lan-ruixin/duo-buildroot-sdk](https://gitee.com/lan-ruixin/duo-buildroot-sdk) — 个人维护的 V1 分支，补了中文编译说明
- [lan-ruixin/milkv-duo-rtl8723du](https://gitee.com/lan-ruixin/milkv-duo-rtl8723du) — RTL8723DU WiFi/蓝牙适配
- [qhw136/milkv_duo_sdk](https://gitee.com/qhw136/milkv_duo_sdk) — 补 LCD/触摸/WiFi/蓝牙的增强 SDK
- [zhidao101/Milkv_duo_Ubuntu_image](https://gitee.com/zhidao101/Milkv_duo_Ubuntu_image) — 256M 与 512MB 的 Ubuntu 22.04 镜像
- [tiberium/duosdk2yocto](https://gitee.com/tiberium/duosdk2yocto) — 把 SDK 改造成 Yocto 构建
- [tiberium/meta-milkv-duo-sdk](https://gitee.com/tiberium/meta-milkv-duo-sdk) — 配套 meta layer
- [fixxer2020/duo-multimedia-examples](https://gitee.com/fixxer2020/duo-multimedia-examples) — 多媒体示例镜像
- [dongshan-community/DongShanPiExtboard](https://gitee.com/dongshan-community/DongShanPiExtboard) — Duo 256M 的 mini-ITX 扩展板
- [linux-proj/Milkv-duo_Cross_Compile_software](https://gitee.com/linux-proj/Milkv-duo_Cross_Compile_software) — 预编译交叉编译依赖包
- [atari/opencv-mobile](https://gitee.com/atari/opencv-mobile) — opencv-mobile 同步仓（riscv64-musl、硬件 JPG 解码、MIPI CSI）· 5★
- [unicornx/riscv-operating-system-mooc](https://gitee.com/unicornx/riscv-operating-system-mooc) — RVOS 课程代码（已移植到 Duo）· 541★
- [openeuler/UniProton](https://gitee.com/openeuler/UniProton) — 含 `demos/milkv-duo` 的大小核示例 · 73★（仓库已迁往 AtomGit）
- [k0059/duo-buildroot-sdk-v2](https://gitee.com/k0059/duo-buildroot-sdk-v2) — SDK V2 的 sg200x-evb 分支
- [xju_kjc/duo-buildroot-sdk](https://gitee.com/xju_kjc/duo-buildroot-sdk) — V1 SDK 完整镜像（中/日/英 README）
- [jinghang/hos](https://gitee.com/jinghang/hos) — HOS：Duo 256M（SG2002）上的裸机最小系统，复用 SDK 的 FSBL/OpenSBI/U-Boot，由 U-Boot 以 FIT 把 S 模式内核加载到 `0x80200000`，串口打印 `Hello Hos`；自带 ST7789V（240×320，SPI2）轮询驱动与 16×32 点阵字体，文档写了 JTAG 调试（把 GP0~GP3 复用成 4-wire JTAG，配 CKLink + T-Head DebugServer）和用 U-Boot `fatload` 更新 `boot.sd` 的流程，工具链用精简版 [host-tools](https://gitee.com/jinghang/host-tools)
- [adrian-tobar/duos-buildroot-arm](https://gitee.com/adrian-tobar/duos-buildroot-arm) — Duo S 的 SDK V2 分支 `ap_img`：裁掉多媒体/蓝牙模块与多余用户工具压小镜像、配好 IPv6 与 udhcpc，再加 hostapd/dnsmasq 配置和 `S99zz-ap-network` 开机脚本，直接出 Wi-Fi AP 镜像；仓库自述支持在 ARM 平台编译

**中文教程与文章（23 篇）**

- 博客园 [milkv-duo 启动流程分析：手动构建 fip.bin [1/2]](https://www.cnblogs.com/maomaotou-thu/p/17765721.html) · [2/2](https://www.cnblogs.com/maomaotou-thu/p/17766024.html) · [手动构建 boot.sd](https://www.cnblogs.com/maomaotou-thu/p/17767315.html) — 想搞懂启动链必读
- 博客园 [Milk-V Duo S 使用报告](https://www.cnblogs.com/BiaoZyx/p/18956632) — 开箱到外设试用，含踩坑
- 博客园 [大作业：milkv-duo 小车设计工作日志](https://www.cnblogs.com/Cybersites/p/18859275)
- 博客园 [小核引导 RTOS —— RISC-V C906](https://www.cnblogs.com/gaoyang3513/articles/18854508)
- 博客园 [集成构建流程之根文件系统 Buildroot](https://www.cnblogs.com/gaoyang3513/p/18854502) · [网络升级固件](https://www.cnblogs.com/gaoyang3513/p/18854509) · [以太网使用与配置](https://www.cnblogs.com/gaoyang3513/p/18854518) · [Docker 开发环境搭建](https://www.cnblogs.com/gaoyang3513/p/18854511)
- 博客园 [milkv duo 256M 使用 Debian 系统](https://www.cnblogs.com/GrootStudy/p/18225934)
- 博客园 [milkV-duo 的 Linux 开发环境搭建](https://www.cnblogs.com/yzh0526/p/18098794)
- 博客园 [milk-v duo 开机引导进入 rust 程序](https://www.cnblogs.com/longxiangam/p/19640491)
- 掘金 [milkv-duo 开发环境搭建 & 烧录](https://juejin.cn/post/7269416466314821668) · [打包 SDK 时遇到的问题及解决](https://juejin.cn/post/7269417409370505235) · [小奶板点灯 & sensor bring up](https://juejin.cn/post/7269644295588659261) · [image burn](https://juejin.cn/post/7269424598260334648) · [milkv 256duo 初品](https://juejin.cn/post/7355829021311238182) · [把 Duo S 变成 Wi-Fi AP](https://juejin.cn/post/7712110170349027391)
- B 站专栏 [Milk-v Duo：35 块带 TPU 1GHz 的 Linux 开发板](https://www.bilibili.com/read/cv24253633) · [Linux 与 RTOS 双核开发实践](https://www.bilibili.com/read/cv27449966) · [Duo S 部署 PicoClaw 完整教程](https://www.bilibili.com/read/cv46804507) · [Ubuntu 20.04 详细编译环境搭建指南](https://www.bilibili.com/read/cv24743710)

> **CSDN 与知乎暂缺**：这两个站在本机网络下返回 521 / 403（浏览器直访同样被拦），无法通过「页面确实存在」的校验，因此不收未核实的链接。RT-Thread 问答社区 `club.rt-thread.org` 同样被 WAF 拦截。等能直连时再补。

---

## 12. 这个索引怎么维护

- 每天 14:00 自动跑一次全网增量扫描（官方 releases、文档站新页、新视频、新仓库），有变化就提交更新
- 只收**能打开**的链接；每次更新跑一遍全量链接检查，死链下线或换新地址
- 视频要求确实用了 Duo 系列；项目要求仓库里真的支持这些板子（不是只提一句）
- 收录不代表背书。第三方镜像与项目的安全性、许可证、维护状态请自己判断
- 发现漏掉的资源，欢迎提 issue 或 PR；提 PR 时请按现有分节放，并注明适用板型（Duo / Duo 256M / Duo S）

[返回语言索引](README.md)
