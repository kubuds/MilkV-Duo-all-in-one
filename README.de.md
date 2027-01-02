# Milk-V Duo – Ressourcensammlung (Duo · Duo 256M · Duo S)

Alle Ressourcen zur Milk-V-Duo-Familie, die sich finden lassen, sind möglichst auf dieser einen Seite versammelt: offizielle Dokumentation und Datenblätter, direkt herunterladbare Images, SDKs und Toolchains, Open-Source-Projekte auf GitHub und Gitee sowie Videos auf Bilibili und YouTube, in denen genau diese Boards tatsächlich verwendet werden.

Diese Seite kopiert oder spiegelt weder Firmware noch Dokumente selbst, sondern nennt nur die Bezugsquelle und den Maintainer. **Community-Images und -Projekte werden von Milk-V weder getestet noch empfohlen**; prüfen Sie vor dem Flashen selbst Boardvariante, SoC, Arbeitsspeicher, Speichermedium und Release Notes.

> **Prüfen Sie zuerst, welches Board Sie in der Hand haben.** Die drei Generationen sind nicht dasselbe: Das Duo nutzt den CV1800B (64 MB RAM), das Duo 256M den SG2002 (256 MB, zusätzlich ein Cortex-A53), das Duo S den SG2000 (512 MB, optional Wi-Fi 6 / BT5 und optional eMMC). **Das ursprüngliche Duo ist offiziell als abgekündigt (EOL) gekennzeichnet**; für neue Projekte empfiehlt sich direkt das 256M oder das Duo S.

---

## 1. Boardmodelle und Varianten

| Modell | SoC | RAM | Speicher | Funk | Ethernet | TPU | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Duo** | CVITEK CV1800B | 64 MB | microSD oder onboard SD NAND | – | 100M (PHY) | 0.5 TOPS@INT8 | abgekündigt EOL |
| **Duo 256M** | SG2002 | 256 MB | microSD oder onboard SD NAND | – | 100M (PHY) | 1.0 TOPS@INT8 | erhältlich |
| **Duo S** | SG2000 | 512 MB | microSD + onboard eMMC-Platz | **optional** Wi-Fi 6 / BT5 | 100M (RJ45, PoE-HAT unterstützt) | 0.5 TOPS@INT8 | erhältlich |
| **Duo Module 01** (Core-Board + Evaluierungsboard) | SG2000 | 512 MB | 8 GB eMMC onboard | Wi-Fi 6 / BT5.4 onboard | 2× 100M | 0.5 TOPS@INT8 | erhältlich |

**Die vier Kombinationen des Duo S**: eMMC bestückt oder nicht × Wi-Fi-Modul bestückt oder nicht, insgesamt vier SKUs. Achten Sie beim Kauf genau darauf, welche davon auf der Produktseite steht.

Images unterscheiden sich **ausschließlich nach dem Boot-Medium** (`-sd` / `-emmc`), nicht nach Wi-Fi – unter den sieben Assets der offiziellen Version v2.0.2 trägt kein einziges Image „wifi“ im Namen (siehe Tabelle unten). Daraus folgt:

- Duo S mit und ohne Wi-Fi flashen dasselbe Image; ob WLAN funktioniert, hängt allein davon ab, ob das Modul auf dem Board bestückt ist
- Boards mit eMMC booten entweder mit `-sd` von der TF-Karte oder werden mit `-emmc` in den onboard Speicher geflasht
- Boards **ohne** eMMC laufen ausschließlich über die TF-Karte

---

## 2. Bezugsquellen

Im Kubuds-Shop (苦芽企业店) auf Taobao gibt es diese drei Varianten (für die Artikeldetails ist ein Taobao-Login nötig; die Links selbst liefern 200):

