# Сводный указатель ресурсов семейства Milk-V Duo (Duo · Duo 256M · Duo S)

Всё, что удалось найти по семейству Milk-V Duo, собрано на этой странице: официальная документация и даташиты, образы для прямой загрузки, SDK и инструментальные цепочки, открытые проекты на GitHub и Gitee, а также видео на Bilibili и YouTube, в которых эти платы действительно используются.

Страница не копирует и не зеркалирует прошивки и документы: указаны только источники и сопровождающие. **Образы и проекты сообщества не тестировались и не одобрялись Milk-V**, поэтому перед прошивкой самостоятельно сверяйте модель платы, SoC, объём памяти, носитель и примечания к выпуску.

> **Сначала определите, какая плата у вас в руках.** Три поколения — это не одно и то же: в Duo используется CV1800B (64 МБ памяти), в Duo 256M — SG2002 (256 МБ и дополнительное ядро Cortex-A53), в Duo S — SG2000 (512 МБ, опционально Wi-Fi 6 / BT5 и опционально eMMC). **Оригинальный Duo официально помечен как снятый с производства (EOL)**, поэтому новые проекты лучше сразу строить на 256M или Duo S.

---

## 1. Платы и варианты

| Модель | SoC | Память | Накопитель | Беспроводная связь | Ethernet | TPU | Статус |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Duo** | CVITEK CV1800B | 64 MB | microSD или SD NAND на плате | нет | 100M (PHY) | 0.5 TOPS@INT8 | снят с производства, EOL |
| **Duo 256M** | SG2002 | 256 MB | microSD или SD NAND на плате | нет | 100M (PHY) | 1.0 TOPS@INT8 | в продаже |
| **Duo S** | SG2000 | 512 MB | microSD + место под eMMC на плате | **опционально** Wi-Fi 6 / BT5 | 100M (RJ45, поддержка PoE HAT) | 0.5 TOPS@INT8 | в продаже |
| **Duo Module 01** (ядро + отладочная плата) | SG2000 | 512 MB | 8 GB eMMC на плате | Wi-Fi 6 / BT5.4 на плате | 2× 100M | 0.5 TOPS@INT8 | в продаже |

**Четыре комбинации Duo S**: с припаянным eMMC или без него × с припаянным модулем Wi-Fi или без него — всего четыре SKU. При покупке уточняйте, какой именно вариант указан на странице товара.

Образы **различаются только по носителю загрузки** (`-sd` / `-emmc`) и не различаются по наличию Wi-Fi: среди семи файлов официального релиза v2.0.2 нет ни одного образа со словом wifi в имени (см. таблицу ниже). Отсюда следует:

- Платы Duo S с Wi-Fi и без него прошиваются одним и тем же образом: беспроводная связь работает только при наличии припаянного модуля на плате
- Плату с eMMC можно прошить образом `-sd` и загружаться с карты TF, а можно образом `-emmc` — в бортовую память
- Плата **без** eMMC может загружаться только с карты TF

---

## 2. Где купить

В магазине Kubuds (苦芽企业店) на Taobao продаются эти три варианта (для просмотра карточки нужен вход в Taobao; сами ссылки отдают 200):

