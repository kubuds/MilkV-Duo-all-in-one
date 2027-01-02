# Milk-V Duo シリーズ リソース総覧（Duo · Duo 256M · Duo S）

Milk-V Duo シリーズで見つけられるリソースは、できるだけこの 1 ページにまとめています。公式ドキュメントとデータシート、すぐにダウンロードできるイメージ、SDK とツールチェーン、GitHub と Gitee のオープンソースプロジェクト、そして Bilibili と YouTube で実際にこのボードを使っている動画です。

このページはファームウェアやドキュメント本体を複製・ミラーせず、出典とメンテナーのみを示します。**コミュニティのイメージとプロジェクトは Milk-V によるテストや承認を受けていません**。書き込みの前に、ボードの種類、SoC、メモリ、ストレージメディア、リリースノートをご自身で確認してください。

> **まず、手元にあるのがどのボードかを確認してください。** 3 世代の製品は同じものではありません。Duo は CV1800B（64 MB メモリ）、Duo 256M は SG2002（256 MB、Cortex-A53 が 1 基追加）、Duo S は SG2000（512 MB、Wi-Fi 6 / BT5 と eMMC はオプション）を搭載しています。**初代 Duo は公式に生産終了（EOL）とされています**。新しいプロジェクトでは 256M か Duo S をそのまま選ぶことをおすすめします。

---

## 1. ボードの種類とバリエーション

| 型番 | SoC | メモリ | ストレージ | 無線 | イーサネット | TPU | ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Duo** | CVITEK CV1800B | 64 MB | microSD またはオンボード SD NAND | なし | 100M（PHY） | 0.5 TOPS@INT8 | 生産終了 EOL |
| **Duo 256M** | SG2002 | 256 MB | microSD またはオンボード SD NAND | なし | 100M（PHY） | 1.0 TOPS@INT8 | 販売中 |
| **Duo S** | SG2000 | 512 MB | microSD + 基板上 eMMC 実装位置 | **オプション** Wi-Fi 6 / BT5 | 100M（RJ45、PoE HAT 対応） | 0.5 TOPS@INT8 | 販売中 |
| **Duo Module 01**（コアボード + 評価ボード） | SG2000 | 512 MB | 8 GB eMMC オンボード | Wi-Fi 6 / BT5.4 オンボード | 2× 100M | 0.5 TOPS@INT8 | 販売中 |

**Duo S の 4 つの組み合わせ**：eMMC の実装あり / なし × Wi-Fi モジュールの実装あり / なしで、全部で 4 つの SKU があります。購入時は、商品ページにどれが書かれているかをよく確認してください。

イメージは**起動メディアだけで区別**され（`-sd` / `-emmc`）、Wi-Fi では区別されません —— 公式 v2.0.2 の 7 つのアセットにも、wifi という文字を含むイメージは 1 つもありません（下表参照）。したがって：

- Wi-Fi あり / なしの Duo S は同じイメージを書き込みます。無線機能は、基板上にそのモジュールがあるかどうかで決まります
- eMMC ありのボードは、`-sd` イメージを書き込んで TF カードから起動することも、`-emmc` イメージをオンボードストレージに書き込むこともできます
- eMMC が**ない**ボードは TF カードのみです

---

## 2. 購入先

Taobao の「苦芽企業店（Kubuds）」で以下の 3 種類を販売しています（商品ページの詳細表示には Taobao へのログインが必要です。リンク自体は 200 を返します）：

- **Milk-V Duo 256M**（SG2002、256 MB、Wi-Fi なし）：https://item.taobao.com/item.htm?id=842972320584&skuId=5661357677549
- **Milk-V Duo S ベーシック版**（SG2000、512 MB、Wi-Fi なし・eMMC なし）：https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544644
- **Milk-V Duo S Wi-Fi 版**（SG2000、512 MB、Wi-Fi 6 / BT あり、eMMC なし）：https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544645

Duo S の 2 件は**同一商品の別 SKU** です（`id` が同じで `skuId` が異なります）。注文時は SKU 名に Wi-Fi が含まれるか確認してください。どちらも eMMC はありません。オンボードストレージが必要なら eMMC 版を別途探してください。初代 Duo（CV1800B）は生産終了のため購入リンクは載せていません。

このページで商業色があるのはこの節だけです。それ以外は上流の出典のみを指しています。

---

## 3. 公式ドキュメント、データシート、ハードウェア資料

**ドキュメントサイト：ページごとの索引**