- **Milk-V Duo 256M** (SG2002, 256 MB, kein Wi-Fi): https://item.taobao.com/item.htm?id=842972320584&skuId=5661357677549
- **Milk-V Duo S Basisversion** (SG2000, 512 MB, kein Wi-Fi, kein eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544644
- **Milk-V Duo S Wi-Fi** (SG2000, 512 MB, Wi-Fi 6 / BT, kein eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544645

Die beiden Duo-S-Positionen sind **zwei SKUs desselben Artikels** (gleiche `id`, unterschiedliche `skuId`) — beim Bestellen im SKU-Namen prüfen, ob Wi-Fi enthalten ist. Beide haben kein eMMC; für Speicher auf dem Board braucht es eine eMMC-Variante. Das ursprüngliche Duo (CV1800B) ist abgekündigt und hat deshalb keinen Kauflink.

Das ist der einzige kommerzielle Teil dieser Seite; alles andere verweist nur auf die Primärquellen.

---

## 3. Offizielle Dokumentation, Datenblätter und Hardware-Unterlagen

**Dokumentationsseite: Seite für Seite indexiert**

- Einstieg: [Überblick über die Duo-Familie und Spezifikationsvergleich](https://milkv.io/docs/duo/overview) (vollständige Spezifikationstabelle aller vier Produkte, zugleich die Quelle der EOL-Erklärung) · [Startseite der Dokumentation](https://milkv.io/docs/duo/getting-started)
- Anleitungen je Board: [Duo](https://milkv.io/docs/duo/getting-started/duo) · [Duo 256M](https://milkv.io/docs/duo/getting-started/duo256m) · [Duo S](https://milkv.io/docs/duo/getting-started/duos) · [Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- Stromversorgung und Flashen: [System booten](https://milkv.io/docs/duo/getting-started/boot) · [Erste Verbindung und USB-Netzwerk](https://milkv.io/docs/duo/getting-started/setup) · [Gesamttabelle der Image-Downloads](https://milkv.io/docs/duo/getting-started/download) · [Build mit dem Buildroot-SDK](https://milkv.io/docs/duo/getting-started/buildroot-sdk) · [RNDIS-Treiber unter Windows installieren](https://milkv.io/docs/duo/getting-started/windows-rndis-dirver)
- Dual-Core und Low-Level: [Entwicklung für den Hilfskern 8051](https://milkv.io/docs/duo/getting-started/8051core) · [RTOS-Entwicklung auf dem kleinen Kern](https://milkv.io/docs/duo/getting-started/rtoscore) · [Arduino-Unterstützung](https://milkv.io/docs/duo/getting-started/arduino) · [Low-Level-Entwicklung](https://milkv.io/docs/duo/low-level-dev) ([MIPI DSI](https://milkv.io/docs/duo/low-level-dev/mipi-dsi))
- Anwendungsentwicklung: [Überblick](https://milkv.io/docs/duo/application-development) · [GPIO sysfs](https://milkv.io/docs/duo/application-development/gpio-sysfs) · [Pin-Multiplexing](https://milkv.io/docs/duo/application-development/pinmux) · [wiringX](https://milkv.io/docs/duo/application-development/wiringx) · [pinpong](https://milkv.io/docs/duo/application-development/pinpong) · [Multimedia-Framework](https://milkv.io/docs/duo/application-development/multimedia)
- Kamera: [USB-Kamera](https://milkv.io/docs/duo/camera/usb) · [GC2083-Sensor](https://milkv.io/docs/duo/camera/gc2083) · [ISP-Tuning](https://milkv.io/docs/duo/camera/tuning)
- TPU und TDL: [Einführung in die TPU](https://milkv.io/docs/duo/application-development/tpu/tpu-introduction) · [Einführung in das TDL-SDK](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-introduction) · YOLO: [v5](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov5) · [v8](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov8) · [v11](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo11) · [v12](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo12) · [Gesichtserkennung](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-face-detection) · [Fußgängererkennung](https://milkv.io/docs/duo/application-development/tdl-sdk/pedestrian-detection) · [Personen- und Haustiererkennung](https://milkv.io/docs/duo/application-development/tdl-sdk/yolov8-person-pets-detection)
- Praktische TPU-Modelltests (Docker-Umgebung nach der offiziellen Anleitung einrichten): [Docker-Umgebung](https://milkv.io/docs/duo/application-development/tpu/tpu-docker) · [ResNet18](https://milkv.io/docs/duo/application-development/tpu/tpu-resnet18) · [MobileNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-mobilenetv2) · [GoogleNet](https://milkv.io/docs/duo/application-development/tpu/tpu-googlenet) · [DenseNet](https://milkv.io/docs/duo/application-development/tpu/tpu-densenet) · [SqueezeNet](https://milkv.io/docs/duo/application-development/tpu/tpu-squeezenet) · [ShuffleNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-shufflenetv2) · [YOLOv5](https://milkv.io/docs/duo/application-development/tpu/tpu-yolov5) — das TPU-Kapitel selbst weist darauf hin, dass für die eigentliche Entwicklung das TDL-SDK gedacht ist
- IO-Erweiterungsboards: [Übersicht der IO-Boards](https://milkv.io/docs/duo/io-board) · [Duo S PoE HAT](https://milkv.io/docs/duo/io-board/duos-poe-hat) · [USB-Ethernet-IO-Board](https://milkv.io/docs/duo/io-board/usb-ethernet-iob)
- Anschluss von Zubehör (offizielle Accessories-Dokumente, alle Beispiele mit dem Duo S): [Pico-8SEG-LED-Segmentanzeige](https://milkv.io/docs/duo/Accessories/Pico-8SEG-LED) · [Pico-ePaper-2.13 E-Paper](https://milkv.io/docs/duo/Accessories/Pico-ePaper-2.13) · [TFT-ST7789-Display](https://milkv.io/docs/duo/Accessories/ST7789)
- [DF9GMS 180°-Mikroservo](https://milkv.io/docs/duo/Accessories/df9gms180) · [DHT22 Temperatur- und Feuchtesensor](https://milkv.io/docs/duo/Accessories/dht22)
- Von offizieller Seite zusammengestellte Ressourcen und Fortschritte im Ökosystem: [Übersicht nützlicher Ressourcen](https://milkv.io/docs/duo/useful-resources) · [Stand der Mainline-Kernel-Unterstützung](https://milkv.io/docs/duo/resources/mainline) · [Stand der Upstream-Unterstützung](https://milkv.io/docs/duo/resources/upstream-status) · [MMF-Multimedia-Framework](https://milkv.io/docs/duo/resources/mmf) · [OpenCV Mobile](https://milkv.io/docs/duo/resources/opencv-mobile) · [SPILVGL](https://milkv.io/docs/duo/resources/spilvgl) · [Visuino](https://milkv.io/docs/duo/resources/visuino) · [xyzdims-Notizen](https://milkv.io/docs/duo/resources/xyzdims)
- [Quellcode der Dokumentationsseite](https://github.com/milk-v/milkv.io) – bei Fehlern in der Doku oder wenn Sie Übersetzungen ergänzen möchten, reichen Sie hier einen PR ein

**Produktseiten**

- [Duo (Familienseite)](https://milkv.io/duo) · [Duo S](https://milkv.io/duo-s) · [Duo Module 01](https://milkv.io/duo-module-01)
- Das Duo 256M hat keine eigene Produktseite; die Spezifikationen stehen auf der Familienseite und in der [Dokumentation](https://milkv.io/docs/duo/getting-started/duo256m)

**Hardware-Dateien und Chip-Datenblätter**

- [duo-files](https://github.com/milkv-duo/duo-files) – offizielles Gesamtarchiv der Board-Dateien: Schaltpläne, Datenblätter, mechanische Zeichnungen, Silkscreen
- Schaltpläne: [Duo](https://github.com/milkv-duo/duo-files/blob/main/duo/hardware/duo-schematic-v1.2.pdf) · [Duo 256M](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/hardware/duo-256m-v1.01-schematic.pdf) · [Duo S](https://github.com/milkv-duo/duo-files/blob/main/duo-s/hardware/duo_s_SCH_v1.1.pdf)
- Datenblätter: [CV1800B/CV1801B englisch](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-en.pdf) ([chinesisch](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-zh.pdf)) · [SG2002 chinesisch](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/datasheet/SG2002_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 chinesisch](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 TRM englisch](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_TRM_V1.0-alpha.pdf)
- [Release-Seite der Sophgo-Dokumentation](https://github.com/sophgo/sophgo-doc/releases) – der offizielle Ausgabekanal für die Upstream-Chip-Dokumentation

---

## 4. Offizielle Images und Flashen

Die offiziellen Images basieren durchweg auf Buildroot und gliedern sich in zwei Linien, V1 und V2. **Für das Duo mit 64 MB empfiehlt sich V1** (die AI-Beispiele von V2 laufen auf 64 MB nicht); Duo 256M und Duo S nutzen V2.

### V2 (empfohlen für Duo 256M / Duo S) · [v2.0.2, 2026-12-25](https://github.com/milkv-duo/duo-buildroot-sdk-v2/releases)

| Asset-Datei | Board | Boot-Medium | C-Bibliothek / Architektur |
| --- | --- | --- | --- |
| `milkv-duo-musl-riscv64-sd_v2.0.2.img.zip` | Duo | TF-Karte | musl / riscv64 |
| `milkv-duo256m-musl-riscv64-sd_v2.0.2.img.zip` | Duo 256M | TF-Karte | musl / riscv64 |
| `milkv-duo256m-glibc-arm64-sd_v2.0.2.img.zip` | Duo 256M | TF-Karte | glibc / arm64 (über A53) |
| `milkv-duos-musl-riscv64-sd_v2.0.2.img.zip` | Duo S | TF-Karte | musl / riscv64 |
| `milkv-duos-glibc-arm64-sd_v2.0.2.img.zip` | Duo S | TF-Karte | glibc / arm64 (über A53) |
| `milkv-duos-musl-riscv64-emmc_v2.0.2.zip` | Duo S (eMMC erforderlich) | onboard eMMC | musl / riscv64 |
| `milkv-duos-glibc-arm64-emmc_v2.0.2.zip` | Duo S (eMMC erforderlich) | onboard eMMC | glibc / arm64 |

Die sieben Assets von v2.0.2 (2026-12-25) entsprechen eins zu eins denen von v2.0.1 – geändert hat sich nur die Versionsangabe in den Dateinamen auf `v2.0.2`; die Abschnitte Change log und Known Issues in den offiziellen Release Notes sind weiterhin Platzhalter (`...`).

### V1 · [v1.1.4, 2024-11-22](https://github.com/milkv-duo/duo-buildroot-sdk/releases)

| Asset-Datei | Board | Boot-Medium |
| --- | --- | --- |
| `milkv-duo-sd-v1.1.4.img.zip` | Duo | TF-Karte |
| `milkv-duo256m-sd-v1.1.4.img.zip` | Duo 256M | TF-Karte |
| `milkv-duos-sd-v1.1.4.img.zip` | Duo S | TF-Karte |
| `milkv-duos-emmc-v1.1.4.zip` | Duo S (eMMC erforderlich) | onboard eMMC |
| `arduino-milkv-duo-sd-v1.1.4.img.zip` u. a. 4 Dateien | alle drei Boards | gleiche Namensregel, Images mit Arduino-Vorinstallation |

### Wichtige Hinweise zum Flashen

- TF-Karten-Images: nach dem Entpacken mit balenaEtcher / `dd` schreiben, Karte einstecken und einschalten; **ssh ist standardmäßig aktiv, die USB-NCM-Netzwerkkarte ebenfalls, das root-Passwort lautet `milkv`**
- eMMC-Images: werden **nicht** wie TF-Karten-Images geschrieben. Beim Duo S die Recovery-Taste gedrückt halten, das Board mit einem Type-C-Datenkabel an den Rechner anschließen und dann mit dem CVITEK-Tool `usb_dl.exe` (Windows) oder `CviBurn` über USB flashen; vorher unbedingt die TF-Karte entfernen
- Das Duo S hat einen **Umschalter für den Start von ARM / RISC-V**; passt die Firmware nicht zur Schalterstellung, bootet es nicht. Steht im seriellen Log als erstes Zeichen ein `C`, startet es von RISC-V, bei `B` von ARM
- Beim Duo S lassen sich Type-C (USB-NCM) und Type-A (USB HOST) **nicht gleichzeitig** nutzen; umgeschaltet wird über einen Symlink auf `/mnt/system/usb.sh`

---

## 5. Images von Drittanbietern (von der Community gepflegt, nach Board gegliedert)

Die offizielle Download-Seite enthält eine [Tabelle der Drittanbieter-Images](https://milkv.io/docs/duo/getting-started/download); hier ist sie nach Board aufgeschlüsselt, damit sich alles direkt anklicken lässt.

### Duo (CV1800B, 64 MB)

- [Fedora-41-Mirror](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo/images/latest/) – von Fedora-V Force gepflegt, folgt dem Upstream
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) – Skript zum Bauen von Images, kann auch das Duo 256M bauen
- [Debian-/Ubuntu-Image-Builder](https://github.com/logicethos/Milk-V_Duo_Linux2SD) – damit erstellen Sie eigene Images
- [Debian 13 (trixie, nur 64 MB, TechnoTUT-Variante)](https://github.com/TechnoTUT/milkv-duo-debian) – Build-Skript-Sammlung mit fertigen Images: seit v0.2.0 standardmäßig Mainline-Linux 6.12 LTS (rund 20 MB nach dem Boot belegt, 33 MB nutzbar), ION auf null, USB-C als NCM-Adapter; `KERNEL=vendor ./build.sh` schaltet auf den Vendor-5.10-Zweig um, Kamera und TPU entfallen
- [Arch Linux](https://community.milkv.io/t/arch-linux-on-milkv-duo-milkv-duo-arch-linux/329) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1) · [Debian-Vollimage](https://community.milkv.io/t/milkv-duo-duo-debian-full-7z-519m-download/862)
- [OpenWrt / VizOS](https://github.com/Pillar1989/VizOS) · [Zephyr (Hilfskern)](https://github.com/kinsamanka/milkv-zephyros) · [Yocto-Layer](https://github.com/kinsamanka/meta-milkv)
- [RT-Thread cvitek BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/cvitek) ([Programmierhandbuch zu RISC-V mit RT-Thread](https://riscv-rtthread-programming-manual.readthedocs.io/zh-cn/latest/)) · [ThreadX-Portierung](https://github.com/saicogn/ThreadX-to-RISC-V64)

### Duo 256M (SG2002)

- [Fedora-41-Mirror](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo256M/images/latest/)
- [Debian (Fishwaldo / sophgo-sg200x-debian)](https://github.com/Fishwaldo/sophgo-sg200x-debian/releases/tag/v1.4.0) – neueste Version v1.4.0 (2024-06-01), bringt eMMC-Unterstützung für den Duo S
- [Debian sid (scpcom / sophgo-sg200x-debian)](https://github.com/scpcom/sophgo-sg200x-debian/releases) – deckt Duo 256M und Duo S ab (SD-Karten- und eMMC-Images); aktuell v1.9.36 (2026-12-30): keine Kernel-Änderungen, die Paketliste des Ziel-Images erhält openssh-client, BSP auf adca27c aktualisiert; v1.9.35 (2026-12-28): keine Kernel-Änderungen, die sg200x-apt-Quellen erhalten das updates-Repo, Abhängigkeiten werden nach apt autoremove neu installiert, damit Bibliotheken nicht entfernt werden, Builds laufen auch ohne qemu-*-static über qemu-user-binfmt, board-support-python3-Version aktualisiert, ttyd erhält einen cmake_minimum_required-3.6-Patch, tinyalsa wird mit der SDK-Toolchain cross-kompiliert, neues python3-zipp-Addon, BSP auf 52960e7 angehoben, forky zur Distributionsliste hinzugefügt; v1.9.34 (2026-12-21): keine Kernel-Änderungen, ustreamer auf 70aad35 angehoben, das ttyd-Addon wird nur noch bei Aktivierung gebaut, und maixcam2-python3 sowie nodesource-npm für nanokvmpro kommen nur noch auf jammy / noble zum Einsatz; v1.9.33 (2026-12-20): keine Kernel-Änderungen, das python3-Addon enthält jetzt python3-installer und der BSP der ax620e-Familie (MaixCAM2 / NanoKVM Pro) wurde auf 35562d8 angehoben; v1.9.32 (2026-12-19): keine Kernel-Änderungen, PiKVM-kvmd auf v4.234 und ustreamer auf v6.67 aktualisiert, BSP-Version 1.0.90, dazu eine kvmd-Variante für nanokvm-pro; v1.9.31 (2026-12-15) aktualisierte Addons (nanokvm-pro 1.2.16, ustreamer, maixcam2); v1.9.30 (2026-12-04) hob den Git-Ref des 5.10-Kernels auf a5ca71a an, v1.9.29 (2026-12-04) fügte die Kernel-Optionen 6.6 / 6.18 hinzu und aktivierte die RISC-V-V-Erweiterung auf Duo 256M, Duo S und LicheeRV Nano
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) · [Arch Linux](https://community.milkv.io/t/debian-arch-linux-on-milkv-duo-256m-milkv-duo-256m-debian-arch-linux/1110) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1)

### Duo S (SG2000)

- [Fedora-41-Mirror](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/DuoS/images/latest/) – Standardkonto `root` / Passwort `riscv`
- [Debian (scpcom)](https://github.com/scpcom/sophgo-sg200x-debian/releases) – zwei Kontosätze: `root`/`rv` und `debian`/`rv`; aktuell v1.9.36 (2026-12-30)
- [Debian 13 (CorBian)](https://github.com/corcor-org/CorBian) – nur für den Duo S: Debian 13 (Trixie) riscv64 auf Linux 7.3.10 mit Linux auf dem C906 und RTOS auf dem C906L parallel; GPG-signiertes APT-Repo, `corbian-doctor`, `corbian-update` (Backup vor dem Update, Rollback auf Paketebene) und `corbian-boot-config`; aktuell v0.3.1 (2027-01-01): behebt das gesperrte Root-Konto der v0.3.0-Images (Initialkonto root, Passwort corcor, Wechsel beim ersten Login erzwungen), aktiviert AIC8800-Bluetooth standardmäßig (bluez 5.82 + `corbian-btattach`-Dienst), `corbian-c906l` 0.1.3 nutzt den Lock-Pfad `/run/corbian-c906l`, und das APT-Repo ist seit 2027-01-01 unter corbian.corcor.org/apt online; SD-Image `CorBian-DuoS-riscv64-sd.img.xz`, eMMC-USB-Flash-Bundle und `SHA256SUMS`
- [NuttX (lupyuen)](https://github.com/lupyuen/nuttx-sg2000/releases) – fertiges Image, um NuttX auf dem Duo S zu betreiben
- [Armbian](https://www.armbian.com/milkv-duos-arm/) · [RISC-V-Version](https://www.armbian.com/milkv-duos-riscv/) – mit 26.11.3 vom 2026-11-25 vom Community-Support (CSC) auf offiziellen Standard-Support gehoben: getrennte Images für ARM und RISC-V, Edge-Kernel 7.3.6, Ubuntu 26.04 / Debian 13 Minimal

---

## 6. SDK, Toolchain und Beispiele

- SDK-Quellcode: [Buildroot SDK V1](https://github.com/milkv-duo/duo-buildroot-sdk) · [Buildroot SDK V2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) · [Host-Toolchain](https://github.com/milkv-duo/host-tools)
- [duo-examples](https://github.com/milkv-duo/duo-examples) – offizielle C/C++-Beispiele: [GPIO-Blinken](https://github.com/milkv-duo/duo-examples/tree/main/blink) · [I²C](https://github.com/milkv-duo/duo-examples/tree/main/i2c) · [SPI](https://github.com/milkv-duo/duo-examples/tree/main/spi) · [Anleitung zur Peripherietreiber-Nutzung (PDF)](https://github.com/milkv-duo/duo-examples/blob/main/adc/PeripheralDriverOperationGuide_en.pdf)
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) (Pin-Multiplexing) · [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) (wiringX-Portierung) · [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) (LVGL-Framebuffer) · [duo-accessories](https://github.com/milkv-duo/accessories) (offizielles Zubehör)
- Arduino: [archivierte offizielle Core-Bibliothek](https://github.com/milkv-duo/duo-arduino) (das Repository verweist inzwischen auf [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · [Arduino-Beispiele für das Duo](https://github.com/milkv-duo/duo-arduino-examples)
- Werkzeuge auf der SoC-Seite: [CV180X TPU SDK](https://github.com/milkv-duo/tpu-sdk-cv180x) · [SG200X TPU SDK](https://github.com/milkv-duo/tpu-sdk-sg200x) · [TPU-MLIR-Modellkonvertierung](https://github.com/milkv-duo/tpu-mlir)
- TDL (Deep-Learning-Beispiele): [CV180X / Duo](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) · [SG200X / Duo 256M & Duo S](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) · [TDL-Beispiele für SDK V2](https://github.com/milkv-duo/duo-tdl-examples) · [YOLO-Deployment](https://github.com/milkv-duo/duo-yolo-deployment)
- Multimedia: [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples)

---

## 7. Offizielle Organisation, Community und Austausch

- [GitHub-Organisation milkv-duo](https://github.com/milkv-duo) – hier liegen die offiziellen SDKs, Beispiele und Hardware-Dateien
- [Duo-Kategorie der Milk-V-Community](https://community.milkv.io/c/duo/5) – die zentrale Anlaufstelle für Fragen und Erfahrungsberichte
- [Dokumentation zum Evaluierungsboard Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- Das frühere `forum.sophgo.com` ist nicht mehr erreichbar (Verbindungstest im Oktober 2026 fehlgeschlagen); Chip-Unterlagen beziehen Sie jetzt über [sophgo-doc](https://github.com/sophgo/sophgo-doc/releases)

---

## 8. Videos: Bilibili (73 Stück)

Alle Einträge wurden einzeln geprüft: Die Seite existiert (HTTP 200), und Titel bzw. Beschreibung weisen tatsächlich auf die Duo-Familie hin; die Aufrufzahlen sind eine Momentaufnahme vom Tag der Aufnahme des jeweiligen Eintrags (31.10.2026 für die früheren) und dienen nur als Hinweis auf die Beliebtheit.

**Reihe von Lehrer Dongdong (eastdong) – ideal, um bei null anzufangen**

- 《零压力上手 RISC-V：东东老师带你玩转 milk-v duo》01. RVOS on Duo — [BV1vm421E7R6](https://www.bilibili.com/video/BV1vm421E7R6/) · 9578
- 02. RT-Thread on Duo — [BV1ym411z7Qo](https://www.bilibili.com/video/BV1ym411z7Qo/) · 3558
- 04. Camera 和 YOLOv5 图像识别 — [BV1mt421A7tL](https://www.bilibili.com/video/BV1mt421A7tL/) · 2972
- 05. TPU 使用 — [BV1Wi421Q7b4](https://www.bilibili.com/video/BV1Wi421Q7b4/) · 2171
- 06. 完结（补讲 Duo 256M 的新变化）— [BV1Fx4y1W7x9](https://www.bilibili.com/video/BV1Fx4y1W7x9/) · 2212

**苦芽科技 – der komplette Lernpfad des offiziellen Duo-S-Kurses**

- 00. 认识 Milk-V Duo S — [BV1PNDoYeEpT](https://www.bilibili.com/video/BV1PNDoYeEpT/) · 2307
- 01. Windows 下安装及启动 — [BV1u3DYYGES7](https://www.bilibili.com/video/BV1u3DYYGES7/) · 376
- macOS 下安装及启动 — [BV1U5qqYUEAm](https://www.bilibili.com/video/BV1U5qqYUEAm/) · 233
- 02. SPI 演示 — [BV1vYqHYnE8G](https://www.bilibili.com/video/BV1vYqHYnE8G/) · 186

**Einstieg und Tests**

- 35 块带 TPU、1GHz 的 Linux 开发板，还玩啥树莓派（科学中国）— [BV19h4y1t7Ct](https://www.bilibili.com/video/BV19h4y1t7Ct/) · 19.000
- 镜像烧写教程：带 TPU 的 RISC-V Linux 板（斑梨电子）— [BV1uM4y1n763](https://www.bilibili.com/video/BV1uM4y1n763/) · 9098
- 能跑轻量 AI 的最便宜 RISC-V Linux 开发板？Duo 64M（捡个肥仔上战场）— [BV11w411j71u](https://www.bilibili.com/video/BV11w411j71u/) · 9365
- RISC-V 峰会现场 Duo 开箱（半导体都市隶人 Ayla）— [BV1oh4y1K724](https://www.bilibili.com/video/BV1oh4y1K724/) · 8415
- 野生的开发板性能再强又有何用，软件适配稀烂：Duo 256M 尝试 Arduino 彻底失败（沈洁 Eacc）— [BV1sZZHYdEPP](https://www.bilibili.com/video/BV1sZZHYdEPP/) · 8026 ← **negative Bewertung, sehenswert**
- 35 元的 milkv-duo Linux 单片机还要啥自行车（开源社区的二掌柜）— [BV1tM4y1Y7kh](https://www.bilibili.com/video/BV1tM4y1Y7kh/) · 2792
- 学习 RISC-V 能跑 Debian & Linux 的最便宜开发板之一（蘭雅 sRGB）— [BV1XQ4y1E7Tj](https://www.bilibili.com/video/BV1XQ4y1E7Tj/) · 3054
- 好玩！RISC-V duo256M 开发板测玩（蘭雅 sRGB）— [BV1Zw411V7bK](https://www.bilibili.com/video/BV1Zw411V7bK/) · 2257
- 麻雀虽小五脏俱全：超高性价比开发板 Milk-V Duo S（qinyunti）— [BV1hyKmzJEw5](https://www.bilibili.com/video/BV1hyKmzJEw5/) · 664
- 刷机教程：Milk-V Duo S 512MB（斑梨电子）— [BV1ez421z7r2](https://www.bilibili.com/video/BV1ez421z7r2/) · 938

**Umgebung einrichten und Flashen**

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

**Peripherie, Display und Dual-Core**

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

**Systemportierung**

- 在 Duo 上运行 ThreadX（谁说现在是冬天呢）— [BV1yi421C7SK](https://www.bilibili.com/video/BV1yi421C7SK/) · 419
- 在小核上运行 Zephyr OS（谁说现在是冬天呢）— [BV1uK421Y7x9](https://www.bilibili.com/video/BV1uK421Y7x9/) · 435
- 在 Duo 256M 上运行 Arch Linux（谁说现在是冬天呢）— [BV1j8yyYTEp2](https://www.bilibili.com/video/BV1j8yyYTEp2/) · 1274
- 在 Duo S 上启动 NuttX（悲伤的黑山羊）— [BV1RMUeYjELe](https://www.bilibili.com/video/BV1RMUeYjELe/) · 75
- 罗君：Duo 的 UniProton 适配（PLCT 内部报告）（lazyparser）— [BV1RD421G773](https://www.bilibili.com/video/BV1RD421G773/) · 903
- Duo S 启动！（谁说现在是冬天呢）— [BV1Bm421N72y](https://www.bilibili.com/video/BV1Bm421N72y/) · 564
- 使用 Wi-Fi 连接 Duo S（谁说现在是冬天呢）— [BV11r421T7Sk](https://www.bilibili.com/video/BV11r421T7Sk/) · 318
- 在 Duo S 上部署 Caddy 服务器（谁说现在是冬天呢）— [BV1poBzYQEoC](https://www.bilibili.com/video/BV1poBzYQEoC/) · 214
- Duo 256M 部署相册文件管理器和博客笔记（蘭雅 sRGB）— [BV1cC4y1e7uk](https://www.bilibili.com/video/BV1cC4y1e7uk/) · 1455
- GameOS-Entwicklungstagebuch: ein selbstgebautes OS spielt Doom und über einen eingebauten „Kleinfernseher“-Client Bilibili-Videos per BV-Nummer ab (我的大可乐呢; das Board wird im Video nicht genannt) — [BV1iZx46BEV7](https://www.bilibili.com/video/BV1iZx46BEV7/) · 38
- 【Milk-V Duo】Milk-V Duo u-boot 支持 tftp 下载 kernel（谁说现在是冬天呢）— [BV1SWHGehE4c](https://www.bilibili.com/video/BV1SWHGehE4c/) · 146
- 【Milk-V Duo】创建自定义 BL33 镜像并引导 RISC-V 操作系统（谁说现在是冬天呢）— [BV1umbweDEnK](https://www.bilibili.com/video/BV1umbweDEnK/) · 228
- 【Milk-V Duo】为 Duo256M 编写一个最简单的内核模块（驱动）（谁说现在是冬天呢）— [BV1kPW7eqEGu](https://www.bilibili.com/video/BV1kPW7eqEGu/) · 546
- 【Milk-V Duo】在 Duo 上运行 OpenWrt 系统（谁说现在是冬天呢）— [BV1z9YRecEVk](https://www.bilibili.com/video/BV1z9YRecEVk/) · 329
- milkv-duo 支持的 simple_http_server_python 简单文件服务器（蘭雅 sRGB）— [BV1KF411r7no](https://www.bilibili.com/video/BV1KF411r7no/) · 608

**KI / Vision**

- Duo 256M 锁头测试：官方脚本跑人脸检测并拉流到电脑（Judehahh）— [BV1w4421A7A2](https://www.bilibili.com/video/BV1w4421A7A2/) · 36.000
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

## 9. Videos: YouTube (54 Stück)

Seiten im Ausland, die sich nur über einen Proxy öffnen lassen; auch hier wurde jeder Eintrag einzeln geprüft, die Seite existiert und der Inhalt befasst sich tatsächlich mit dem Duo.

**Tests und Erste Schritte**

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
- Anh cốt đơ Review — vietnamesisches Review: Unboxing, Anschlüsse und erster Praxiseindruck (laut Titel 50-mal so schnell wie ein Arduino für rund 200.000 Dong) — [BNv4HiiqCZ8](https://www.youtube.com/watch?v=BNv4HiiqCZ8) · Duo

**Einstieg, Flashen und Netzwerk**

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
- Longdilo — portugiesisches Tutorial: die Onboard-LED nach dem Linux-Setup in C blinken lassen — [lVJ-aOWjy44](https://www.youtube.com/watch?v=lVJ-aOWjy44) · Duo

**Peripherie und KI**

- Anton Maltsev — Is it good for computer vision? How to start a neural network on it — [dkIVDOd_Fa4](https://www.youtube.com/watch?v=dkIVDOd_Fa4) · Duo
- Mark Birss — Milk-V Duo USB input ST7789 240×240 SPI display — [Swo-zJ6brQI](https://www.youtube.com/watch?v=Swo-zJ6brQI) · Duo
- Sonny Cruz — I²C demo, source in the description — [85uglOz48Pg](https://www.youtube.com/watch?v=85uglOz48Pg) · Duo
- Sonny Cruz — RC servo demo using PWM — [1u2LZJWPtNU](https://www.youtube.com/watch?v=1u2LZJWPtNU) · Duo
- Leigh — Duo + CAM-GC2083: fix RTSP streaming to VLC — [PjiUDsoWCvo](https://www.youtube.com/watch?v=PjiUDsoWCvo) · Duo
- Muhammad Yunus — YOLOX inference on Duo S using TDL SDK + VPSS — [wzUTGK4TuqA](https://www.youtube.com/watch?v=wzUTGK4TuqA) · Duo S
- RISC-V Developers — S1E3 Enjoy RISC-V with Milk-V Duo: LED, DHT22 and DF9GMS — [IGVcgQISmaw](https://www.youtube.com/watch?v=IGVcgQISmaw) · Duo

**Systemportierung und Komplettprojekte**

- Muhammad Yunus — RT-Thread on Duo S: the best RTOS for cheap RISC-V? — [WjWM5YoAq-c](https://www.youtube.com/watch?v=WjWM5YoAq-c) · Duo S
- RISC-V Developers — S1E2 Enjoy RISC-V with Milk-V Duo: RT-Thread — [B7EXWE6l9xE](https://www.youtube.com/watch?v=B7EXWE6l9xE) · Duo
- Chris McDonough — NixOS 71: NixOS on RISC-V (Milk-V Duo / Duo 256M) — [-ydXjEWUlGE](https://www.youtube.com/watch?v=-ydXjEWUlGE) · Duo-Serie
- admin ka — Running Ubuntu glibc 24.04.4 on the Duo 256M — [0Dqbdtjt8Ro](https://www.youtube.com/watch?v=0Dqbdtjt8Ro) · Duo 256M
- 福田重夫 — Running Linux on the Duo 256M (RISC-V + ARM) — [Ga3HX-d8GHQ](https://www.youtube.com/watch?v=Ga3HX-d8GHQ) · Duo 256M
- Nch-Lab — Milk-V Duo 256M を買ったので Linux を動かしてみる — [tcAqYCwbqeU](https://www.youtube.com/watch?v=tcAqYCwbqeU) · Duo 256M
- Mark Birss — Duo 256 CyberDeck LoRa communicator (TLMVC) — [9qOJ3fKwfC0](https://www.youtube.com/watch?v=9qOJ3fKwfC0) · Duo 256M
- Lup Yuen Lee — #RISCV #Sophgo SG2000 Debian CoreMark: 2,470 (#MilkV Duo S) — [ql8hauB3Cyo](https://www.youtube.com/watch?v=ql8hauB3Cyo) · Duo S
- Trey Dahlberg — Doom on the Duo S — [ZidiVE5-7M4](https://www.youtube.com/watch?v=ZidiVE5-7M4) · Duo S
- Julian DeVante — Project Blue OS Alpha 1.5 update (Duo S) — [5p_DkVa_BQE](https://www.youtube.com/watch?v=5p_DkVa_BQE) · Duo S
- hgfullspec — Duo 256M treibt eine 16×10-WS2812-Matrix als RSS-Nachrichtenticker: der Linux-Kern holt die Schlagzeilen, der FreeRTOS-Kern steuert 160 LEDs — [X6sXmO1LhgM](https://www.youtube.com/watch?v=X6sXmO1LhgM) · Duo 256M
- Julian DeVante — Project Blue OS V1.7 Update (Duo S) — [Zqdmpxj7mmo](https://www.youtube.com/watch?v=Zqdmpxj7mmo) · Duo S

---

## 10. Open-Source-Projekte auf GitHub

Nach Einsatzzweck gegliedert. Star-Zahlen und Datum des letzten Commits sind eine Momentaufnahme vom 31.10.2026 und ändern sich; mit „offiziell“ gekennzeichnete Repositories gehören zur Organisation milkv-duo.

**Offizielle SDKs, Firmware und Werkzeuge**

- [duo-buildroot-sdk](https://github.com/milkv-duo/duo-buildroot-sdk) — offizielles Buildroot SDK V1 (Duo/CV1800B) · 495★
- [duo-buildroot-sdk-v2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) — offizielles SDK V2 (Duo 256M / Duo S, SG200x) · 154★
- [duo-examples](https://github.com/milkv-duo/duo-examples) — offizielle C/C++-Beispiele für Peripherie · 159★
- [duo-sdk](https://github.com/milkv-duo/duo-sdk) — Cross-Compile-SDK für den Host (duo-app-sdk) · 5★
- [host-tools](https://github.com/milkv-duo/host-tools) — vorkompilierte gcc-Toolchain für den Host · 9★
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) — Konfigurationswerkzeug für Pin-Multiplexing · 7★
- [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) — wiringX-Portierung für das Duo · 11★
- [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples) — Beispiele für die Multimedia-Kette · 6★
- [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) — LVGL auf dem Framebuffer · 10★
- [duo-arduino](https://github.com/milkv-duo/duo-arduino) — offizielle Arduino-Unterstützung (archiviert, verweist auf [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · 20★
- [duo-arduino-examples](https://github.com/milkv-duo/duo-arduino-examples) — Arduino-Beispiele
- [duo-tdl-examples](https://github.com/milkv-duo/duo-tdl-examples) — TDL-Beispiele für SDK V2 · 13★
- [cvitek-tdl-sdk-sg200x](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) — TDL-SDK-Beispiele für SG200x · 30★
- [cvitek-tdl-sdk-cv180x](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) — TDL-SDK-Beispiele für CV180x
- [tpu-sdk-sg200x](https://github.com/milkv-duo/tpu-sdk-sg200x) — TPU SDK für SG200x · 5★
- [tpu-sdk-cv180x](https://github.com/milkv-duo/tpu-sdk-cv180x) — TPU SDK für CV180x
- [tpu-mlir](https://github.com/milkv-duo/tpu-mlir) — TPU-MLIR-Modellkonvertierung · 9★
- [duo-yolo-deployment](https://github.com/milkv-duo/duo-yolo-deployment) — Beispiel für YOLO-Deployment
- [milkv-duo-linux](https://github.com/milkv-duo/milkv-duo-linux) — offizieller Kernel-Baum · 1★
- [milkv-duo-u-boot](https://github.com/milkv-duo/milkv-duo-u-boot) — offizieller U-Boot-Baum · 4★
- [milkv-duo-opensbi](https://github.com/milkv-duo/milkv-duo-opensbi) — offizielle OpenSBI-Portierung · 2★
- [milkv-duo-smallcore-freertos](https://github.com/milkv-duo/milkv-duo-smallcore-freertos) — FreeRTOS auf dem kleinen C906-Kern · 17★
- [duo-8051](https://github.com/milkv-duo/duo-8051) — Beispiele für den integrierten 8051-Kern · 8★

**Offizielle Dokumentation und Hardware-Unterlagen**

- [duo-files](https://github.com/milkv-duo/duo-files) — Gesamtarchiv für Schaltpläne, Datenblätter und mechanische Zeichnungen · 203★
- [accessories](https://github.com/milkv-duo/accessories) — Unterlagen zum offiziellen Zubehör · 14★
- [milkv.io](https://github.com/milk-v/milkv.io) — Quellcode von Website und Dokumentationsseite · 4★
- [sophgo-doc](https://github.com/sophgo/sophgo-doc) — Ausgabekanal für die Upstream-Chip-Dokumentation
- [datasheet-en](https://github.com/taspenwall/datasheet-en) — englische Übersetzung des SG2002-Datenblatts · 5★
- [riscv-rtthread-programming-manual](https://github.com/flyingcys/riscv-rtthread-programming-manual) — Begleitcode zu „RISC-V-Programmierhandbuch: mit RT-Thread und Milk-V Duo“ · 10★
- [MilkV-Duo-Resources](https://github.com/robtech21/MilkV-Duo-Resources) — Ressourcensammlung
- [johandevlabs/milk-v-duo-s-notes](https://github.com/johandevlabs/milk-v-duo-s-notes) — Notizen zum Herumexperimentieren mit dem Duo S · 5★
- [Mirrorium227/MilkvDuo_Basic](https://github.com/Mirrorium227/MilkvDuo_Basic) — Fehlersuche und Beispiele für den CV1800B
- [imagineeeinc/things-on-milkv-duo](https://github.com/imagineeeinc/things-on-milkv-duo) — mit Nim auf dem Duo experimentieren
- [NatTuck/sg2000-hints](https://github.com/NatTuck/sg2000-hints) — Lehrnotizen und Folien zum SG2000 (Milk-V Duo S): vom Schreiben des Fishwaldo-Images und Arduino auf dem zweiten Kern bis zu GPIO / I2C / TPU / NPU / FreeRTOS, physischem Speicher und Leistungsaufnahme, dazu Notizen zum Port auf das Oz64 · 1★

**Bootloader und Firmware**

- [u-boot/u-boot](https://github.com/u-boot/u-boot) — Mainline enthält bereits `board/sophgo/milkv_duo` · 5309★
- [sg_boot](https://github.com/platform-system-interface/sg_boot) — in Rust geschriebener Bootloader für CV1800B/SG200x · 12★
- [gtxzsxxk/milkv-duo-firmware-fsbl](https://github.com/gtxzsxxk/milkv-duo-firmware-fsbl) — FSBL-Implementierung · 6★
- [Taumille/uboot-milkv](https://github.com/Taumille/uboot-milkv) — Community-Fork des verschwundenen offiziellen u-boot-Repositories
- [NixVegas/sophgone](https://github.com/NixVegas/sophgone) — Secure-Boot-Umgehung über das Masken-ROM von SG2000/SG200x: eine einzige polyglotte `fip.bin` übernimmt sowohl das BootROM des A53 als auch das des C906, erlangt Ausführung im EL3- bzw. M-Modus vor der Prüfung und lädt anschließend NixOS auf dem Kern, den der GPIO-Strap auswählt; die Sicherheitsmeldung nennt Milk-V Duo S und Duo Module 01 als betroffen, das ROM selbst lässt sich nicht patchen · 4★
- [slopization/u-boot-cv181x](https://github.com/slopization/u-boot-cv181x) — ein einziges Quellbaum-Bündel aus U-Boot v2026.04 und OpenSBI v1.8.1 für SG2002 (Duo 256M / Duo S): Board-DTS-Eingaben, das FIP-Bauwerkzeug und die Vendor-Firmware-Blobs liegen unter `firmware/`, verpackt als Debian-3.0-(quilt-)Rezept; alle acht früheren Quilt-Patches wurden zu Quell-Commits, das Rezept trägt derzeit keine Patches · 0★

**Distributionen und System-Images**

- [armbian/build](https://github.com/armbian/build) — enthält bereits die Boardtypen `milkv-duos-riscv` / `milkv-duos-arm` · 5499★
- [Fishwaldo/sophgo-sg200x-debian](https://github.com/Fishwaldo/sophgo-sg200x-debian) — der ursprüngliche Debian-Build für SG200x (Duo 256M / Duo S / LicheeRV Nano), zuletzt aktualisiert im November 2024; aktiv gepflegt wird der Fork von scpcom · 219★
- [ambraglow/milkv-duo-ubuntu](https://github.com/ambraglow/milkv-duo-ubuntu) — Ubuntu für das Duo · 68★
- [olivaw448/milkv-duo-s-512mb-debian](https://github.com/olivaw448/milkv-duo-s-512mb-debian) — Debian für Duo S 512MB (mit WiFi/Bluetooth/USB host/Kamera) · 11★
- [eznix86/milkv-duo-s-alpine-linux](https://github.com/eznix86/milkv-duo-s-alpine-linux) — Alpine für das Duo S · 9★
- [BiaoZyx/Alpenglow](https://github.com/BiaoZyx/Alpenglow) — Alpine-Linux-Port für den Duo S: offizieller Kernel, Device Tree und Bootloader bleiben erhalten, der Userspace wird durch Alpine aarch64 (musl) mit apk / OpenRC / wpa_supplicant / Dropbear ersetzt; Images erscheinen bis v1.1.2 (2026-12-13: Boot-Fixes, überarbeiteter Shell-Prompt und acht POSIX-Werkzeuge aus zv-shkit; keine Kernel-Änderungen, direkt von v1.1.1 übernehmbar; rund 12 MB, mit `.sha256`-Prüfsummendatei), das rootfs bleibt bei 768 MB und wird im laufenden Betrieb mit dem einen Befehl `all growfs` erweitert; seit v1.1 ist `build.sh` standardmäßig interaktiv und verlangt ein Board-Profil (`--list-boards` listet sie, `--board` überspringt die Abfrage) · 0★
- [hkcfs/alpine-milk-v](https://github.com/hkcfs/alpine-milk-v) — Alpine-Images für das Duo 256M (SG2002): Docker-Build, der RISC-V- (C906) und ARM64-Variante (A53) in einem Lauf erzeugt und dem neuesten Alpine-Release folgt · 0★
- [CrocNet/duo-docker-builder](https://github.com/CrocNet/duo-docker-builder) — Ubuntu-Images mit Docker bauen · 9★
- [logicethos/Milk-V_Duo_Linux2SD](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — bauen und direkt auf die Karte schreiben · 21★
- [RawFish69/ubuntu-milkv-duos](https://github.com/RawFish69/ubuntu-milkv-duos) — Ubuntu 22.04 für das Duo S
- [draftbottle/Milkv-duo-openwrt](https://github.com/draftbottle/Milkv-duo-openwrt) — OpenWrt auf Basis von VizOS
- [draftbottle/milkv-duos-feeds](https://github.com/draftbottle/milkv-duos-feeds) — OpenWrt-Feed von Drittanbietern für den Duo S (SG2000 / CV1813H), je ein Build pro Kern: ARM64 (Cortex-A53, Target `sophgo/cv1813h_arm64`) und RISC-V (C906, `sophgo/cv1813h`); auf OpenWrt 25.12.7 und mainline Linux 7.3, mit LuCI, dnsmasq, firewall4 und AIC8800-SDIO-WiFi-Firmware; Kernel 7.3 gehört nicht zu 25.12.7, daher müssen die Kernel-Konfiguration aus `generic/` und die Packaging-Patches aus `patches/` zusätzlich installiert werden; SD-Layout: 128 MiB FAT boot plus 320 MiB ext4 rootfs, Ergebnis sind `milkv-duo-arm64.img` und `milkv-duo-riscv64.img`; v1.0-Images veröffentlicht (2026-12-31, `milkv-duos-openwrt-arm64.img` und `milkv-duos-openwrt-riscv64.img`, je ~450 MB), lokal auf WSL Ubuntu 22.04 gebaut, weil der GitHub-Actions-Build fehlschlägt und noch repariert werden muss; kein offizieller OpenWrt-Feed · 0★
- [Pillar1989/VizOS](https://github.com/Pillar1989/VizOS) — das OpenWrt-/VizOS-Projekt
- [georgewhewell/nixos-nanokvm](https://github.com/georgewhewell/nixos-nanokvm) — NixOS-Konfiguration für SG2000/SG2002
- [kinsamanka/meta-milkv](https://github.com/kinsamanka/meta-milkv) — Yocto-/OpenEmbedded-Layer
- [cybersyn-stm/milkv_duo_sdk](https://github.com/cybersyn-stm/milkv_duo_sdk) — angepasstes SDK V2 für das Duo 256M (SG2002): der große Kern C906B läuft mit Linux, der kleine Kern C906L mit RT-Thread, beide unabhängig vom FSBL gestartet; dazu ein RTL8188FU-WLAN-Treiber mit hostapd-AP-Modus, DS3231-RTC (I2C1) zur Zeitsynchronisierung, ein eingebauter Webdienst und ein YOLOv5-Overlay zur Gestenerkennung; außerdem ist der Eigentümerfehler im Root-Dateisystem beim Bauen als Nicht-root behoben · 0★
- [beitlab-inc/beitlab-os-milkv-duo-sdk](https://github.com/beitlab-inc/beitlab-os-milkv-duo-sdk) — Robotik-Image und Toolchain für das Duo S (MIT, 0.4.1): zehn Patches auf dem offiziellen SDK ergänzen den `remoteproc`-Treiber für den C906L, reservierten Speicher, ein DTS-Fragment und ein Rootfs-Overlay; das Image bringt einen seriellen WLAN-Assistenten auf J22 (115200 8N1), einen normalen Benutzer `beitlab` mit sudo und SSH-Public-Key-Anmeldung sowie PlatformIO-Beispiele mit — ein auf dem PC cross-kompiliertes C906-ELF startet nur den kleinen Kern neu, Linux und die SSH-Sitzung laufen weiter; das 0.4.1-SD-Image ist lokal gebaut und hat Abnahmetests auf einem Duo S bestanden (2026-11-19), ein GitHub-Release ist aber noch nicht veröffentlicht · 0★
- [queenkjuul/milkv-duo-snap](https://github.com/queenkjuul/milkv-duo-snap) — „Classic“-Gadget-Snaps, um mit `ubuntu-image` Ubuntu-Karten zu bauen: je eigene `-src`- und vorgebaute Branches für Duo S (`duos`) und Duo 256M (`duo256m`), im YAML als `type: prebuilt` referenziert; das Basis-Image-Rezept stammt vom selben Autor (`milkv-duo-ubuntu`) · 0★
- [slopization/linux-cv181x-sodoport-debian](https://github.com/slopization/linux-cv181x-sodoport-debian) — Debian-Kernel-Paketierrezept für Linux 7.1 auf dem Duo 256M (SG2002-Familie, einschließlich NanoKVM PCIe): der Kernel-Quelltext liegt im Repository `linux-cv181x-sodoport` desselben Autors, Branch `cv181x` (Basis v7.3, mit acht Hardware-Commits für Kamera, pinctrl, Ethernet, den CV1800B-Watchdog-Knoten und Wave420L in gestapelten Themen-Branches); Board-DTS und Watchdog-Aktivierung des NanoKVM PCIe bleiben außerhalb des Quell-Branches und kommen über `debian/patches` · 0★
- [TechnoTUT/milkv-duo-debian](https://github.com/TechnoTUT/milkv-duo-debian) — Debian-13-Build-Skript (trixie, riscv64) und fertige Images für den 64-MB-Duo (CV1800B): seit v0.2.0 standardmäßig Mainline-Linux 6.12 LTS (OpenWrt-CV18xx-Patches plus eigene: aus 6.18 zurückportierter USB-PHY-Treiber, dwc2 im Peripheral-Modus mit internem DMA, User-LED über `gpio-leds`), Bootkette aus FSBL / OpenSBI / U-Boot des Vendor-SDK, rootfs mit `mmdebstrap` erstellt; ION auf null lässt von den 64 MB rund 33 MB nutzbar, nach dem Boot sind rund 20 MB belegt, Dropbear startet pro Verbindung (Host-Key nur ed25519), das root-Passwort liegt als SHA-512-Hash vor (das Debian-Standard-yescrypt brauchte auf diesem Board über eine Minute pro Prüfung), USB-C als NCM-Adapter (Platine `192.168.42.1`, unter Windows 10 RNDIS), zram-Swap; der Mainline-Kernel ist für einen CPU-Kern gebaut, Kamera / TPU entfallen, und `DMX_CORE=small` gibt UART2 an ein C906L-DMX512-Programm mit TOPPERS/ASP3 ab (siehe dmx-gateway desselben Autors); fertige `.img.xz` + `SHA256SUMS` (rund 1,2 GB) für v0.1.0 (2026-12-13) und v0.2.0 (2026-12-14), Start auf echter Hardware verifiziert · 0★
- [corcor-org/CorBian](https://github.com/corcor-org/CorBian) — Debian-13-Distribution (Trixie) für den Duo S (SG2000): unter Linux 7.3.10 laufen Linux auf dem C906 und ein RTOS auf dem C906L parallel (CMDQU-Mailbox mit 1000/1000 Roundtrips und 5000/5000 Antworten unter Last, 0 Fehler verifiziert); TPU-Integration im Kernel (`cv181x_tpu`, DMA-BUF/CMA) und ein experimenteller, optional zuschaltbarer XTheadVector-Kernelkanal (VLEN 128, 24/24 Board-Checks, 32/32 Benchmarks); das Userland stammt aus fixierten offiziellen Debian-Snapshots, ergänzt werden nur Duo-S-spezifische Kernel-, Device-Tree-, initramfs-, Boot- und Recovery-Komponenten; GPG-signiertes APT-Repo und reproduzierbare Basispakete sowie `corbian-doctor`, `corbian-update` (Backup vor dem Update, Datei- und Paket-Rollback), `corbian-stock-rollback` und `corbian-boot-config`; v0.3.1 (2027-01-01, Build final-20261231d; die Images booten den experimentellen XTheadVector-Kernel 7.3.10-corevo-xtheadvector-exp 1.0.0~exp2) behebt die Root-Sperre von v0.3.0: der Build verlangt eine Root-Passwortdatei, setzt root / corcor mit erzwungenem Wechsel beim ersten Login (`chage -d 0`) und prüft `etc/shadow`; `corbian-doctor` nutzt `/boot/corbian.env` statt der entfernten armbianEnv.txt (17/17 Board-Prüfungen), `corbian-c906l` 0.1.3 sperrt `/run/corbian-c906l`, `corbian-platform` 0.1.15 installiert `corbian-mailbox-ping` und `corbian-hw-smoke.sh`, AIC8800-Bluetooth ist aktiv (bluez 5.82 + `corbian-bluetooth` 0.1.1); das APT-Repo ist seit 2027-01-01 unter corbian.corcor.org/apt deployed; v0.3.0 (2026-12-31) ist wegen des gesperrten Root-Kontos zurückgezogen, nicht verwenden; v0.2.0-rc2 (2026-12-29, Build final-20261229c) bringt den eMMC-FIP-Fix für den C906L-Heartbeat und `corbian-platform` 0.1.10 (erhält die WiFi-Konfiguration bei Upgrades); das Release liefert das SD-Image `CorBian-DuoS-riscv64-sd.img.xz` (~100 MB), ein eMMC-USB-Bundle (~134 MB) und `SHA256SUMS` · 0★

**RTOS und Bare-Metal**

- [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) — `bsp/cvitek` enthält milkv-duo / duo256m / duos · 12318★
- [lupyuen/nuttx-sg2000](https://github.com/lupyuen/nuttx-sg2000) — NuttX auf dem Duo S · 45★
- [kinsamanka/milkv-zephyros](https://github.com/kinsamanka/milkv-zephyros) — Zephyr auf dem kleinen Kern · 35★
- [saicogn/ThreadX-to-RISC-V64](https://github.com/saicogn/ThreadX-to-RISC-V64) — ThreadX-Portierung · 8★
- [Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK](https://github.com/Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK) — Bare-Metal auf beiden Kernen ohne SDK · 11★
- [zuki/xv6-milkv-duo](https://github.com/zuki/xv6-milkv-duo) — xv6 on Duo · 7★
- [jiegegena/milkv-sg2002-xv6](https://github.com/jiegegena/milkv-sg2002-xv6) — xv6 on SG2002
- [Lam920/xv6-cv1800b](https://github.com/Lam920/xv6-cv1800b) — xv6 on CV1800B
- [Velcaen/Myxv6-milkvduo-riscv](https://github.com/Velcaen/Myxv6-milkvduo-riscv) — xv6-riscv auf das Duo 256M (SG2002 / C906) portiert, mit 15 KB chinesischer Portierungsanleitung (vier Stufen: UART → Interrupts → Dateisystem) und einer Diff-Auswertung · 0★
- [rota1001/milkv-baremetal-toolkit](https://github.com/rota1001/milkv-baremetal-toolkit) — Bare-Metal-Images mit einem Befehl erzeugen · 8★
- [PeterForth/MILKV-FORTH](https://github.com/PeterForth/MILKV-FORTH) — Forth auf dem Duo · 8★
- [xingrz/milkv-duo-zephyr-mailbox-example](https://github.com/xingrz/milkv-duo-zephyr-mailbox-example) — Mailbox-Kommunikation zwischen Zephyr und Linux
- [DivByDiamond/OnyxOS](https://github.com/DivByDiamond/OnyxOS) — monolithischer RISC-V-Kernel in Rust (insgesamt ca. 272 KB inklusive C++-Bootloader und Self-Hosting-C-Compiler); enthält SG2000-Plattformtreiber, Duo S ist als Zielplatine genannt · 0★
- [iceice666/slime_os](https://github.com/iceice666/slime_os) — Rust-`no_std`-Userspace auf upstream seL4; das Ziel `riscv64-sel4-milkv-duo` enthält eine seL4-Konfiguration für cv1800b-duo, ein Skript zum Verpacken der Payload in ein bootfähiges Duo-FIT sowie Startprotokolle vom realen Board im S-Modus, der übrige Nachweis läuft noch überwiegend auf QEMU aarch64 · 3★
- [allegro0132/vibeos](https://github.com/allegro0132/vibeos) — in Rust geschriebener capability-sicherer Kernel mit einem einzigen Adressraum, zu den Zielplatinen gehört das Milk-V Duo (CV1800B): festes Speicherlayout, Sv39, UART0/PLIC, 25-MHz-Zeitbasis, native microSD/DWMAC und DWC2-USB-Host (HID, CDC-ECM), FIT/SD-Images auf Basis des offiziellen Buildroot-SDK; am 2026-08-11 Basisabnahme auf einer echten CV1800B-Platine bestanden (Selbsttest 388 von 388, DHCP über USB-Netzwerkkarte plus acht TCP-Ströme, 11 SSH-Prüfungen); nur Single-Core C906B, C906L und SMP nicht unterstützt, noch keine Images veröffentlicht — in Arbeit, kein nutzbares Release · 1★
- [Czzqq/ziggurat](https://github.com/Czzqq/ziggurat) — ZigguratOS: ein RISC-V-Lernbetriebssystem mit Zig-Kernel und Rust-`no_std`-Userspace; der Duo S ist ein vollwertiges Ziel: `make duos` baut ein S-Mode-Payload für den großen C906-Kern (S-Mode, Sv39, ein Hart, DW APB UART, eingebettetes Initramfs; ersetzt `LOADER_2ND` im FIP auf SDK-FSBL + OpenSBI, ohne U-Boot), `make duos-smallcore` einen Kernel für den C906L im nativen M-Mode ohne MMU (UART-Shell, tmpfs/devfs), wobei der Kernelcode mit dem QEMU-virt-Ziel geteilt wird. Implementiert sind physische Seiten und Heap, fork/exec/wait, Timer-Scheduling, VFS, Geräteregistrierung und einfaches SMP; die Shell beherrscht `<`, `>` und `|` sowie streamingfähiges `wc -c`, und `tools/run_syscheck.py` fährt Syscall-, Uhr- und Persistenz-Regressionen · 2★
- [neri/poe](https://github.com/neri/poe) — POE („POE is Not an Operating System“): ein Frühost-Experiment, das nur im S-Mode läuft, kein Multitasking und minimalen Speicherschutz bietet und bei jeder Exception anhält; die Plattformtabelle führt für Milk-V Duo und Duo 256M Boot, SBI-Seriellkonsole, USB-Tastatur, Timer, Panic-Handler und USB/SD-Blockgerät als implementiert, und SD-Block-I/O wurde auf echter Duo-64M/256M-Hardware geprüft — kompakte Lektüre, wie eine minimale RISC-V-S-Mode-Laufzeit aufgebaut ist · 3★
- [pengzechen/avatar-next](https://github.com/pengzechen/avatar-next) — Avatar OS: ein 64-Bit-freestanding-Kernel für AArch64 / RISC-V 64 / x86_64 mit Linux-Syscall-ABI; zu den Zielplatinen gehört SG2002 (LicheeRV Nano / Milk-V Duo S) — `PLATFORM=sg2002-riscv64` läuft auf echter Hardware, Rootfs auf SD-Karte über sdblk, ein Kern, keine H-Erweiterung. Derselbe Kernel bringt busybox und dynamisches musl-Userland, ext4/FAT, lwIP, eigene RT-Scheduling-Klassen (FIFO/RR 1..99, verschachtelte PI-Ketten, RT-Throttling) und Virtualisierung (RISC-V-H-Erweiterung) unter QEMU mit; die Board-Dokumentation beschreibt serielle Konsole, Karten-Erstellung, Einschalten und erwartete Ausgabe, MIT · 9★
- [riscv-vela-os/vela](https://github.com/riscv-vela-os/vela) — Vela: ein kleines monolithisches RISC-V-Betriebssystem in Zig, aufbauend auf Architektur und Schnittstellen von xv6, für das Duo 64M (CV1800B), das Duo 256M (SG2002, C906 RV64GC, 256 MiB DRAM) und QEMU virt; der Kernel bringt Sv39-Virtualspeicher, Prozess-Scheduling, PLIC/SBI-Timer, ein Journal-Dateisystem, einen kompakten eingebauten TCP/IP-Stack (mit DHCP-Server) und einen Userland-sshd (Passwort-Login, exec- und pty-Sitzungen) mit; auf dem Duo ist USB-Netzwerk standardmäßig CDC-NCM + DHCP (RNDIS optional). v1.0.0 (2026-12-26) war die erste Veröffentlichung, v1.1.0 (2026-12-27) fügt einen SDHCI-PIO-Treiber mit einer 768 MiB großen persistenten microSD-p2-Rootpartition im Duo-64M-Vollkartenimage hinzu, außerdem einen sshd mit 6-Worker-Parallelität (rekey, Portweiterleitung, SFTP, legacy SCP) und eine bash-artige Shell, enthält `vela-top` und `vela-ed` sowie ein `vela-httpd`-Beispiel; die Releases bieten Vollkarten-Images und `boot.sd` für Duo 64M und Duo 256M, und `zig build duo-image` erzeugt weiterhin ein FIT-`boot.sd` für die offizielle Bootkette; MIT; auf echter Duo-64M-Hardware verifiziert, Duo 256M noch nicht · 0★

**Toolchain und Build-Umgebung**

- [aidancrowther/Milk-V-Duo-Docker-Compile](https://github.com/aidancrowther/Milk-V-Duo-Docker-Compile) — Docker-Image mit vorinstallierter Toolchain · 24★
- [ejortega/milkv-host-tools](https://github.com/ejortega/milkv-host-tools) — baut mit crosstool-ng in Docker eine riscv64-musl-Cross-Toolchain aus den SDK-V2-Quellen und stellt fertige Tarballs für amd64 und arm64 in den Releases bereit; fest auf SDK V2 v2.0.0 — nützlich, wenn die vorkompilierten host-tools-Binaries auf neueren Distributionen nicht mehr laufen · 1★
- [Tosainu/docker-milkv-duo-linux](https://github.com/Tosainu/docker-milkv-duo-linux) — Linux im Container bauen
- [boberace/milkv_duo_dc](https://github.com/boberace/milkv_duo_dc) — VS Code Dev Container
- [kitnerboy/milkv-duo-buildroot](https://github.com/kitnerboy/milkv-duo-buildroot) — Buildroot-BSP nach Mainline-Vorbild
- [jorgencorrea/milkv-duos-v2](https://github.com/jorgencorrea/milkv-duos-v2) — holt die Arduino-Unterstützung in SDK V2 zurück: was der `arduino`-Zweig von V1 hatte und V2 fehlte — `cvitek_remoteproc`-Treiber, reservierter Speicherbereich mit `c906l_rproc`-Device-Tree-Knoten und der `burnd`-Daemon — liegt als drei Patches für `git am` vor, geprüft auf einem echten Duo S (SSH, serielle Konsole, Sketch-Upload); pinpong ist noch in Arbeit · 0★
- [prejudicing/triton2tpu](https://github.com/prejudicing/triton2tpu) — Triton2TPU (v0.2.0rc1): ein C++/MLIR-Compiler von unterstützten statischen Triton-Programmen zu Deployment-Paketen für CV181X / Duo S. Das Python-Frontend exportiert echtes TTIR, Aufrufverträge und eingefrorene Gewichte, C++/MLIR analysiert SSA, Speicherindizes, Masken, Schleifen und Reduktionen und erzeugt Top IR, danach liefert das offizielle TPU-MLIR-Backend ein BF16-`.cvimodel` — ohne ONNX-Import. Ein angepasstes Triton-ResNet18 ist auf Hardware verifiziert; am 2026-12-05 stimmten bei 1000 Realbildern offizieller ONNX- und eigener Pfad mit Top-1 57,4 % und 99,8 % Vorhersageübereinstimmung überein, inklusive TTIR/Top/TPU/Backend-IR und Build-Logs · 0★
- [Muhammad-Yunus/DuoS_Vision_Studio](https://github.com/Muhammad-Yunus/DuoS_Vision_Studio) — visuelle Embedded-IDE für den Duo S: auf einer React-Flow-Zeichenfläche entstehen heterogene Pipelines OV5647 → VI → ISP → VPSS → TPU/NMS → OSD → VENC → RTSP → Mailbox/IPC sowie FreeRTOS/8051, mit Live-DRC (Bus-Kompatibilität, Domänentrennung Big Core / Little Core / 8051, J3/J4-Pinmux-Konflikte, 256-MB-ION-Budget), Code-Generierung für alle Kerne (`main.c`, `CMakeLists.txt`, `pinmux_setup.sh`, `freertos_app.c`, `mcu8051_main.c`, manuelle Änderungen in Monaco bleiben erhalten), TPU-Modellverwaltung (Upload von `.cvimodel`/`.onnx`/`.pt` und TPU-MLIR-Konvertierungsskripte), Web-Serial-UART-Terminal, RTSP-Prüfung und SSH/SCP-Deployment; Host ist Linux oder Windows + WSL 2 · 1★

**Treiber und Peripherie**

- [hexdump0815/linux-cvitek-cv18xx-kernel](https://github.com/hexdump0815/linux-cvitek-cv18xx-kernel) — Kernel-Baum der Community (Kernelquelle mehrerer Images)
- [leafpmpmp/sg200x-camera-dkms](https://github.com/leafpmpmp/sg200x-camera-dkms) — DKMS-Paket der Mainline-Kameratreiber für SG200x (`cv1800-csi2`, `cv1800-vi`); Armbian baut sie in den Kernel ein. Auf dem Duo S mit Linux 7.2 auf beiden Kernen getestet: Camera Module 3 / v1 an J2, Milk-V CAM-GC2083 an J1 (nur riscv64) · 0★
- [ret7020/CVI_HW_OpenCV](https://github.com/ret7020/CVI_HW_OpenCV) — OpenCV-Portierung mit NPU-Beschleunigung · 7★
- [pavelanni/gpiod-milkvduo](https://github.com/pavelanni/gpiod-milkvduo) — Verwendung von libgpiod · 3★
- [Satharus/I2C-WiringX-Milk-V](https://github.com/Satharus/I2C-WiringX-Milk-V) — I²C über wiringX · 2★
- [KuLvo/milk-v_duo_oled_driver](https://github.com/KuLvo/milk-v_duo_oled_driver) — Treiber für 0,96-Zoll-OLED · 3★
- [queenkjuul/aic8800-milkv-duos](https://github.com/queenkjuul/aic8800-milkv-duos) — Anpassung für AIC8800 WiFi+BT
- [GrootLiu/milkv-duo-rtl8723du](https://github.com/GrootLiu/milkv-duo-rtl8723du) — RTL8723DU-WiFi-Portierung
- [harshareddy1611/milkv-duo-s-baremetal-drivers](https://github.com/harshareddy1611/milkv-duo-s-baremetal-drivers) — Bare-Metal GPIO/UART für das Duo S
- [wanghengZzz/Milkv-Duo-FreeRTOS-DMA](https://github.com/wanghengZzz/Milkv-Duo-FreeRTOS-DMA) — FreeRTOS-DMA-HAL
- [qtopie/mt7603u](https://github.com/qtopie/mt7603u) — mac80211-Treiber für den MediaTek MT7603U (USB 802.11n 2T2R), C-Gerüst plus Logik in `no_std` Rust; auf dem Duo S (SG2000, Linux 5.10.4 musl) geprüft: USB-Enumeration, Firmware-Laden, Scan und RSSI, AP-Modus, Monitor-Modus; das README beschreibt die Cross-Kompilierung gegen den Kernelbaum des Duo-SDK · 4★
- [open-ep/PIXPAPER-213-M](https://github.com/open-ep/PIXPAPER-213-M) — monochromes (4 Graustufen) E-Paper-Modul mit 2,13 Zoll, SPI-Schnittstelle und Teilaktualisierung, GPL-3.0; das Repository enthält eine Anleitung zu Verdrahtung und Treiber für das Duo 256M sowie Hinweise für Pico-, Zephyr- und Arduino-Platinen · 2★

**Projekte aus der Praxis**
- [tidesense](https://github.com/HumpbackLab/tidesense) — Stereo-Visual-Inertial-Odometrie auf SG2002 (eigene Platine, kein Duo 256M): zwei OV9281 mit Global Shutter plus SC7U22-IMU, SchurVINS mit 20 Hz visueller Korrektur / 200 Hz Prädiktion, dazu OpenVINS-Vergleich, Kalibrierung und Dataset-Werkzeuge; das VIO läuft auf dem Cortex-A53 und bootet ausschließlich von SD. Die Hardware ist unter CC BY-NC-SA 4.0 offen (Link im README des Repositories) · 142★

- [pavelanni/milkv-duo-experiments](https://github.com/pavelanni/milkv-duo-experiments) — Sammlung von Experimenten in Go · 27★
- [driver1998/DiscEmu](https://github.com/driver1998/DiscEmu) — CD-ROM-Emulator mit dem Duo · 11★
- [0x1iii1ii/Pwn-V-Duo](https://github.com/0x1iii1ii/Pwn-V-Duo) — Portierung des PPPwn-Exploits · 6★
- [aceraoc/MilkV-Duo_TPU](https://github.com/aceraoc/MilkV-Duo_TPU) — Beispiele für TPU-Inferenz · 8★
- [xmdjy/milkv-car](https://github.com/xmdjy/milkv-car) — intelligentes Fahrzeug auf Basis des Duo
- [Arielfoever/milkv-duo-yolo11](https://github.com/Arielfoever/milkv-duo-yolo11) — YOLO11-Deployment
- [Basicname/SG200x_GC2083_Yolov8_11](https://github.com/Basicname/SG200x_GC2083_Yolov8_11) — YOLOv8/11 + GC2083 in einer einzigen Datei
- [chius-cc/globi-v](https://github.com/chius-cc/globi-v) — Sehassistenz-System für das Duo S
- [f3jry/milkv-duo-xmrsigner](https://github.com/f3jry/milkv-duo-xmrsigner) — Monero-Cold-Wallet auf das Duo portiert
- [sdwood68/MilkV_Duo_S_Camera](https://github.com/sdwood68/MilkV_Duo_S_Camera) — Kameraknoten für Frigate / Home Assistant
- [ar90n/ptp-server-milkv-duos](https://github.com/ar90n/ptp-server-milkv-duos) — PTP-Master-Clock-Server
- [avalitan/MilkV-Duo-S-NTP-UPS-Server](https://github.com/avalitan/MilkV-Duo-S-NTP-UPS-Server) — NTP- und NUT-UPS-Überwachung
- [vojinvukcevic/boot-time-optimization-milkv](https://github.com/vojinvukcevic/boot-time-optimization-milkv) — vollständige Dokumentation: Kaltstart von 14,1 s auf 3,2 s verkürzt
- [manio/milkv-duos-hwcodec-test](https://github.com/manio/milkv-duos-hwcodec-test) — der kleinste Hardwareselbsttest für den H.264-Codec auf dem Duo S: ruft libsys / libvenc / libvdec aus cvi_mpi direkt auf, überspringt VI/VPSS/VO, kodiert synthetische Frames und dekodiert sie zum PSNR-Vergleich zurück (standardmäßig 1280×720, 60 Frames), gemessen auf einem Buildroot-Image (Kernel 5.10.4) · 0★
- [Tom-game-project/MilkV-DuoS-rust-tpu-example](https://github.com/Tom-game-project/MilkV-DuoS-rust-tpu-example) — TPU-Matrixmultiplikation aus Rust auf der Duo S: Das Makefile holt host-tools, tpu-sdk-sg200x und tpu-mlir, kompiliert ONNX zu .cvimodel, cross-kompiliert Rust für riscv64 musl und überträgt per scp · 0★
- [lukaszsobala/duos-camera](https://github.com/lukaszsobala/duos-camera) — ausführlicher Bericht zum CAM-GC2083 am Duo S: 1080p mit 29.7 fps an J1, die Treiber sind in Armbian main übernommen (PR #10936), H.265 läuft noch · 0★
- [leafpmpmp/duos-detect](https://github.com/leafpmpmp/duos-detect) — YOLO11-Personenerkennung auf dem Duo S mit Camera Module 3: 60 fps, 35 ms von Bild bis Ergebnis, JSON-API / SSE / MJPEG-Vorschau, Debian-Pakete und systemd-Dienst · 0★
- [wsdmzz/SG2000-Hand-Gesture-Recognition](https://github.com/wsdmzz/SG2000-Hand-Gesture-Recognition) — ein vollständiger Erfahrungsbericht zur Gestenerkennung auf dem Duo S (SG2000, 512 MB): GC2083-Aufnahme → Handerkennung → 21 Keypoints → Gestenklassifikation → MJPEG/RTSP-Streaming, inklusive des offiziellen Keypoint-Wegs im TDL SDK und der ONNX→cvimodel-Konvertierung für ein selbst trainiertes YOLOv8-pose-Modell; die Stolperfallen-Liste enthält zwei harte Befunde — `convertPixelFormat` aus dem TDL akzeptiert nur INT8/UINT8 (eigene FP32-Modelle brauchen das rohe cviruntime), und `CONFIG_PWM_CVITEK` teilt sich `clk_fpll` mit der TPU, sodass aktives PWM die Keypoint-Inferenz zusammenbrechen lässt (Kernel ohne PWM booten); mit Validierungslog #0-#128, funktionierendem `boot.sd`-Baseline und SSH-Einzeilern, MIT · 0★
- [cybersyn-stm/milkv-duo-256-yolov5_s-gesture](https://github.com/cybersyn-stm/milkv-duo-256-yolov5_s-gesture) — vollständige Pipeline zur Erkennung von fünf Gesten (one/two/three/four/five) auf dem Duo 256M / Duo S (SG200x, CV181x-TPU): selbst erstellter Datensatz mit 1645 Trainings- und 554 Validierungsbildern (leere Hintergründe als Negativproben gegen Fehlalarme), YOLOv5s als ONNX mit 9 Ausgaben exportiert und mit TPU-MLIR v1.28.1 INT8-symmetrisch quantisiert — bei der Konvertierung müssen die Ausgaben per `--output_names` zu `[obj,cls,bbox]` umsortiert werden, sonst funktioniert das ältere `CVI_TDL_Detection` nicht; zwei C-Programme für die Platine (Stapelverarbeitung einzelner Bilder und Live-Kamera GC2083), gemessen 73,8 ms/Bild (13,6 fps inklusive Dekodierung und NMS), Top-1 100 % und keine Hintergrund-Fehlalarme bei 200 Validierungsbildern (Obergrenze derselben Verteilung), inklusive TDL-SDK-Handbücher, Konfusionsmatrix und Ein-Klick-Auswerteskript · 0★
- [ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S](https://github.com/ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S) — natives ROS 2 Humble auf einer Crazyflie-2.1-Nano-Drohne über ein eigenes Deck (BT-MV Duo 01 Deck) mit Duo Module 01 (SG2000): Der Crazyflie liefert die Lage mit 100 Hz über UART2, eine rclpy-Bridge auf dem einzelnen C906-Kern publiziert `/joint_states` per DDS mit gemessenen 35–45 Hz (510 mW für die ganze Platine), RViz2 auf dem Remote-PC zeigt die Orientierung live; dasselbe Image läuft auch auf einer eigenständigen Duo S, inklusive Schaltplan / Layout / BOM, Anleitung zum Nachbau von Grund auf und fertigem Image auf Zenodo · 1★
- [brolando1/auto-uav-milkv](https://github.com/brolando1/auto-uav-milkv) — komplettes Setup für autonomen Torflug mit einer Crazyflie 2.x (AI-deck + ToF deck): Inferenz, Flugregelung, Crash-Erkennung und Nachtraining laufen vollständig auf dem Duo S, der PC übernimmt nur die Crazyradio-Brücke, die Anzeige und die Tastenweitergabe. JPEG vom GAP8 und ToF-Frames vom STM32 erreichen den Duo S über das WiFi des AI-deck (die Platine ist der einzige Client), die Regelschleife läuft mit 33 Hz inklusive Hindernisvermeidung; nach einem Crash werden die letzten 90 Frames des Ringpuffers als Datensatz gesichert, der Klassifikator nachtrainiert und die neuen Gewichte im Betrieb getauscht, wobei die Inferenz während des Trainings auf etwa 1 Hz fällt. Abreißender Datenstrom, ausbleibende Tasten und ein toter PC haben jeweils eigene Failsafes (Schweben nach 0,3–1 s, Landen nach 2–3 s, der Watchdog der Crazyflie selbst stoppt die Motoren in rund 500 ms). Auf der Platine läuft scpcoms Debian-13-riscv64-Image (Vendor-Kernel 5.10); torch / onnxruntime kommen nur über apt, da es keine pip-Wheels für riscv64 gibt · 0★
- [aa-proxy/aa-proxy-rs](https://github.com/aa-proxy/aa-proxy-rs) — kabelgebundener und drahtloser Android-Auto-Proxy in Rust, die Liste der unterstützten Platinen enthält das Milk-V Duo S: auf dem Duo S wird der Hardware-H.264-Codec des Herstellers über `cvi_mpi` genutzt (`overlay_hw_accel = "cvi"`, benötigt die Module `cvi_vc_driver` und die Firmware unter `/usr/share/fw_vcodec`), die im Buildroot-Image bereits enthalten sind; ohne Hardware fällt er auf Software-Encoding zurück · 525★
- [Laikulo/milkv-ups](https://github.com/Laikulo/milkv-ups) — externer Buildroot-Baum, der ein Image mit NUT für das Duo (CV1800B, Start von SD-Karte) baut und UPS-Überwachung in ein Minimalsystem bringt: buildroot 2025.02 LTS plus containerisierte Build-Umgebung (ccache, eigenes dl-Verzeichnis, UID-Mapping), Konfigurationsschnipsel werden über `confload` zusammengeführt · 1★
- [vooon/odin-os](https://github.com/vooon/odin-os) – externer Buildroot-Baum für den Odin-Flugcontroller: baut Boot-Kette, Kernel, Root-Dateisystem und USB-A/B-Update-System für CV1800B-/SG2002-Boards; läuft derzeit auf dem Milk-V Duo (CV1800B) mit eigener Boot-Kette, aktualisiert sich über USB, der Pfad von Kamera zu Encoder funktioniert, die Firmware des kleinen Kerns ist noch nicht gestartet · 0★
- [hitsan/duo-lab](https://github.com/hitsan/duo-lab) – zwei Experimente auf dem Duo (CV1800B, 64 MB): `vcamera` macht das Board zu einer USB-UVC-Kamera (in das Mikrofon sprechen, der gezeichnete Mund bewegt sich), `sobel` verteilt die Bildkantenerkennung auf Linux-Kern und RTOS-Kern; gebaut mit der duo-examples-Toolchain · 0★
- [xuyifeng77/dianzi-shixun-digital-twin](https://github.com/xuyifeng77/dianzi-shixun-digital-twin) – ein Kursprojekt aus der Elektronikausbildung, „Vier-Augen-Edge“: zwei Duo 256M (SG2002, 256 MB, auf vier erweiterbar) dienen als Edge-Vision-Knoten, ein Arduino UNO als Hard-Realtime-Schicht; verglichen werden zwei Architekturen – Inferenz am Rand oder im Zentrum. Auf der Duo-Seite läuft TDL-Gesichtserkennung (`scrfd_768_432_int8_1x.cvimodel`), das Brückenskript `duo_bridge` v1.5.2 schickt die Ergebnisse per HTTP nach einem JSON-Schema an ein PC-Dashboard, samt 29 Offline-Unit-Tests und einer Evidenzbibliothek · 0★
- [Lam920/ghibi_music_player](https://github.com/Lam920/ghibi_music_player) — eine Ghibli-Musikbox auf dem Duo (CV1800B): GIFs auf einem 1,56-Zoll-240×320-ST7789-SPI-Panel, Ton über einen PCM5102-(I2S-)DAC, Zeit von einer DS3231-(I2C-)RTC; drei Daemons hängen an einem Event-Bus über Unix-Domain-Sockets — `event_bus` ist ein epoll-Pub/Sub-Broker, `display_manager` schreibt vorab konvertierte `.bin`-Frames direkt nach `/dev/fb0` (umschaltbar auf Uhr/Kalender), `music_player` folgt GIF-Wechseln über TinyALSA und regelt die Lautstärke über den ADC-Gain des CV1800B; dazu ein GIF→`.bin`-Konverter und Notizen zu Kernel-Patches für ST7789-Framebuffer und DS3231 · 0★
- [RetroCoreLabs/nd100x](https://github.com/RetroCoreLabs/nd100x) — ein in C geschriebener Emulator des Norsk-Data-ND-100-Minicomputers mit vollem Terminal, Debugger und SINTRAN-OS-Inspektionswerkzeugen; in den Releases liegt `nd100x-linux-riscv64.tar.gz` für RISC-V 64 musl, mit Milk-Vs `host-tools` cross-kompiliert und unter `qemu-user-static` rauchgetestet, ausgelegt auf den Duo (CV1800B / C906); im RISC-V-Build bleibt die ND-500-Zweit-CPU standardmäßig aus, weil die Platine für beide zu klein ist · 2★
- [Shmeeeh/CS4250-Project](https://github.com/Shmeeeh/CS4250-Project) — ein Kursprojekt, ein „Mini-Arcade-Automat": ursprünglich sollte alles auf dem Duo S laufen; da die Platine kein HDMI hat und hochauflösende Anzeige plus Emulation zu schwer wiegen, wurde der Duo S zur Encoder-Platine für den Controller — der Arduino-Kern (`remoteproc0`) pollt die zehn Arcade-Eingänge am J3-Header (`INPUT_PULLUP`, 5 ms Entprellung) und sendet bei jeder Zustandsänderung ein 3-Byte-Paket `[0xAA, High, Low]` über `UART1_TX` (Pin 18) an einen Raspberry Pi 3, wo eine Python-`uinput`-Brücke daraus ein virtuelles Gamepad macht; später ließ sich auch der Linux-Kern des Duo S dazu bringen, über USB-C ein USB-Gamepad zu emulieren — reaktionsschneller, und dieser Weg wurde gewählt · 0★
- [lspecian/milkv-duo-experimentations](https://github.com/lspecian/milkv-duo-experimentations) — Praxisprotokoll und Experimente am Duo (CV1800B, 64 MB) von der leeren SD-Karte bis SSH: das nur mit der Rust-Standardbibliothek geschriebene Prometheus-Metrik-Dashboard `duo-metrics` (CPU-Temperatur, Speicher, top, Raumsensor, FreeRTOS, auf `:8080`), das Mailbox-Werkzeug `duo-mbox` zwischen Linux und FreeRTOS-Kern, RVV-0.7.1-Vektortests in `duo-vector` sowie ein Bandlaufwerk-Emulator, bei dem eine microSD an SPI das Band ist — der FreeRTOS-Kern fungiert als Laufwerk, ein Rust-Host unter Linux als virtuelle Bandbibliothek (SIMH-`.tap`-Format, Oberflächen für Terminal und Browser); alle Rust-Werkzeuge lassen sich mit `cargo build --release` für `riscv64gc-unknown-linux-musl` übersetzen; `fip/` enthält FreeRTOS-Patches für das SDK, die in Reihenfolge mit `git am` angewandt werden (der Hersteller-`fip.bin` liegt nicht bei, er muss aus dem öffentlichen SDK v1.1.4 neu gebaut werden); Code MIT · 0★
- [TechnoTUT/dmx-gateway](https://github.com/TechnoTUT/dmx-gateway) — Art-Net-→-DMX512-Gateway-Prototyp für den Duo (CV1800B, 64 MB): `artnet2dmx` nimmt Art-Net auf UDP 6454 an und treibt über UART2 (`/dev/ttyS2`) und einen LTC485CN8-RS-485-Transceiver eine DMX512-Leitung; die 7 Tests auf Pseudoterminals in `make test` laufen durch, das Programm wurde für riscv64 übersetzt und auf einem Duo gestartet, einschließlich der Fehlerpfade; Verdrahtung und BOM sind nach Datenblättern entworfen, aber nicht aufgebaut oder geprüft, und UART2-Pinmux sowie reales DMX-Timing sind ungemessen (der UART-Takt des Duo trifft keine exakten 250000 Baud, siehe `docs/design.md`) — Entwurf plus lauffähige Software, kein fertiges Produkt; MIT · 0★
- [weilinfox/a7r5-milkv-duo-bridge](https://github.com/weilinfox/a7r5-milkv-duo-bridge) — Kit zum Offline-Booten und schreibgeschützten Sichern einer Sony A7R V mit einem Duo (CV1800B / Duo 256M): Die 40-polige Stiftleiste speist über eine 1,8-V-Pegelisolierung den 15-poligen Multi-Seriellport der Kamera für die BootROM-Serien-RAM-Injektion, der USB-Host verbindet sich mit dem seitlichen USB-Typ-C der Kamera (per Build wieder auf USB 2.0 der vorderen Multi-Reihe umstellbar) für Fastboot mit 480 Mbit/s; der Autostart ist standardmäßig schreibgeschützt, nach der Übertragung wird der Seitencache verworfen, kalt neu gelesen und SHA-256 + SHA-512 doppelt geprüft, dazu `SHA256SUMS.txt` / `SHA512SUMS.txt`, und die blaue LED blinkt Statuscodes. Vier Teile: `uart-boot` (Linux-Kern + exaktes Timing des C906-Kerns), `usb-fastboot` (Host-Werkzeug in reinem C), `camera-payload` (AArch64-Bare-Metal-Payload `fastboot.bin`, rund 24,8 KiB) und `system` (Buildroot-Autostart und Ein-Zeilen-SSH-Deployment), dazu 4.338 Host-Unit-Asserts; der 32-Bit-BootROM-Entsperrcode ist nicht enthalten und muss aus dem Upstream-Repo eingetragen werden; Host-Seite MIT, Payload GPL-2.0-only · 0★
- [chuckyemsys/duos-eldercare-ai](https://github.com/chuckyemsys/duos-eldercare-ai) — Einschlafradio und Gemini-Sprachbegleiter für Senioren auf dem Duo S (Thailändisch / Englisch): Unter Debian 13 laufen eine Flask-Weboberfläche auf :8080 und ein systemd-Dienst, Offline-MP3s oder YouTube-Ton werden über Bluetooth A2DP mit PulseAudio 17 abgespielt, dazu ein Einschlaf-Timer von 30 Minuten bis 6 Stunden mit Ausblenden; das README dokumentiert vier auf echter Hardware geprüfte Fallen samt Lösung — PipeWire aus Debian 13 sendet auf dem C906 RVV-1.0-Befehle und stirbt mit SIGILL (Umstieg auf PulseAudio), AIC8800-Debuglogs fluten den seriellen Port und halten den SBC-Bitpool bei 2 fest (nach dem Stummschalten wieder 53), journald frisst 30 % des RAM (auf etwa 9 MB gedrückt), das eingebaute Mikrofon liefert über HFP 0 Bytes (USB-Mikrofon verwenden); MIT · 0★

**Hardware und Gehäuse**

- [iyegoroff/milkv-duo-s-case](https://github.com/iyegoroff/milkv-duo-s-case) — parametrisches 3D-Druck-Gehäuse für das Duo S · 12★
- [pauleffect90/MilkVDuoKicad](https://github.com/pauleffect90/MilkVDuoKicad) — KiCad-Symbole und -Footprints · 4★
- [Tosainu/milkv-duo-iob](https://github.com/Tosainu/milkv-duo-iob) — Designdateien für das IO-Erweiterungsboard
- [ambraglow/milkv-pi-template](https://github.com/ambraglow/milkv-pi-template) — KiCad-Vorlage für eine Platine im Raspberry-Pi-Zero-HAT-Format am Milk-V Duo: Duo-Symbole und -Footprints (`MilkV_Duo.kicad_sym` / `MilkV_Duo.pretty`) plus ein Trägerplattenprojekt, das auf die Montagelöcher des Pi Zero v1.3 HAT abgestimmt ist · 0★

---

## 11. Gitee-Projekte und chinesischsprachige Anleitungen

**Gitee (21 Stück)**

- [tinylab/milkv-buildroot](https://gitee.com/tinylab/milkv-buildroot) — Buildroot-Buildprojekt für die Images der TinyLab-Community
- [tinylab/duo-buildroot-sdk](https://gitee.com/tinylab/duo-buildroot-sdk) — in China gehosteter Mirror des offiziellen V1 SDK
- [tinylab/duo-examples](https://gitee.com/tinylab/duo-examples) — in China gehosteter Mirror der offiziellen Beispiele
- [tinylab/i2c-lsm6dsr](https://gitee.com/tinylab/i2c-lsm6dsr) — I²C-Beispiel für den LSM6DSR-Sensor
- [weilinfox/pinpong-milkv-duo-doc](https://gitee.com/weilinfox/pinpong-milkv-duo-doc) — pinpong auf dem Duo ausführen · 3★
- [lan-ruixin/duo-buildroot-sdk](https://gitee.com/lan-ruixin/duo-buildroot-sdk) — persönlich gepflegter V1-Zweig mit ergänzter chinesischer Build-Anleitung
- [lan-ruixin/milkv-duo-rtl8723du](https://gitee.com/lan-ruixin/milkv-duo-rtl8723du) — Anpassung für RTL8723DU WiFi/Bluetooth
- [qhw136/milkv_duo_sdk](https://gitee.com/qhw136/milkv_duo_sdk) — erweitertes SDK mit LCD/Touch/WiFi/Bluetooth
- [zhidao101/Milkv_duo_Ubuntu_image](https://gitee.com/zhidao101/Milkv_duo_Ubuntu_image) — Ubuntu-22.04-Images für 256M und 512MB
- [tiberium/duosdk2yocto](https://gitee.com/tiberium/duosdk2yocto) — das SDK in einen Yocto-Build umwandeln
- [tiberium/meta-milkv-duo-sdk](https://gitee.com/tiberium/meta-milkv-duo-sdk) — zugehöriger Meta-Layer
- [fixxer2020/duo-multimedia-examples](https://gitee.com/fixxer2020/duo-multimedia-examples) — Mirror der Multimedia-Beispiele
- [dongshan-community/DongShanPiExtboard](https://gitee.com/dongshan-community/DongShanPiExtboard) — mini-ITX-Erweiterungsboard für das Duo 256M
- [linux-proj/Milkv-duo_Cross_Compile_software](https://gitee.com/linux-proj/Milkv-duo_Cross_Compile_software) — vorkompilierte Cross-Compile-Abhängigkeitspakete
- [atari/opencv-mobile](https://gitee.com/atari/opencv-mobile) — synchronisierter Stand von opencv-mobile (riscv64-musl, Hardware-JPG-Dekodierung, MIPI CSI) · 5★
- [unicornx/riscv-operating-system-mooc](https://gitee.com/unicornx/riscv-operating-system-mooc) — Kurs-Code des RVOS (bereits auf das Duo portiert) · 541★
- [openeuler/UniProton](https://gitee.com/openeuler/UniProton) — enthält `demos/milkv-duo` mit Beispielen für großen und kleinen Kern · 73★ (das Repository ist inzwischen zu AtomGit umgezogen)
- [k0059/duo-buildroot-sdk-v2](https://gitee.com/k0059/duo-buildroot-sdk-v2) — sg200x-evb-Zweig von SDK V2
- [xju_kjc/duo-buildroot-sdk](https://gitee.com/xju_kjc/duo-buildroot-sdk) — vollständiger Mirror des V1 SDK (README auf Chinesisch/Japanisch/Englisch)
- [jinghang/hos](https://gitee.com/jinghang/hos) — HOS: ein minimales Bare-Metal-System für das Duo 256M (SG2002), das FSBL/OpenSBI/U-Boot aus dem SDK wiederverwendet; U-Boot lädt per FIT einen S-Mode-Kernel nach `0x80200000`, der `Hello Hos` auf der UART ausgibt. Enthalten sind ein ST7789V-Treiber (240×320, SPI2, Polling) und eine 16×32-Bitmap-Schrift; die Doku beschreibt JTAG-Debugging (GP0~GP3 auf 4-wire JTAG umgeschaltet, mit CKLink + T-Head DebugServer) und das Aktualisieren von `boot.sd` per U-Boot `fatload`; die Toolchain ist ein abgespecktes [host-tools](https://gitee.com/jinghang/host-tools)
- [adrian-tobar/duos-buildroot-arm](https://gitee.com/adrian-tobar/duos-buildroot-arm) — SDK-V2-Zweig `ap_img` für das Duo S: entfernt Multimedia-/Bluetooth-Module und überflüssige Benutzerwerkzeuge, um das Image zu verkleinern, konfiguriert IPv6 und udhcpc, ergänzt hostapd/dnsmasq-Konfigurationen und ein `S99zz-ap-network`-Init-Skript und erzeugt so direkt ein Wi-Fi-AP-Image; laut Repository ist der Build auf ARM-Plattformen möglich

**Chinesischsprachige Anleitungen und Artikel (23 Stück)**

- 博客园 [milkv-duo 启动流程分析：手动构建 fip.bin [1/2]](https://www.cnblogs.com/maomaotou-thu/p/17765721.html) · [2/2](https://www.cnblogs.com/maomaotou-thu/p/17766024.html) · [手动构建 boot.sd](https://www.cnblogs.com/maomaotou-thu/p/17767315.html) — Pflichtlektüre, wenn Sie die Boot-Kette verstehen wollen
- 博客园 [Milk-V Duo S 使用报告](https://www.cnblogs.com/BiaoZyx/p/18956632) — vom Auspacken bis zum Test der Peripherie, inklusive Stolperfallen
- 博客园 [大作业：milkv-duo 小车设计工作日志](https://www.cnblogs.com/Cybersites/p/18859275)
- 博客园 [小核引导 RTOS —— RISC-V C906](https://www.cnblogs.com/gaoyang3513/articles/18854508)
- 博客园 [集成构建流程之根文件系统 Buildroot](https://www.cnblogs.com/gaoyang3513/p/18854502) · [网络升级固件](https://www.cnblogs.com/gaoyang3513/p/18854509) · [以太网使用与配置](https://www.cnblogs.com/gaoyang3513/p/18854518) · [Docker 开发环境搭建](https://www.cnblogs.com/gaoyang3513/p/18854511)
- 博客园 [milkv duo 256M 使用 Debian 系统](https://www.cnblogs.com/GrootStudy/p/18225934)
- 博客园 [milkV-duo 的 Linux 开发环境搭建](https://www.cnblogs.com/yzh0526/p/18098794)
- 博客园 [milk-v duo 开机引导进入 rust 程序](https://www.cnblogs.com/longxiangam/p/19640491)
- 掘金 [milkv-duo 开发环境搭建 & 烧录](https://juejin.cn/post/7269416466314821668) · [打包 SDK 时遇到的问题及解决](https://juejin.cn/post/7269417409370505235) · [小奶板点灯 & sensor bring up](https://juejin.cn/post/7269644295588659261) · [image burn](https://juejin.cn/post/7269424598260334648) · [milkv 256duo 初品](https://juejin.cn/post/7355829021311238182) · [Duo S als WLAN-Access-Point nutzen](https://juejin.cn/post/7712110170349027391)
- Bilibili-Kolumnen [Milk-v Duo：35 块带 TPU 1GHz 的 Linux 开发板](https://www.bilibili.com/read/cv24253633) · [Linux 与 RTOS 双核开发实践](https://www.bilibili.com/read/cv27449966) · [Duo S 部署 PicoClaw 完整教程](https://www.bilibili.com/read/cv46804507) · [Ubuntu 20.04 详细编译环境搭建指南](https://www.bilibili.com/read/cv24743710)

> **CSDN und Zhihu fehlen noch**: Beide Seiten antworten in diesem Netz mit 521 / 403 (auch der direkte Aufruf im Browser wird blockiert) und bestehen die Prüfung „Seite existiert tatsächlich“ daher nicht; ungeprüfte Links werden deshalb nicht aufgenommen. Auch die RT-Thread-Q&A-Community `club.rt-thread.org` wird von einer WAF blockiert. Ergänzung folgt, sobald die Seiten direkt erreichbar sind.

---

## 12. Wie dieser Index gepflegt wird

- Täglich um 14:00 Uhr läuft automatisch ein inkrementeller Scan des gesamten Netzes (offizielle Releases, neue Seiten der Dokumentation, neue Videos, neue Repositories); bei Änderungen wird ein Update eingereicht
- Aufgenommen werden nur Links, die sich **öffnen lassen**; bei jeder Aktualisierung läuft eine vollständige Linkprüfung, tote Links werden entfernt oder durch neue Adressen ersetzt
- Bei Videos muss das Duo tatsächlich verwendet worden sein; bei Projekten muss das Repository diese Boards wirklich unterstützen (nicht nur nebenbei erwähnen)
- Die Aufnahme ist keine Empfehlung. Sicherheit, Lizenz und Wartungsstand von Images und Projekten Dritter sind selbst zu beurteilen
- Fehlende Ressourcen gern als Issue oder PR melden; beim PR bitte in die vorhandene Gliederung einsortieren und das passende Board angeben (Duo / Duo 256M / Duo S)

[Zurück zum Sprachindex](README.md)