- **Milk-V Duo 256M** (SG2002, 256 MB, без Wi-Fi): https://item.taobao.com/item.htm?id=842972320584&skuId=5661357677549
- **Milk-V Duo S, базовая версия** (SG2000, 512 MB, без Wi-Fi и без eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544644
- **Milk-V Duo S Wi-Fi** (SG2000, 512 MB, с Wi-Fi 6 / BT, без eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544645

Две позиции Duo S — это **два SKU одного товара** (одинаковый `id`, разные `skuId`); при заказе проверяйте, есть ли Wi-Fi в названии SKU. eMMC нет ни у одной, поэтому для бортовой памяти ищите версию с eMMC отдельно. Оригинальный Duo (CV1800B) снят с производства, ссылки на покупку для него нет.

Это единственная коммерческая часть страницы; всё остальное указывает только на первоисточники.

---

## 3. Официальная документация, даташиты и аппаратные материалы

**Сайт документации: постраничный указатель**

- Начало: [обзор семейства Duo и сравнение характеристик](https://milkv.io/docs/duo/overview) (полная таблица характеристик всех четырёх продуктов, оттуда же взято заявление об EOL) · [главная страница документации](https://milkv.io/docs/duo/getting-started)
- Руководства по платам: [Duo](https://milkv.io/docs/duo/getting-started/duo) · [Duo 256M](https://milkv.io/docs/duo/getting-started/duo256m) · [Duo S](https://milkv.io/docs/duo/getting-started/duos) · [Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- Питание и прошивка: [загрузка системы](https://milkv.io/docs/duo/getting-started/boot) · [первое подключение и USB-сеть](https://milkv.io/docs/duo/getting-started/setup) · [сводная таблица образов](https://milkv.io/docs/duo/getting-started/download) · [сборка Buildroot SDK](https://milkv.io/docs/duo/getting-started/buildroot-sdk) · [установка драйвера RNDIS для Windows](https://milkv.io/docs/duo/getting-started/windows-rndis-dirver)
- Два ядра и низкий уровень: [разработка для вспомогательного ядра 8051](https://milkv.io/docs/duo/getting-started/8051core) · [разработка RTOS для малого ядра](https://milkv.io/docs/duo/getting-started/rtoscore) · [поддержка Arduino](https://milkv.io/docs/duo/getting-started/arduino) · [низкоуровневая разработка](https://milkv.io/docs/duo/low-level-dev) ([MIPI DSI](https://milkv.io/docs/duo/low-level-dev/mipi-dsi))
- Разработка приложений: [обзор](https://milkv.io/docs/duo/application-development) · [GPIO sysfs](https://milkv.io/docs/duo/application-development/gpio-sysfs) · [мультиплексирование выводов](https://milkv.io/docs/duo/application-development/pinmux) · [wiringX](https://milkv.io/docs/duo/application-development/wiringx) · [pinpong](https://milkv.io/docs/duo/application-development/pinpong) · [мультимедийный фреймворк](https://milkv.io/docs/duo/application-development/multimedia)
- Камеры: [USB-камера](https://milkv.io/docs/duo/camera/usb) · [датчик GC2083](https://milkv.io/docs/duo/camera/gc2083) · [ISP tuning](https://milkv.io/docs/duo/camera/tuning)
- TPU и TDL: [введение в TPU](https://milkv.io/docs/duo/application-development/tpu/tpu-introduction) · [введение в TDL SDK](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-introduction) · YOLO: [v5](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov5) · [v8](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov8) · [v11](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo11) · [v12](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo12) · [обнаружение лиц](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-face-detection) · [обнаружение пешеходов](https://milkv.io/docs/duo/application-development/tdl-sdk/pedestrian-detection) · [обнаружение людей и домашних животных](https://milkv.io/docs/duo/application-development/tdl-sdk/yolov8-person-pets-detection)
- Практические тесты моделей на TPU (окружение Docker настраивается по официальной инструкции): [окружение Docker](https://milkv.io/docs/duo/application-development/tpu/tpu-docker) · [ResNet18](https://milkv.io/docs/duo/application-development/tpu/tpu-resnet18) · [MobileNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-mobilenetv2) · [GoogleNet](https://milkv.io/docs/duo/application-development/tpu/tpu-googlenet) · [DenseNet](https://milkv.io/docs/duo/application-development/tpu/tpu-densenet) · [SqueezeNet](https://milkv.io/docs/duo/application-development/tpu/tpu-squeezenet) · [ShuffleNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-shufflenetv2) · [YOLOv5](https://milkv.io/docs/duo/application-development/tpu/tpu-yolov5) — в самой главе про TPU сказано, что для реальной разработки следует использовать TDL SDK
- Платы расширения IO: [обзор IO Board](https://milkv.io/docs/duo/io-board) · [Duo S PoE HAT](https://milkv.io/docs/duo/io-board/duos-poe-hat) · [IO-плата USB Ethernet](https://milkv.io/docs/duo/io-board/usb-ethernet-iob)
- Подключение аксессуаров (официальные документы Accessories, все примеры — на Duo S): [Pico-8SEG-LED, сегментный индикатор](https://milkv.io/docs/duo/Accessories/Pico-8SEG-LED) · [Pico-ePaper-2.13, электронная бумага](https://milkv.io/docs/duo/Accessories/Pico-ePaper-2.13) · [дисплей TFT-ST7789](https://milkv.io/docs/duo/Accessories/ST7789)
- [микросервопривод DF9GMS 180°](https://milkv.io/docs/duo/Accessories/df9gms180) · [датчик температуры и влажности DHT22](https://milkv.io/docs/duo/Accessories/dht22)
- Официальная подборка ресурсов и состояние экосистемы: [сводная таблица полезных ресурсов](https://milkv.io/docs/duo/useful-resources) · [состояние поддержки в mainline-ядре](https://milkv.io/docs/duo/resources/mainline) · [текущее состояние поддержки в upstream](https://milkv.io/docs/duo/resources/upstream-status) · [мультимедийный фреймворк MMF](https://milkv.io/docs/duo/resources/mmf) · [OpenCV Mobile](https://milkv.io/docs/duo/resources/opencv-mobile) · [SPILVGL](https://milkv.io/docs/duo/resources/spilvgl) · [Visuino](https://milkv.io/docs/duo/resources/visuino) · [заметки xyzdims](https://milkv.io/docs/duo/resources/xyzdims)
- [Исходный код сайта документации](https://github.com/milk-v/milkv.io) — сюда отправляйте PR, если нашли ошибку в документации или хотите добавить перевод

**Страницы продуктов**

- [Duo (страница серии)](https://milkv.io/duo) · [Duo S](https://milkv.io/duo-s) · [Duo Module 01](https://milkv.io/duo-module-01)
- У Duo 256M нет отдельной страницы товара: характеристики приведены на странице серии и в [документации](https://milkv.io/docs/duo/getting-started/duo256m)

**Аппаратные файлы и документация на микросхемы**

- [duo-files](https://github.com/milkv-duo/duo-files) — общее хранилище официальных файлов плат: схемы, даташиты, механические чертежи, шелкография
- Схемы: [Duo](https://github.com/milkv-duo/duo-files/blob/main/duo/hardware/duo-schematic-v1.2.pdf) · [Duo 256M](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/hardware/duo-256m-v1.01-schematic.pdf) · [Duo S](https://github.com/milkv-duo/duo-files/blob/main/duo-s/hardware/duo_s_SCH_v1.1.pdf)
- Даташиты: [CV1800B/CV1801B, английский](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-en.pdf) ([китайский](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-zh.pdf)) · [SG2002, китайский](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/datasheet/SG2002_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000, китайский](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 TRM, английский](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_TRM_V1.0-alpha.pdf)
- [Страница публикации документации Sophgo](https://github.com/sophgo/sophgo-doc/releases) — официальный канал документации на микросхемы от upstream

---

## 4. Официальные образы и прошивка

Все официальные образы основаны на Buildroot и делятся на две ветки — V1 и V2. **Для Duo с 64 МБ рекомендуется V1** (примеры ИИ из V2 на 64 МБ не работают); для Duo 256M и Duo S используется V2.

### V2 (рекомендуется для Duo 256M / Duo S) · [v2.0.2, 2026-12-25](https://github.com/milkv-duo/duo-buildroot-sdk-v2/releases)

| Файл образа | Плата | Носитель загрузки | C-библиотека / архитектура |
| --- | --- | --- | --- |
| `milkv-duo-musl-riscv64-sd_v2.0.2.img.zip` | Duo | карта TF | musl / riscv64 |
| `milkv-duo256m-musl-riscv64-sd_v2.0.2.img.zip` | Duo 256M | карта TF | musl / riscv64 |
| `milkv-duo256m-glibc-arm64-sd_v2.0.2.img.zip` | Duo 256M | карта TF | glibc / arm64 (через A53) |
| `milkv-duos-musl-riscv64-sd_v2.0.2.img.zip` | Duo S | карта TF | musl / riscv64 |
| `milkv-duos-glibc-arm64-sd_v2.0.2.img.zip` | Duo S | карта TF | glibc / arm64 (через A53) |
| `milkv-duos-musl-riscv64-emmc_v2.0.2.zip` | Duo S (требуется eMMC) | eMMC на плате | musl / riscv64 |
| `milkv-duos-glibc-arm64-emmc_v2.0.2.zip` | Duo S (требуется eMMC) | eMMC на плате | glibc / arm64 |

Семь файлов v2.0.2 (2026-12-25) соответствуют файлам v2.0.1 один к одному — в именах файлов изменилась только версия на `v2.0.2`; разделы Change log и Known Issues в официальных примечаниях к релизу пока остаются заглушками (`...`).

### V1 · [v1.1.4, 2024-11-22](https://github.com/milkv-duo/duo-buildroot-sdk/releases)

| Файл образа | Плата | Носитель загрузки |
| --- | --- | --- |
| `milkv-duo-sd-v1.1.4.img.zip` | Duo | карта TF |
| `milkv-duo256m-sd-v1.1.4.img.zip` | Duo 256M | карта TF |
| `milkv-duos-sd-v1.1.4.img.zip` | Duo S | карта TF |
| `milkv-duos-emmc-v1.1.4.zip` | Duo S (требуется eMMC) | eMMC на плате |
| `arduino-milkv-duo-sd-v1.1.4.img.zip` и ещё 3 | три платы | та же схема имён, образы с предустановленным Arduino |

### Ключевые моменты прошивки

- Образ для карты TF: распакуйте и запишите через balenaEtcher / `dd`, вставьте карту и подайте питание; **SSH и сетевой интерфейс USB-NCM включены по умолчанию, пароль root — `milkv`**
- Образ для eMMC: это **не** то же самое, что запись образа на карту TF. На Duo S нужно удерживать кнопку Recovery и подключить плату к компьютеру кабелем Type-C, после чего прошить через USB утилитой CVITEK `usb_dl.exe` (Windows) или `CviBurn`; перед прошивкой обязательно извлеките карту TF
- На Duo S есть **переключатель загрузки ARM / RISC-V**; если прошивка не соответствует положению переключателя, плата не загрузится. Первый символ в журнале последовательного порта — `C` при загрузке с RISC-V и `B` при загрузке с ARM
- На Duo S порты Type-C (USB-NCM) и Type-A (USB HOST) **не могут работать одновременно**; переключение выполняется через символическую ссылку `/mnt/system/usb.sh`

---

## 5. Сторонние образы (поддерживаются сообществом, сгруппированы по платам)

На официальной странице загрузки есть [таблица сторонних образов](https://milkv.io/docs/duo/getting-started/download); здесь она развёрнута по платам, чтобы по ссылкам можно было переходить сразу.

### Duo (CV1800B, 64 MB)

- [Зеркало Fedora 41](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo/images/latest/) — поддерживается Fedora-V Force, следует за upstream
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) — скрипты сборки образа, подходят и для Duo 256M
- [Сборщик образов Debian / Ubuntu](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — используйте его для сборки собственных образов
- [Debian 13 (trixie, только для 64 МБ, вариант TechnoTUT)](https://github.com/TechnoTUT/milkv-duo-debian) — система сборки образа с готовыми образами: начиная с v0.2.0 по умолчанию основное ядро Linux 6.12 LTS (около 20 МБ занято после загрузки, около 33 МБ доступно), ION обнулён, USB-C как сетевой адаптер NCM; `KERNEL=vendor ./build.sh` переключает на вендорное ядро 5.10, камера и TPU не работают
- [Arch Linux](https://community.milkv.io/t/arch-linux-on-milkv-duo-milkv-duo-arch-linux/329) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1) · [полный образ Debian](https://community.milkv.io/t/milkv-duo-duo-debian-full-7z-519m-download/862)
- [OpenWrt / VizOS](https://github.com/Pillar1989/VizOS) · [Zephyr (вспомогательное ядро)](https://github.com/kinsamanka/milkv-zephyros) · [слой Yocto](https://github.com/kinsamanka/meta-milkv)
- [RT-Thread cvitek BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/cvitek) ([руководство по программированию на RISC-V RT-Thread](https://riscv-rtthread-programming-manual.readthedocs.io/zh-cn/latest/)) · [порт ThreadX](https://github.com/saicogn/ThreadX-to-RISC-V64)

### Duo 256M (SG2002)

- [Зеркало Fedora 41](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo256M/images/latest/)
- [Debian (Fishwaldo / sophgo-sg200x-debian)](https://github.com/Fishwaldo/sophgo-sg200x-debian/releases/tag/v1.4.0) — последняя версия v1.4.0 (2024-06-01), добавлена поддержка eMMC у Duo S
- [Debian sid (scpcom / sophgo-sg200x-debian)](https://github.com/scpcom/sophgo-sg200x-debian/releases) — покрывает и Duo 256M, и Duo S (образы для SD-карты и eMMC); текущая версия v1.9.36 (2026-12-30): ядро не менялось, в список пакетов целевого образа добавлен openssh-client, BSP обновлён до adca27c; v1.9.35 (2026-12-28): ядро не менялось, в apt-источники sg200x добавлен репозиторий updates, зависимости переустанавливаются после apt autoremove, чтобы библиотеки не удалялись, сборка работает без qemu-*-static через qemu-user-binfmt, обновлена версия python3 в board-support, для ttyd добавлен патч cmake_minimum_required 3.6, tinyalsa теперь кросс-компилируется тулчейном SDK, добавлен addon python3-zipp, BSP обновлён до 52960e7, в список дистрибутивов добавлен forky; v1.9.34 (2026-12-21): ядро не менялось, ustreamer обновлён до 70aad35, addon ttyd собирается только при включении, а maixcam2-python3 и nodesource-npm для nanokvmpro ставятся только на jammy / noble; v1.9.33 (2026-12-20): ядро не менялось, в addon python3 добавлен python3-installer, BSP семейства ax620e (MaixCAM2 / NanoKVM Pro) обновлён до 35562d8; v1.9.32 (2026-12-19): ядро не менялось, kvmd из PiKVM обновлён до v4.234, ustreamer до v6.67, версия BSP 1.0.90, добавлен вариант kvmd для nanokvm-pro; v1.9.31 (2026-12-15) обновил addon-компоненты (nanokvm-pro 1.2.16, ustreamer, maixcam2); v1.9.30 (2026-12-04) обновил git-ref ядра 5.10 до a5ca71a, а в v1.9.29 (2026-12-04) добавлены варианты ядра 6.6 / 6.18 и включено расширение RISC-V V на Duo 256M, Duo S и LicheeRV Nano
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) · [Arch Linux](https://community.milkv.io/t/debian-arch-linux-on-milkv-duo-256m-milkv-duo-256m-debian-arch-linux/1110) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1)

### Duo S (SG2000)

- [Зеркало Fedora 41](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/DuoS/images/latest/) — учётная запись по умолчанию `root`, пароль `riscv`
- [Debian (scpcom)](https://github.com/scpcom/sophgo-sg200x-debian/releases) — два набора учётных данных: `root`/`rv` и `debian`/`rv`; текущая версия v1.9.36 (2026-12-30)
- [Debian 13 (CorBian)](https://github.com/corcor-org/CorBian) — только для Duo S: Debian 13 (Trixie) riscv64 на ядре 7.3.10, где старшее ядро C906 крутит Linux, а C906L — RTOS параллельно; подписанный GPG APT-репозиторий, `corbian-doctor`, `corbian-update` (резервная копия перед обновлением, откат на уровне пакетов) и `corbian-boot-config`; последняя v0.3.1 (2027-01-01): исправлена блокировка учётной записи root в образах v0.3.0 (начальная учётная запись root, пароль corcor, принудительная смена при первом входе), по умолчанию включён Bluetooth AIC8800 (bluez 5.82 и служба `corbian-btattach`), `corbian-c906l` 0.1.3 использует путь блокировки `/run/corbian-c906l`, APT-репозиторий с 2027-01-01 работает по адресу corbian.corcor.org/apt; SD-образ `CorBian-DuoS-riscv64-sd.img.xz`, комплект для записи eMMC через USB и `SHA256SUMS`
- [NuttX (lupyuen)](https://github.com/lupyuen/nuttx-sg2000/releases) — готовый образ с NuttX для Duo S
- [Armbian](https://www.armbian.com/milkv-duos-arm/) · [версия для RISC-V](https://www.armbian.com/milkv-duos-riscv/) — с версии 26.11.3 от 2026-11-25 переведён из общественной поддержки (CSC) в официальный Standard: отдельные образы для ARM и RISC-V, ядро edge 7.3.6, Ubuntu 26.04 / Debian 13 Minimal

---

## 6. SDK, инструментальные цепочки и примеры

- Исходный код SDK: [Buildroot SDK V1](https://github.com/milkv-duo/duo-buildroot-sdk) · [Buildroot SDK V2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) · [инструментальная цепочка для хост-системы](https://github.com/milkv-duo/host-tools)
- [duo-examples](https://github.com/milkv-duo/duo-examples) — официальные примеры на C/C++: [мигание GPIO](https://github.com/milkv-duo/duo-examples/tree/main/blink) · [I²C](https://github.com/milkv-duo/duo-examples/tree/main/i2c) · [SPI](https://github.com/milkv-duo/duo-examples/tree/main/spi) · [руководство по работе с драйверами периферии (PDF)](https://github.com/milkv-duo/duo-examples/blob/main/adc/PeripheralDriverOperationGuide_en.pdf)
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) (мультиплексирование выводов) · [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) (порт wiringX) · [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) (LVGL framebuffer) · [duo-accessories](https://github.com/milkv-duo/accessories) (официальные аксессуары)
- Arduino: [архивированная официальная библиотека ядра](https://github.com/milkv-duo/duo-arduino) (репозиторий перенаправляет на [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · [примеры Arduino для Duo](https://github.com/milkv-duo/duo-arduino-examples)
- Инструменты для SoC: [CV180X TPU SDK](https://github.com/milkv-duo/tpu-sdk-cv180x) · [SG200X TPU SDK](https://github.com/milkv-duo/tpu-sdk-sg200x) · [преобразование моделей TPU-MLIR](https://github.com/milkv-duo/tpu-mlir)
- TDL (примеры глубокого обучения): [CV180X / Duo](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) · [SG200X / Duo 256M & Duo S](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) · [примеры TDL для SDK V2](https://github.com/milkv-duo/duo-tdl-examples) · [развёртывание YOLO](https://github.com/milkv-duo/duo-yolo-deployment)
- Мультимедиа: [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples)

---

## 7. Официальная организация, сообщество и общение

- [Организация milkv-duo на GitHub](https://github.com/milkv-duo) — здесь собраны официальные SDK, примеры и аппаратные файлы
- [Раздел Duo в сообществе Milk-V](https://community.milkv.io/c/duo/5) — основное место для вопросов и обмена опытом
- [Документация отладочной платы Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- Прежний `forum.sophgo.com` больше недоступен (в 2026-10 проверено: соединение не устанавливается), материалы по микросхемам теперь берутся из [sophgo-doc](https://github.com/sophgo/sophgo-doc/releases)

---

## 8. Видео: Bilibili (73 роликов)

Для каждого ролика проверено, что страница существует (HTTP 200), а заголовок и описание действительно относятся к семейству Duo; число просмотров — снимок на день добавления каждой записи (2026-10-31 для более ранних), приводится только как ориентир по популярности.

**Серия 东东老师 (eastdong) — лучше всего подходит для старта с нуля**

- 《零压力上手 RISC-V：东东老师带你玩转 milk-v duo》01. RVOS on Duo — [BV1vm421E7R6](https://www.bilibili.com/video/BV1vm421E7R6/) · 9578
- 02. RT-Thread on Duo — [BV1ym411z7Qo](https://www.bilibili.com/video/BV1ym411z7Qo/) · 3558
- 04. Camera 和 YOLOv5 图像识别 — [BV1mt421A7tL](https://www.bilibili.com/video/BV1mt421A7tL/) · 2972
- 05. TPU 使用 — [BV1Wi421Q7b4](https://www.bilibili.com/video/BV1Wi421Q7b4/) · 2171
- 06. 完结（补讲 Duo 256M 的新变化）— [BV1Fx4y1W7x9](https://www.bilibili.com/video/BV1Fx4y1W7x9/) · 2212

**苦芽科技 — полный цикл официального курса по Duo S**

- 00. 认识 Milk-V Duo S — [BV1PNDoYeEpT](https://www.bilibili.com/video/BV1PNDoYeEpT/) · 2307
- 01. Windows 下安装及启动 — [BV1u3DYYGES7](https://www.bilibili.com/video/BV1u3DYYGES7/) · 376
- macOS 下安装及启动 — [BV1U5qqYUEAm](https://www.bilibili.com/video/BV1U5qqYUEAm/) · 233
- 02. SPI 演示 — [BV1vYqHYnE8G](https://www.bilibili.com/video/BV1vYqHYnE8G/) · 186

**Знакомство и обзоры**

- 35 块带 TPU、1GHz 的 Linux 开发板，还玩啥树莓派（科学中国）— [BV19h4y1t7Ct](https://www.bilibili.com/video/BV19h4y1t7Ct/) · 1.9 万
- 镜像烧写教程：带 TPU 的 RISC-V Linux 板（斑梨电子）— [BV1uM4y1n763](https://www.bilibili.com/video/BV1uM4y1n763/) · 9098
- 能跑轻量 AI 的最便宜 RISC-V Linux 开发板？Duo 64M（捡个肥仔上战场）— [BV11w411j71u](https://www.bilibili.com/video/BV11w411j71u/) · 9365
- RISC-V 峰会现场 Duo 开箱（半导体都市隶人 Ayla）— [BV1oh4y1K724](https://www.bilibili.com/video/BV1oh4y1K724/) · 8415
- 野生的开发板性能再强又有何用，软件适配稀烂：Duo 256M 尝试 Arduino 彻底失败（沈洁 Eacc）— [BV1sZZHYdEPP](https://www.bilibili.com/video/BV1sZZHYdEPP/) · 8026 ← **негативный обзор, стоит посмотреть**
- 35 元的 milkv-duo Linux 单片机还要啥自行车（开源社区的二掌柜）— [BV1tM4y1Y7kh](https://www.bilibili.com/video/BV1tM4y1Y7kh/) · 2792
- 学习 RISC-V 能跑 Debian & Linux 的最便宜开发板之一（蘭雅 sRGB）— [BV1XQ4y1E7Tj](https://www.bilibili.com/video/BV1XQ4y1E7Tj/) · 3054
- 好玩！RISC-V duo256M 开发板测玩（蘭雅 sRGB）— [BV1Zw411V7bK](https://www.bilibili.com/video/BV1Zw411V7bK/) · 2257
- 麻雀虽小五脏俱全：超高性价比开发板 Milk-V Duo S（qinyunti）— [BV1hyKmzJEw5](https://www.bilibili.com/video/BV1hyKmzJEw5/) · 664
- 刷机教程：Milk-V Duo S 512MB（斑梨电子）— [BV1ez421z7r2](https://www.bilibili.com/video/BV1ez421z7r2/) · 938

**Настройка окружения и прошивка**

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

**Периферия, дисплей и два ядра**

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

**Портирование систем**

- 在 Duo 上运行 ThreadX（谁说现在是冬天呢）— [BV1yi421C7SK](https://www.bilibili.com/video/BV1yi421C7SK/) · 419
- 在小核上运行 Zephyr OS（谁说现在是冬天呢）— [BV1uK421Y7x9](https://www.bilibili.com/video/BV1uK421Y7x9/) · 435
- 在 Duo 256M 上运行 Arch Linux（谁说现在是冬天呢）— [BV1j8yyYTEp2](https://www.bilibili.com/video/BV1j8yyYTEp2/) · 1274
- 在 Duo S 上启动 NuttX（悲伤的黑山羊）— [BV1RMUeYjELe](https://www.bilibili.com/video/BV1RMUeYjELe/) · 75
- 罗君：Duo 的 UniProton 适配（PLCT 内部报告）（lazyparser）— [BV1RD421G773](https://www.bilibili.com/video/BV1RD421G773/) · 903
- Duo S 启动！（谁说现在是冬天呢）— [BV1Bm421N72y](https://www.bilibili.com/video/BV1Bm421N72y/) · 564
- 使用 Wi-Fi 连接 Duo S（谁说现在是冬天呢）— [BV11r421T7Sk](https://www.bilibili.com/video/BV11r421T7Sk/) · 318
- 在 Duo S 上部署 Caddy 服务器（谁说现在是冬天呢）— [BV1poBzYQEoC](https://www.bilibili.com/video/BV1poBzYQEoC/) · 214
- Duo 256M 部署相册文件管理器和博客笔记（蘭雅 sRGB）— [BV1cC4y1e7uk](https://www.bilibili.com/video/BV1cC4y1e7uk/) · 1455
- Дневник разработки GameOS: самодельная ОС запускает Doom и проигрывает ролики Bilibili по BV-номеру через встроенный клиент «маленький телевизор» (我的大可乐呢; автор не указывает модель платы) — [BV1iZx46BEV7](https://www.bilibili.com/video/BV1iZx46BEV7/) · 38
- 【Milk-V Duo】Milk-V Duo u-boot 支持 tftp 下载 kernel（谁说现在是冬天呢）— [BV1SWHGehE4c](https://www.bilibili.com/video/BV1SWHGehE4c/) · 146
- 【Milk-V Duo】创建自定义 BL33 镜像并引导 RISC-V 操作系统（谁说现在是冬天呢）— [BV1umbweDEnK](https://www.bilibili.com/video/BV1umbweDEnK/) · 228
- 【Milk-V Duo】为 Duo256M 编写一个最简单的内核模块（驱动）（谁说现在是冬天呢）— [BV1kPW7eqEGu](https://www.bilibili.com/video/BV1kPW7eqEGu/) · 546
- 【Milk-V Duo】在 Duo 上运行 OpenWrt 系统（谁说现在是冬天呢）— [BV1z9YRecEVk](https://www.bilibili.com/video/BV1z9YRecEVk/) · 329
- milkv-duo 支持的 simple_http_server_python 简单文件服务器（蘭雅 sRGB）— [BV1KF411r7no](https://www.bilibili.com/video/BV1KF411r7no/) · 608

**ИИ / компьютерное зрение**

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

## 9. Видео: YouTube (54 роликов)

Зарубежный сайт, открывается только через прокси; каждая страница также проверена по отдельности — она существует, и её содержание действительно касается Duo.

**Обзоры и первые шаги**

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
- Anh cốt đơ Review — обзор на вьетнамском: распаковка, разъёмы и первые впечатления (в заголовке заявлены 50-кратная производительность относительно Arduino и цена около 200 000 донгов) — [BNv4HiiqCZ8](https://www.youtube.com/watch?v=BNv4HiiqCZ8) · Duo

**Начало работы, прошивка и сеть**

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
- Longdilo — вводный ролик на португальском: мигание встроенным светодиодом на C после настройки Linux — [lVJ-aOWjy44](https://www.youtube.com/watch?v=lVJ-aOWjy44) · Duo

**Периферия и ИИ**

- Anton Maltsev — Is it good for computer vision? How to start a neural network on it — [dkIVDOd_Fa4](https://www.youtube.com/watch?v=dkIVDOd_Fa4) · Duo
- Mark Birss — Milk-V Duo USB input ST7789 240×240 SPI display — [Swo-zJ6brQI](https://www.youtube.com/watch?v=Swo-zJ6brQI) · Duo
- Sonny Cruz — I²C demo, source in the description — [85uglOz48Pg](https://www.youtube.com/watch?v=85uglOz48Pg) · Duo
- Sonny Cruz — RC servo demo using PWM — [1u2LZJWPtNU](https://www.youtube.com/watch?v=1u2LZJWPtNU) · Duo
- Leigh — Duo + CAM-GC2083: fix RTSP streaming to VLC — [PjiUDsoWCvo](https://www.youtube.com/watch?v=PjiUDsoWCvo) · Duo
- Muhammad Yunus — YOLOX inference on Duo S using TDL SDK + VPSS — [wzUTGK4TuqA](https://www.youtube.com/watch?v=wzUTGK4TuqA) · Duo S
- RISC-V Developers — S1E3 Enjoy RISC-V with Milk-V Duo: LED, DHT22 and DF9GMS — [IGVcgQISmaw](https://www.youtube.com/watch?v=IGVcgQISmaw) · Duo

**Портирование систем и проекты на базе платы**

- Muhammad Yunus — RT-Thread on Duo S: the best RTOS for cheap RISC-V? — [WjWM5YoAq-c](https://www.youtube.com/watch?v=WjWM5YoAq-c) · Duo S
- RISC-V Developers — S1E2 Enjoy RISC-V with Milk-V Duo: RT-Thread — [B7EXWE6l9xE](https://www.youtube.com/watch?v=B7EXWE6l9xE) · Duo
- Chris McDonough — NixOS 71: NixOS on RISC-V (Milk-V Duo / Duo 256M) — [-ydXjEWUlGE](https://www.youtube.com/watch?v=-ydXjEWUlGE) · серия Duo
- admin ka — Running Ubuntu glibc 24.04.4 on the Duo 256M — [0Dqbdtjt8Ro](https://www.youtube.com/watch?v=0Dqbdtjt8Ro) · Duo 256M
- 福田重夫 — Running Linux on the Duo 256M (RISC-V + ARM) — [Ga3HX-d8GHQ](https://www.youtube.com/watch?v=Ga3HX-d8GHQ) · Duo 256M
- Nch-Lab — Milk-V Duo 256M を買ったので Linux を動かしてみる — [tcAqYCwbqeU](https://www.youtube.com/watch?v=tcAqYCwbqeU) · Duo 256M
- Mark Birss — Duo 256 CyberDeck LoRa communicator (TLMVC) — [9qOJ3fKwfC0](https://www.youtube.com/watch?v=9qOJ3fKwfC0) · Duo 256M
- Lup Yuen Lee — #RISCV #Sophgo SG2000 Debian CoreMark: 2,470 (#MilkV Duo S) — [ql8hauB3Cyo](https://www.youtube.com/watch?v=ql8hauB3Cyo) · Duo S
- Trey Dahlberg — Doom on the Duo S — [ZidiVE5-7M4](https://www.youtube.com/watch?v=ZidiVE5-7M4) · Duo S
- Julian DeVante — Project Blue OS Alpha 1.5 update (Duo S) — [5p_DkVa_BQE](https://www.youtube.com/watch?v=5p_DkVa_BQE) · Duo S
- hgfullspec — Duo 256M управляет матрицей 16×10 на WS2812 в роли бегущей строки RSS: ядро Linux получает заголовки, ядро FreeRTOS управляет 160 светодиодами — [X6sXmO1LhgM](https://www.youtube.com/watch?v=X6sXmO1LhgM) · Duo 256M
- Julian DeVante — обновление Project Blue OS V1.7 (Duo S) — [Zqdmpxj7mmo](https://www.youtube.com/watch?v=Zqdmpxj7mmo) · Duo S

---

## 10. Открытые проекты на GitHub

Проекты сгруппированы по назначению. Число звёзд и дата последнего коммита — снимок на 2026-10-31, они меняются; пометка «официальный» означает репозиторий в организации milkv-duo.

**Официальные SDK, прошивки и инструменты**

- [duo-buildroot-sdk](https://github.com/milkv-duo/duo-buildroot-sdk) — официальный Buildroot SDK V1 (Duo/CV1800B) · 495★
- [duo-buildroot-sdk-v2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) — официальный SDK V2 (Duo 256M / Duo S, SG200x) · 154★
- [duo-examples](https://github.com/milkv-duo/duo-examples) — официальные примеры периферии на C/C++ · 159★
- [duo-sdk](https://github.com/milkv-duo/duo-sdk) — SDK кросс-компиляции на стороне хост-системы (duo-app-sdk) · 5★
- [host-tools](https://github.com/milkv-duo/host-tools) — предварительно собранная хост-цепочка gcc · 9★
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) — утилита настройки мультиплексирования выводов · 7★
- [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) — порт wiringX для Duo · 11★
- [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples) — примеры мультимедийного конвейера · 6★
- [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) — LVGL on framebuffer · 10★
- [duo-arduino](https://github.com/milkv-duo/duo-arduino) — официальная поддержка Arduino (архивирована, ведёт на [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · 20★
- [duo-arduino-examples](https://github.com/milkv-duo/duo-arduino-examples) — примеры Arduino
- [duo-tdl-examples](https://github.com/milkv-duo/duo-tdl-examples) — примеры TDL для SDK V2 · 13★
- [cvitek-tdl-sdk-sg200x](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) — примеры TDL-SDK для SG200x · 30★
- [cvitek-tdl-sdk-cv180x](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) — примеры TDL-SDK для CV180x
- [tpu-sdk-sg200x](https://github.com/milkv-duo/tpu-sdk-sg200x) — SG200x TPU SDK · 5★
- [tpu-sdk-cv180x](https://github.com/milkv-duo/tpu-sdk-cv180x) — CV180x TPU SDK
- [tpu-mlir](https://github.com/milkv-duo/tpu-mlir) — преобразование моделей TPU-MLIR · 9★
- [duo-yolo-deployment](https://github.com/milkv-duo/duo-yolo-deployment) — пример развёртывания YOLO
- [milkv-duo-linux](https://github.com/milkv-duo/milkv-duo-linux) — официальное дерево ядра · 1★
- [milkv-duo-u-boot](https://github.com/milkv-duo/milkv-duo-u-boot) — официальное дерево U-Boot · 4★
- [milkv-duo-opensbi](https://github.com/milkv-duo/milkv-duo-opensbi) — официальный порт OpenSBI · 2★
- [milkv-duo-smallcore-freertos](https://github.com/milkv-duo/milkv-duo-smallcore-freertos) — FreeRTOS на малом ядре C906 · 17★
- [duo-8051](https://github.com/milkv-duo/duo-8051) — примеры для встроенного ядра 8051 · 8★

**Официальная документация и аппаратные материалы**

- [duo-files](https://github.com/milkv-duo/duo-files) — хранилище схем, даташитов и механических чертежей · 203★
- [accessories](https://github.com/milkv-duo/accessories) — материалы по официальным аксессуарам · 14★
- [milkv.io](https://github.com/milk-v/milkv.io) — исходный код сайта и документации · 4★
- [sophgo-doc](https://github.com/sophgo/sophgo-doc) — канал публикации документации на микросхемы от upstream
- [datasheet-en](https://github.com/taspenwall/datasheet-en) — английский перевод даташита SG2002 · 5★
- [riscv-rtthread-programming-manual](https://github.com/flyingcys/riscv-rtthread-programming-manual) — сопроводительный код к книге 《RISC-V 编程指南：基于 RT-Thread 与 Milk-V Duo》 · 10★
- [MilkV-Duo-Resources](https://github.com/robtech21/MilkV-Duo-Resources) — подборка ресурсов
- [johandevlabs/milk-v-duo-s-notes](https://github.com/johandevlabs/milk-v-duo-s-notes) — заметки об экспериментах с Duo S · 5★
- [Mirrorium227/MilkvDuo_Basic](https://github.com/Mirrorium227/MilkvDuo_Basic) — диагностика неполадок и примеры для CV1800B
- [imagineeeinc/things-on-milkv-duo](https://github.com/imagineeeinc/things-on-milkv-duo) — Duo на Nim
- [NatTuck/sg2000-hints](https://github.com/NatTuck/sg2000-hints) — учебные заметки и слайды по SG2000 (Milk-V Duo S): от записи образа Fishwaldo и запуска Arduino на втором ядре до GPIO / I2C / TPU / NPU / FreeRTOS, физической памяти и энергопотребления, плюс заметки о переносе на Oz64 · 1★

**Загрузчики и прошивки**

- [u-boot/u-boot](https://github.com/u-boot/u-boot) — в mainline уже есть `board/sophgo/milkv_duo` · 5309★
- [sg_boot](https://github.com/platform-system-interface/sg_boot) — загрузчик для CV1800B/SG200x на Rust · 12★
- [gtxzsxxk/milkv-duo-firmware-fsbl](https://github.com/gtxzsxxk/milkv-duo-firmware-fsbl) — реализация FSBL · 6★
- [Taumille/uboot-milkv](https://github.com/Taumille/uboot-milkv) — форк сообщества, появившийся после исчезновения официального репозитория u-boot
- [NixVegas/sophgone](https://github.com/NixVegas/sophgone) — обход secure boot через масочный ROM SG2000/SG200x: один polyglot `fip.bin` перехватывает BootROM и ядра A53, и C906, получает исполнение в EL3 / M-режиме до проверки, а затем цепочкой загружает NixOS на том ядре, которое выбрано перемычкой GPIO; в бюллетене прямо указаны Milk-V Duo S и Duo Module 01, сам ROM исправить нельзя · 4★
- [slopization/u-boot-cv181x](https://github.com/slopization/u-boot-cv181x) — единое дерево U-Boot v2026.04 + OpenSBI v1.8.1 для SG2002 (Duo 256M / Duo S): входные DTS платы, сборщик FIP и вендорские blob'ы прошивки лежат в `firmware/`, всё оформлено как Debian-рецепт 3.0 (quilt); восемь прежних quilt-патчей перенесены в коммиты исходников, так что патчей в рецепте сейчас нет · 0★

**Дистрибутивы и системные образы**

- [armbian/build](https://github.com/armbian/build) — уже содержит платы `milkv-duos-riscv` / `milkv-duos-arm` · 5499★
- [Fishwaldo/sophgo-sg200x-debian](https://github.com/Fishwaldo/sophgo-sg200x-debian) — первая сборка Debian для SG200x (Duo 256M / Duo S / LicheeRV Nano), последнее обновление — ноябрь 2024; активно поддерживается форк scpcom · 219★
- [ambraglow/milkv-duo-ubuntu](https://github.com/ambraglow/milkv-duo-ubuntu) — Ubuntu для Duo · 68★
- [olivaw448/milkv-duo-s-512mb-debian](https://github.com/olivaw448/milkv-duo-s-512mb-debian) — Debian для Duo S 512MB (с WiFi/Bluetooth/USB host/камерой) · 11★
- [eznix86/milkv-duo-s-alpine-linux](https://github.com/eznix86/milkv-duo-s-alpine-linux) — Alpine для Duo S · 9★
- [BiaoZyx/Alpenglow](https://github.com/BiaoZyx/Alpenglow) — порт Alpine Linux для Duo S: официальные ядро, device tree и загрузчик сохраняются, пользовательское пространство заменено на Alpine aarch64 (musl) с apk / OpenRC / wpa_supplicant / Dropbear; образы выходят вплоть до v1.1.2 (2026-12-13: исправления загрузки, переработанная подсказка оболочки и восемь POSIX-утилит из zv-shkit; ядро не менялось, можно перейти прямо с v1.1.1; около 12 MB, с файлом контрольной суммы `.sha256`), rootfs фиксирован на 768 MB и расширяется на месте одной командой `all growfs`; начиная с v1.1 `build.sh` по умолчанию интерактивен и требует выбрать профиль платы (`--list-boards` показывает список, `--board` пропускает запрос) · 0★
- [hkcfs/alpine-milk-v](https://github.com/hkcfs/alpine-milk-v) — образы Alpine для Duo 256M (SG2002): сборка в Docker сразу выдаёт варианты для RISC-V (C906) и ARM64 (A53) и следует за последним релизом Alpine · 0★
- [CrocNet/duo-docker-builder](https://github.com/CrocNet/duo-docker-builder) — сборка образа Ubuntu в Docker · 9★
- [logicethos/Milk-V_Duo_Linux2SD](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — сборка с записью сразу на карту · 21★
- [RawFish69/ubuntu-milkv-duos](https://github.com/RawFish69/ubuntu-milkv-duos) — Ubuntu 22.04 для Duo S
- [draftbottle/Milkv-duo-openwrt](https://github.com/draftbottle/Milkv-duo-openwrt) — OpenWrt на базе VizOS
- [draftbottle/milkv-duos-feeds](https://github.com/draftbottle/milkv-duos-feeds) — сторонний OpenWrt feed для Duo S (SG2000 / CV1813H), по сборке на каждое ядро: ARM64 (Cortex-A53, target `sophgo/cv1813h_arm64`) и RISC-V (C906, `sophgo/cv1813h`); на базе OpenWrt 25.12.7 и mainline Linux 7.3, с LuCI, dnsmasq, firewall4 и прошивкой AIC8800 SDIO WiFi; ядро 7.3 не входит в 25.12.7, поэтому нужны ещё конфигурация ядра из `generic/` и патчи сборки из `patches/`; разметка SD-карты — 128 MiB FAT boot плюс 320 MiB ext4 rootfs, на выходе `milkv-duo-arm64.img` и `milkv-duo-riscv64.img`; выпущены образы v1.0 (2026-12-31, `milkv-duos-openwrt-arm64.img` и `milkv-duos-openwrt-riscv64.img`, по ~450 МБ), собранные локально на WSL Ubuntu 22.04, так как автосборка на GitHub Actions падает и требует доработки; это не официальный feed OpenWrt · 0★
- [Pillar1989/VizOS](https://github.com/Pillar1989/VizOS) — проект OpenWrt / VizOS
- [georgewhewell/nixos-nanokvm](https://github.com/georgewhewell/nixos-nanokvm) — конфигурация NixOS для SG2000/SG2002
- [kinsamanka/meta-milkv](https://github.com/kinsamanka/meta-milkv) — слой Yocto / OpenEmbedded
- [cybersyn-stm/milkv_duo_sdk](https://github.com/cybersyn-stm/milkv_duo_sdk) — кастомный SDK V2 для Duo 256M (SG2002): большое ядро C906B работает под Linux, малое C906L — под RT-Thread, FSBL запускает их независимо друг от друга; добавлены драйвер WiFi RTL8188FU с режимом AP через hostapd, синхронизация часов по DS3231 RTC (I2C1), встроенный веб-сервис и overlay для распознавания жестов на YOLOv5, а также исправлена проблема с владельцем корневой ФС при сборке не от root · 0★
- [beitlab-inc/beitlab-os-milkv-duo-sdk](https://github.com/beitlab-inc/beitlab-os-milkv-duo-sdk) — образ и инструментарий для робототехники на Duo S (MIT, 0.4.1): десять патчей поверх официального SDK добавляют драйвер `remoteproc` для C906L, зарезервированную память, фрагмент DTS и overlay корневой файловой системы; в образе есть мастер настройки Wi-Fi по последовательному порту (J22, 115200 8N1), обычный пользователь `beitlab` с sudo и входом по SSH-ключу, а также примеры PlatformIO — ELF для C906 собирается на ПК и перезапускает только малое ядро, так что Linux и SSH-сессия продолжают работать; SD-образ 0.4.1 собран локально и прошёл приёмочные тесты на Duo S (2026-11-19), но GitHub Release пока не опубликован · 0★
- [queenkjuul/milkv-duo-snap](https://github.com/queenkjuul/milkv-duo-snap) — gadget snap'ы для сборки карт Ubuntu через `ubuntu-image classic`: отдельные ветки `-src` и готовые ветки для Duo S (`duos`) и Duo 256M (`duo256m`), которые подключаются в YAML как `type: prebuilt`; рецепт базового образа — `milkv-duo-ubuntu` того же автора · 0★
- [slopization/linux-cv181x-sodoport-debian](https://github.com/slopization/linux-cv181x-sodoport-debian) — Debian-рецепт сборки ядра Linux 7.1 для Duo 256M (семейство SG2002, включая NanoKVM PCIe): исходники ядра — в репозитории того же автора `linux-cv181x-sodoport`, ветка `cv181x` (на базе v7.3; восемь аппаратных коммитов — камера, pinctrl, Ethernet, узел watchdog CV1800B, Wave420L — сгруппированы в тематические ветки); DTS платы NanoKVM PCIe и включение watchdog остаются вне ветки исходников и идут в `debian/patches` · 0★
- [TechnoTUT/milkv-duo-debian](https://github.com/TechnoTUT/milkv-duo-debian) — скрипты сборки образа Debian 13 (trixie, riscv64) и готовые образы для Duo 64 МБ (CV1800B): начиная с v0.2.0 по умолчанию основное ядро Linux 6.12 LTS (патчи OpenWrt CV18xx плюс собственные: драйвер USB PHY, перенесённый из 6.18, dwc2 в режиме периферии с внутренним DMA, пользовательский LED через `gpio-leds`), загрузочная цепочка FSBL / OpenSBI / U-Boot из вендорного SDK, rootfs собирается через `mmdebstrap`; при обнулённом ION из 64 МБ доступно около 33 МБ, после загрузки занято около 20 МБ, Dropbear запускается на каждое соединение (хост-ключ только ed25519), пароль root хранится как хеш SHA-512 (стандартный в Debian yescrypt на этой плате проверял пароль больше минуты), USB-C как адаптер NCM (плата `192.168.42.1`, под Windows 10 — RNDIS), zram swap; основное ядро собрано под одно ядро CPU, камера / TPU не работают, а `DMX_CORE=small` отдаёт UART2 программе DMX512 на C906L под TOPPERS/ASP3 (см. dmx-gateway того же автора); готовые `.img.xz` + `SHA256SUMS` (около 1,2 ГБ) для v0.1.0 (2026-12-13) и v0.2.0 (2026-12-14), загрузка проверена на реальной плате · 0★
- [corcor-org/CorBian](https://github.com/corcor-org/CorBian) — дистрибутив Debian 13 (Trixie) для Duo S (SG2000): на ядре Linux 7.3.10 C906 исполняет Linux, а C906L — RTOS одновременно (почтовый ящик CMDQU: 1000/1000 круговых обменов и 5000/5000 ответов под нагрузкой, 0 ошибок); интегрирован TPU (ядро `cv181x_tpu`, DMA-BUF/CMA) и экспериментальный опциональный канал XTheadVector (VLEN 128, 24/24 проверки на плате, 32/32 бенчмарка); пользовательская среда взята из зафиксированных официальных снимков Debian, добавлены только специфичные для Duo S компоненты ядра, дерева устройств, initramfs, загрузки и восстановления; подписанный GPG APT-репозиторий и воспроизводимые базовые пакеты, а также `corbian-doctor`, `corbian-update` (резервная копия перед обновлением, откат файлов и пакетов), `corbian-stock-rollback` и `corbian-boot-config`; v0.3.1 (2027-01-01, сборка final-20261231d; образы загружают экспериментальное ядро XTheadVector 7.3.10-corevo-xtheadvector-exp 1.0.0~exp2) исправляет блокировку root из v0.3.0: сборка требует файл пароля root, задаёт root / corcor с принудительной сменой при первом входе (`chage -d 0`) и проверяет `etc/shadow`; `corbian-doctor` использует `/boot/corbian.env` вместо удалённого armbianEnv.txt (проверки платы 17/17), `corbian-c906l` 0.1.3 переносит путь блокировки в `/run/corbian-c906l`, `corbian-platform` 0.1.15 ставит `corbian-mailbox-ping` и `corbian-hw-smoke.sh`, Bluetooth AIC8800 включён (bluez 5.82 + `corbian-bluetooth` 0.1.1); APT-репозиторий развёрнут на corbian.corcor.org/apt с 2027-01-01; v0.3.0 (2026-12-31) отозвана из-за заблокированного root, не использовать; v0.2.0-rc2 (2026-12-29, сборка final-20261229c) включает исправление eMMC FIP для heartbeat C906L и `corbian-platform` 0.1.10 (сохраняет настройки WiFi при обновлении), в Release — SD-образ `CorBian-DuoS-riscv64-sd.img.xz` (~100 МБ), комплект для eMMC через USB (~134 МБ) и `SHA256SUMS` · 0★

**RTOS и bare-metal**

- [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) — в `bsp/cvitek` есть milkv-duo / duo256m / duos · 12318★
- [lupyuen/nuttx-sg2000](https://github.com/lupyuen/nuttx-sg2000) — NuttX на Duo S · 45★
- [kinsamanka/milkv-zephyros](https://github.com/kinsamanka/milkv-zephyros) — Zephyr на малом ядре · 35★
- [saicogn/ThreadX-to-RISC-V64](https://github.com/saicogn/ThreadX-to-RISC-V64) — порт ThreadX · 8★
- [Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK](https://github.com/Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK) — bare-metal на двух ядрах без SDK · 11★
- [zuki/xv6-milkv-duo](https://github.com/zuki/xv6-milkv-duo) — xv6 on Duo · 7★
- [jiegegena/milkv-sg2002-xv6](https://github.com/jiegegena/milkv-sg2002-xv6) — xv6 on SG2002
- [Lam920/xv6-cv1800b](https://github.com/Lam920/xv6-cv1800b) — xv6 on CV1800B
- [Velcaen/Myxv6-milkvduo-riscv](https://github.com/Velcaen/Myxv6-milkvduo-riscv) — портирование xv6-riscv на Duo 256M (SG2002 / C906): руководство по портированию на китайском на 15 КБ (четыре этапа: UART → прерывания → файловая система) и разбор различий · 0★
- [rota1001/milkv-baremetal-toolkit](https://github.com/rota1001/milkv-baremetal-toolkit) — генерация bare-metal образа одной командой · 8★
- [PeterForth/MILKV-FORTH](https://github.com/PeterForth/MILKV-FORTH) — Forth на Duo · 8★
- [xingrz/milkv-duo-zephyr-mailbox-example](https://github.com/xingrz/milkv-duo-zephyr-mailbox-example) — обмен через mailbox между Zephyr и Linux
- [DivByDiamond/OnyxOS](https://github.com/DivByDiamond/OnyxOS) — монолитное ядро RISC-V на Rust (около 272 KB вместе с загрузчиком на C++ и самодостаточным компилятором C); содержит драйверы платформы SG2000, среди целевых плат указан Duo S · 0★
- [iceice666/slime_os](https://github.com/iceice666/slime_os) — пользовательское пространство на Rust `no_std` поверх upstream seL4; цель `riscv64-sel4-milkv-duo` включает конфигурацию seL4 для cv1800b-duo, скрипт упаковки полезной нагрузки в загрузочный FIT для Duo и журналы запуска на реальной плате в режиме S, остальная проверка пока идёт на QEMU aarch64 · 3★
- [allegro0132/vibeos](https://github.com/allegro0132/vibeos) — написанное на Rust capability-secure ядро с единым адресным пространством, среди целевых плат — Milk-V Duo (CV1800B): фиксированная раскладка памяти, Sv39, UART0/PLIC, тактовая частота 25 МГц, штатные microSD/DWMAC и DWC2 USB host (HID, CDC-ECM), сборка FIT/SD-образов поверх официального Buildroot SDK; 2026-08-11 базовая приёмка пройдена на реальной плате CV1800B (самотест 388 из 388, DHCP и восемь TCP-потоков через USB-сетевую карту, 11 проверок SSH); поддерживается только одно ядро C906B, C906L и SMP не поддерживаются, образы пока не публикуются — работа идёт, это не готовый релиз · 1★
- [Czzqq/ziggurat](https://github.com/Czzqq/ziggurat) — ZigguratOS: учебная RISC-V ОС с ядром на Zig и пользовательским пространством на Rust `no_std`; Duo S — полноценная цель: `make duos` собирает S-mode-пейлоад для большого ядра C906 (S-mode, Sv39, один hart, DW APB UART, встроенный initramfs; заменяет `LOADER_2ND` в FIP поверх SDK FSBL + OpenSBI, без U-Boot), `make duos-smallcore` — ядро для малого ядра C906L в нативном M-mode без MMU (UART shell, tmpfs/devfs), при этом код ядра общий с QEMU virt. Реализованы физические страницы и куча, fork/exec/wait, планировщик по таймеру, VFS, реестр устройств и базовый SMP; shell поддерживает `<`, `>` и `|`, а также потоковый `wc -c`; `tools/run_syscheck.py` прогоняет регрессии syscall, часов и сохранности данных · 2★
- [neri/poe](https://github.com/neri/poe) — POE («POE is Not an Operating System»): эксперимент по ранней разработке ОС, работает только в S-mode, без многозадачности, с минимальной защитой памяти и остановкой при исключении; в таблице платформ для Milk-V Duo и Duo 256M отмечены как реализованные загрузка, последовательная консоль через SBI, USB-клавиатура, таймер, panic handler и блочные устройства USB/SD, причём блочный ввод-вывод SD проверен на реальных Duo 64M/256M. Компактный материал о том, как устроен минимальный рантайм RISC-V S-mode · 3★
- [pengzechen/avatar-next](https://github.com/pengzechen/avatar-next) — Avatar OS: 64-битное freestanding-ядро для AArch64 / RISC-V 64 / x86_64 с ABI системных вызовов Linux; среди целевых плат — SG2002 (LicheeRV Nano / Milk-V Duo S): конфигурация `PLATFORM=sg2002-riscv64` уже работает на реальной плате, rootfs на SD-карте через sdblk, одно ядро, без расширения H. В том же ядре — busybox и динамический musl-userland, ext4/FAT, lwIP, собственные классы RT-планирования (FIFO/RR 1..99, вложенные PI-цепочки, RT throttling), виртуализация (расширение H RISC-V) под QEMU; документация по плате описывает последовательную консоль, создание карты, включение и ожидаемый вывод, MIT · 9★
- [riscv-vela-os/vela](https://github.com/riscv-vela-os/vela) — Vela: небольшая монолитная ОС для RISC-V, написанная на Zig, основанная на архитектуре и интерфейсах xv6; целевые платформы — Duo 64M (CV1800B), Duo 256M (SG2002, C906 RV64GC, 256 MiB DRAM) и QEMU virt. Ядро включает виртуальную память Sv39, планирование процессов, таймеры PLIC/SBI, журналируемую ФС, компактный встроенный TCP/IP (с DHCP-сервером) и пользовательский sshd (вход по паролю, exec и pty-сессии); на Duo USB-сеть по умолчанию CDC-NCM + DHCP (можно переключить на RNDIS). v1.0.0 (2026-12-26) — первый релиз; v1.1.0 (2026-12-27) добавляет драйвер SDHCI PIO и постоянную корневую ФС microSD p2 на 768 MiB в цельном образе для Duo 64M, 6-воркерный sshd (rekey, проброс портов, SFTP, legacy SCP) и bash-подобный shell, включает `vela-top` и `vela-ed`, а также пример `vela-httpd`. В Releases выложены цельные образы и `boot.sd` для Duo 64M и Duo 256M; `zig build duo-image` по-прежнему собирает FIT `boot.sd` под официальную загрузочную цепочку; MIT; проверено на реальной Duo 64M, на Duo 256M не тестировалось · 0★

**Инструментальные цепочки и окружение сборки**

- [aidancrowther/Milk-V-Duo-Docker-Compile](https://github.com/aidancrowther/Milk-V-Duo-Docker-Compile) — Docker-образ с предустановленной инструментальной цепочкой · 24★
- [ejortega/milkv-host-tools](https://github.com/ejortega/milkv-host-tools) — сборка кросс-цепочки riscv64 musl из исходников SDK V2 через crosstool-ng в Docker; в Releases лежат готовые tarball для amd64 и arm64, версия привязана к SDK V2 v2.0.0 — пригодится, когда готовые бинарники host-tools не запускаются на новых дистрибутивах · 1★
- [Tosainu/docker-milkv-duo-linux](https://github.com/Tosainu/docker-milkv-duo-linux) — сборка Linux в контейнере
- [boberace/milkv_duo_dc](https://github.com/boberace/milkv_duo_dc) — VS Code Dev Container
- [kitnerboy/milkv-duo-buildroot](https://github.com/kitnerboy/milkv-duo-buildroot) — Buildroot BSP в стиле mainline
- [jorgencorrea/milkv-duos-v2](https://github.com/jorgencorrea/milkv-duos-v2) — возвращает поддержку Arduino в SDK V2: то, что было в ветке `arduino` версии V1 и отсутствовало в V2 — драйвер `cvitek_remoteproc`, зарезервированная память с узлом `c906l_rproc` в device tree и демон `burnd` — оформлено тремя патчами для `git am`, проверено на реальном Duo S (SSH, последовательная консоль, загрузка скетчей); поддержка pinpong пока в работе · 0★
- [prejudicing/triton2tpu](https://github.com/prejudicing/triton2tpu) — Triton2TPU (v0.2.0rc1): компилятор C++/MLIR, превращающий поддерживаемые статические программы Triton в пакеты развёртывания для CV181X / Duo S. Python-фронтенд выдаёт настоящий TTIR, контракты вызова и замороженные веса, C++/MLIR анализирует SSA, индексацию памяти, маски, циклы и свёртки и строит Top IR, после чего официальный бэкенд TPU-MLIR выдаёт BF16 `.cvimodel` — без импорта ONNX. Адаптированный Triton ResNet18 проверен на железе; 2026-12-05 на 1000 реальных изображениях официальный ONNX и собственный маршрут дали Top-1 57,4% при совпадении предсказаний 99,8%; сохраняются TTIR/Top/TPU/IR бэкенда и логи сборки · 0★
- [Muhammad-Yunus/DuoS_Vision_Studio](https://github.com/Muhammad-Yunus/DuoS_Vision_Studio) — визуальная встраиваемая IDE для Duo S: на холсте React Flow собираются гетерогенные конвейеры OV5647 → VI → ISP → VPSS → TPU/NMS → OSD → VENC → RTSP → Mailbox/IPC и FreeRTOS/8051, с DRC в реальном времени (совместимость шин, изоляция доменов большого ядра / малого ядра / 8051, конфликты pinmux J3/J4, бюджет 256 МБ ION), генерацией кода для всех ядер (`main.c`, `CMakeLists.txt`, `pinmux_setup.sh`, `freertos_app.c`, `mcu8051_main.c`, ручные правки в Monaco сохраняются), управлением моделями TPU (загрузка `.cvimodel`/`.onnx`/`.pt` и скрипты конвертации TPU-MLIR), терминалом UART через Web Serial, проверкой RTSP и развёртыванием по SSH/SCP; хост — Linux или Windows + WSL 2 · 1★

**Драйверы и периферия**

- [hexdump0815/linux-cvitek-cv18xx-kernel](https://github.com/hexdump0815/linux-cvitek-cv18xx-kernel) — дерево ядра от сообщества (источник ядра для многих образов)
- [leafpmpmp/sg200x-camera-dkms](https://github.com/leafpmpmp/sg200x-camera-dkms) — DKMS-пакет драйверов камеры SG200x из mainline (`cv1800-csi2`, `cv1800-vi`); Armbian встраивает их в своё ядро. Проверено на Duo S с Linux 7.2 на обоих ядрах: Camera Module 3 / v1 на J2, Milk-V CAM-GC2083 на J1 (только riscv64) · 0★
- [ret7020/CVI_HW_OpenCV](https://github.com/ret7020/CVI_HW_OpenCV) — порт OpenCV с ускорением на NPU · 7★
- [pavelanni/gpiod-milkvduo](https://github.com/pavelanni/gpiod-milkvduo) — примеры использования libgpiod · 3★
- [Satharus/I2C-WiringX-Milk-V](https://github.com/Satharus/I2C-WiringX-Milk-V) — работа с I²C через wiringX · 2★
- [KuLvo/milk-v_duo_oled_driver](https://github.com/KuLvo/milk-v_duo_oled_driver) — драйвер OLED 0,96 дюйма · 3★
- [queenkjuul/aic8800-milkv-duos](https://github.com/queenkjuul/aic8800-milkv-duos) — поддержка AIC8800 WiFi+BT
- [GrootLiu/milkv-duo-rtl8723du](https://github.com/GrootLiu/milkv-duo-rtl8723du) — порт WiFi RTL8723DU
- [harshareddy1611/milkv-duo-s-baremetal-drivers](https://github.com/harshareddy1611/milkv-duo-s-baremetal-drivers) — bare-metal GPIO/UART для Duo S
- [wanghengZzz/Milkv-Duo-FreeRTOS-DMA](https://github.com/wanghengZzz/Milkv-Duo-FreeRTOS-DMA) — FreeRTOS DMA HAL
- [qtopie/mt7603u](https://github.com/qtopie/mt7603u) — драйвер mac80211 для MediaTek MT7603U (USB 802.11n 2T2R): каркас на C плюс логика на `no_std` Rust; на Duo S (SG2000, Linux 5.10.4 musl) проверены перечисление USB, загрузка прошивки, сканирование и RSSI, режим AP и monitor; в README описана кросс-сборка под дерево ядра из Duo SDK · 4★
- [open-ep/PIXPAPER-213-M](https://github.com/open-ep/PIXPAPER-213-M) — монохромный (4 градации) модуль электронной бумаги 2,13 дюйма, интерфейс SPI, поддержка частичного обновления, GPL-3.0; в репозитории есть руководство по подключению и драйверу для Duo 256M, а также материалы для плат Pico, Zephyr и Arduino · 2★

**Практические проекты**
- [tidesense](https://github.com/HumpbackLab/tidesense) — стерео визуально-инерционная одометрия на SG2002 (собственная плата, не Duo 256M): два глобальных затвора OV9281 плюс IMU SC7U22, SchurVINS с визуальной коррекцией 20 Гц и предсказанием 200 Гц, плюс сравнение с OpenVINS, калибровка и средства работы с датасетами; VIO работает на Cortex-A53 и загружается только с SD-карты. Аппаратная часть открыта под CC BY-NC-SA 4.0 (ссылка в README репозитория) · 142★

- [pavelanni/milkv-duo-experiments](https://github.com/pavelanni/milkv-duo-experiments) — набор экспериментов на Go · 27★
- [driver1998/DiscEmu](https://github.com/driver1998/DiscEmu) — эмулятор CD-ROM на Duo · 11★
- [0x1iii1ii/Pwn-V-Duo](https://github.com/0x1iii1ii/Pwn-V-Duo) — порт эксплойта PPPwn · 6★
- [aceraoc/MilkV-Duo_TPU](https://github.com/aceraoc/MilkV-Duo_TPU) — примеры инференса на TPU · 8★
- [xmdjy/milkv-car](https://github.com/xmdjy/milkv-car) — умная машинка на базе Duo
- [Arielfoever/milkv-duo-yolo11](https://github.com/Arielfoever/milkv-duo-yolo11) — развёртывание YOLO11
- [Basicname/SG200x_GC2083_Yolov8_11](https://github.com/Basicname/SG200x_GC2083_Yolov8_11) — развёртывание YOLOv8/11 + GC2083 в одном файле
- [chius-cc/globi-v](https://github.com/chius-cc/globi-v) — система компьютерного зрения для помощи слабовидящим на Duo S
- [f3jry/milkv-duo-xmrsigner](https://github.com/f3jry/milkv-duo-xmrsigner) — порт холодного кошелька Monero на Duo
- [sdwood68/MilkV_Duo_S_Camera](https://github.com/sdwood68/MilkV_Duo_S_Camera) — узел камеры с поддержкой Frigate / Home Assistant
- [ar90n/ptp-server-milkv-duos](https://github.com/ar90n/ptp-server-milkv-duos) — сервер точного времени PTP
- [avalitan/MilkV-Duo-S-NTP-UPS-Server](https://github.com/avalitan/MilkV-Duo-S-NTP-UPS-Server) — мониторинг NTP + NUT UPS
- [vojinvukcevic/boot-time-optimization-milkv](https://github.com/vojinvukcevic/boot-time-optimization-milkv) — полный разбор ускорения холодной загрузки с 14,1 s до 3,2 s
- [manio/milkv-duos-hwcodec-test](https://github.com/manio/milkv-duos-hwcodec-test) — минимальный самотест аппаратного кодека H.264 на Duo S: напрямую вызывает libsys / libvenc / libvdec из cvi_mpi, минуя VI/VPSS/VO, кодирует синтетические кадры и декодирует их обратно для сравнения PSNR (по умолчанию 1280×720, 60 кадров); измерено на образе Buildroot (ядро 5.10.4) · 0★
- [Tom-game-project/MilkV-DuoS-rust-tpu-example](https://github.com/Tom-game-project/MilkV-DuoS-rust-tpu-example) — матричные вычисления на TPU из Rust на Duo S: Makefile сам подтягивает host-tools, tpu-sdk-sg200x и tpu-mlir, собирает .cvimodel из ONNX, кросс-компилирует Rust под riscv64 musl и копирует на плату через scp · 0★
- [lukaszsobala/duos-camera](https://github.com/lukaszsobala/duos-camera) — подробный отчёт о запуске CAM-GC2083 на Duo S: 1080p при 29.7 fps на J1, драйверы уже в основной ветке Armbian (PR #10936), H.265 пока в работе · 0★
- [leafpmpmp/duos-detect](https://github.com/leafpmpmp/duos-detect) — детекция людей на YOLO11 на Duo S с Camera Module 3: 60 fps, 35 мс от кадра до результата, JSON API / SSE / MJPEG-превью, пакеты Debian и служба systemd · 0★
- [wsdmzz/SG2000-Hand-Gesture-Recognition](https://github.com/wsdmzz/SG2000-Hand-Gesture-Recognition) — полный отчёт о распознавании жестов на Duo S (SG2000, 512 МБ): захват с GC2083 → детекция руки → 21 ключевая точка → классификация жеста → поток MJPEG/RTSP, включая официальный маршрут TDL SDK по ключевым точкам и конвертацию ONNX→cvimodel для самостоятельно обученной модели YOLOv8-pose; в журнале проблем два жёстких вывода — `convertPixelFormat` из TDL принимает только INT8/UINT8 (для своих FP32-моделей нужен голый cviruntime), а `CONFIG_PWM_CVITEK` делит `clk_fpll` с TPU, поэтому с включённым PWM вывод по ключевым точкам рассыпается (загружать ядро без PWM); приложены журнал проверок #0-#128, рабочий baseline `boot.sd` и скрипты SSH в один запуск, MIT · 0★
- [cybersyn-stm/milkv-duo-256-yolov5_s-gesture](https://github.com/cybersyn-stm/milkv-duo-256-yolov5_s-gesture) — полный конвейер распознавания пяти жестов (one/two/three/four/five) на Duo 256M / Duo S (SG200x, TPU CV181x): собственный набор из 1645 обучающих и 554 проверочных изображений (пустой фон как негативы для подавления ложных срабатываний), YOLOv5s экспортируется в ONNX с 9 выходами и квантуется в INT8 symmetric через TPU-MLIR v1.28.1 — при конвертации выходы нужно переупорядочить в `[obj,cls,bbox]` ключом `--output_names`, иначе старый `CVI_TDL_Detection` не сработает; две программы на C для платы (пакетная обработка одиночных снимков и живая камера GC2083), измерено 73,8 мс/кадр (13,6 fps с учётом декодирования и NMS), Top-1 100% и ноль ложных срабатываний на фоне на 200 проверочных изображениях (предел в пределах того же распределения); приложены руководства TDL SDK, матрица ошибок и скрипт оценки одним запуском · 0★
- [ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S](https://github.com/ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S) — нативный ROS 2 Humble на нано-дроне Crazyflie 2.1 через самодельную плату расширения (BT-MV Duo 01 Deck) с Duo Module 01 (SG2000): Crazyflie отдаёт ориентацию по UART2 на 100 Гц, мост на rclpy на единственном ядре C906 публикует `/joint_states` через DDS с измеренной частотой 35–45 Гц (510 мВт на всю плату), а RViz2 на удалённом ПК повторяет ориентацию в реальном времени; тот же образ работает и на отдельной Duo S, в комплекте схема / трассировка / BOM, руководство сборки с нуля и готовый образ на Zenodo · 1★
- [brolando1/auto-uav-milkv](https://github.com/brolando1/auto-uav-milkv) — готовый комплект для автономного пролёта ворот на Crazyflie 2.x (AI-deck + ToF deck): вывод, управление полётом, обнаружение столкновений и дообучение выполняются на Duo S, а ПК только мостит Crazyradio, показывает картинку и передаёт нажатия клавиш. JPEG с GAP8 и кадры ToF с STM32 приходят на Duo S по WiFi AI-deck (плата — единственный клиент), контур управления 33 Гц с обходом препятствий; после столкновения последние 90 кадров кольцевого буфера сохраняются как датасет, классификатор дообучается, новые веса подменяются на ходу, а вывод во время обучения падает до ~1 Гц. Обрыв потока, пропажа нажатий и падение ПК имеют отдельные failsafe-сценарии (зависание через 0,3–1 с, посадка через 2–3 с, собственный сторожевой таймер Crazyflie снимает моторы примерно за 500 мс). На плате используется образ Debian 13 riscv64 от scpcom (вендорное ядро 5.10), torch / onnxruntime ставятся только из apt — pip-колёс для riscv64 нет · 0★
- [aa-proxy/aa-proxy-rs](https://github.com/aa-proxy/aa-proxy-rs) — проводной и беспроводной прокси Android Auto на Rust, в списке поддерживаемых плат — Milk-V Duo S: на Duo S используется аппаратный кодек H.264 из вендорской `cvi_mpi` (`overlay_hw_accel = "cvi"`, нужны модули `cvi_vc_driver` и прошивка в `/usr/share/fw_vcodec`), которые уже входят в образ Buildroot; при недоступности аппаратного кодека включается программный · 525★
- [Laikulo/milkv-ups](https://github.com/Laikulo/milkv-ups) — внешнее дерево Buildroot, собирающее образ с NUT для Duo (CV1800B, загрузка с SD-карты), — мониторинг UPS в минимальной системе: buildroot 2025.02 LTS и контейнерное окружение сборки (ccache, отдельный каталог dl, отображение UID), фрагменты конфигурации объединяются через `confload` · 1★
- [vooon/odin-os](https://github.com/vooon/odin-os) — внешнее дерево Buildroot для полётного контроллера Odin: собирает загрузочную цепочку, ядро, корневую файловую систему и систему обновления через USB с A/B-слотами для плат CV1800B / SG2002; сейчас загружается на Milk-V Duo (CV1800B) собственной загрузочной цепочкой, обновляется по USB, путь от камеры до энкодера работает, прошивка малого ядра ещё не запущена · 0★
- [hitsan/duo-lab](https://github.com/hitsan/duo-lab) — два эксперимента на Duo (CV1800B, 64 МБ): `vcamera` превращает плату в USB UVC-камеру (говорите в микрофон — нарисованный рот двигается), `sobel` делит обнаружение краёв изображения между ядром Linux и ядром RTOS; сборка через инструментарий duo-examples · 0★
- [xuyifeng77/dianzi-shixun-digital-twin](https://github.com/xuyifeng77/dianzi-shixun-digital-twin) — учебный проект «Четырёхглазый край»: две платы Duo 256M (SG2002, 256 МБ, расширяемо до четырёх) работают как граничные визуальные узлы, Arduino UNO — как слой жёсткого реального времени; сравниваются две архитектуры — вывод на периферии или в центре. На стороне Duo запускается детекция лиц TDL (`scrfd_768_432_int8_1x.cvimodel`), а скрипт-мост `duo_bridge` v1.5.2 отправляет результаты на PC-дашборд по HTTP по JSON-схеме; прилагаются 29 офлайн-юнит-тестов и библиотека свидетельств · 0★
- [Lam920/ghibi_music_player](https://github.com/Lam920/ghibi_music_player) — музыкальная шкатулка в стиле Гибли на Duo (CV1800B): GIF на SPI-панели ST7789 1,56″ 240×320, звук через ЦАП PCM5102 (I2S), время от RTC DS3231 (I2C); три демона связаны шиной событий на Unix-сокете — `event_bus` на epoll реализует pub/sub, `display_manager` пишет заранее сконвертированные кадры `.bin` прямо в `/dev/fb0` (умеет переключаться на часы/календарь), `music_player` через TinyALSA меняет трек вслед за GIF и регулирует громкость усилением АЦП CV1800B; в комплекте конвертер GIF→`.bin` и заметки о патчах ядра для framebuffer ST7789 и DS3231 · 0★
- [RetroCoreLabs/nd100x](https://github.com/RetroCoreLabs/nd100x) — эмулятор мини-ЭВМ Norsk Data ND-100 на C с полноценным терминалом, отладчиком и инструментами инспекции SINTRAN OS; в Releases лежит `nd100x-linux-riscv64.tar.gz` для RISC-V 64 musl, собранный кросс-компилятором из Milk-V `host-tools` и проверенный в `qemu-user-static`, ориентирован на Duo (CV1800B / C906); в RISC-V-сборке второй CPU ND-500 по умолчанию отключён — плата слишком мала для обоих · 2★
- [Shmeeeh/CS4250-Project](https://github.com/Shmeeeh/CS4250-Project) — учебный проект «мини-аркадный автомат»: изначально всё планировали запускать на Duo S, но у платы нет HDMI, а высокое разрешение плюс эмуляция оказались слишком тяжёлыми, поэтому Duo S стал платой-энкодером контроллера — ядро Arduino (`remoteproc0`) опрашивает десять аркадных входов на гребёнке J3 (`INPUT_PULLUP`, антидребезг 5 мс) и при каждом изменении состояния отправляет 3-байтовый пакет `[0xAA, старший, младший]` через `UART1_TX` (Pin 18) на Raspberry Pi 3, где Python-мост `uinput` превращает его в виртуальный геймпад; позже удалось заставить Linux-ядро Duo S эмулировать USB-геймпад через USB-C — отклик лучше, этот путь и выбран · 0★
- [lspecian/milkv-duo-experimentations](https://github.com/lspecian/milkv-duo-experimentations) — практический журнал и набор экспериментов на Duo (CV1800B, 64 МБ) от чистой SD-карты до SSH: панель метрик Prometheus `duo-metrics` на Rust только со std (температура CPU, память, top, датчик температуры в комнате, FreeRTOS, на `:8080`), почтовый ящик между Linux и ядром FreeRTOS `duo-mbox`, векторные тесты RVV 0.7.1 `duo-vector` и эмулятор ленточного накопителя, где microSD на SPI — это лента: ядро FreeRTOS выступает приводом, а Rust-хост на Linux — виртуальной ленточной библиотекой (формат SIMH `.tap`, интерфейсы в терминале и браузере); все Rust-инструменты кросс-компилируются `cargo build --release` под `riscv64gc-unknown-linux-musl`; в `fip/` — патчи к FreeRTOS из SDK, применяемые по порядку через `git am` (вендорский `fip.bin` в репозиторий не входит, его нужно собрать из публичного SDK v1.1.4); код MIT · 0★
- [TechnoTUT/dmx-gateway](https://github.com/TechnoTUT/dmx-gateway) — прототип шлюза Art-Net → DMX512 для Duo (CV1800B, 64 МБ): `artnet2dmx` принимает Art-Net по UDP 6454 и выдаёт кадры DMX512 через UART2 (`/dev/ttyS2`) и трансивер LTC485CN8; 7 тестов на псевдотерминале в `make test` проходят, проект собрали под riscv64 и запускали на Duo, проверив запуск и ошибочные пути; схема подключения и BOM спроектированы по даташитам, но плата не собрана и не проверена, а мультиплексирование выводов UART2 и реальный тайминг DMX не измерены (UART-клок Duo не даёт ровно 250000 бод, см. `docs/design.md`) — это проект плюс работающее ПО, а не готовое изделие; MIT · 0★
- [weilinfox/a7r5-milkv-duo-bridge](https://github.com/weilinfox/a7r5-milkv-duo-bridge) — офлайн-загрузка и резервное копирование только для чтения для камеры Sony A7R V на Duo (CV1800B / Duo 256M): 40-контактный разъём через схему согласования уровней 1,8 В подключается к 15-контактному последовательному порту Multi и выполняет инъекцию в RAM через BootROM, а USB Host соединяется с боковым USB Type-C камеры (пересборкой можно вернуть USB 2.0 переднего ряда Multi) и работает в Fastboot на 480 Мбит/с; автозапуск при включении по умолчанию только читает, после передачи сбрасывает кэш страниц и перечитывает данные для двойной проверки SHA-256 + SHA-512 с записью `SHA256SUMS.txt` / `SHA512SUMS.txt`, а синий светодиод мигает кодами состояния. Четыре части: `uart-boot` (Linux-ядро + точные тайминги ядра C906), `usb-fastboot` (хост-утилита на чистом C), `camera-payload` (AArch64-загрузчик `fastboot.bin`, около 24.8 КиБ) и `system` (автозапуск в Buildroot и развёртывание одной командой по SSH), плюс 4 338 хост-тестов; 32-битный код разблокировки BootROM не вшит и вводится вручную по ссылке из исходного репозитория; хост-часть MIT, загрузчик GPL-2.0-only · 0★
- [chuckyemsys/duos-eldercare-ai](https://github.com/chuckyemsys/duos-eldercare-ai) — радиоприёмник для сна и голосовой компаньон на Gemini для пожилых на Duo S (тайский / английский): под Debian 13 работают Flask-интерфейс на :8080 и systemd-сервис, офлайн-MP3 или звук YouTube воспроизводятся по Bluetooth A2DP через PulseAudio 17, есть таймер сна от 30 минут до 6 часов с плавным затуханием; в README описаны четыре реальные ловушки и их решение — PipeWire из Debian 13 на C906 выдаёт инструкции RVV 1.0 и падает с SIGILL (переход на PulseAudio), отладочные логи AIC8800 забивают последовательный порт и держат SBC Bitpool на 2 (после приглушения возвращается 53), journald съедает 30% RAM (сжато до ~9 МБ), встроенный микрофон по HFP отдаёт 0 байт (нужен USB-микрофон); MIT · 0★

**Аппаратная часть и корпуса**

- [iyegoroff/milkv-duo-s-case](https://github.com/iyegoroff/milkv-duo-s-case) — параметрический корпус для 3D-печати для Duo S · 12★
- [pauleffect90/MilkVDuoKicad](https://github.com/pauleffect90/MilkVDuoKicad) — символы и посадочные места KiCad · 4★
- [Tosainu/milkv-duo-iob](https://github.com/Tosainu/milkv-duo-iob) — файлы проекта платы расширения IO
- [ambraglow/milkv-pi-template](https://github.com/ambraglow/milkv-pi-template) — шаблон KiCad для платы формата Raspberry Pi Zero HAT на Milk-V Duo: символы и посадочные места Duo (`MilkV_Duo.kicad_sym` / `MilkV_Duo.pretty`) плюс проект платы-носителя, размеченный по крепёжным отверстиям Pi Zero v1.3 HAT · 0★

---

## 11. Проекты на Gitee и китайские руководства

**Gitee (21 проект)**

- [tinylab/milkv-buildroot](https://gitee.com/tinylab/milkv-buildroot) — проект сборки Buildroot для зеркала сообщества TinyLab
- [tinylab/duo-buildroot-sdk](https://gitee.com/tinylab/duo-buildroot-sdk) — китайское зеркало официального SDK V1
- [tinylab/duo-examples](https://gitee.com/tinylab/duo-examples) — китайское зеркало официальных примеров
- [tinylab/i2c-lsm6dsr](https://gitee.com/tinylab/i2c-lsm6dsr) — пример работы с датчиком LSM6DSR по I²C
- [weilinfox/pinpong-milkv-duo-doc](https://gitee.com/weilinfox/pinpong-milkv-duo-doc) — pinpong на Duo · 3★
- [lan-ruixin/duo-buildroot-sdk](https://gitee.com/lan-ruixin/duo-buildroot-sdk) — личная ветка V1 с добавленными китайскими инструкциями по сборке
- [lan-ruixin/milkv-duo-rtl8723du](https://gitee.com/lan-ruixin/milkv-duo-rtl8723du) — поддержка WiFi/Bluetooth RTL8723DU
- [qhw136/milkv_duo_sdk](https://gitee.com/qhw136/milkv_duo_sdk) — расширенный SDK с LCD/тачскрином/WiFi/Bluetooth
- [zhidao101/Milkv_duo_Ubuntu_image](https://gitee.com/zhidao101/Milkv_duo_Ubuntu_image) — образы Ubuntu 22.04 для 256M и 512MB
- [tiberium/duosdk2yocto](https://gitee.com/tiberium/duosdk2yocto) — переделка SDK в сборку Yocto
- [tiberium/meta-milkv-duo-sdk](https://gitee.com/tiberium/meta-milkv-duo-sdk) — сопутствующий meta layer
- [fixxer2020/duo-multimedia-examples](https://gitee.com/fixxer2020/duo-multimedia-examples) — зеркало мультимедийных примеров
- [dongshan-community/DongShanPiExtboard](https://gitee.com/dongshan-community/DongShanPiExtboard) — плата расширения mini-ITX для Duo 256M
- [linux-proj/Milkv-duo_Cross_Compile_software](https://gitee.com/linux-proj/Milkv-duo_Cross_Compile_software) — предварительно собранные пакеты зависимостей для кросс-компиляции
- [atari/opencv-mobile](https://gitee.com/atari/opencv-mobile) — синхронизированное зеркало opencv-mobile (riscv64-musl, аппаратное декодирование JPG, MIPI CSI) · 5★
- [unicornx/riscv-operating-system-mooc](https://gitee.com/unicornx/riscv-operating-system-mooc) — код курса RVOS (портирован на Duo) · 541★
- [openeuler/UniProton](https://gitee.com/openeuler/UniProton) — примеры для большого и малого ядер, включая `demos/milkv-duo` · 73★ (репозиторий переехал на AtomGit)
- [k0059/duo-buildroot-sdk-v2](https://gitee.com/k0059/duo-buildroot-sdk-v2) — ветка sg200x-evb SDK V2
- [xju_kjc/duo-buildroot-sdk](https://gitee.com/xju_kjc/duo-buildroot-sdk) — полное зеркало SDK V1 (README на китайском/японском/английском)
- [jinghang/hos](https://gitee.com/jinghang/hos) — HOS: минимальная bare-metal система для Duo 256M (SG2002), использующая FSBL/OpenSBI/U-Boot из SDK: U-Boot загружает S-mode ядро по адресу `0x80200000` через FIT, и ядро печатает `Hello Hos` в UART. В комплекте драйвер ST7789V (240×320, SPI2) с опросом и растровый шрифт 16×32; в документации описаны отладка по JTAG (GP0~GP3 переводятся в режим 4-wire JTAG, используется CKLink + T-Head DebugServer) и обновление `boot.sd` через U-Boot `fatload`; тулчейн — урезанный [host-tools](https://gitee.com/jinghang/host-tools)
- [adrian-tobar/duos-buildroot-arm](https://gitee.com/adrian-tobar/duos-buildroot-arm) — ветка `ap_img` SDK V2 для Duo S: убраны модули мультимедиа/Bluetooth и лишние пользовательские утилиты ради уменьшения образа, настроены IPv6 и udhcpc, добавлены конфиги hostapd/dnsmasq и загрузочный скрипт `S99zz-ap-network` — на выходе сразу образ точки доступа Wi-Fi; по словам автора, сборка возможна на ARM-платформе

**Китайские руководства и статьи (23 материала)**

- 博客园 [milkv-duo 启动流程分析：手动构建 fip.bin [1/2]](https://www.cnblogs.com/maomaotou-thu/p/17765721.html) · [2/2](https://www.cnblogs.com/maomaotou-thu/p/17766024.html) · [手动构建 boot.sd](https://www.cnblogs.com/maomaotou-thu/p/17767315.html) — обязательно к прочтению, если хотите разобраться в цепочке загрузки
- 博客园 [Milk-V Duo S 使用报告](https://www.cnblogs.com/BiaoZyx/p/18956632) — от распаковки до проверки периферии, включая подводные камни
- 博客园 [大作业：milkv-duo 小车设计工作日志](https://www.cnblogs.com/Cybersites/p/18859275)
- 博客园 [小核引导 RTOS —— RISC-V C906](https://www.cnblogs.com/gaoyang3513/articles/18854508)
- 博客园 [集成构建流程之根文件系统 Buildroot](https://www.cnblogs.com/gaoyang3513/p/18854502) · [网络升级固件](https://www.cnblogs.com/gaoyang3513/p/18854509) · [以太网使用与配置](https://www.cnblogs.com/gaoyang3513/p/18854518) · [Docker 开发环境搭建](https://www.cnblogs.com/gaoyang3513/p/18854511)
- 博客园 [milkv duo 256M 使用 Debian 系统](https://www.cnblogs.com/GrootStudy/p/18225934)
- 博客园 [milkV-duo 的 Linux 开发环境搭建](https://www.cnblogs.com/yzh0526/p/18098794)
- 博客园 [milk-v duo 开机引导进入 rust 程序](https://www.cnblogs.com/longxiangam/p/19640491)
- 掘金 [milkv-duo 开发环境搭建 & 烧录](https://juejin.cn/post/7269416466314821668) · [打包 SDK 时遇到的问题及解决](https://juejin.cn/post/7269417409370505235) · [小奶板点灯 & sensor bring up](https://juejin.cn/post/7269644295588659261) · [image burn](https://juejin.cn/post/7269424598260334648) · [milkv 256duo 初品](https://juejin.cn/post/7355829021311238182) · [Превращаем Duo S в точку доступа Wi-Fi](https://juejin.cn/post/7712110170349027391)
- B 站专栏 [Milk-v Duo：35 块带 TPU 1GHz 的 Linux 开发板](https://www.bilibili.com/read/cv24253633) · [Linux 与 RTOS 双核开发实践](https://www.bilibili.com/read/cv27449966) · [Duo S 部署 PicoClaw 完整教程](https://www.bilibili.com/read/cv46804507) · [Ubuntu 20.04 详细编译环境搭建指南](https://www.bilibili.com/read/cv24743710)

> **CSDN и 知乎 пока отсутствуют**: в этой сети оба сайта отвечают 521 / 403 (прямой заход из браузера тоже блокируется), поэтому проверку «страница действительно существует» они не проходят, и непроверенные ссылки не добавляются. Вопросно-ответное сообщество RT-Thread `club.rt-thread.org` также блокируется WAF. Добавим, когда появится прямой доступ.

---

## 12. Как поддерживается этот указатель

- Каждый день в 14:00 автоматически выполняется инкрементальный обход сети (официальные релизы, новые страницы документации, новые видео, новые репозитории); при изменениях готовится обновление
- Принимаются только **работающие** ссылки; при каждом обновлении выполняется полная проверка ссылок, мёртвые ссылки удаляются или заменяются новыми адресами
- От видео требуется, чтобы в нём действительно использовалась плата семейства Duo; от проекта — чтобы репозиторий действительно поддерживал эти платы, а не просто упоминал их
- Включение в список не означает одобрения. Безопасность, лицензию и состояние поддержки сторонних образов и проектов оценивайте самостоятельно
- Если нашли пропущенный ресурс — создайте issue или PR; в PR размещайте материал в существующем разделе и указывайте поддерживаемые платы (Duo / Duo 256M / Duo S)

[Вернуться к списку языков](README.md)