- 起点：[Duo シリーズの概要と仕様比較](https://milkv.io/docs/duo/overview)（4 製品の完全な仕様表で、EOL 声明の出典でもあります） · [ドキュメントサイトのトップ](https://milkv.io/docs/duo/getting-started)
- ボード別ガイド：[Duo](https://milkv.io/docs/duo/getting-started/duo) · [Duo 256M](https://milkv.io/docs/duo/getting-started/duo256m) · [Duo S](https://milkv.io/docs/duo/getting-started/duos) · [Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- 電源投入と書き込み：[システムの起動](https://milkv.io/docs/duo/getting-started/boot) · [初回接続と USB ネットワーク](https://milkv.io/docs/duo/getting-started/setup) · [イメージダウンロード一覧](https://milkv.io/docs/duo/getting-started/download) · [Buildroot SDK のビルド](https://milkv.io/docs/duo/getting-started/buildroot-sdk) · [Windows RNDIS ドライバーのインストール](https://milkv.io/docs/duo/getting-started/windows-rndis-dirver)
- デュアルコアと低レベル：[サブコア 8051 の開発](https://milkv.io/docs/duo/getting-started/8051core) · [RTOS 小コア開発](https://milkv.io/docs/duo/getting-started/rtoscore) · [Arduino サポート](https://milkv.io/docs/duo/getting-started/arduino) · [低レベル開発](https://milkv.io/docs/duo/low-level-dev)（[MIPI DSI](https://milkv.io/docs/duo/low-level-dev/mipi-dsi)）
- アプリケーション開発：[概要](https://milkv.io/docs/duo/application-development) · [GPIO sysfs](https://milkv.io/docs/duo/application-development/gpio-sysfs) · [ピンマルチプレクス](https://milkv.io/docs/duo/application-development/pinmux) · [wiringX](https://milkv.io/docs/duo/application-development/wiringx) · [pinpong](https://milkv.io/docs/duo/application-development/pinpong) · [マルチメディアフレームワーク](https://milkv.io/docs/duo/application-development/multimedia)
- カメラ：[USB カメラ](https://milkv.io/docs/duo/camera/usb) · [GC2083 センサー](https://milkv.io/docs/duo/camera/gc2083) · [ISP tuning](https://milkv.io/docs/duo/camera/tuning)
- TPU と TDL：[TPU の紹介](https://milkv.io/docs/duo/application-development/tpu/tpu-introduction) · [TDL SDK の紹介](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-introduction) · YOLO：[v5](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov5) · [v8](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov8) · [v11](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo11) · [v12](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo12) · [顔検出](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-face-detection) · [歩行者検出](https://milkv.io/docs/duo/application-development/tdl-sdk/pedestrian-detection) · [人とペットの検出](https://milkv.io/docs/duo/application-development/tdl-sdk/yolov8-person-pets-detection)
- TPU モデルの実測（公式手順どおりに Docker 環境を用意）：[Docker 環境](https://milkv.io/docs/duo/application-development/tpu/tpu-docker) · [ResNet18](https://milkv.io/docs/duo/application-development/tpu/tpu-resnet18) · [MobileNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-mobilenetv2) · [GoogleNet](https://milkv.io/docs/duo/application-development/tpu/tpu-googlenet) · [DenseNet](https://milkv.io/docs/duo/application-development/tpu/tpu-densenet) · [SqueezeNet](https://milkv.io/docs/duo/application-development/tpu/tpu-squeezenet) · [ShuffleNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-shufflenetv2) · [YOLOv5](https://milkv.io/docs/duo/application-development/tpu/tpu-yolov5) —— TPU の章自身が、本格的な開発には TDL SDK を使うよう注記しています
- IO 拡張ボード：[IO Board の概要](https://milkv.io/docs/duo/io-board) · [Duo S PoE HAT](https://milkv.io/docs/duo/io-board/duos-poe-hat) · [USB イーサネット IO ボード](https://milkv.io/docs/duo/io-board/usb-ethernet-iob)
- アクセサリ接続（公式 Accessories ドキュメント、いずれも Duo S を例に説明）：[Pico-8SEG-LED 数字管](https://milkv.io/docs/duo/Accessories/Pico-8SEG-LED) · [Pico-ePaper-2.13 電子ペーパー](https://milkv.io/docs/duo/Accessories/Pico-ePaper-2.13) · [TFT-ST7789 ディスプレイ](https://milkv.io/docs/duo/Accessories/ST7789)
- [DF9GMS 180° マイクロサーボ](https://milkv.io/docs/duo/Accessories/df9gms180) · [DHT22 温湿度センサー](https://milkv.io/docs/duo/Accessories/dht22)
- 公式がまとめたリソースとエコシステムの進捗：[有用なリソース一覧](https://milkv.io/docs/duo/useful-resources) · [メインラインカーネルのサポート状況](https://milkv.io/docs/duo/resources/mainline) · [アップストリーム対応の現状](https://milkv.io/docs/duo/resources/upstream-status) · [MMF マルチメディアフレームワーク](https://milkv.io/docs/duo/resources/mmf) · [OpenCV Mobile](https://milkv.io/docs/duo/resources/opencv-mobile) · [SPILVGL](https://milkv.io/docs/duo/resources/spilvgl) · [Visuino](https://milkv.io/docs/duo/resources/visuino) · [xyzdims のノート](https://milkv.io/docs/duo/resources/xyzdims)
- [ドキュメントサイトのソース](https://github.com/milk-v/milkv.io) —— ドキュメントの誤りや翻訳の追加は、ここに PR を送ってください

**製品ページ**

- [Duo（シリーズページ）](https://milkv.io/duo) · [Duo S](https://milkv.io/duo-s) · [Duo Module 01](https://milkv.io/duo-module-01)
- Duo 256M には独立した製品ページがありません。仕様はシリーズページと[ドキュメント](https://milkv.io/docs/duo/getting-started/duo256m)を参照してください

**ハードウェアファイルとチップのマニュアル**

- [duo-files](https://github.com/milkv-duo/duo-files) —— 公式のボード関連ファイル総合リポジトリ：回路図、データシート、機械図、シルク印刷
- 回路図：[Duo](https://github.com/milkv-duo/duo-files/blob/main/duo/hardware/duo-schematic-v1.2.pdf) · [Duo 256M](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/hardware/duo-256m-v1.01-schematic.pdf) · [Duo S](https://github.com/milkv-duo/duo-files/blob/main/duo-s/hardware/duo_s_SCH_v1.1.pdf)
- データシート：[CV1800B/CV1801B 英語版](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-en.pdf)（[中国語版](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-zh.pdf)） · [SG2002 中国語版](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/datasheet/SG2002_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 中国語版](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 TRM 英語版](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_TRM_V1.0-alpha.pdf)
- [Sophgo ドキュメントのリリースページ](https://github.com/sophgo/sophgo-doc/releases) —— 上流チップドキュメントの正式な配布窓口

---

## 4. 公式イメージと書き込み

公式イメージはすべて Buildroot ベースで、V1 / V2 の 2 系統に分かれます。**64 MB の Duo には V1 をおすすめします**（V2 の AI サンプルは 64 MB では動きません）。Duo 256M と Duo S は V2 を使います。

### V2（Duo 256M / Duo S に推奨）· [v2.0.2、2026-12-25](https://github.com/milkv-duo/duo-buildroot-sdk-v2/releases)

| アセットファイル | ボード | 起動メディア | C ライブラリ / アーキテクチャ |
| --- | --- | --- | --- |
| `milkv-duo-musl-riscv64-sd_v2.0.2.img.zip` | Duo | TF カード | musl / riscv64 |
| `milkv-duo256m-musl-riscv64-sd_v2.0.2.img.zip` | Duo 256M | TF カード | musl / riscv64 |
| `milkv-duo256m-glibc-arm64-sd_v2.0.2.img.zip` | Duo 256M | TF カード | glibc / arm64（A53 経由） |
| `milkv-duos-musl-riscv64-sd_v2.0.2.img.zip` | Duo S | TF カード | musl / riscv64 |
| `milkv-duos-glibc-arm64-sd_v2.0.2.img.zip` | Duo S | TF カード | glibc / arm64（A53 経由） |
| `milkv-duos-musl-riscv64-emmc_v2.0.2.zip` | Duo S（eMMC 必須） | オンボード eMMC | musl / riscv64 |
| `milkv-duos-glibc-arm64-emmc_v2.0.2.zip` | Duo S（eMMC 必須） | オンボード eMMC | glibc / arm64 |

v2.0.2（2026-12-25）の 7 つのアセットは v2.0.1 と 1 対 1 に対応しており、ファイル名のバージョンが `v2.0.2` になっただけです。公式リリースノートの Change log と Known Issues の各節は、まだプレースホルダー（`...`）のままです。

### V1 · [v1.1.4、2024-11-22](https://github.com/milkv-duo/duo-buildroot-sdk/releases)

| アセットファイル | ボード | 起動メディア |
| --- | --- | --- |
| `milkv-duo-sd-v1.1.4.img.zip` | Duo | TF カード |
| `milkv-duo256m-sd-v1.1.4.img.zip` | Duo 256M | TF カード |
| `milkv-duos-sd-v1.1.4.img.zip` | Duo S | TF カード |
| `milkv-duos-emmc-v1.1.4.zip` | Duo S（eMMC 必須） | オンボード eMMC |
| `arduino-milkv-duo-sd-v1.1.4.img.zip` など 4 個 | 3 種類のボード | 同じ命名規則、Arduino プリセットイメージ |

### 書き込みのポイント

- TF カードイメージ：解凍後に balenaEtcher / `dd` で書き込み、カードを挿して電源を入れれば使えます。**ssh はデフォルトで有効、USB-NCM ネットワークインターフェースもデフォルトで有効、root のパスワードは `milkv`**
- eMMC イメージ：TF カードイメージとは**書き方が違います**。Duo S は Recovery キーを押しながら Type-C ケーブルで PC に接続し、CVITEK の `usb_dl.exe`（Windows）または `CviBurn` ツールで USB から書き込みます。書き込みの前に必ず TF カードを抜いてください
- Duo S には **ARM / RISC-V の起動切り替えスイッチ**があり、ファームウェアとスイッチが一致しないと起動しません。シリアルログの先頭文字が `C` なら RISC-V 起動、`B` なら ARM 起動です
- Duo S の Type-C（USB-NCM）と Type-A（USB HOST）は**同時に使えません**。`/mnt/system/usb.sh` のシンボリックリンクで切り替えます

---

## 5. サードパーティイメージ（コミュニティ管理、ボード別）

公式ダウンロードページに[サードパーティイメージの表](https://milkv.io/docs/duo/getting-started/download)があります。ここではボード別に並べ、直接クリックできるようにしています。

### Duo（CV1800B、64 MB）

- [Fedora 41 ミラーサイト](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo/images/latest/) —— Fedora-V Force が管理、上流に追随して更新
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) —— イメージビルドスクリプト、Duo 256M 用もビルドできます
- [Debian / Ubuntu イメージビルダー](https://github.com/logicethos/Milk-V_Duo_Linux2SD) —— 自分でイメージを作るならこれ
- [Debian 13（trixie、64MB 専用、TechnoTUT 版）](https://github.com/TechnoTUT/milkv-duo-debian) —— 書き込みスクリプトと既成イメージ：v0.2.0（2026-12-14）以降は既定でメインライン Linux 6.12 LTS（起動後約 20MB 使用、約 33MB 使用可能）、ION を 0 に、USB-C は NCM ネットワークアダプタ。`KERNEL=vendor ./build.sh` でベンダー 5.10 版に切り替え可能、カメラと TPU は使えない
- [Arch Linux](https://community.milkv.io/t/arch-linux-on-milkv-duo-milkv-duo-arch-linux/329) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1) · [Debian フルイメージ](https://community.milkv.io/t/milkv-duo-duo-debian-full-7z-519m-download/862)
- [OpenWrt / VizOS](https://github.com/Pillar1989/VizOS) · [Zephyr（サブコア）](https://github.com/kinsamanka/milkv-zephyros) · [Yocto レイヤー](https://github.com/kinsamanka/meta-milkv)
- [RT-Thread cvitek BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/cvitek)（[RISC-V RT-Thread プログラミングガイド](https://riscv-rtthread-programming-manual.readthedocs.io/zh-cn/latest/)） · [ThreadX 移植](https://github.com/saicogn/ThreadX-to-RISC-V64)

### Duo 256M（SG2002）

- [Fedora 41 ミラーサイト](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo256M/images/latest/)
- [Debian（Fishwaldo / sophgo-sg200x-debian）](https://github.com/Fishwaldo/sophgo-sg200x-debian/releases/tag/v1.4.0) —— 最新 v1.4.0（2024-06-01）、Duo S の eMMC 対応を追加
- [Debian sid（scpcom / sophgo-sg200x-debian）](https://github.com/scpcom/sophgo-sg200x-debian/releases) —— Duo 256M と Duo S の両方をカバー（SD カードと eMMC のイメージ）、現在 v1.9.36（2026-12-30）：カーネルの変更はなく、ターゲットイメージのパッケージに openssh-client を追加、BSP が adca27c に更新；v1.9.35（2026-12-28）：カーネルの変更はなく、sg200x の apt ソースに updates リポジトリを追加、apt autoremove 後に依存を再インストールしてライブラリの誤削除を防止、qemu-*-static がなくても qemu-user-binfmt でビルド可能、board-support の python3 バージョン更新、ttyd に cmake_minimum_required 3.6 パッチ、tinyalsa を SDK ツールチェーンでクロスコンパイル、python3-zipp addon 追加、BSP を 52960e7 に更新、ディストリビューションに forky を追加；v1.9.34（2026-12-21）：カーネルの変更はなく、ustreamer を 70aad35 に更新、ttyd addon は有効時のみビルド、nanokvmpro の maixcam2-python3 と nodesource-npm は jammy / noble のみでインストール；v1.9.33（2026-12-20）：カーネルの変更はなく、python3 addon に python3-installer を追加、ax620e ファミリ（MaixCAM2 / NanoKVM Pro）の BSP を 35562d8 に更新。v1.9.32（2026-12-19）はカーネルの変更がなく、PiKVM の kvmd を v4.234、ustreamer を v6.67 に更新、BSP バージョン 1.0.90、nanokvm-pro 向け kvmd バリアントも追加。v1.9.31（2026-12-15）は nanokvm-pro 1.2.16・ustreamer・maixcam2 などの addon を更新、v1.9.30（2026-12-04）は 5.10 カーネルの git ref を a5ca71a に更新、v1.9.29（2026-12-04）では 6.6 / 6.18 のカーネル選択肢を追加し Duo 256M・Duo S・LicheeRV Nano の 3 ボードで RISC-V V 拡張を有効化
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) · [Arch Linux](https://community.milkv.io/t/debian-arch-linux-on-milkv-duo-256m-milkv-duo-256m-debian-arch-linux/1110) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1)

### Duo S（SG2000）

- [Fedora 41 ミラーサイト](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/DuoS/images/latest/) —— デフォルトのアカウントは `root`、パスワードは `riscv`
- [Debian（scpcom）](https://github.com/scpcom/sophgo-sg200x-debian/releases) —— `root`/`rv` と `debian`/`rv` の 2 組のアカウント、現在 v1.9.36（2026-12-30）
- [Debian 13（CorBian）](https://github.com/corcor-org/CorBian) —— Duo S 専用、Debian 13（Trixie）riscv64。カーネル 7.3.10 上でビッグコアの Linux と C906L の RTOS が並行動作。GPG 署名付き APT リポジトリ、`corbian-doctor` / `corbian-update`（更新前バックアップ・パッケージ単位ロールバック）、`corbian-boot-config` を備える。最新 v0.3.1（2027-01-01）：v0.3.0 イメージで root アカウントがロックされていた問題を修正（初期アカウント root・パスワード corcor、初回ログインで変更強制）、AIC8800 Bluetooth を既定で有効化（bluez 5.82 と `corbian-btattach` サービス）、`corbian-c906l` 0.1.3 はロックパスを `/run/corbian-c906l` に変更、APT リポジトリは 2027-01-01 から corbian.corcor.org/apt で公開；SD イメージ `CorBian-DuoS-riscv64-sd.img.xz`、eMMC USB 書き込みバンドル、`SHA256SUMS`
- [NuttX（lupyuen）](https://github.com/lupyuen/nuttx-sg2000/releases) —— Duo S で NuttX を動かす既成イメージ
- [Armbian](https://www.armbian.com/milkv-duos-arm/) · [RISC-V 版](https://www.armbian.com/milkv-duos-riscv/) —— 2026-11-25 の 26.11.3 でコミュニティ支援（CSC）から公式 Standard に昇格：ARM 版と RISC-V 版の 2 種類のイメージ、edge カーネル 7.3.6、Ubuntu 26.04 / Debian 13 Minimal

---

## 6. SDK、ツールチェーン、サンプル

- SDK ソース：[Buildroot SDK V1](https://github.com/milkv-duo/duo-buildroot-sdk) · [Buildroot SDK V2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) · [ホスト側ツールチェーン](https://github.com/milkv-duo/host-tools)
- [duo-examples](https://github.com/milkv-duo/duo-examples) —— 公式 C/C++ サンプル：[GPIO 点滅](https://github.com/milkv-duo/duo-examples/tree/main/blink) · [I²C](https://github.com/milkv-duo/duo-examples/tree/main/i2c) · [SPI](https://github.com/milkv-duo/duo-examples/tree/main/spi) · [ペリフェラルドライバ操作ガイド（PDF）](https://github.com/milkv-duo/duo-examples/blob/main/adc/PeripheralDriverOperationGuide_en.pdf)
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux)（ピンマルチプレクス） · [duo-wiringx](https://github.com/milkv-duo/duo-wiringx)（wiringX 移植） · [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo)（LVGL framebuffer） · [duo-accessories](https://github.com/milkv-duo/accessories)（公式アクセサリー）
- Arduino：[アーカイブ済みの公式コアライブラリ](https://github.com/milkv-duo/duo-arduino)（リポジトリは [sophgo-arduino](https://github.com/kubuds/sophgo-arduino) を指しています） · [Duo Arduino サンプル](https://github.com/milkv-duo/duo-arduino-examples)
- SoC 側ツール：[CV180X TPU SDK](https://github.com/milkv-duo/tpu-sdk-cv180x) · [SG200X TPU SDK](https://github.com/milkv-duo/tpu-sdk-sg200x) · [TPU-MLIR モデル変換](https://github.com/milkv-duo/tpu-mlir)
- TDL（深層学習サンプル）：[CV180X / Duo](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) · [SG200X / Duo 256M & Duo S](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) · [SDK V2 版 TDL サンプル](https://github.com/milkv-duo/duo-tdl-examples) · [YOLO デプロイ](https://github.com/milkv-duo/duo-yolo-deployment)
- マルチメディア：[duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples)

---

## 7. 公式組織、コミュニティ、交流

- [milkv-duo GitHub 組織](https://github.com/milkv-duo) —— 公式 SDK、サンプル、ハードウェアファイルはすべてここにあります
- [Milk-V コミュニティの Duo カテゴリ](https://community.milkv.io/c/duo/5) —— 質問と体験談の主な場所
- [Duo Module 01 評価ボードのドキュメント](https://milkv.io/docs/duo/getting-started/duo-module-01)
- 旧 `forum.sophgo.com` はアクセスできません（2026-10 の実測で接続失敗）。チップ側の資料は [sophgo-doc](https://github.com/sophgo/sophgo-doc/releases) から入手してください

---

## 8. 動画：Bilibili（73 本）

すべて 1 件ずつページの存在（HTTP 200）と、タイトル・概要が実際に Duo シリーズを指していることを確認済みです。再生数は各項目の収録日時点のスナップショット（既存項目は 2026-10-31）で、人気の参考程度です。

**东东老师 シリーズ（eastdong）—— ゼロから始めるのに最適**

- 《零压力上手 RISC-V：东东老师带你玩转 milk-v duo》01. RVOS on Duo — [BV1vm421E7R6](https://www.bilibili.com/video/BV1vm421E7R6/) · 9578
- 02. RT-Thread on Duo — [BV1ym411z7Qo](https://www.bilibili.com/video/BV1ym411z7Qo/) · 3558
- 04. Camera 和 YOLOv5 图像识别 — [BV1mt421A7tL](https://www.bilibili.com/video/BV1mt421A7tL/) · 2972
- 05. TPU 使用 — [BV1Wi421Q7b4](https://www.bilibili.com/video/BV1Wi421Q7b4/) · 2171
- 06. 完结（补讲 Duo 256M 的新变化）— [BV1Fx4y1W7x9](https://www.bilibili.com/video/BV1Fx4y1W7x9/) · 2212

**苦芽科技 —— Duo S 公式コースの一連の流れ**

- 00. 认识 Milk-V Duo S — [BV1PNDoYeEpT](https://www.bilibili.com/video/BV1PNDoYeEpT/) · 2307
- 01. Windows 下安装及启动 — [BV1u3DYYGES7](https://www.bilibili.com/video/BV1u3DYYGES7/) · 376
- macOS 下安装及启动 — [BV1U5qqYUEAm](https://www.bilibili.com/video/BV1U5qqYUEAm/) · 233
- 02. SPI 演示 — [BV1vYqHYnE8G](https://www.bilibili.com/video/BV1vYqHYnE8G/) · 186

**入門とレビュー**

- 35 块带 TPU、1GHz 的 Linux 开发板，还玩啥树莓派（科学中国）— [BV19h4y1t7Ct](https://www.bilibili.com/video/BV19h4y1t7Ct/) · 1.9 万
- 镜像烧写教程：带 TPU 的 RISC-V Linux 板（斑梨电子）— [BV1uM4y1n763](https://www.bilibili.com/video/BV1uM4y1n763/) · 9098
- 能跑轻量 AI 的最便宜 RISC-V Linux 开发板？Duo 64M（捡个肥仔上战场）— [BV11w411j71u](https://www.bilibili.com/video/BV11w411j71u/) · 9365
- RISC-V 峰会现场 Duo 开箱（半导体都市隶人 Ayla）— [BV1oh4y1K724](https://www.bilibili.com/video/BV1oh4y1K724/) · 8415
- 野生的开发板性能再强又有何用，软件适配稀烂：Duo 256M 尝试 Arduino 彻底失败（沈洁 Eacc）— [BV1sZZHYdEPP](https://www.bilibili.com/video/BV1sZZHYdEPP/) · 8026 ← **否定的なレビュー、一見の価値あり**
- 35 元的 milkv-duo Linux 单片机还要啥自行车（开源社区的二掌柜）— [BV1tM4y1Y7kh](https://www.bilibili.com/video/BV1tM4y1Y7kh/) · 2792
- 学习 RISC-V 能跑 Debian & Linux 的最便宜开发板之一（蘭雅 sRGB）— [BV1XQ4y1E7Tj](https://www.bilibili.com/video/BV1XQ4y1E7Tj/) · 3054
- 好玩！RISC-V duo256M 开发板测玩（蘭雅 sRGB）— [BV1Zw411V7bK](https://www.bilibili.com/video/BV1Zw411V7bK/) · 2257
- 麻雀虽小五脏俱全：超高性价比开发板 Milk-V Duo S（qinyunti）— [BV1hyKmzJEw5](https://www.bilibili.com/video/BV1hyKmzJEw5/) · 664
- 刷机教程：Milk-V Duo S 512MB（斑梨电子）— [BV1ez421z7r2](https://www.bilibili.com/video/BV1ez421z7r2/) · 938

**環境構築と書き込み**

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

**ペリフェラル、表示、デュアルコア**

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

**システム移植**

- 在 Duo 上运行 ThreadX（谁说现在是冬天呢）— [BV1yi421C7SK](https://www.bilibili.com/video/BV1yi421C7SK/) · 419
- 在小核上运行 Zephyr OS（谁说现在是冬天呢）— [BV1uK421Y7x9](https://www.bilibili.com/video/BV1uK421Y7x9/) · 435
- 在 Duo 256M 上运行 Arch Linux（谁说现在是冬天呢）— [BV1j8yyYTEp2](https://www.bilibili.com/video/BV1j8yyYTEp2/) · 1274
- 在 Duo S 上启动 NuttX（悲伤的黑山羊）— [BV1RMUeYjELe](https://www.bilibili.com/video/BV1RMUeYjELe/) · 75
- 罗君：Duo 的 UniProton 适配（PLCT 内部报告）（lazyparser）— [BV1RD421G773](https://www.bilibili.com/video/BV1RD421G773/) · 903
- Duo S 启动！（谁说现在是冬天呢）— [BV1Bm421N72y](https://www.bilibili.com/video/BV1Bm421N72y/) · 564
- 使用 Wi-Fi 连接 Duo S（谁说现在是冬天呢）— [BV11r421T7Sk](https://www.bilibili.com/video/BV11r421T7Sk/) · 318
- 在 Duo S 上部署 Caddy 服务器（谁说现在是冬天呢）— [BV1poBzYQEoC](https://www.bilibili.com/video/BV1poBzYQEoC/) · 214
- Duo 256M 部署相册文件管理器和博客笔记（蘭雅 sRGB）— [BV1cC4y1e7uk](https://www.bilibili.com/video/BV1cC4y1e7uk/) · 1455
- GameOS 開発日誌：自作 OS で Doom を動かし、内蔵の「小さなテレビ」機能から BV 番号で Bilibili 動画を再生（我的大可乐呢／作者はボード名を明記していません）— [BV1iZx46BEV7](https://www.bilibili.com/video/BV1iZx46BEV7/) · 38
- 【Milk-V Duo】Milk-V Duo u-boot 支持 tftp 下载 kernel（谁说现在是冬天呢）— [BV1SWHGehE4c](https://www.bilibili.com/video/BV1SWHGehE4c/) · 146
- 【Milk-V Duo】创建自定义 BL33 镜像并引导 RISC-V 操作系统（谁说现在是冬天呢）— [BV1umbweDEnK](https://www.bilibili.com/video/BV1umbweDEnK/) · 228
- 【Milk-V Duo】为 Duo256M 编写一个最简单的内核模块（驱动）（谁说现在是冬天呢）— [BV1kPW7eqEGu](https://www.bilibili.com/video/BV1kPW7eqEGu/) · 546
- 【Milk-V Duo】在 Duo 上运行 OpenWrt 系统（谁说现在是冬天呢）— [BV1z9YRecEVk](https://www.bilibili.com/video/BV1z9YRecEVk/) · 329
- milkv-duo 支持的 simple_http_server_python 简单文件服务器（蘭雅 sRGB）— [BV1KF411r7no](https://www.bilibili.com/video/BV1KF411r7no/) · 608

**AI / ビジョン**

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

## 9. 動画：YouTube（54 本）

海外サイトのため、プロキシ経由でないと開けません。こちらも 1 件ずつページの存在と、内容が実際に Duo に関係することを確認済みです。

**レビューと導入**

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
- Anh cốt đơ Review — ベトナム語のレビュー：開封・インターフェース・ファーストインプレッション（タイトルでは Arduino の 50 倍の性能、約 20 万ドンと謳う）— [BNv4HiiqCZ8](https://www.youtube.com/watch?v=BNv4HiiqCZ8) · Duo

**入門、書き込み、ネットワーク**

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
- Longdilo — ポルトガル語の入門：Linux 設定後に C でオンボード LED を点滅 — [lVJ-aOWjy44](https://www.youtube.com/watch?v=lVJ-aOWjy44) · Duo

**ペリフェラルと AI**

- Anton Maltsev — Is it good for computer vision? How to start a neural network on it — [dkIVDOd_Fa4](https://www.youtube.com/watch?v=dkIVDOd_Fa4) · Duo
- Mark Birss — Milk-V Duo USB input ST7789 240×240 SPI display — [Swo-zJ6brQI](https://www.youtube.com/watch?v=Swo-zJ6brQI) · Duo
- Sonny Cruz — I²C demo, source in the description — [85uglOz48Pg](https://www.youtube.com/watch?v=85uglOz48Pg) · Duo
- Sonny Cruz — RC servo demo using PWM — [1u2LZJWPtNU](https://www.youtube.com/watch?v=1u2LZJWPtNU) · Duo
- Leigh — Duo + CAM-GC2083: fix RTSP streaming to VLC — [PjiUDsoWCvo](https://www.youtube.com/watch?v=PjiUDsoWCvo) · Duo
- Muhammad Yunus — YOLOX inference on Duo S using TDL SDK + VPSS — [wzUTGK4TuqA](https://www.youtube.com/watch?v=wzUTGK4TuqA) · Duo S
- RISC-V Developers — S1E3 Enjoy RISC-V with Milk-V Duo: LED, DHT22 and DF9GMS — [IGVcgQISmaw](https://www.youtube.com/watch?v=IGVcgQISmaw) · Duo

**システム移植と完成品プロジェクト**

- Muhammad Yunus — RT-Thread on Duo S: the best RTOS for cheap RISC-V? — [WjWM5YoAq-c](https://www.youtube.com/watch?v=WjWM5YoAq-c) · Duo S
- RISC-V Developers — S1E2 Enjoy RISC-V with Milk-V Duo: RT-Thread — [B7EXWE6l9xE](https://www.youtube.com/watch?v=B7EXWE6l9xE) · Duo
- Chris McDonough — NixOS 71: NixOS on RISC-V (Milk-V Duo / Duo 256M) — [-ydXjEWUlGE](https://www.youtube.com/watch?v=-ydXjEWUlGE) · Duo 系列
- admin ka — Running Ubuntu glibc 24.04.4 on the Duo 256M — [0Dqbdtjt8Ro](https://www.youtube.com/watch?v=0Dqbdtjt8Ro) · Duo 256M
- 福田重夫 — Running Linux on the Duo 256M (RISC-V + ARM) — [Ga3HX-d8GHQ](https://www.youtube.com/watch?v=Ga3HX-d8GHQ) · Duo 256M
- Nch-Lab — Milk-V Duo 256M を買ったので Linux を動かしてみる — [tcAqYCwbqeU](https://www.youtube.com/watch?v=tcAqYCwbqeU) · Duo 256M
- Mark Birss — Duo 256 CyberDeck LoRa communicator (TLMVC) — [9qOJ3fKwfC0](https://www.youtube.com/watch?v=9qOJ3fKwfC0) · Duo 256M
- Lup Yuen Lee — #RISCV #Sophgo SG2000 Debian CoreMark: 2,470 (#MilkV Duo S) — [ql8hauB3Cyo](https://www.youtube.com/watch?v=ql8hauB3Cyo) · Duo S
- Trey Dahlberg — Doom on the Duo S — [ZidiVE5-7M4](https://www.youtube.com/watch?v=ZidiVE5-7M4) · Duo S
- Julian DeVante — Project Blue OS Alpha 1.5 update (Duo S) — [5p_DkVa_BQE](https://www.youtube.com/watch?v=5p_DkVa_BQE) · Duo S
- hgfullspec — Duo 256M で 16×10 の WS2812 マトリクスを駆動する RSS ニュースティッカー。Linux コアがヘッドラインを取得し、FreeRTOS コアが 160 個の LED を制御 — [X6sXmO1LhgM](https://www.youtube.com/watch?v=X6sXmO1LhgM) · Duo 256M
- Julian DeVante — Project Blue OS V1.7 アップデート（Duo S） — [Zqdmpxj7mmo](https://www.youtube.com/watch?v=Zqdmpxj7mmo) · Duo S

---

## 10. GitHub オープンソースプロジェクト

用途別に分類しています。star 数と最終コミット日は 2026-10-31 時点のスナップショットで、変化します。「公式」と付いたものは milkv-duo 組織のリポジトリです。

**公式 SDK、ファームウェア、ツール**

- [duo-buildroot-sdk](https://github.com/milkv-duo/duo-buildroot-sdk) — 公式 Buildroot SDK V1（Duo/CV1800B）· 495★
- [duo-buildroot-sdk-v2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) — 公式 SDK V2（Duo 256M / Duo S、SG200x）· 154★
- [duo-examples](https://github.com/milkv-duo/duo-examples) — 公式 C/C++ ペリフェラルサンプル · 159★
- [duo-sdk](https://github.com/milkv-duo/duo-sdk) — ホスト側クロスコンパイル SDK（duo-app-sdk）· 5★
- [host-tools](https://github.com/milkv-duo/host-tools) — プリビルドのホスト gcc ツールチェーン · 9★
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) — ピンマルチプレクス設定ツール · 7★
- [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) — wiringX の Duo 移植 · 11★
- [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples) — マルチメディアパイプラインのサンプル · 6★
- [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) — LVGL on framebuffer · 10★
- [duo-arduino](https://github.com/milkv-duo/duo-arduino) — 公式 Arduino サポート（アーカイブ済み、[sophgo-arduino](https://github.com/kubuds/sophgo-arduino) を指す）· 20★
- [duo-arduino-examples](https://github.com/milkv-duo/duo-arduino-examples) — Arduino サンプル
- [duo-tdl-examples](https://github.com/milkv-duo/duo-tdl-examples) — SDK V2 の TDL サンプル · 13★
- [cvitek-tdl-sdk-sg200x](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) — SG200x TDL-SDK サンプル · 30★
- [cvitek-tdl-sdk-cv180x](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) — CV180x TDL-SDK サンプル
- [tpu-sdk-sg200x](https://github.com/milkv-duo/tpu-sdk-sg200x) — SG200x TPU SDK · 5★
- [tpu-sdk-cv180x](https://github.com/milkv-duo/tpu-sdk-cv180x) — CV180x TPU SDK
- [tpu-mlir](https://github.com/milkv-duo/tpu-mlir) — TPU-MLIR モデル変換 · 9★
- [duo-yolo-deployment](https://github.com/milkv-duo/duo-yolo-deployment) — YOLO デプロイサンプル
- [milkv-duo-linux](https://github.com/milkv-duo/milkv-duo-linux) — 公式カーネルツリー · 1★
- [milkv-duo-u-boot](https://github.com/milkv-duo/milkv-duo-u-boot) — 公式 U-Boot ツリー · 4★
- [milkv-duo-opensbi](https://github.com/milkv-duo/milkv-duo-opensbi) — 公式 OpenSBI 移植 · 2★
- [milkv-duo-smallcore-freertos](https://github.com/milkv-duo/milkv-duo-smallcore-freertos) — 小コア C906 で FreeRTOS · 17★
- [duo-8051](https://github.com/milkv-duo/duo-8051) — 内蔵 8051 コアのサンプル · 8★

**公式ドキュメントとハードウェア資料**

- [duo-files](https://github.com/milkv-duo/duo-files) — 回路図、データシート、機械図の総合リポジトリ · 203★
- [accessories](https://github.com/milkv-duo/accessories) — 公式アクセサリー資料 · 14★
- [milkv.io](https://github.com/milk-v/milkv.io) — 公式サイトとドキュメントサイトのソース · 4★
- [sophgo-doc](https://github.com/sophgo/sophgo-doc) — 上流チップドキュメントの配布窓口
- [datasheet-en](https://github.com/taspenwall/datasheet-en) — SG2002 データシートの英訳 · 5★
- [riscv-rtthread-programming-manual](https://github.com/flyingcys/riscv-rtthread-programming-manual) — 『RISC-V 编程指南：基于 RT-Thread 与 Milk-V Duo』のサンプルコード · 10★
- [MilkV-Duo-Resources](https://github.com/robtech21/MilkV-Duo-Resources) — リソース集
- [johandevlabs/milkv-duo-s-notes](https://github.com/johandevlabs/milk-v-duo-s-notes) — Duo S の試行錯誤メモ · 5★
- [Mirrorium227/MilkvDuo_Basic](https://github.com/Mirrorium227/MilkvDuo_Basic) — CV1800B のトラブルシューティングとサンプル
- [imagineeeinc/things-on-milkv-duo](https://github.com/imagineeeinc/things-on-milkv-duo) — Nim で Duo を動かす
- [NatTuck/sg2000-hints](https://github.com/NatTuck/sg2000-hints) — SG2000（Milk-V Duo S）向けの講義ノートとスライド：Fishwaldo イメージの書き込みと 2 コア目での Arduino 実行から、GPIO / I2C / TPU / NPU / FreeRTOS、物理メモリと消費電力まで。Oz64 への移植ノートも付属 · 1★

**ブートローダーとファームウェア**

- [u-boot/u-boot](https://github.com/u-boot/u-boot) — メインラインに `board/sophgo/milkv_duo` を含む · 5309★
- [sg_boot](https://github.com/platform-system-interface/sg_boot) — Rust で書かれた CV1800B/SG200x ブートローダー · 12★
- [gtxzsxxk/milkv-duo-firmware-fsbl](https://github.com/gtxzsxxk/milkv-duo-firmware-fsbl) — FSBL の実装 · 6★
- [Taumille/uboot-milkv](https://github.com/Taumille/uboot-milkv) — すでに消えた公式 u-boot リポジトリのコミュニティ fork
- [NixVegas/sophgone](https://github.com/NixVegas/sophgone) — SG2000/SG200x のマスク ROM によるセキュアブート回避：1 つの polyglot `fip.bin` が A53 と C906 の両方の BootROM を乗っ取り、検証前に EL3 / M モードの実行権を得て、GPIO ストラップで選ばれたコアに NixOS をチェーンロードする。セキュリティ勧告は Milk-V Duo S と Duo Module 01 を対象として明記しており、ROM 側に修正はない · 4★
- [slopization/u-boot-cv181x](https://github.com/slopization/u-boot-cv181x) — SG2002（Duo 256M / Duo S）向けの U-Boot v2026.04 + OpenSBI v1.8.1 を 1 本のツリーにまとめた構成：ボード DTS の入力、FIP 組み立てツール、ベンダーのファームウェア blob を `firmware/` に置き、Debian 3.0 (quilt) のパッケージレシピを添える。従来の 8 本の quilt パッチはすべてソースのコミットに移したため、レシピ側にパッチはない · 0★

**ディストリビューションとシステムイメージ**

- [armbian/build](https://github.com/armbian/build) — `milkv-duos-riscv` / `milkv-duos-arm` ボードを含む · 5499★
- [Fishwaldo/sophgo-sg200x-debian](https://github.com/Fishwaldo/sophgo-sg200x-debian) — SG200x Debian の最初のビルド（Duo 256M / Duo S / LicheeRV Nano）、2024-11 以降は更新なし。現在活発に保守されているのは scpcom のフォーク · 219★
- [ambraglow/milkv-duo-ubuntu](https://github.com/ambraglow/milkv-duo-ubuntu) — Duo Ubuntu · 68★
- [olivaw448/milkv-duo-s-512mb-debian](https://github.com/olivaw448/milkv-duo-s-512mb-debian) — Duo S 512MB Debian（WiFi/Bluetooth/USB host/カメラ対応）· 11★
- [eznix86/milkv-duo-s-alpine-linux](https://github.com/eznix86/milkv-duo-s-alpine-linux) — Duo S Alpine · 9★
- [BiaoZyx/Alpenglow](https://github.com/BiaoZyx/Alpenglow) — Duo S 向け Alpine Linux 移植：公式のカーネル、デバイスツリー、ブートローダーを残し、ユーザー空間を Alpine aarch64（musl）+ apk / OpenRC / wpa_supplicant / Dropbear に置き換える。イメージは v1.1.2 まで公開済み（2026-12-13：起動周りの修正、shell プロンプトの作り直し、zv-shkit の POSIX ツール 8 本を同梱。カーネル変更なしで v1.1.1 からそのまま移行可。約 12 MB、`.sha256` チェックサム付き）、rootfs は 768 MB 固定で `all growfs` 一発でオンライン拡張できる。v1.1 以降 `build.sh` は対話式が既定でボードプロファイルの選択が必須（`--list-boards` で一覧、`--board` でプロンプトを省略）· 0★
- [hkcfs/alpine-milk-v](https://github.com/hkcfs/alpine-milk-v) — Duo 256M（SG2002）向け Alpine イメージ。Docker でビルドし、RISC-V（C906）版と ARM64（A53）版を同時に生成、Alpine の最新版に自動追従 · 0★
- [CrocNet/duo-docker-builder](https://github.com/CrocNet/duo-docker-builder) — Docker で Ubuntu イメージをビルド · 9★
- [logicethos/Milk-V_Duo_Linux2SD](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — ビルドして直接カードに書き込み · 21★
- [RawFish69/ubuntu-milkv-duos](https://github.com/RawFish69/ubuntu-milkv-duos) — Duo S Ubuntu 22.04
- [draftbottle/Milkv-duo-openwrt](https://github.com/draftbottle/Milkv-duo-openwrt) — VizOS ベースの OpenWrt
- [draftbottle/milkv-duos-feeds](https://github.com/draftbottle/milkv-duos-feeds) — Duo S（SG2000 / CV1813H）向けのサードパーティ OpenWrt feed。ARM64（Cortex-A53、target `sophgo/cv1813h_arm64`）と RISC-V（C906、`sophgo/cv1813h`）の 2 コア分をそれぞれ提供。OpenWrt 25.12.7 と mainline Linux 7.3 をベースに、LuCI、dnsmasq、firewall4、AIC8800 SDIO WiFi ファームウェアを含む。カーネル 7.3 は 25.12.7 付属のバージョンではないため、`generic/` のカーネル設定と `patches/` のパッケージングパッチも別途入れる必要がある。SD カードのレイアウトは 128 MiB FAT boot と 320 MiB ext4 rootfs で、`milkv-duo-arm64.img` / `milkv-duo-riscv64.img` を生成。v1.0 イメージを公開（2026-12-31、`milkv-duos-openwrt-arm64.img` と `milkv-duos-openwrt-riscv64.img`、各約 450 MB）：ローカルの WSL Ubuntu 22.04 でビルド、GitHub Actions の自動ビルドは失敗中のため要修正。OpenWrt 公式 feed ではない · 0★
- [Pillar1989/VizOS](https://github.com/Pillar1989/VizOS) — OpenWrt / VizOS プロジェクト
- [georgewhewell/nixos-nanokvm](https://github.com/georgewhewell/nixos-nanokvm) — SG2000/SG2002 の NixOS 設定
- [kinsamanka/meta-milkv](https://github.com/kinsamanka/meta-milkv) — Yocto / OpenEmbedded レイヤー
- [cybersyn-stm/milkv_duo_sdk](https://github.com/cybersyn-stm/milkv_duo_sdk) — Duo 256M（SG2002）向けカスタム SDK V2：大コア C906B で Linux、小コア C906L で RT-Thread を動かし、FSBL がそれぞれ独立に起動する。RTL8188FU WiFi ドライバと hostapd の AP モード、DS3231 RTC（I2C1）の時刻同期、組み込み Web サービス、YOLOv5 手ジェスチャー認識の overlay を含み、非 root ユーザーでのビルド時にルートファイルシステムの所有者が壊れる問題も修正 · 0★
- [beitlab-inc/beitlab-os-milkv-duo-sdk](https://github.com/beitlab-inc/beitlab-os-milkv-duo-sdk) — Duo S 向けのロボティクス用イメージとツールチェーン（MIT、0.4.1）：公式 SDK に 10 個のパッチを当て、C906L の `remoteproc` ドライバ、予約メモリ、DTS フラグメント、ルートファイルシステムの overlay を追加。イメージにはシリアル経由の Wi-Fi 設定ウィザード（J22、115200 8N1）、通常ユーザー `beitlab` と sudo・SSH 公開鍵ログイン、PlatformIO のサンプルを同梱——PC 側で C906 の ELF をクロスコンパイルして転送すると小コアだけが再起動し、Linux と SSH セッションは維持される。0.4.1 の SD イメージはローカルでビルドし Duo S 実機で受け入れ試験済み（2026-11-19）だが、GitHub Release は未公開 · 0★
- [queenkjuul/milkv-duo-snap](https://github.com/queenkjuul/milkv-duo-snap) — `ubuntu-image classic` で Ubuntu の SD カードを作るための gadget snap。Duo S と Duo 256M それぞれに `-src`（ビルド用）とプリビルドブランチ（`duos` / `duo256m`）があり、YAML で `type: prebuilt` として参照すればそのままカードを作れる。ベースイメージのレシピは同一作者の `milkv-duo-ubuntu` · 0★
- [slopization/linux-cv181x-sodoport-debian](https://github.com/slopization/linux-cv181x-sodoport-debian) — Duo 256M（SG2002 系、NanoKVM PCIe を含む）向け Linux 7.1 の Debian カーネルパッケージレシピ：カーネル本体は同一作者の `linux-cv181x-sodoport` リポジトリ `cv181x` ブランチ（v7.3 ベース。カメラ、pinctrl、Ethernet、CV1800B のウォッチドッグノード、Wave420L など 8 つのハードウェアコミットをトピックブランチとして積み上げ）、NanoKVM PCIe のボード DTS とウォッチドッグ有効化はソースブランチに載せず `debian/patches` で持つ · 0★
- [TechnoTUT/milkv-duo-debian](https://github.com/TechnoTUT/milkv-duo-debian) — Duo 64MB（CV1800B）向け Debian 13（trixie、riscv64）SD カード作成スクリプトと既成イメージ：v0.2.0（2026-12-14）以降は既定でメインライン Linux 6.12 LTS（OpenWrt CV18xx パッチ + 6.18 からバックポートした USB PHY ドライバ、dwc2 ペリフェラルモードと内部 DMA、`gpio-leds` ユーザー LED）、ブートチェーンはベンダー SDK で FSBL / OpenSBI / U-Boot を生成し、root ファイルシステムは `mmdebstrap` で構築；ION を 0 にして 64MB のうち約 33MB 使用可能、起動後約 20MB 使用、Dropbear は接続ごとに起動（ホスト鍵は ed25519 のみ）、root パスワードは SHA-512 ハッシュ（Debian 既定の yescrypt はこのボードで 1 回の照合に 1 分以上かかる）、USB-C は NCM アダプタ（ボード `192.168.42.1`、Windows 10 は RNDIS）、zram swap 付き；メインラインカーネルはシングルコア向けにビルドされカメラ / TPU は使えず、`DMX_CORE=small` で UART2 を C906L の TOPPERS/ASP3 DMX512 用に空けられる（同作者の dmx-gateway を参照）；v0.1.0（2026-12-13）と v0.2.0（2026-12-14）に約 1.2GB の既成 `.img.xz` + `SHA256SUMS` あり、実機で起動確認済み · 0★
- [corcor-org/CorBian](https://github.com/corcor-org/CorBian) — Duo S（SG2000）向け Debian 13（Trixie）ディストリビューション：Linux 7.3.10 上で C906 が Linux、C906L が RTOS を並行実行（CMDQU mailbox は 1000/1000 往復、負荷時 5000/5000 応答ともエラー 0）、TPU カーネル統合（`cv181x_tpu`、DMA-BUF/CMA）と実験的なオプトイン XTheadVector カーネルチャネル（VLEN 128、ボードチェック 24/24、ベンチマーク 32/32）を搭載。ユーザーランドは固定した公式 Debian スナップショットから取り、Duo S 専用のカーネル・デバイスツリー・initramfs・起動／復旧コンポーネントだけを追加。GPG 署名付き APT リポジトリと再現可能な基本パッケージに加え、`corbian-doctor`、`corbian-update`（更新前バックアップ、ファイル／パッケージ単位ロールバック）、`corbian-stock-rollback`、`corbian-boot-config` を同梱。v0.3.1（2027-01-01、build final-20261231d、イメージは実験的な XTheadVector カーネル 7.3.10-corevo-xtheadvector-exp 1.0.0~exp2 で起動）は v0.3.0 の root ロックを修正：ビルドで root パスワードファイルを必須にし、初期アカウント root / corcor・初回ログインで変更強制（`chage -d 0`）、`etc/shadow` を検証；`corbian-doctor` は `/boot/corbian.env` を使用（ボード検査 17/17 通過）、`corbian-c906l` 0.1.3 はロックパスを `/run/corbian-c906l` に変更、`corbian-platform` 0.1.15 は `corbian-mailbox-ping` と `corbian-hw-smoke.sh` を同梱、AIC8800 Bluetooth を既定で有効化（bluez 5.82 + `corbian-bluetooth` 0.1.1）；APT リポジトリは 2027-01-01 から corbian.corcor.org/apt に公開；v0.3.0（2026-12-31）は root ロックのため撤回、使わないこと；v0.2.0-rc2（2026-12-29、build final-20261229c）は C906L heartbeat の eMMC FIP 修正と `corbian-platform` 0.1.10（アップグレード時に WiFi 設定を保持）を含み、Release で SD イメージ `CorBian-DuoS-riscv64-sd.img.xz`（約 100 MB）、eMMC USB 書き込みバンドル（約 134 MB）、`SHA256SUMS` を配布 · 0★

**RTOS とベアメタル**

- [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) — `bsp/cvitek` に milkv-duo / duo256m / duos を含む · 12318★
- [lupyuen/nuttx-sg2000](https://github.com/lupyuen/nuttx-sg2000) — Duo S 上の NuttX · 45★
- [kinsamanka/milkv-zephyros](https://github.com/kinsamanka/milkv-zephyros) — 小コアの Zephyr · 35★
- [saicogn/ThreadX-to-RISC-V64](https://github.com/saicogn/ThreadX-to-RISC-V64) — ThreadX 移植 · 8★
- [Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK](https://github.com/Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK) — SDK を使わないデュアルコアのベアメタル · 11★
- [zuki/xv6-milkv-duo](https://github.com/zuki/xv6-milkv-duo) — xv6 on Duo · 7★
- [jiegegena/milkv-sg2002-xv6](https://github.com/jiegegena/milkv-sg2002-xv6) — xv6 on SG2002
- [Lam920/xv6-cv1800b](https://github.com/Lam920/xv6-cv1800b) — xv6 on CV1800B
- [Velcaen/Myxv6-milkvduo-riscv](https://github.com/Velcaen/Myxv6-milkvduo-riscv) — xv6-riscv を Duo 256M（SG2002 / C906）へ移植。15 KB の中国語移植ガイド（UART → 割り込み → ファイルシステムの 4 段階）と差分解説付き · 0★
- [rota1001/milkv-baremetal-toolkit](https://github.com/rota1001/milkv-baremetal-toolkit) — ワンクリックでベアメタルイメージを生成 · 8★
- [PeterForth/MILKV-FORTH](https://github.com/PeterForth/MILKV-FORTH) — Duo 上の Forth · 8★
- [xingrz/milkv-duo-zephyr-mailbox-example](https://github.com/xingrz/milkv-duo-zephyr-mailbox-example) — Zephyr と Linux の mailbox 通信
- [DivByDiamond/OnyxOS](https://github.com/DivByDiamond/OnyxOS) — Rust で書かれた RISC-V モノリシックカーネル（C++ ブートローダーとセルフホスト C コンパイラを含め全体で約 272 KB）。SG2000 のプラットフォームドライバを備え、対象ボードに Duo S を挙げています · 0★
- [iceice666/slime_os](https://github.com/iceice666/slime_os) — upstream seL4 上で動く Rust の `no_std` ユーザー空間システム。`riscv64-sel4-milkv-duo` ターゲットには cv1800b-duo 向け seL4 設定、ペイロードを Duo で起動可能な FIT にまとめるスクリプト、S モードでの実機起動ログが含まれ、その他の検証は主に QEMU aarch64 で行われています · 3★
- [allegro0132/vibeos](https://github.com/allegro0132/vibeos) — Rust で書かれた capability-secure な単一アドレス空間カーネル。対象ボードに Milk-V Duo（CV1800B）を含む：固定メモリ配置、Sv39、UART0/PLIC、25 MHz タイムベース、ネイティブ microSD/DWMAC、DWC2 USB host（HID、CDC-ECM）を備え、公式 Buildroot SDK 上で FIT/SD イメージを生成する。2026-08-11 に CV1800B 実機で基本検収に合格（セルフテスト 388 項目すべて成功、USB NIC の DHCP と TCP 8 本、SSH 11 項目）。単核 C906B のみ対応で C906L と SMP は未対応、イメージ未公開のため開発中で実用段階ではない · 1★
- [Czzqq/ziggurat](https://github.com/Czzqq/ziggurat) — ZigguratOS：Zig 製カーネルと Rust `no_std` ユーザー空間で作る RISC-V 学習用 OS。Duo S の大コア／小コアを対象に持ち、`make duos` で C906 S-mode・Sv39・単一 hart・DW APB UART・initramfs 埋め込みの S-mode ペイロード（FIP の `LOADER_2ND` を置換し、SDK FSBL + OpenSBI 上で動作、U-Boot 不要）、`make duos-smallcore` で C906L ネイティブ M-mode・MMU なしのカーネル（UART shell、tmpfs/devfs）を生成し、QEMU virt と同じカーネルコードを共有します。物理ページ／ヒープ確保、fork/exec/wait、タイマースケジューリング、VFS、デバイス登録、基本 SMP を実装し、shell は `<` `>` `|` とストリーミング `wc -c` に対応、`tools/run_syscheck.py` が syscall・時計・永続化の回帰を実行 · 2★
- [neri/poe](https://github.com/neri/poe) — POE（「POE is Not an Operating System」）：S モードのみで動き、マルチタスクなし・メモリ保護は最小限・例外で停止する初期 OS 実験プロジェクト。プラットフォーム表では Milk-V Duo と Duo 256M の起動、SBI シリアル、USB キーボード、タイマー、panic ハンドラ、USB/SD ブロックデバイスがすべて実装済みとされ、SD ブロック I/O は Duo 64M/256M の実機で検証済み。最小限の RISC-V S モード実行環境を読む教材に向く · 3★
- [pengzechen/avatar-next](https://github.com/pengzechen/avatar-next) — Avatar OS：AArch64 / RISC-V 64 / x86_64 の三アーキテクチャで Linux システムコール ABI を話す 64 ビットの freestanding カーネル。対象ボードに SG2002（LicheeRV Nano / Milk-V Duo S）を含み、`PLATFORM=sg2002-riscv64` は実機で稼働済み（SD カード rootfs は sdblk、シングルコア、H 拡張なし）。同じカーネルで busybox と動的 musl ユーザーランド、ext4/FAT、lwIP、独自の RT スケジューリングクラス（FIFO/RR 1..99、ネストした PI チェーン、RT throttling）、仮想化（RISC-V H 拡張）は QEMU 上で動作。ボード向け文書にはシリアル、カード作成、電源投入と期待される出力を記載、MIT · 9★
- [riscv-vela-os/vela](https://github.com/riscv-vela-os/vela) — Vela：Zig で書かれた RISC-V モノリシック OS で、xv6 のアーキテクチャとインターフェースに基づく。対象ボードは Duo 64M（CV1800B）、Duo 256M（SG2002、C906 RV64GC、256 MiB DRAM）、QEMU virt。カーネルは Sv39 仮想メモリ、プロセススケジューリング、PLIC/SBI タイマー、ログ構造ファイルシステム、組み込みの簡易 TCP/IP（DHCP サーバーを含む）とユーザーランド sshd（パスワードログイン、exec と pty セッション）を備える。Duo 側の USB ネットワークは既定で CDC-NCM + DHCP（RNDIS に切替可能）。v1.0.0（2026-12-26）が初回リリース、v1.1.0（2026-12-27）では SDHCI PIO ドライバと 768 MiB の microSD p2 永続ルートを Duo 64M のフルカードイメージに組み込み、6 ワーカー並行 sshd（rekey、ポート転送、SFTP、legacy SCP）と bash 風シェルを追加、`vela-top` と `vela-ed` を同梱し `vela-httpd` のサンプルも用意。Release では Duo 64M と Duo 256M のフルカードイメージと `boot.sd` を配布、`zig build duo-image` でも公式ブートチェーン向け FIT `boot.sd` を生成できる。MIT。Duo 64M は実機検証済み、Duo 256M は実機未検証 · 0★

**ツールチェーンとビルド環境**

- [aidancrowther/Milk-V-Duo-Docker-Compile](https://github.com/aidancrowther/Milk-V-Duo-Docker-Compile) — ツールチェーンをプリインストールした Docker イメージ · 24★
- [ejortega/milkv-host-tools](https://github.com/ejortega/milkv-host-tools) — Docker 内の crosstool-ng で SDK V2 のソースから riscv64 musl クロスツールチェーンをビルドし、amd64 / arm64 向け tarball を Releases で配布。SDK V2 v2.0.0 に固定されており、host-tools のプリビルドバイナリが新しいディストリビューションで動かないときの代替になる · 1★
- [Tosainu/docker-milkv-duo-linux](https://github.com/Tosainu/docker-milkv-duo-linux) — コンテナ化した Linux ビルド
- [boberace/milkv_duo_dc](https://github.com/boberace/milkv_duo_dc) — VS Code Dev Container
- [kitnerboy/milkv-duo-buildroot](https://github.com/kitnerboy/milkv-duo-buildroot) — メインライン流の Buildroot BSP
- [jorgencorrea/milkv-duos-v2](https://github.com/jorgencorrea/milkv-duos-v2) — SDK V2 に Arduino サポートを戻す取り組み：v1 の `arduino` ブランチにあった `cvitek_remoteproc` ドライバ、予約メモリ領域と `c906l_rproc` デバイスツリーノード、`burnd` デーモンを 3 本の `git am` 用パッチにまとめたもの。Duo S の実機で SSH・シリアル・スケッチ転送まで確認済み、pinpong 対応は進行中 · 0★
- [prejudicing/triton2tpu](https://github.com/prejudicing/triton2tpu) — Triton2TPU（v0.2.0rc1）：対応する静的 Triton プログラムを CV181X / Duo S 向け展開パッケージへコンパイルする C++/MLIR コンパイラ。Python フロントエンドが TTIR、呼び出し契約、凍結重みを出力し、C++/MLIR が SSA、メモリアクセス、Mask、ループ、リダクションを解析して Top IR を生成、公式 TPU-MLIR バックエンドで BF16 `.cvimodel` を出力します（ONNX インポート不要）。適応済み Triton ResNet18 は実機検証済みで、2026-12-05 には 1000 枚の実機比較で公式 ONNX 経路と Top-1 57.4%、予測一致率 99.8% を確認。TTIR/Top/TPU/バックエンド IR とビルドログを保持 · 0★
- [Muhammad-Yunus/DuoS_Vision_Studio](https://github.com/Muhammad-Yunus/DuoS_Vision_Studio) — Duo S 向けのビジュアル組み込み IDE。React Flow のキャンバス上で OV5647 → VI → ISP → VPSS → TPU/NMS → OSD → VENC → RTSP → Mailbox/IPC と FreeRTOS/8051 の異種パイプラインを組み、リアルタイム DRC（バス互換、ビッグコア／リトルコア／8051 のドメイン分離、J3/J4 pinmux の衝突、256 MB ION 予算）、マルチコアのコード生成（`main.c`、`CMakeLists.txt`、`pinmux_setup.sh`、`freertos_app.c`、`mcu8051_main.c`、Monaco での手修正を保持）、TPU モデル管理（`.cvimodel`/`.onnx`/`.pt` のアップロードと TPU-MLIR 変換スクリプト）、Web Serial による UART 端末、RTSP プローブ、SSH/SCP デプロイを備える。ホストは Linux または Windows + WSL 2 · 1★

**ドライバとペリフェラル**

- [hexdump0815/linux-cvitek-cv18xx-kernel](https://github.com/hexdump0815/linux-cvitek-cv18xx-kernel) — コミュニティのカーネルツリー（複数のイメージのカーネル供給元）
- [leafpmpmp/sg200x-camera-dkms](https://github.com/leafpmpmp/sg200x-camera-dkms) — SG200x のメインラインカメラドライバ（`cv1800-csi2` / `cv1800-vi` など）の DKMS パッケージ。Armbian はこれをカーネルに組み込む。Duo S + Linux 7.2 の両コアで実測：J2 に Camera Module 3 / v1、J1 に Milk-V CAM-GC2083（riscv64 のみ）· 0★
- [ret7020/CVI_HW_OpenCV](https://github.com/ret7020/CVI_HW_OpenCV) — NPU で高速化した OpenCV 移植 · 7★
- [pavelanni/gpiod-milkvduo](https://github.com/pavelanni/gpiod-milkvduo) — libgpiod の使い方 · 3★
- [Satharus/I2C-WiringX-Milk-V](https://github.com/Satharus/I2C-WiringX-Milk-V) — wiringX で I²C を操作 · 2★
- [KuLvo/milk-v_duo_oled_driver](https://github.com/KuLvo/milk-v_duo_oled_driver) — 0.96 インチ OLED ドライバ · 3★
- [queenkjuul/aic8800-milkv-duos](https://github.com/queenkjuul/aic8800-milkv-duos) — AIC8800 WiFi+BT 対応
- [GrootLiu/milkv-duo-rtl8723du](https://github.com/GrootLiu/milkv-duo-rtl8723du) — RTL8723DU WiFi 移植
- [harshareddy1611/milkv-duo-s-baremetal-drivers](https://github.com/harshareddy1611/milkv-duo-s-baremetal-drivers) — Duo S ベアメタル GPIO/UART
- [wanghengZzz/Milkv-Duo-FreeRTOS-DMA](https://github.com/wanghengZzz/Milkv-Duo-FreeRTOS-DMA) — FreeRTOS DMA HAL
- [qtopie/mt7603u](https://github.com/qtopie/mt7603u) — MediaTek MT7603U（USB 802.11n 2T2R）向け mac80211 ドライバ。C の骨格に `no_std` Rust のロジックを組み合わせる。Duo S（SG2000、Linux 5.10.4 musl）で USB 列挙、ファームウェア読み込み、スキャンと RSSI、AP モード、monitor モードを実測し、Duo SDK のカーネルツリーに対するクロスコンパイル手順を README に記載 · 4★
- [open-ep/PIXPAPER-213-M](https://github.com/open-ep/PIXPAPER-213-M) — 2.13 インチ単色（4 階調）電子ペーパーモジュール。SPI 接続で部分更新に対応、GPL-3.0。リポジトリには Duo 256M の配線とドライバのガイドがあり、Pico、Zephyr、Arduino 各ボード向けの説明も同梱 · 2★

**実践プロジェクト**
- [tidesense](https://github.com/HumpbackLab/tidesense) — SG2002 によるステレオ視覚惯性オドメトリ（自作ボードで、Duo 256M ではありません）：OV9281 グローバルシャッターのステレオ + SC7U22 IMU、SchurVINS が 20 Hz の視覚補正 / 200 Hz の予測、OpenVINS との比較・キャリブレーション・データセット用ツールを同梱。VIO は Cortex-A53 上で動作し、SD のみで起動。ハードウェアは CC BY-NC-SA 4.0 で公開（リンクはリポジトリの README）· 142★

- [pavelanni/milkv-duo-experiments](https://github.com/pavelanni/milkv-duo-experiments) — Go で書いた実験集 · 27★
- [driver1998/DiscEmu](https://github.com/driver1998/DiscEmu) — Duo で CD-ROM エミュレーター · 11★
- [0x1iii1ii/Pwn-V-Duo](https://github.com/0x1iii1ii/Pwn-V-Duo) — PPPwn 脆弱性エクスプロイトの移植 · 6★
- [aceraoc/MilkV-Duo_TPU](https://github.com/aceraoc/MilkV-Duo_TPU) — TPU 推論の実例 · 8★
- [xmdjy/milkv-car](https://github.com/xmdjy/milkv-car) — Duo ベースのスマートカー
- [Arielfoever/milkv-duo-yolo11](https://github.com/Arielfoever/milkv-duo-yolo11) — YOLO11 デプロイ
- [Basicname/SG200x_GC2083_Yolov8_11](https://github.com/Basicname/SG200x_GC2083_Yolov8_11) — YOLOv8/11 + GC2083 の単一ファイルデプロイ
- [chius-cc/globi-v](https://github.com/chius-cc/globi-v) — Duo S 上の視覚障害者支援システム
- [f3jry/milkv-duo-xmrsigner](https://github.com/f3jry/milkv-duo-xmrsigner) — Monero コールドウォレットの Duo 移植
- [sdwood68/MilkV_Duo_S_Camera](https://github.com/sdwood68/MilkV_Duo_S_Camera) — Frigate / Home Assistant に接続できるカメラノード
- [ar90n/ptp-server-milkv-duos](https://github.com/ar90n/ptp-server-milkv-duos) — PTP マスタークロックサーバー
- [avalitan/MilkV-Duo-S-NTP-UPS-Server](https://github.com/avalitan/MilkV-Duo-S-NTP-UPS-Server) — NTP + NUT UPS 監視
- [vojinvukcevic/boot-time-optimization-milkv](https://github.com/vojinvukcevic/boot-time-optimization-milkv) — コールドブート 14.1 秒 → 3.2 秒の完全な記録
- [manio/milkv-duos-hwcodec-test](https://github.com/manio/milkv-duos-hwcodec-test) — Duo S で最小構成のハードウェア H.264 コーデック自己診断：cvi_mpi の libsys / libvenc / libvdec を直接呼び、VI/VPSS/VO を経由せずに合成フレームをエンコードしてデコードし直し PSNR を比較（既定 1280×720・60 フレーム）。Buildroot イメージ（カーネル 5.10.4）で実測 · 0★
- [Tom-game-project/MilkV-DuoS-rust-tpu-example](https://github.com/Tom-game-project/MilkV-DuoS-rust-tpu-example) — Duo S 上で Rust から TPU の行列演算を実行：Makefile が host-tools、tpu-sdk-sg200x、tpu-mlir を自動取得し、ONNX を .cvimodel に変換、Rust を riscv64 musl 向けにクロスコンパイルして scp で転送 · 0★
- [lukaszsobala/duos-camera](https://github.com/lukaszsobala/duos-camera) — Duo S で CAM-GC2083 を動かすまでの記録。J1 から 1080p 29.7 fps、ドライバは Armbian 本線にマージ済み（PR #10936）、H.265 は作業中 · 0★
- [leafpmpmp/duos-detect](https://github.com/leafpmpmp/duos-detect) — Duo S + Camera Module 3 による YOLO11 人物検出。60 fps、エンドツーエンド 35 ms、JSON API / SSE / MJPEG プレビュー、Debian パッケージと systemd サービス付き · 0★
- [wsdmzz/SG2000-Hand-Gesture-Recognition](https://github.com/wsdmzz/SG2000-Hand-Gesture-Recognition) — Duo S（SG2000、512 MB）でのジェスチャー認識の全記録：GC2083 で取り込み → 手検出 → 21 キーポイント → ジェスチャー分類 → MJPEG/RTSP 配信まで、TDL SDK の公式キーポイント方式と自前学習した YOLOv8-pose モデルの ONNX→cvimodel 変換を含む。つまずき記録には大胆な結論が二つ——TDL の `convertPixelFormat` は INT8/UINT8 しか受け付けず（独自の FP32 モデルは生の cviruntime で回避）、`CONFIG_PWM_CVITEK` は TPU と `clk_fpll` を共有するため PWM を有効にするとキーポイント推論が崩れる（PWM なしカーネルで起動する）。#0〜#128 の検証ログ、動作する `boot.sd` ベースライン、SSH ワンショットスクリプト付き、MIT · 0★
- [cybersyn-stm/milkv-duo-256-yolov5_s-gesture](https://github.com/cybersyn-stm/milkv-duo-256-yolov5_s-gesture) — Duo 256M / Duo S（SG200x、CV181x TPU）で YOLOv5s による5クラスのジェスチャー認識（one/two/three/four/five）を動かす一連のパイプライン：自前収集の訓練 1645 枚／検証 554 枚（空背景のネガティブを含め誤検出を抑制）、YOLOv5s を9出力の ONNX に書き出して TPU-MLIR v1.28.1 で INT8 対称量子化。変換時は `--output_names` で出力を `[obj,cls,bbox]` に並べ替えないと旧版 `CVI_TDL_Detection` で動かない；ボード側 C プログラムは単画像バッチと GC2083 実カメラの2種、実測 73.8 ms/枚（デコードと NMS 込みで 13.6 fps）、検証 200 枚で Top-1 100%・背景の誤検出 0（同一分布での上限値）。TDL SDK のマニュアル、混同行列、一括評価スクリプト付き · 0★
- [ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S](https://github.com/ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S) — Crazyflie 2.1 ナノドローンに自作拡張ボード（BT-MV Duo 01 Deck、Duo Module 01 / SG2000 搭載）を載せてネイティブ ROS 2 Humble を実行：Crazyflie 側が UART2 で 100 Hz の姿勢データを送出し、C906 単一コア上の rclpy ブリッジが DDS で `/joint_states` を実測 35–45 Hz で配信（ボード全体で 510 mW）、遠隔の RViz2 が姿勢をリアルタイム表示；同じイメージは単体の Duo S でも動作し、回路図 / レイアウト / BOM、ゼロからの構築ガイド、Zenodo のビルド済みイメージを同梱 · 1★
- [brolando1/auto-uav-milkv](https://github.com/brolando1/auto-uav-milkv) — Crazyflie 2.x（AI-deck + ToF deck）で自律的にゲートをくぐる一式：推論、飛行制御、衝突検知、オンライン再学習のすべてを Duo S 上で動かし、PC は Crazyradio のブリッジと映像表示、キー転送だけを担当する。GAP8 の JPEG と STM32 の ToF は AI-deck の WiFi 経由で Duo S に届き（ボードが唯一のクライアント）、制御ループは 33 Hz で障害物回避も入る。衝突すると直近 90 フレームのリングバッファをデータセットとして書き出し、分類器を微調整して新しい重みをホットスワップ、学習中は推論を約 1 Hz に落とす。ストリーム途絶・キー入力途絶・PC 停止にはそれぞれ段階的なフェイルセーフがあり（0.3–1 秒でホバリング、2–3 秒で着陸、Crazyflie 自身のウォッチドッグは約 500 ms でモーターを停止）。ボード側は scpcom の Debian 13 riscv64 イメージ（ベンダー 5.10 カーネル）で、torch / onnxruntime は apt から入れるしかない（riscv64 向け pip wheel が無い）· 0★
- [aa-proxy/aa-proxy-rs](https://github.com/aa-proxy/aa-proxy-rs) — Android Auto の有線・無線プロキシ（Rust）。対応ボード一覧に Milk-V Duo S を含む：Duo S ではベンダーの `cvi_mpi` によるハードウェア H.264 コーデックを使う（`overlay_hw_accel = "cvi"`、`cvi_vc_driver` モジュールと `/usr/share/fw_vcodec` のファームウェアが必要）。Buildroot イメージには同梱済み。ハードウェアが使えない場合はソフトウェアエンコードに戻る · 525★
- [Laikulo/milkv-ups](https://github.com/Laikulo/milkv-ups) — Buildroot の外部ツリーで Duo（CV1800B、SD カード起動）向けの NUT 入りイメージを構築し、UPS 監視を最小構成に載せる：buildroot 2025.02 LTS とコンテナ化したビルド環境（ccache、独立した dl ディレクトリ、UID マッピング）を使い、設定スニペットは `confload` でマージ · 1★
- [vooon/odin-os](https://github.com/vooon/odin-os) — Odin フライトコントローラ向けの Buildroot 外部ツリー：CV1800B / SG2002 ボードのブートチェーン、カーネル、ルートファイルシステム、USB A/B スロット更新を構築。現在は Milk-V Duo（CV1800B）で独自のブートチェーンから起動し、USB 経由で自己更新、カメラからエンコーダーまでの経路も動作、小コアのファームウェアは未着手 · 0★
- [hitsan/duo-lab](https://github.com/hitsan/duo-lab) — Duo（CV1800B、64 MB）での実験 2 本：`vcamera` はボードを USB UVC カメラにする（マイクに向かって話すとイラストの口が動く）、`sobel` は画像のエッジ検出を Linux コアと RTOS コアで分担する。ビルドは duo-examples のツールチェーンを使用 · 0★
- [xuyifeng77/dianzi-shixun-digital-twin](https://github.com/xuyifeng77/dianzi-shixun-digital-twin) — 電子実習の課程プロジェクト「四目エッジ」：Duo 256M（SG2002、256 MB、最大 4 台まで拡張可）2 台をエッジ視覚ノード、Arduino UNO をハードリアルタイム層として、「推論をエッジに置くか中央に置くか」の 2 アーキテクチャを比較。Duo 側では TDL の顔検出（`scrfd_768_432_int8_1x.cvimodel`）を実行し、ブリッジスクリプト `duo_bridge` v1.5.2 が JSON schema に従って HTTP で結果を PC ダッシュボードへ送信。29 項目のオフライン単体テストと証拠ライブラリ付き · 0★
- [Lam920/ghibi_music_player](https://github.com/Lam920/ghibi_music_player) — Duo（CV1800B）上のジブリ風オルゴール：1.56 インチ 240×320 ST7789 SPI パネルに GIF、PCM5102（I2S）DAC で音声、DS3231（I2C）RTC で時刻を扱い、3 つのデーモンが Unix ドメインソケットのイベントバスで連携します。`event_bus` は epoll の pub/sub ブローカー、`display_manager` は事前変換した `.bin` フレームを `/dev/fb0` に直接書き込み（時計・カレンダー表示にも切替）、`music_player` は TinyALSA で GIF の切替に追従して曲を変え、CV1800B の ADC ゲインで音量を調整。GIF→`.bin` 変換スクリプトと ST7789 framebuffer、DS3231 ドライバのカーネルパッチ手順付き · 0★
- [RetroCoreLabs/nd100x](https://github.com/RetroCoreLabs/nd100x) — C で書かれた Norsk Data ND-100 ミニコンのエミュレータで、完全なターミナル、デバッガ、SINTRAN OS 検査ツールを備えます。Releases には RISC-V 64 musl 向け `nd100x-linux-riscv64.tar.gz` があり、Milk-V `host-tools` でクロスコンパイルし `qemu-user-static` でスモークテスト済みDuo（CV1800B / C906）向けです。RISC-V 版はメモリ節約のため ND-500 副 CPU を既定で無効化 · 2★
- [Shmeeeh/CS4250-Project](https://github.com/Shmeeeh/CS4250-Project) — 授業プロジェクト「ミニアーケード筐体」：当初は Duo S 単体で動かす計画だったが、HDMI がなく高解像度ディスプレイとエミュレータの同時実行は厳しいため、Duo S はコントローラ用エンコーダ基板に専任——Arduino コア（`remoteproc0`）で J3 ヘッダの 10 個のアーケード入力をポーリングし（`INPUT_PULLUP`、5 ms デバウンス）、状態が変わるたびに `UART1_TX`（Pin 18）から 3 バイト `[0xAA, 上位, 下位]` を Raspberry Pi 3 へ送信、Pi 側の Python `uinput` ブリッジで仮想ゲームパッドに変換。後に Linux コアから USB-C 経由で USB ゲームパッドをエミュレートする方式も成功し、応答が良いため最終的にこちらを採用 · 0★
- [lspecian/milkv-duo-experimentations](https://github.com/lspecian/milkv-duo-experimentations) — Duo（CV1800B、64 MB）で空の SD カードから SSH までを実際に通した記録と実験集：Rust 標準ライブラリだけの Prometheus メトリクスパネル `duo-metrics`（CPU 温度・メモリ・top・室温センサー・FreeRTOS、`:8080`）、Linux と FreeRTOS サブコアの mailbox ツール `duo-mbox`、RVV 0.7.1 ベクトルテスト `duo-vector`、さらに SPI 接続の microSD をテープに見立てたテープドライブエミュレータ——FreeRTOS コアがドライブ、Linux 上の Rust ホストが仮想テープライブラリ（SIMH `.tap` 形式、ターミナルとブラウザの 2 フロントエンド）；Rust ツールはすべて `cargo build --release` で `riscv64gc-unknown-linux-musl` にクロスコンパイルでき、`fip/` には SDK の FreeRTOS を順番に `git am` するパッチを収録（ベンダーの `fip.bin` は同梱されないため、公開 SDK v1.1.4 から自分で再構築する）；コードは MIT · 0★
- [TechnoTUT/dmx-gateway](https://github.com/TechnoTUT/dmx-gateway) — Duo（CV1800B、64 MB）向け Art-Net → DMX512 ゲートウェイの試作：`artnet2dmx` は UDP 6454 で Art-Net を受け、UART2（`/dev/ttyS2`）と LTC485CN8 トランシーバを介して DMX512 フレームを出す。`make test` の疑似端末テスト 7 件が通り、riscv64 にクロスビルドして Duo 上で起動とエラー経路を確認済み；配線と BOM はデータシートに沿って設計したが基板は未実装・未検証、UART2 のピン多重化と実機での DMX タイミングも未計測（Duo の UART クロックでは 250000 ボーを正確に出せない、`docs/design.md` 参照）。「設計 + 動作するソフトウェア」であって完成品ではない；MIT · 0★
- [weilinfox/a7r5-milkv-duo-bridge](https://github.com/weilinfox/a7r5-milkv-duo-bridge) — Duo（CV1800B / Duo 256M）で Sony A7R V カメラをオフライン起動し読み取り専用バックアップを行うキット：40 ピンヘッダから 1.8V レベルの絶縁回路を経てカメラの Multi 15 ピンシリアルに接続し BootROM のシリアル RAM 注入を行い、USB Host はカメラ側面の USB Type-C（ビルドで Multi 前列 USB 2.0 に切替可能）に接続して 480 Mbps Fastboot を実行する。起動時の自動実行は既定で読み取り専用、転送後にページキャッシュを破棄して冷再読み込みし SHA-256 + SHA-512 のダブルハッシュを再計算して `SHA256SUMS.txt` / `SHA512SUMS.txt` を保存、青 LED の点滅パターンで状態を通知する。`uart-boot`（Linux 側 + C906 サブコアの精密タイミング）、`usb-fastboot`（ホスト側の純 C ツール）、`camera-payload`（AArch64 ベアメタルペイロード `fastboot.bin`、約 24.8 KiB）、`system`（Buildroot 自動起動とワンショット SSH デプロイ）の 4 部構成で、ホスト単体テスト 4,338 件付き。32 ビット BootROM アンロックコードは同梱されず上流リポジトリから自分で入力する；ホスト側 MIT、ペイロード GPL-2.0-only · 0★
- [chuckyemsys/duos-eldercare-ai](https://github.com/chuckyemsys/duos-eldercare-ai) — Duo S で動かす高齢者向け睡眠ラジオ兼 Gemini 音声コンパニオン（タイ語 / 英語）：Debian 13 上で Flask の Web UI（:8080）と systemd サービスを動かし、PulseAudio 17 経由で Bluetooth A2DP のスピーカーからオフライン MP3 や YouTube 音声を再生、30 分〜6 時間のフェードアウト付きスリープタイマーを備える。README には実機で検証した 4 つの罠と対処を記載——Debian 13 の PipeWire は C906 で RVV 1.0 命令を発して SIGILL（PulseAudio に変更）、AIC8800 のデバッグログがシリアルを埋め尽くし SBC Bitpool が 2 で固定（静かにすると 53 に戻る）、journald が RAM の 30% を消費（約 9 MB に削減）、内蔵マイクは HFP で 0 バイト（USB マイクを使う）。MIT · 0★

**ハードウェアとケース**

- [iyegoroff/milkv-duo-s-case](https://github.com/iyegoroff/milkv-duo-s-case) — Duo S のパラメトリック 3D プリントケース · 12★
- [pauleffect90/MilkVDuoKicad](https://github.com/pauleffect90/MilkVDuoKicad) — KiCad のシンボルとフットプリント · 4★
- [Tosainu/milkv-duo-iob](https://github.com/Tosainu/milkv-duo-iob) — IO 拡張ボードの設計ファイル
- [ambraglow/milkv-pi-template](https://github.com/ambraglow/milkv-pi-template) — Milk-V Duo 向けラズベリー Pi Zero HAT サイズの KiCad テンプレート：Duo の回路図シンボルとフットプリント（`MilkV_Duo.kicad_sym` / `MilkV_Duo.pretty`）に、Pi Zero v1.3 HAT の取り付け穴に合わせたキャリア基板のプロジェクトを同梱 · 0★

---

## 11. Gitee プロジェクトと中国語チュートリアル

**Gitee（21 件）**

- [tinylab/milkv-buildroot](https://gitee.com/tinylab/milkv-buildroot) — 泰晓コミュニティのミラー用 Buildroot ビルドプロジェクト
- [tinylab/duo-buildroot-sdk](https://gitee.com/tinylab/duo-buildroot-sdk) — 公式 V1 SDK の中国国内ミラー
- [tinylab/duo-examples](https://gitee.com/tinylab/duo-examples) — 公式サンプルの中国国内ミラー
- [tinylab/i2c-lsm6dsr](https://gitee.com/tinylab/i2c-lsm6dsr) — I²C LSM6DSR センサーのサンプル
- [weilinfox/pinpong-milkv-duo-doc](https://gitee.com/weilinfox/pinpong-milkv-duo-doc) — Duo 上で pinpong を動かす · 3★
- [lan-ruixin/duo-buildroot-sdk](https://gitee.com/lan-ruixin/duo-buildroot-sdk) — 個人管理の V1 ブランチ、中国語のビルド手順を追加
- [lan-ruixin/milkv-duo-rtl8723du](https://gitee.com/lan-ruixin/milkv-duo-rtl8723du) — RTL8723DU WiFi/Bluetooth 対応
- [qhw136/milkv_duo_sdk](https://gitee.com/qhw136/milkv_duo_sdk) — LCD/タッチ/WiFi/Bluetooth を追加した拡張 SDK
- [zhidao101/Milkv_duo_Ubuntu_image](https://gitee.com/zhidao101/Milkv_duo_Ubuntu_image) — 256M と 512MB 向けの Ubuntu 22.04 イメージ
- [tiberium/duosdk2yocto](https://gitee.com/tiberium/duosdk2yocto) — SDK を Yocto ビルドに改造
- [tiberium/meta-milkv-duo-sdk](https://gitee.com/tiberium/meta-milkv-duo-sdk) — 対応する meta layer
- [fixxer2020/duo-multimedia-examples](https://gitee.com/fixxer2020/duo-multimedia-examples) — マルチメディアサンプルのミラー
- [dongshan-community/DongShanPiExtboard](https://gitee.com/dongshan-community/DongShanPiExtboard) — Duo 256M の mini-ITX 拡張ボード
- [linux-proj/Milkv-duo_Cross_Compile_software](https://gitee.com/linux-proj/Milkv-duo_Cross_Compile_software) — プリビルドのクロスコンパイル依存パッケージ
- [atari/opencv-mobile](https://gitee.com/atari/opencv-mobile) — opencv-mobile の同期リポジトリ（riscv64-musl、ハードウェア JPG デコード、MIPI CSI）· 5★
- [unicornx/riscv-operating-system-mooc](https://gitee.com/unicornx/riscv-operating-system-mooc) — RVOS コースのコード（Duo に移植済み）· 541★
- [openeuler/UniProton](https://gitee.com/openeuler/UniProton) — `demos/milkv-duo` を含む大小コアのサンプル · 73★（リポジトリは AtomGit に移転済み）
- [k0059/duo-buildroot-sdk-v2](https://gitee.com/k0059/duo-buildroot-sdk-v2) — SDK V2 の sg200x-evb ブランチ
- [xju_kjc/duo-buildroot-sdk](https://gitee.com/xju_kjc/duo-buildroot-sdk) — V1 SDK の完全ミラー（中/日/英 README）
- [jinghang/hos](https://gitee.com/jinghang/hos) — HOS：Duo 256M（SG2002）上のベアメタル最小システム。SDK の FSBL/OpenSBI/U-Boot を流用し、U-Boot が FIT で S モードのカーネルを `0x80200000` にロード、カーネルは UART に `Hello Hos` と出力する。ST7789V（240×320、SPI2）のポーリングドライバと 16×32 ドットフォントを同梱し、JTAG デバッグ（GP0~GP3 を 4-wire JTAG に切り替え、CKLink + T-Head DebugServer を使用）と U-Boot の `fatload` による `boot.sd` 更新手順を文書化。ツールチェーンは軽量版 [host-tools](https://gitee.com/jinghang/host-tools)
- [adrian-tobar/duos-buildroot-arm](https://gitee.com/adrian-tobar/duos-buildroot-arm) — Duo S 向け SDK V2 の `ap_img` ブランチ：マルチメディア／Bluetooth モジュールと余分なユーザーツールを削ってイメージを縮小し、IPv6 と udhcpc を設定、hostapd/dnsmasq の設定と `S99zz-ap-network` 起動スクリプトを追加して Wi-Fi AP イメージを直接生成する。リポジトリは ARM プラットフォームでのビルドに対応すると述べている

**中国語のチュートリアルと記事（23 件）**

- 博客园 [milkv-duo 启动流程分析：手动构建 fip.bin [1/2]](https://www.cnblogs.com/maomaotou-thu/p/17765721.html) · [2/2](https://www.cnblogs.com/maomaotou-thu/p/17766024.html) · [手动构建 boot.sd](https://www.cnblogs.com/maomaotou-thu/p/17767315.html) —— 起動チェーンを理解したいなら必読
- 博客园 [Milk-V Duo S 使用报告](https://www.cnblogs.com/BiaoZyx/p/18956632) — 開封からペリフェラル試用まで、つまずきどころも収録
- 博客园 [大作业：milkv-duo 小车设计工作日志](https://www.cnblogs.com/Cybersites/p/18859275)
- 博客园 [小核引导 RTOS —— RISC-V C906](https://www.cnblogs.com/gaoyang3513/articles/18854508)
- 博客园 [集成构建流程之根文件系统 Buildroot](https://www.cnblogs.com/gaoyang3513/p/18854502) · [网络升级固件](https://www.cnblogs.com/gaoyang3513/p/18854509) · [以太网使用与配置](https://www.cnblogs.com/gaoyang3513/p/18854518) · [Docker 开发环境搭建](https://www.cnblogs.com/gaoyang3513/p/18854511)
- 博客园 [milkv duo 256M 使用 Debian 系统](https://www.cnblogs.com/GrootStudy/p/18225934)
- 博客园 [milkV-duo 的 Linux 开发环境搭建](https://www.cnblogs.com/yzh0526/p/18098794)
- 博客园 [milk-v duo 开机引导进入 rust 程序](https://www.cnblogs.com/longxiangam/p/19640491)
- 掘金 [milkv-duo 开发环境搭建 & 烧录](https://juejin.cn/post/7269416466314821668) · [打包 SDK 时遇到的问题及解决](https://juejin.cn/post/7269417409370505235) · [小奶板点灯 & sensor bring up](https://juejin.cn/post/7269644295588659261) · [image burn](https://juejin.cn/post/7269424598260334648) · [milkv 256duo 初品](https://juejin.cn/post/7355829021311238182) · [Duo S を Wi-Fi AP にする](https://juejin.cn/post/7712110170349027391)
- Bilibili コラム [Milk-v Duo：35 块带 TPU 1GHz 的 Linux 开发板](https://www.bilibili.com/read/cv24253633) · [Linux 与 RTOS 双核开发实践](https://www.bilibili.com/read/cv27449966) · [Duo S 部署 PicoClaw 完整教程](https://www.bilibili.com/read/cv46804507) · [Ubuntu 20.04 详细编译环境搭建指南](https://www.bilibili.com/read/cv24743710)

> **CSDN と知乎は今回は未収録**：この 2 つのサイトは、この環境のネットワークから 521 / 403 を返し（ブラウザで直接アクセスしても同じくブロックされます）、「ページが実際に存在する」という検証を通せません。そのため未確認のリンクは掲載していません。RT-Thread の Q&A コミュニティ `club.rt-thread.org` も同様に WAF でブロックされます。直接接続できるようになったら追加します。

---

## 12. この索引のメンテナンス方法

- 毎日 14:00 に Web 全体の増分スキャンを自動で 1 回実行し（公式 releases、ドキュメントサイトの新規ページ、新しい動画、新しいリポジトリ）、変更があれば更新をコミットします
- **開くことができる**リンクだけを掲載します。更新のたびに全リンクのチェックを実行し、リンク切れは削除するか新しいアドレスに差し替えます
- 動画は実際に Duo シリーズを使っていること、プロジェクトはリポジトリが本当にこれらのボードをサポートしていること（単に一言触れているだけでは不可）を条件とします
- 掲載は推奨を意味しません。サードパーティのイメージとプロジェクトの安全性、ライセンス、メンテナンス状況はご自身で判断してください
- 抜けているリソースを見つけたら、issue や PR を歓迎します。PR は既存のセクションに合わせて配置し、対象ボード（Duo / Duo 256M / Duo S）を明記してください

[言語一覧に戻る](README.md)
