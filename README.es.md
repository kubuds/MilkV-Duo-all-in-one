# Índice de recursos de la familia Milk-V Duo (Duo · Duo 256M · Duo S)

Todos los recursos de la familia Milk-V Duo que hemos podido encontrar están reunidos en esta página: documentación oficial y hojas de datos, imágenes listas para descargar, SDK y cadenas de herramientas, proyectos de código abierto en GitHub y Gitee, y vídeos de Bilibili y YouTube en los que realmente se ha usado esta placa.

Esta página no copia ni replica ningún firmware ni documento: solo indica la fuente y el mantenedor. **Las imágenes y los proyectos de la comunidad no han sido probados ni respaldados por Milk-V**; antes de grabar una imagen, comprueba por tu cuenta el modelo de placa, el SoC, la memoria, el medio de almacenamiento y las notas de la versión.

> **Primero confirma qué placa tienes.** Las tres generaciones no son lo mismo: el Duo usa el CV1800B (64 MB de RAM), el Duo 256M usa el SG2002 (256 MB y un Cortex-A53 adicional) y el Duo S usa el SG2000 (512 MB, con Wi-Fi 6 / BT5 opcional y eMMC opcional). **El Duo original está marcado oficialmente como descatalogado (EOL)**; para proyectos nuevos conviene ir directamente al 256M o al Duo S.

---

## 1. Modelos y variantes

| Modelo | SoC | Memoria | Almacenamiento | Inalámbrico | Ethernet | TPU | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Duo** | CVITEK CV1800B | 64 MB | microSD o SD NAND integrada | No | 100M (PHY) | 0.5 TOPS@INT8 | Descatalogado (EOL) |
| **Duo 256M** | SG2002 | 256 MB | microSD o SD NAND integrada | No | 100M (PHY) | 1.0 TOPS@INT8 | En venta |
| **Duo S** | SG2000 | 512 MB | microSD + zócalo eMMC en placa | Wi-Fi 6 / BT5 **opcional** | 100M (RJ45, admite PoE HAT) | 0.5 TOPS@INT8 | En venta |
| **Duo Module 01** (módulo principal + placa de evaluación) | SG2000 | 512 MB | 8 GB eMMC integrada | Wi-Fi 6 / BT5.4 integrados | 2× 100M | 0.5 TOPS@INT8 | En venta |

**Las cuatro combinaciones del Duo S**: con o sin eMMC soldado × con o sin módulo Wi-Fi, cuatro SKU en total. Al comprar, fíjate bien en cuál de ellas indica la página del producto.

Las imágenes **solo se distinguen por el medio de arranque** (`-sd` / `-emmc`), no por el Wi-Fi: entre los siete archivos de la versión oficial v2.0.2 no hay ninguna imagen con la palabra wifi (véase la tabla siguiente). Por lo tanto:

- Los Duo S con y sin Wi-Fi usan la misma imagen; la función inalámbrica depende de si la placa lleva o no ese módulo
- Una placa con eMMC puede arrancar desde la tarjeta TF con la imagen `-sd` o grabar en el almacenamiento integrado con la `-emmc`
- Una placa **sin** eMMC solo puede usar la tarjeta TF

---

## 2. Dónde comprarla

La tienda de Kubuds (苦芽企业店) en Taobao tiene estas tres (la ficha requiere iniciar sesión en Taobao; los enlaces en sí devuelven 200):

- **Milk-V Duo 256M** (SG2002, 256 MB, sin Wi-Fi): https://item.taobao.com/item.htm?id=842972320584&skuId=5661357677549
- **Milk-V Duo S versión básica** (SG2000, 512 MB, sin Wi-Fi y sin eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544644
- **Milk-V Duo S Wi-Fi** (SG2000, 512 MB, con Wi-Fi 6 / BT, sin eMMC): https://item.taobao.com/item.htm?id=842237425635&skuId=5659147544645

Las dos entradas de Duo S son **dos SKU del mismo artículo** (mismo `id`, distinto `skuId`); al comprar, comprueba si el nombre del SKU incluye Wi-Fi. Ninguna lleva eMMC, así que para almacenamiento integrado hay que buscar una variante con eMMC. El Duo original (CV1800B) está descatalogado, por eso no hay enlace de compra.

Esta es la única parte comercial de la página; el resto solo apunta a las fuentes originales.

---

## 3. Documentación oficial, hojas de datos y material de hardware

**Sitio de documentación: índice página por página**

- Punto de partida: [visión general de la familia Duo y comparación de especificaciones](https://milkv.io/docs/duo/overview) (tabla completa de especificaciones de los cuatro productos y origen del aviso de EOL) · [portada del sitio de documentación](https://milkv.io/docs/duo/getting-started)
- Guías por placa: [Duo](https://milkv.io/docs/duo/getting-started/duo) · [Duo 256M](https://milkv.io/docs/duo/getting-started/duo256m) · [Duo S](https://milkv.io/docs/duo/getting-started/duos) · [Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- Encendido y grabación: [arranque del sistema](https://milkv.io/docs/duo/getting-started/boot) · [primera conexión y red por USB](https://milkv.io/docs/duo/getting-started/setup) · [tabla general de descarga de imágenes](https://milkv.io/docs/duo/getting-started/download) · [compilación con el SDK de Buildroot](https://milkv.io/docs/duo/getting-started/buildroot-sdk) · [instalación del controlador RNDIS en Windows](https://milkv.io/docs/duo/getting-started/windows-rndis-dirver)
- Doble núcleo y bajo nivel: [desarrollo en el núcleo auxiliar 8051](https://milkv.io/docs/duo/getting-started/8051core) · [desarrollo de RTOS en el núcleo pequeño](https://milkv.io/docs/duo/getting-started/rtoscore) · [compatibilidad con Arduino](https://milkv.io/docs/duo/getting-started/arduino) · [desarrollo de bajo nivel](https://milkv.io/docs/duo/low-level-dev) ([MIPI DSI](https://milkv.io/docs/duo/low-level-dev/mipi-dsi))
- Desarrollo de aplicaciones: [visión general](https://milkv.io/docs/duo/application-development) · [GPIO sysfs](https://milkv.io/docs/duo/application-development/gpio-sysfs) · [multiplexación de pines](https://milkv.io/docs/duo/application-development/pinmux) · [wiringX](https://milkv.io/docs/duo/application-development/wiringx) · [pinpong](https://milkv.io/docs/duo/application-development/pinpong) · [framework multimedia](https://milkv.io/docs/duo/application-development/multimedia)
- Cámaras: [cámara USB](https://milkv.io/docs/duo/camera/usb) · [sensor GC2083](https://milkv.io/docs/duo/camera/gc2083) · [ajuste de ISP (tuning)](https://milkv.io/docs/duo/camera/tuning)
- TPU y TDL: [introducción al TPU](https://milkv.io/docs/duo/application-development/tpu/tpu-introduction) · [introducción al TDL SDK](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-introduction) · YOLO: [v5](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov5) · [v8](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolov8) · [v11](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo11) · [v12](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-yolo12) · [detección de rostros](https://milkv.io/docs/duo/application-development/tdl-sdk/tdl-sdk-face-detection) · [detección de peatones](https://milkv.io/docs/duo/application-development/tdl-sdk/pedestrian-detection) · [detección de personas y mascotas](https://milkv.io/docs/duo/application-development/tdl-sdk/yolov8-person-pets-detection)
- Pruebas de modelos en la TPU (con el entorno Docker configurado según los pasos oficiales): [entorno Docker](https://milkv.io/docs/duo/application-development/tpu/tpu-docker) · [ResNet18](https://milkv.io/docs/duo/application-development/tpu/tpu-resnet18) · [MobileNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-mobilenetv2) · [GoogleNet](https://milkv.io/docs/duo/application-development/tpu/tpu-googlenet) · [DenseNet](https://milkv.io/docs/duo/application-development/tpu/tpu-densenet) · [SqueezeNet](https://milkv.io/docs/duo/application-development/tpu/tpu-squeezenet) · [ShuffleNetV2](https://milkv.io/docs/duo/application-development/tpu/tpu-shufflenetv2) · [YOLOv5](https://milkv.io/docs/duo/application-development/tpu/tpu-yolov5) — el propio capítulo de TPU advierte que para desarrollar de verdad conviene usar el TDL SDK
- Placas de expansión IO: [visión general de la IO Board](https://milkv.io/docs/duo/io-board) · [Duo S PoE HAT](https://milkv.io/docs/duo/io-board/duos-poe-hat) · [placa IO con Ethernet USB](https://milkv.io/docs/duo/io-board/usb-ethernet-iob)
- Conexión de accesorios (documentos oficiales de Accessories, todos con el Duo S como ejemplo): [Pico-8SEG-LED, visualizador de segmentos](https://milkv.io/docs/duo/Accessories/Pico-8SEG-LED) · [Pico-ePaper-2.13, papel electrónico](https://milkv.io/docs/duo/Accessories/Pico-ePaper-2.13) · [pantalla TFT-ST7789](https://milkv.io/docs/duo/Accessories/ST7789)
- [microservo DF9GMS de 180°](https://milkv.io/docs/duo/Accessories/df9gms180) · [sensor de temperatura y humedad DHT22](https://milkv.io/docs/duo/Accessories/dht22)
- Recursos y avances del ecosistema recopilados por el fabricante: [tabla de recursos útiles](https://milkv.io/docs/duo/useful-resources) · [estado del soporte en el kernel principal](https://milkv.io/docs/duo/resources/mainline) · [situación del soporte upstream](https://milkv.io/docs/duo/resources/upstream-status) · [framework multimedia MMF](https://milkv.io/docs/duo/resources/mmf) · [OpenCV Mobile](https://milkv.io/docs/duo/resources/opencv-mobile) · [SPILVGL](https://milkv.io/docs/duo/resources/spilvgl) · [Visuino](https://milkv.io/docs/duo/resources/visuino) · [notas de xyzdims](https://milkv.io/docs/duo/resources/xyzdims)
- [Código fuente del sitio de documentación](https://github.com/milk-v/milkv.io) — si hay errores en la documentación o quieres añadir traducciones, envía un PR aquí

**Páginas de producto**

- [Duo (página de la familia)](https://milkv.io/duo) · [Duo S](https://milkv.io/duo-s) · [Duo Module 01](https://milkv.io/duo-module-01)
- El Duo 256M no tiene página de producto propia; sus especificaciones están en la página de la familia y en la [documentación](https://milkv.io/docs/duo/getting-started/duo256m)

**Archivos de hardware y manuales de los chips**

- [duo-files](https://github.com/milkv-duo/duo-files) — repositorio oficial de archivos de las placas: esquemáticos, hojas de datos, planos mecánicos y serigrafía
- Esquemáticos: [Duo](https://github.com/milkv-duo/duo-files/blob/main/duo/hardware/duo-schematic-v1.2.pdf) · [Duo 256M](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/hardware/duo-256m-v1.01-schematic.pdf) · [Duo S](https://github.com/milkv-duo/duo-files/blob/main/duo-s/hardware/duo_s_SCH_v1.1.pdf)
- Hojas de datos: [CV1800B/CV1801B en inglés](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-en.pdf) ([en chino](https://github.com/milkv-duo/duo-files/blob/main/duo/datasheet/CV1800B-CV1801B-Preliminary-Datasheet-full-zh.pdf)) · [SG2002 en chino](https://github.com/milkv-duo/duo-files/blob/main/duo-256M/datasheet/SG2002_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 en chino](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_Preliminary_Datasheet_V1.0-alpha_CN.pdf) · [SG2000 TRM en inglés](https://github.com/milkv-duo/duo-files/blob/main/duo-s/datasheet/SG2000_TRM_V1.0-alpha.pdf)
- [Página de publicaciones de documentación de Sophgo](https://github.com/sophgo/sophgo-doc/releases) — canal oficial de la documentación de los chips upstream

---

## 4. Imágenes oficiales y grabación

Todas las imágenes oficiales se basan en Buildroot y se dividen en dos líneas, V1 y V2. **Para el Duo de 64 MB se recomienda V1** (los ejemplos de IA de V2 no funcionan en 64 MB); para el Duo 256M y el Duo S, usa V2.

### V2 (recomendada para Duo 256M / Duo S) · [v2.0.2, 2026-12-25](https://github.com/milkv-duo/duo-buildroot-sdk-v2/releases)

| Archivo | Placa | Medio de arranque | Biblioteca C / arquitectura |
| --- | --- | --- | --- |
| `milkv-duo-musl-riscv64-sd_v2.0.2.img.zip` | Duo | Tarjeta TF | musl / riscv64 |
| `milkv-duo256m-musl-riscv64-sd_v2.0.2.img.zip` | Duo 256M | Tarjeta TF | musl / riscv64 |
| `milkv-duo256m-glibc-arm64-sd_v2.0.2.img.zip` | Duo 256M | Tarjeta TF | glibc / arm64 (vía A53) |
| `milkv-duos-musl-riscv64-sd_v2.0.2.img.zip` | Duo S | Tarjeta TF | musl / riscv64 |
| `milkv-duos-glibc-arm64-sd_v2.0.2.img.zip` | Duo S | Tarjeta TF | glibc / arm64 (vía A53) |
| `milkv-duos-musl-riscv64-emmc_v2.0.2.zip` | Duo S (requiere eMMC) | eMMC integrada | musl / riscv64 |
| `milkv-duos-glibc-arm64-emmc_v2.0.2.zip` | Duo S (requiere eMMC) | eMMC integrada | glibc / arm64 |

Los siete archivos de v2.0.2 (2026-12-25) se corresponden uno a uno con los de v2.0.1: solo cambia la versión en el nombre de archivo a `v2.0.2`; las secciones Change log y Known Issues de las notas de la versión oficial siguen siendo marcadores de posición (`...`).

### V1 · [v1.1.4, 2024-11-22](https://github.com/milkv-duo/duo-buildroot-sdk/releases)

| Archivo | Placa | Medio de arranque |
| --- | --- | --- |
| `milkv-duo-sd-v1.1.4.img.zip` | Duo | Tarjeta TF |
| `milkv-duo256m-sd-v1.1.4.img.zip` | Duo 256M | Tarjeta TF |
| `milkv-duos-sd-v1.1.4.img.zip` | Duo S | Tarjeta TF |
| `milkv-duos-emmc-v1.1.4.zip` | Duo S (requiere eMMC) | eMMC integrada |
| `arduino-milkv-duo-sd-v1.1.4.img.zip` y otras 3 variantes (4 en total) | Las tres placas | Misma regla de nombres, imágenes con Arduino preinstalado |

### Puntos clave de la grabación

- Imágenes para tarjeta TF: descomprime y escribe con balenaEtcher o `dd`; inserta la tarjeta y enciende. **SSH y la tarjeta de red USB-NCM vienen activados por defecto; la contraseña de root es `milkv`**
- Imágenes para eMMC: **no** se graban como las de tarjeta TF. En el Duo S hay que mantener pulsada la tecla Recovery, conectar la placa al ordenador con un cable Type-C y grabar por USB con `usb_dl.exe` de CVITEK (Windows) o con la herramienta `CviBurn`; antes de grabar, quita siempre la tarjeta TF
- El Duo S tiene un **conmutador de arranque ARM / RISC-V**; si el firmware y el conmutador no coinciden, no arranca. Si el primer carácter del registro serie es `C`, el arranque fue desde RISC-V; si es `B`, desde ARM
- En el Duo S, el Type-C (USB-NCM) y el Type-A (USB HOST) **no pueden usarse a la vez**; se alternan mediante el enlace simbólico `/mnt/system/usb.sh`

---

## 5. Imágenes de terceros (mantenidas por la comunidad, por placa)

La página oficial de descargas incluye una [tabla de imágenes de terceros](https://milkv.io/docs/duo/getting-started/download); aquí están ordenadas por placa para poder abrirlas directamente.

### Duo (CV1800B, 64 MB)

- [Espejo de Fedora 41](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo/images/latest/) — mantenido por Fedora-V Force, que sigue el despliegue upstream
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) — scripts de compilación de imágenes; también sirven para el Duo 256M
- [Generador de imágenes Debian / Ubuntu](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — úsalo si quieres crear tus propias imágenes
- [Debian 13 (trixie, solo para 64 MB, versión de TechnoTUT)](https://github.com/TechnoTUT/milkv-duo-debian) — un conjunto de scripts de creación con imágenes ya hechas: desde v0.2.0 el kernel por defecto es Linux 6.12 LTS mainline (unos 20 MB ocupados tras el arranque, 33 MB utilizables), ION a cero, USB-C como adaptador NCM; `KERNEL=vendor ./build.sh` cambia al kernel 5.10 del fabricante, sin cámara ni TPU
- [Arch Linux](https://community.milkv.io/t/arch-linux-on-milkv-duo-milkv-duo-arch-linux/329) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1) · [imagen completa de Debian](https://community.milkv.io/t/milkv-duo-duo-debian-full-7z-519m-download/862)
- [OpenWrt / VizOS](https://github.com/Pillar1989/VizOS) · [Zephyr (núcleo auxiliar)](https://github.com/kinsamanka/milkv-zephyros) · [capa de Yocto](https://github.com/kinsamanka/meta-milkv)
- [RT-Thread cvitek BSP](https://github.com/RT-Thread/rt-thread/tree/master/bsp/cvitek) ([guía de programación de RT-Thread en RISC-V](https://riscv-rtthread-programming-manual.readthedocs.io/zh-cn/latest/)) · [port de ThreadX](https://github.com/saicogn/ThreadX-to-RISC-V64)

### Duo 256M (SG2002)

- [Espejo de Fedora 41](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/Duo256M/images/latest/)
- [Debian (Fishwaldo / sophgo-sg200x-debian)](https://github.com/Fishwaldo/sophgo-sg200x-debian/releases/tag/v1.4.0) — última versión v1.4.0 (2024-06-01), añade soporte de eMMC para el Duo S
- [Debian sid (scpcom / sophgo-sg200x-debian)](https://github.com/scpcom/sophgo-sg200x-debian/releases) — cubre tanto el Duo 256M como el Duo S (imágenes para tarjeta SD y eMMC); actual v1.9.36 (2026-12-30): sin cambios en el kernel, la lista de paquetes de la imagen objetivo añade openssh-client, BSP actualizado a adca27c; v1.9.35 (2026-12-28): sin cambios en el kernel, las fuentes apt de sg200x añaden el repositorio updates, las dependencias se reinstalan tras apt autoremove para evitar que se eliminen bibliotecas, la compilación funciona sin qemu-*-static mediante qemu-user-binfmt, versión de python3 de board-support actualizada, ttyd recibe un parche de cmake_minimum_required 3.6, tinyalsa pasa a compilarse en cruz con la toolchain del SDK, nuevo complemento python3-zipp, BSP sube a 52960e7 y forky se añade a la lista de distribuciones; v1.9.34 (2026-12-21): sin cambios en el kernel, ustreamer sube a 70aad35, el complemento ttyd solo se compila si está habilitado, y maixcam2-python3 y nodesource-npm de nanokvmpro solo se instalan en jammy / noble; v1.9.33 (2026-12-20): sin cambios en el kernel, el complemento python3 añade python3-installer y el BSP de la familia ax620e (MaixCAM2 / NanoKVM Pro) sube a 35562d8; v1.9.32 (2026-12-19): sin cambios en el kernel, kvmd de PiKVM actualizado a v4.234 y ustreamer a v6.67, versión BSP 1.0.90, y añadida una variante de kvmd para nanokvm-pro; v1.9.31 (2026-12-15) actualizó complementos (nanokvm-pro 1.2.16, ustreamer, maixcam2); v1.9.30 (2026-12-04) subió el git ref del kernel 5.10 a a5ca71a, y v1.9.29 (2026-12-04) añadió las opciones de kernel 6.6 / 6.18 y habilitó la extensión RISC-V V en Duo 256M, Duo S y LicheeRV Nano
- [Ubuntu 22.04](https://github.com/ambraglow/milkv-duo-ubuntu) · [Arch Linux](https://community.milkv.io/t/debian-arch-linux-on-milkv-duo-256m-milkv-duo-256m-debian-arch-linux/1110) · [Alpine Linux](https://github.com/cwt/duo-buildroot-sdk/releases/tag/poc1)

### Duo S (SG2000)

- [Espejo de Fedora 41](https://mirror.iscas.ac.cn/fedora-riscv/dl/Milk-V/DuoS/images/latest/) — cuenta por defecto `root` / contraseña `riscv`
- [Debian (scpcom)](https://github.com/scpcom/sophgo-sg200x-debian/releases) — dos juegos de cuentas: `root`/`rv` y `debian`/`rv`; actual v1.9.36 (2026-12-30)
- [Debian 13 (CorBian)](https://github.com/corcor-org/CorBian) — solo para el Duo S: Debian 13 (Trixie) riscv64 sobre Linux 7.3.10 con Linux en el C906 y RTOS en el C906L en paralelo; repositorio APT firmado con GPG, `corbian-doctor`, `corbian-update` (copia antes de actualizar, rollback a nivel de paquete) y `corbian-boot-config`; última v0.3.1 (2027-01-01): corrige la cuenta root bloqueada de las imágenes v0.3.0 (cuenta inicial root, contraseña corcor, cambio forzado en el primer inicio de sesión), habilita Bluetooth AIC8800 por defecto (bluez 5.82 + servicio `corbian-btattach`), `corbian-c906l` 0.1.3 usa la ruta de bloqueo `/run/corbian-c906l` y el repositorio APT está disponible en corbian.corcor.org/apt desde el 2027-01-01; imagen SD `CorBian-DuoS-riscv64-sd.img.xz`, paquete USB de grabación eMMC y `SHA256SUMS`
- [NuttX (lupyuen)](https://github.com/lupyuen/nuttx-sg2000/releases) — imagen lista para ejecutar NuttX en el Duo S
- [Armbian](https://www.armbian.com/milkv-duos-arm/) · [versión RISC-V](https://www.armbian.com/milkv-duos-riscv/) — desde 26.11.3 del 2026-11-25 pasó de soporte comunitario (CSC) a Standard oficial: imágenes separadas para ARM y RISC-V, kernel edge 7.3.6, Ubuntu 26.04 / Debian 13 Minimal

---

## 6. SDK, cadenas de herramientas y ejemplos

- Código fuente del SDK: [Buildroot SDK V1](https://github.com/milkv-duo/duo-buildroot-sdk) · [Buildroot SDK V2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) · [herramientas de compilación del host](https://github.com/milkv-duo/host-tools)
- [duo-examples](https://github.com/milkv-duo/duo-examples) — ejemplos oficiales en C/C++: [parpadeo de GPIO](https://github.com/milkv-duo/duo-examples/tree/main/blink) · [I²C](https://github.com/milkv-duo/duo-examples/tree/main/i2c) · [SPI](https://github.com/milkv-duo/duo-examples/tree/main/spi) · [guía de uso de controladores de periféricos (PDF)](https://github.com/milkv-duo/duo-examples/blob/main/adc/PeripheralDriverOperationGuide_en.pdf)
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) (multiplexación de pines) · [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) (port de wiringX) · [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) (LVGL sobre framebuffer) · [duo-accessories](https://github.com/milkv-duo/accessories) (accesorios oficiales)
- Arduino: [núcleo oficial archivado](https://github.com/milkv-duo/duo-arduino) (el repositorio ya apunta a [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · [ejemplos de Arduino para Duo](https://github.com/milkv-duo/duo-arduino-examples)
- Herramientas del lado del SoC: [SDK TPU para CV180X](https://github.com/milkv-duo/tpu-sdk-cv180x) · [SDK TPU para SG200X](https://github.com/milkv-duo/tpu-sdk-sg200x) · [conversión de modelos TPU-MLIR](https://github.com/milkv-duo/tpu-mlir)
- TDL (ejemplos de aprendizaje profundo): [CV180X / Duo](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) · [SG200X / Duo 256M y Duo S](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) · [ejemplos TDL del SDK V2](https://github.com/milkv-duo/duo-tdl-examples) · [despliegue de YOLO](https://github.com/milkv-duo/duo-yolo-deployment)
- Multimedia: [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples)

---

## 7. Organización oficial, comunidad e interacción

- [Organización de milkv-duo en GitHub](https://github.com/milkv-duo) — aquí están el SDK oficial, los ejemplos y los archivos de hardware
- [Categoría Duo de la comunidad Milk-V](https://community.milkv.io/c/duo/5) — el lugar principal para preguntas y experiencias
- [Documentación de la placa de evaluación Duo Module 01](https://milkv.io/docs/duo/getting-started/duo-module-01)
- El antiguo `forum.sophgo.com` ya no es accesible (la conexión falló en una prueba real en octubre de 2026); el material del chip se obtiene ahora de [sophgo-doc](https://github.com/sophgo/sophgo-doc/releases)

---

## 8. Vídeos: Bilibili (73)

Se comprobó uno por uno que cada página existe (HTTP 200) y que el título o la descripción remiten realmente a la familia Duo; las reproducciones son una instantánea del día en que se añadió cada entrada (2026-10-31 para las anteriores) y solo sirven como referencia de popularidad.

**Serie de 东东老师 (eastdong) — la más adecuada para empezar desde cero**

- 《零压力上手 RISC-V：东东老师带你玩转 milk-v duo》01. RVOS on Duo — [BV1vm421E7R6](https://www.bilibili.com/video/BV1vm421E7R6/) · 9578
- 02. RT-Thread on Duo — [BV1ym411z7Qo](https://www.bilibili.com/video/BV1ym411z7Qo/) · 3558
- 04. Camera 和 YOLOv5 图像识别 — [BV1mt421A7tL](https://www.bilibili.com/video/BV1mt421A7tL/) · 2972
- 05. TPU 使用 — [BV1Wi421Q7b4](https://www.bilibili.com/video/BV1Wi421Q7b4/) · 2171
- 06. 完结（补讲 Duo 256M 的新变化）— [BV1Fx4y1W7x9](https://www.bilibili.com/video/BV1Fx4y1W7x9/) · 2212

**苦芽科技 — la cadena completa del curso oficial del Duo S**

- 00. 认识 Milk-V Duo S — [BV1PNDoYeEpT](https://www.bilibili.com/video/BV1PNDoYeEpT/) · 2307
- 01. Windows 下安装及启动 — [BV1u3DYYGES7](https://www.bilibili.com/video/BV1u3DYYGES7/) · 376
- macOS 下安装及启动 — [BV1U5qqYUEAm](https://www.bilibili.com/video/BV1U5qqYUEAm/) · 233
- 02. SPI 演示 — [BV1vYqHYnE8G](https://www.bilibili.com/video/BV1vYqHYnE8G/) · 186

**Iniciación y análisis**

- 35 块带 TPU、1GHz 的 Linux 开发板，还玩啥树莓派（科学中国）— [BV19h4y1t7Ct](https://www.bilibili.com/video/BV19h4y1t7Ct/) · 19 000
- 镜像烧写教程：带 TPU 的 RISC-V Linux 板（斑梨电子）— [BV1uM4y1n763](https://www.bilibili.com/video/BV1uM4y1n763/) · 9098
- 能跑轻量 AI 的最便宜 RISC-V Linux 开发板？Duo 64M（捡个肥仔上战场）— [BV11w411j71u](https://www.bilibili.com/video/BV11w411j71u/) · 9365
- RISC-V 峰会现场 Duo 开箱（半导体都市隶人 Ayla）— [BV1oh4y1K724](https://www.bilibili.com/video/BV1oh4y1K724/) · 8415
- 野生的开发板性能再强又有何用，软件适配稀烂：Duo 256M 尝试 Arduino 彻底失败（沈洁 Eacc）— [BV1sZZHYdEPP](https://www.bilibili.com/video/BV1sZZHYdEPP/) · 8026 ← **análisis negativo, merece la pena verlo**
- 35 元的 milkv-duo Linux 单片机还要啥自行车（开源社区的二掌柜）— [BV1tM4y1Y7kh](https://www.bilibili.com/video/BV1tM4y1Y7kh/) · 2792
- 学习 RISC-V 能跑 Debian & Linux 的最便宜开发板之一（蘭雅 sRGB）— [BV1XQ4y1E7Tj](https://www.bilibili.com/video/BV1XQ4y1E7Tj/) · 3054
- 好玩！RISC-V duo256M 开发板测玩（蘭雅 sRGB）— [BV1Zw411V7bK](https://www.bilibili.com/video/BV1Zw411V7bK/) · 2257
- 麻雀虽小五脏俱全：超高性价比开发板 Milk-V Duo S（qinyunti）— [BV1hyKmzJEw5](https://www.bilibili.com/video/BV1hyKmzJEw5/) · 664
- 刷机教程：Milk-V Duo S 512MB（斑梨电子）— [BV1ez421z7r2](https://www.bilibili.com/video/BV1ez421z7r2/) · 938

**Preparación del entorno y grabación**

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

**Periféricos, pantalla y doble núcleo**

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

**Portes de sistemas**

- 在 Duo 上运行 ThreadX（谁说现在是冬天呢）— [BV1yi421C7SK](https://www.bilibili.com/video/BV1yi421C7SK/) · 419
- 在小核上运行 Zephyr OS（谁说现在是冬天呢）— [BV1uK421Y7x9](https://www.bilibili.com/video/BV1uK421Y7x9/) · 435
- 在 Duo 256M 上运行 Arch Linux（谁说现在是冬天呢）— [BV1j8yyYTEp2](https://www.bilibili.com/video/BV1j8yyYTEp2/) · 1274
- 在 Duo S 上启动 NuttX（悲伤的黑山羊）— [BV1RMUeYjELe](https://www.bilibili.com/video/BV1RMUeYjELe/) · 75
- 罗君：Duo 的 UniProton 适配（PLCT 内部报告）（lazyparser）— [BV1RD421G773](https://www.bilibili.com/video/BV1RD421G773/) · 903
- Duo S 启动！（谁说现在是冬天呢）— [BV1Bm421N72y](https://www.bilibili.com/video/BV1Bm421N72y/) · 564
- 使用 Wi-Fi 连接 Duo S（谁说现在是冬天呢）— [BV11r421T7Sk](https://www.bilibili.com/video/BV11r421T7Sk/) · 318
- 在 Duo S 上部署 Caddy 服务器（谁说现在是冬天呢）— [BV1poBzYQEoC](https://www.bilibili.com/video/BV1poBzYQEoC/) · 214
- Duo 256M 部署相册文件管理器和博客笔记（蘭雅 sRGB）— [BV1cC4y1e7uk](https://www.bilibili.com/video/BV1cC4y1e7uk/) · 1455
- Diario de desarrollo de GameOS: un sistema propio que ejecuta Doom y reproduce vídeos de Bilibili por BV a través de un cliente «pequeña televisión» integrado (我的大可乐呢; el autor no indica el modelo de placa) — [BV1iZx46BEV7](https://www.bilibili.com/video/BV1iZx46BEV7/) · 38
- 【Milk-V Duo】Milk-V Duo u-boot 支持 tftp 下载 kernel（谁说现在是冬天呢）— [BV1SWHGehE4c](https://www.bilibili.com/video/BV1SWHGehE4c/) · 146
- 【Milk-V Duo】创建自定义 BL33 镜像并引导 RISC-V 操作系统（谁说现在是冬天呢）— [BV1umbweDEnK](https://www.bilibili.com/video/BV1umbweDEnK/) · 228
- 【Milk-V Duo】为 Duo256M 编写一个最简单的内核模块（驱动）（谁说现在是冬天呢）— [BV1kPW7eqEGu](https://www.bilibili.com/video/BV1kPW7eqEGu/) · 546
- 【Milk-V Duo】在 Duo 上运行 OpenWrt 系统（谁说现在是冬天呢）— [BV1z9YRecEVk](https://www.bilibili.com/video/BV1z9YRecEVk/) · 329
- milkv-duo 支持的 simple_http_server_python 简单文件服务器（蘭雅 sRGB）— [BV1KF411r7no](https://www.bilibili.com/video/BV1KF411r7no/) · 608

**IA / visión**

- Duo 256M 锁头测试：官方脚本跑人脸检测并拉流到电脑（Judehahh）— [BV1w4421A7A2](https://www.bilibili.com/video/BV1w4421A7A2/) · 36 000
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

## 9. Vídeos: YouTube (54)

Sitio extranjero: hace falta un proxy para abrirlo; también se comprobó uno por uno que la página existe y que el contenido trata realmente del Duo.

**Análisis y primeros pasos**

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
- Anh cốt đơ Review — análisis en vietnamita: unboxing, conectores y primeras impresiones (el título afirma 50 veces el rendimiento de un Arduino por unos 200 000 dong) — [BNv4HiiqCZ8](https://www.youtube.com/watch?v=BNv4HiiqCZ8) · Duo

**Iniciación, grabación y red**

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
- Longdilo — tutorial en portugués: hacer parpadear el LED de la placa en C tras configurar Linux — [lVJ-aOWjy44](https://www.youtube.com/watch?v=lVJ-aOWjy44) · Duo

**Periféricos e IA**

- Anton Maltsev — Is it good for computer vision? How to start a neural network on it — [dkIVDOd_Fa4](https://www.youtube.com/watch?v=dkIVDOd_Fa4) · Duo
- Mark Birss — Milk-V Duo USB input ST7789 240×240 SPI display — [Swo-zJ6brQI](https://www.youtube.com/watch?v=Swo-zJ6brQI) · Duo
- Sonny Cruz — I²C demo, source in the description — [85uglOz48Pg](https://www.youtube.com/watch?v=85uglOz48Pg) · Duo
- Sonny Cruz — RC servo demo using PWM — [1u2LZJWPtNU](https://www.youtube.com/watch?v=1u2LZJWPtNU) · Duo
- Leigh — Duo + CAM-GC2083: fix RTSP streaming to VLC — [PjiUDsoWCvo](https://www.youtube.com/watch?v=PjiUDsoWCvo) · Duo
- Muhammad Yunus — YOLOX inference on Duo S using TDL SDK + VPSS — [wzUTGK4TuqA](https://www.youtube.com/watch?v=wzUTGK4TuqA) · Duo S
- RISC-V Developers — S1E3 Enjoy RISC-V with Milk-V Duo: LED, DHT22 and DF9GMS — [IGVcgQISmaw](https://www.youtube.com/watch?v=IGVcgQISmaw) · Duo

**Portes de sistemas y proyectos completos**

- Muhammad Yunus — RT-Thread on Duo S: the best RTOS for cheap RISC-V? — [WjWM5YoAq-c](https://www.youtube.com/watch?v=WjWM5YoAq-c) · Duo S
- RISC-V Developers — S1E2 Enjoy RISC-V with Milk-V Duo: RT-Thread — [B7EXWE6l9xE](https://www.youtube.com/watch?v=B7EXWE6l9xE) · Duo
- Chris McDonough — NixOS 71: NixOS on RISC-V (Milk-V Duo / Duo 256M) — [-ydXjEWUlGE](https://www.youtube.com/watch?v=-ydXjEWUlGE) · familia Duo
- admin ka — Running Ubuntu glibc 24.04.4 on the Duo 256M — [0Dqbdtjt8Ro](https://www.youtube.com/watch?v=0Dqbdtjt8Ro) · Duo 256M
- 福田重夫 — Running Linux on the Duo 256M (RISC-V + ARM) — [Ga3HX-d8GHQ](https://www.youtube.com/watch?v=Ga3HX-d8GHQ) · Duo 256M
- Nch-Lab — Milk-V Duo 256M を買ったので Linux を動かしてみる — [tcAqYCwbqeU](https://www.youtube.com/watch?v=tcAqYCwbqeU) · Duo 256M
- Mark Birss — Duo 256 CyberDeck LoRa communicator (TLMVC) — [9qOJ3fKwfC0](https://www.youtube.com/watch?v=9qOJ3fKwfC0) · Duo 256M
- Lup Yuen Lee — #RISCV #Sophgo SG2000 Debian CoreMark: 2,470 (#MilkV Duo S) — [ql8hauB3Cyo](https://www.youtube.com/watch?v=ql8hauB3Cyo) · Duo S
- Trey Dahlberg — Doom on the Duo S — [ZidiVE5-7M4](https://www.youtube.com/watch?v=ZidiVE5-7M4) · Duo S
- Julian DeVante — Project Blue OS Alpha 1.5 update (Duo S) — [5p_DkVa_BQE](https://www.youtube.com/watch?v=5p_DkVa_BQE) · Duo S
- hgfullspec — Duo 256M mueve una matriz WS2812 de 16×10 como teletipo de noticias RSS: el núcleo Linux descarga los titulares y el núcleo FreeRTOS controla 160 LED — [X6sXmO1LhgM](https://www.youtube.com/watch?v=X6sXmO1LhgM) · Duo 256M
- Julian DeVante — actualización de Project Blue OS V1.7 (Duo S) — [Zqdmpxj7mmo](https://www.youtube.com/watch?v=Zqdmpxj7mmo) · Duo S

---

## 10. Proyectos de código abierto en GitHub

Clasificados por uso. El número de estrellas y la fecha del último commit son una instantánea del 2026-10-31 y cambian con el tiempo; los marcados como «oficiales» son repositorios de la organización milkv-duo.

**SDK, firmware y herramientas oficiales**

- [duo-buildroot-sdk](https://github.com/milkv-duo/duo-buildroot-sdk) — SDK oficial de Buildroot V1 (Duo/CV1800B) · 495★
- [duo-buildroot-sdk-v2](https://github.com/milkv-duo/duo-buildroot-sdk-v2) — SDK oficial V2 (Duo 256M / Duo S, SG200x) · 154★
- [duo-examples](https://github.com/milkv-duo/duo-examples) — ejemplos oficiales de periféricos en C/C++ · 159★
- [duo-sdk](https://github.com/milkv-duo/duo-sdk) — SDK de compilación cruzada para el host (duo-app-sdk) · 5★
- [host-tools](https://github.com/milkv-duo/host-tools) — cadena de herramientas gcc del host precompilada · 9★
- [duo-pinmux](https://github.com/milkv-duo/duo-pinmux) — herramienta de configuración de la multiplexación de pines · 7★
- [duo-wiringx](https://github.com/milkv-duo/duo-wiringx) — port de wiringX para el Duo · 11★
- [duo-multimedia-examples](https://github.com/milkv-duo/duo-multimedia-examples) — ejemplos de la cadena multimedia · 6★
- [duo-lvgl-fb-demo](https://github.com/milkv-duo/duo-lvgl-fb-demo) — LVGL sobre framebuffer · 10★
- [duo-arduino](https://github.com/milkv-duo/duo-arduino) — compatibilidad oficial con Arduino (archivado, apunta a [sophgo-arduino](https://github.com/kubuds/sophgo-arduino)) · 20★
- [duo-arduino-examples](https://github.com/milkv-duo/duo-arduino-examples) — ejemplos de Arduino
- [duo-tdl-examples](https://github.com/milkv-duo/duo-tdl-examples) — ejemplos TDL del SDK V2 · 13★
- [cvitek-tdl-sdk-sg200x](https://github.com/milkv-duo/cvitek-tdl-sdk-sg200x) — ejemplos del TDL-SDK para SG200x · 30★
- [cvitek-tdl-sdk-cv180x](https://github.com/milkv-duo/cvitek-tdl-sdk-cv180x) — ejemplos del TDL-SDK para CV180x
- [tpu-sdk-sg200x](https://github.com/milkv-duo/tpu-sdk-sg200x) — SDK TPU para SG200x · 5★
- [tpu-sdk-cv180x](https://github.com/milkv-duo/tpu-sdk-cv180x) — SDK TPU para CV180x
- [tpu-mlir](https://github.com/milkv-duo/tpu-mlir) — conversión de modelos TPU-MLIR · 9★
- [duo-yolo-deployment](https://github.com/milkv-duo/duo-yolo-deployment) — ejemplos de despliegue de YOLO
- [milkv-duo-linux](https://github.com/milkv-duo/milkv-duo-linux) — árbol del kernel oficial · 1★
- [milkv-duo-u-boot](https://github.com/milkv-duo/milkv-duo-u-boot) — árbol de U-Boot oficial · 4★
- [milkv-duo-opensbi](https://github.com/milkv-duo/milkv-duo-opensbi) — port oficial de OpenSBI · 2★
- [milkv-duo-smallcore-freertos](https://github.com/milkv-duo/milkv-duo-smallcore-freertos) — FreeRTOS en el núcleo pequeño C906 · 17★
- [duo-8051](https://github.com/milkv-duo/duo-8051) — ejemplos para el núcleo 8051 integrado · 8★

**Documentación oficial y material de hardware**

- [duo-files](https://github.com/milkv-duo/duo-files) — repositorio general de esquemáticos, hojas de datos y planos mecánicos · 203★
- [accessories](https://github.com/milkv-duo/accessories) — documentación de accesorios oficiales · 14★
- [milkv.io](https://github.com/milk-v/milkv.io) — código fuente del sitio web y de la documentación · 4★
- [sophgo-doc](https://github.com/sophgo/sophgo-doc) — canal de publicación de la documentación del chip upstream
- [datasheet-en](https://github.com/taspenwall/datasheet-en) — traducción al inglés de la hoja de datos del SG2002 · 5★
- [riscv-rtthread-programming-manual](https://github.com/flyingcys/riscv-rtthread-programming-manual) — código de acompañamiento de «RISC-V 编程指南：基于 RT-Thread 与 Milk-V Duo» · 10★
- [MilkV-Duo-Resources](https://github.com/robtech21/MilkV-Duo-Resources) — recopilación de recursos
- [johandevlabs/milk-v-duo-s-notes](https://github.com/johandevlabs/milk-v-duo-s-notes) — notas de experimentos con el Duo S · 5★
- [Mirrorium227/MilkvDuo_Basic](https://github.com/Mirrorium227/MilkvDuo_Basic) — resolución de problemas y ejemplos para el CV1800B
- [imagineeeinc/things-on-milkv-duo](https://github.com/imagineeeinc/things-on-milkv-duo) — usar Nim en el Duo
- [NatTuck/sg2000-hints](https://github.com/NatTuck/sg2000-hints) — apuntes y diapositivas de clase sobre el SG2000 (Milk-V Duo S): desde grabar la imagen de Fishwaldo y ejecutar Arduino en el segundo núcleo hasta GPIO / I2C / TPU / NPU / FreeRTOS, memoria física y consumo, con notas sobre el port al Oz64 · 1★

**Arranque y firmware**

- [u-boot/u-boot](https://github.com/u-boot/u-boot) — la línea principal ya incluye `board/sophgo/milkv_duo` · 5309★
- [sg_boot](https://github.com/platform-system-interface/sg_boot) — cargador de arranque para CV1800B/SG200x escrito en Rust · 12★
- [gtxzsxxk/milkv-duo-firmware-fsbl](https://github.com/gtxzsxxk/milkv-duo-firmware-fsbl) — implementación de FSBL · 6★
- [Taumille/uboot-milkv](https://github.com/Taumille/uboot-milkv) — fork comunitario del repositorio oficial de u-boot desaparecido
- [NixVegas/sophgone](https://github.com/NixVegas/sophgone) — omisión del arranque seguro mediante la ROM enmascarada del SG2000/SG200x: un único `fip.bin` políglota secuestra tanto la BootROM del A53 como la del C906, obtiene ejecución en EL3 / modo M antes de la verificación y luego carga NixOS en el núcleo que selecciona el strap de GPIO; el aviso de seguridad nombra el Milk-V Duo S y el Duo Module 01 como afectados, y la ROM no se puede parchear · 4★
- [slopization/u-boot-cv181x](https://github.com/slopization/u-boot-cv181x) — un único árbol de código con U-Boot v2026.04 y OpenSBI v1.8.1 para SG2002 (Duo 256M / Duo S): las entradas DTS de la placa, la herramienta de ensamblado de FIP y los blobs de firmware del fabricante viven en `firmware/`, empaquetado como receta Debian 3.0 (quilt); los ocho parches quilt anteriores pasaron a ser commits del código, así que la receta hoy no lleva ninguno · 0★

**Distribuciones e imágenes de sistema**

- [armbian/build](https://github.com/armbian/build) — ya incluye las placas `milkv-duos-riscv` / `milkv-duos-arm` · 5499★
- [Fishwaldo/sophgo-sg200x-debian](https://github.com/Fishwaldo/sophgo-sg200x-debian) — la compilación original de Debian para SG200x (Duo 256M / Duo S / LicheeRV Nano), sin actualizaciones desde noviembre de 2024; el fork mantenido activamente es el de scpcom · 219★
- [ambraglow/milkv-duo-ubuntu](https://github.com/ambraglow/milkv-duo-ubuntu) — Ubuntu para el Duo · 68★
- [olivaw448/milkv-duo-s-512mb-debian](https://github.com/olivaw448/milkv-duo-s-512mb-debian) — Debian para Duo S 512MB (con WiFi/Bluetooth/USB host/cámara) · 11★
- [eznix86/milkv-duo-s-alpine-linux](https://github.com/eznix86/milkv-duo-s-alpine-linux) — Alpine para el Duo S · 9★
- [BiaoZyx/Alpenglow](https://github.com/BiaoZyx/Alpenglow) — port de Alpine Linux para el Duo S: conserva el kernel, el device tree y el bootloader oficiales y sustituye el espacio de usuario por Alpine aarch64 (musl) con apk / OpenRC / wpa_supplicant / Dropbear; las imágenes llegan hasta v1.1.2 (2026-12-13: correcciones de arranque, prompt de shell rehecho y ocho herramientas POSIX de zv-shkit; sin cambios en el kernel, se puede pasar directamente desde v1.1.1; unos 12 MB, con archivo de suma de comprobación `.sha256`), el rootfs es fijo de 768 MB y se amplía en caliente con el único comando `all growfs`; desde v1.1 `build.sh` es interactivo por defecto y exige elegir un perfil de placa (`--list-boards` los lista, `--board` omite la pregunta) · 0★
- [hkcfs/alpine-milk-v](https://github.com/hkcfs/alpine-milk-v) — imágenes Alpine para el Duo 256M (SG2002): compilación con Docker que genera en una pasada las variantes RISC-V (C906) y ARM64 (A53) y sigue la última versión de Alpine · 0★
- [CrocNet/duo-docker-builder](https://github.com/CrocNet/duo-docker-builder) — compilación de imágenes Ubuntu con Docker · 9★
- [logicethos/Milk-V_Duo_Linux2SD](https://github.com/logicethos/Milk-V_Duo_Linux2SD) — compila y escribe directamente en la tarjeta · 21★
- [RawFish69/ubuntu-milkv-duos](https://github.com/RawFish69/ubuntu-milkv-duos) — Ubuntu 22.04 para el Duo S
- [draftbottle/Milkv-duo-openwrt](https://github.com/draftbottle/Milkv-duo-openwrt) — OpenWrt basado en VizOS
- [draftbottle/milkv-duos-feeds](https://github.com/draftbottle/milkv-duos-feeds) — feed de OpenWrt de terceros para el Duo S (SG2000 / CV1813H), una compilación por núcleo: ARM64 (Cortex-A53, target `sophgo/cv1813h_arm64`) y RISC-V (C906, `sophgo/cv1813h`); basado en OpenWrt 25.12.7 y mainline Linux 7.3, con LuCI, dnsmasq, firewall4 y firmware WiFi AIC8800 SDIO; el kernel 7.3 no es el que trae 25.12.7, así que hay que instalar además la configuración de kernel de `generic/` y los parches de empaquetado de `patches/`; el diseño de la SD es 128 MiB FAT boot más 320 MiB ext4 rootfs, y genera `milkv-duo-arm64.img` y `milkv-duo-riscv64.img`; publicadas imágenes v1.0 (2026-12-31, `milkv-duos-openwrt-arm64.img` y `milkv-duos-openwrt-riscv64.img`, ~450 MB cada una), compiladas localmente en WSL Ubuntu 22.04 porque la compilación automática de GitHub Actions falla y falta arreglarla; no es un feed oficial de OpenWrt · 0★
- [Pillar1989/VizOS](https://github.com/Pillar1989/VizOS) — proyecto OpenWrt / VizOS
- [georgewhewell/nixos-nanokvm](https://github.com/georgewhewell/nixos-nanokvm) — configuración de NixOS para SG2000/SG2002
- [kinsamanka/meta-milkv](https://github.com/kinsamanka/meta-milkv) — capa de Yocto / OpenEmbedded
- [cybersyn-stm/milkv_duo_sdk](https://github.com/cybersyn-stm/milkv_duo_sdk) — SDK V2 personalizado para el Duo 256M (SG2002): el núcleo grande C906B ejecuta Linux y el pequeño C906L ejecuta RT-Thread, arrancados de forma independiente por el FSBL; añade un driver WiFi RTL8188FU con modo AP vía hostapd, sincronización de reloj con DS3231 RTC (I2C1), un servicio web integrado y un overlay de reconocimiento de gestos con YOLOv5, y corrige el problema de propietario del sistema de archivos raíz al compilar como usuario no root · 0★
- [beitlab-inc/beitlab-os-milkv-duo-sdk](https://github.com/beitlab-inc/beitlab-os-milkv-duo-sdk) — imagen y cadena de herramientas de robótica para el Duo S (MIT, 0.4.1): diez parches sobre el SDK oficial añaden el controlador `remoteproc` del C906L, memoria reservada, un fragmento DTS y un overlay del rootfs; la imagen incluye un asistente serie de Wi-Fi en J22 (115200 8N1), un usuario normal `beitlab` con sudo y acceso SSH por clave pública, además de ejemplos de PlatformIO: el ELF para C906 se compila en el PC y solo se reinicia el núcleo pequeño, mientras Linux y la sesión SSH siguen en marcha; la imagen SD 0.4.1 se compiló en local y pasó las pruebas de aceptación en un Duo S (2026-11-19), pero aún no hay GitHub Release publicada · 0★
- [queenkjuul/milkv-duo-snap](https://github.com/queenkjuul/milkv-duo-snap) — gadget snaps «classic» para crear tarjetas Ubuntu con `ubuntu-image`: ramas `-src` y precompiladas separadas para el Duo S (`duos`) y el Duo 256M (`duo256m`), que se referencian en el YAML como `type: prebuilt`; la receta de la imagen base es `milkv-duo-ubuntu`, del mismo autor · 0★
- [slopization/linux-cv181x-sodoport-debian](https://github.com/slopization/linux-cv181x-sodoport-debian) — receta de empaquetado Debian del kernel Linux 7.1 para el Duo 256M (familia SG2002, NanoKVM PCIe incluido): el código del kernel está en el repositorio `linux-cv181x-sodoport` del mismo autor, rama `cv181x` (base v7.3, con ocho commits de hardware —cámara, pinctrl, Ethernet, el nodo watchdog del CV1800B y Wave420L— agrupados en ramas temáticas apiladas); el DTS de la placa NanoKVM PCIe y la activación de su watchdog quedan fuera de la rama del código y viajan en `debian/patches` · 0★
- [TechnoTUT/milkv-duo-debian](https://github.com/TechnoTUT/milkv-duo-debian) — scripts de creación de imagen Debian 13 (trixie, riscv64) e imágenes ya hechas para el Duo de 64 MB (CV1800B): desde v0.2.0 el kernel por defecto es Linux 6.12 LTS mainline (parches de OpenWrt CV18xx más propios: controlador USB PHY retroportado desde 6.18, dwc2 en modo periférico con DMA interno, LED de usuario como `gpio-leds`), cadena de arranque FSBL / OpenSBI / U-Boot del SDK del fabricante, rootfs creado con `mmdebstrap`; con ION a cero quedan unos 33 MB utilizables de los 64 MB y unos 20 MB ocupados tras el arranque, Dropbear se inicia por conexión (clave de host solo ed25519), la contraseña de root se guarda como hash SHA-512 (el yescrypt por defecto de Debian tardaba más de un minuto por comprobación en esta placa), USB-C como adaptador NCM (placa en `192.168.42.1`, RNDIS en Windows 10), zram swap; el kernel mainline se compila para un solo núcleo de CPU, sin cámara ni TPU, y `DMX_CORE=small` libera UART2 para un programa DMX512 en C906L con TOPPERS/ASP3 (véase dmx-gateway del mismo autor); imágenes `.img.xz` + `SHA256SUMS` (unos 1,2 GB) para v0.1.0 (2026-12-13) y v0.2.0 (2026-12-14), con arranque verificado en hardware real · 0★
- [corcor-org/CorBian](https://github.com/corcor-org/CorBian) — distribución Debian 13 (Trixie) para el Duo S (SG2000): con Linux 7.3.10 el C906 ejecuta Linux y el C906L un RTOS en paralelo (buzón CMDQU verificado con 1000/1000 idas y vueltas y 5000/5000 respuestas bajo carga, 0 errores); integración del TPU en el kernel (`cv181x_tpu`, DMA-BUF/CMA) y un canal de kernel XTheadVector opcional y experimental (VLEN 128, 24/24 comprobaciones en placa, 32/32 benchmarks); el userland sale de instantáneas oficiales de Debian fijadas y solo se añaden componentes de kernel, árbol de dispositivos, initramfs, arranque y recuperación propios del Duo S; repositorio APT firmado con GPG y paquetes base reproducibles, más `corbian-doctor`, `corbian-update` (copia previa, rollback de archivos y paquetes), `corbian-stock-rollback` y `corbian-boot-config`; v0.3.1 (2027-01-01, build final-20261231d; las imágenes arrancan el kernel experimental XTheadVector 7.3.10-corevo-xtheadvector-exp 1.0.0~exp2) corrige el bloqueo de root de v0.3.0: la compilación exige un archivo de contraseña de root, fija root / corcor con cambio forzado en el primer inicio (`chage -d 0`) y verifica `etc/shadow`; `corbian-doctor` usa `/boot/corbian.env` en lugar del eliminado armbianEnv.txt (17/17 comprobaciones de placa), `corbian-c906l` 0.1.3 bloquea `/run/corbian-c906l`, `corbian-platform` 0.1.15 instala `corbian-mailbox-ping` y `corbian-hw-smoke.sh`, Bluetooth AIC8800 queda habilitado (bluez 5.82 + `corbian-bluetooth` 0.1.1); el repositorio APT está desplegado en corbian.corcor.org/apt desde el 2027-01-01; v0.3.0 (2026-12-31) queda retirada por el root bloqueado, no usarla; v0.2.0-rc2 (2026-12-29, build final-20261229c) incluye el arreglo de FIP para el heartbeat del C906L y `corbian-platform` 0.1.10 (conserva la configuración WiFi al actualizar); el release entrega la imagen SD `CorBian-DuoS-riscv64-sd.img.xz` (~100 MB), el paquete USB para eMMC (~134 MB) y `SHA256SUMS` · 0★

**RTOS y bare metal**

- [RT-Thread/rt-thread](https://github.com/RT-Thread/rt-thread) — `bsp/cvitek` incluye milkv-duo / duo256m / duos · 12318★
- [lupyuen/nuttx-sg2000](https://github.com/lupyuen/nuttx-sg2000) — NuttX en el Duo S · 45★
- [kinsamanka/milkv-zephyros](https://github.com/kinsamanka/milkv-zephyros) — Zephyr en el núcleo pequeño · 35★
- [saicogn/ThreadX-to-RISC-V64](https://github.com/saicogn/ThreadX-to-RISC-V64) — port de ThreadX · 8★
- [Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK](https://github.com/Chalandi/Baremetal_Milk-V_Duo_Dual_RV64_Cores_NoSDK) — bare metal en ambos núcleos sin SDK · 11★
- [zuki/xv6-milkv-duo](https://github.com/zuki/xv6-milkv-duo) — xv6 on Duo · 7★
- [jiegegena/milkv-sg2002-xv6](https://github.com/jiegegena/milkv-sg2002-xv6) — xv6 on SG2002
- [Lam920/xv6-cv1800b](https://github.com/Lam920/xv6-cv1800b) — xv6 on CV1800B
- [Velcaen/Myxv6-milkvduo-riscv](https://github.com/Velcaen/Myxv6-milkvduo-riscv) — xv6-riscv portado al Duo 256M (SG2002 / C906), con una guía de portabilidad de 15 KB en chino (cuatro etapas: UART → interrupciones → sistema de archivos) y un análisis de diferencias · 0★
- [rota1001/milkv-baremetal-toolkit](https://github.com/rota1001/milkv-baremetal-toolkit) — genera imágenes bare metal con un solo comando · 8★
- [PeterForth/MILKV-FORTH](https://github.com/PeterForth/MILKV-FORTH) — Forth en el Duo · 8★
- [xingrz/milkv-duo-zephyr-mailbox-example](https://github.com/xingrz/milkv-duo-zephyr-mailbox-example) — comunicación por mailbox entre Zephyr y Linux
- [DivByDiamond/OnyxOS](https://github.com/DivByDiamond/OnyxOS) — núcleo monolítico RISC-V escrito en Rust (unos 272 KB en total, con cargador de arranque en C++ y compilador de C autohospedado); incluye controladores de plataforma SG2000 y menciona la Duo S entre las placas objetivo · 0★
- [iceice666/slime_os](https://github.com/iceice666/slime_os) — espacio de usuario en Rust `no_std` sobre upstream seL4; el objetivo `riscv64-sel4-milkv-duo` incluye una configuración de seL4 para cv1800b-duo, un script que empaqueta la carga útil en un FIT arrancable para la Duo y registros de arranque en placa real en modo S, mientras que el resto de la validación sigue en QEMU aarch64 · 3★
- [allegro0132/vibeos](https://github.com/allegro0132/vibeos) — kernel capability-secure de espacio de direcciones único escrito en Rust, con la Milk-V Duo (CV1800B) entre sus placas objetivo: mapa de memoria fijo, Sv39, UART0/PLIC, base de tiempo de 25 MHz, microSD/DWMAC nativos y host USB DWC2 (HID, CDC-ECM), empaquetado en imágenes FIT/SD sobre el SDK Buildroot oficial; el 2026-08-11 superó la aceptación básica en una placa CV1800B real (autotest 388 de 388, DHCP y ocho flujos TCP con la tarjeta USB, 11 comprobaciones SSH); solo admite el núcleo único C906B, C906L y SMP no están soportados y todavía no publica imágenes: está en desarrollo, no es una versión utilizable · 1★
- [Czzqq/ziggurat](https://github.com/Czzqq/ziggurat) — ZigguratOS: un sistema operativo RISC-V para aprender diseño de sistemas, con kernel en Zig y espacio de usuario en Rust `no_std`; el Duo S es un objetivo completo: `make duos` genera un payload en S-mode para el núcleo C906 (S-mode, Sv39, un solo hart, DW APB UART, initramfs embebido; reemplaza el `LOADER_2ND` del FIP sobre SDK FSBL + OpenSBI, sin U-Boot), `make duos-smallcore` un kernel para el C906L en M-mode nativo sin MMU (shell UART, tmpfs/devfs), compartiendo el código del kernel con el objetivo QEMU virt. Ya implementa páginas físicas y heap, fork/exec/wait, planificación por temporizador, VFS, registro de dispositivos y SMP básico; la shell admite `<`, `>` y `|` además de `wc -c` en streaming, y `tools/run_syscheck.py` ejecuta regresiones de syscalls, reloj y persistencia · 2★
- [neri/poe](https://github.com/neri/poe) — POE («POE is Not an Operating System»): un experimento de desarrollo temprano de SO que corre solo en S-mode, sin multitarea y con protección de memoria mínima, y se detiene ante cualquier excepción; su tabla de plataformas marca como implementados en Milk-V Duo y Duo 256M el arranque, la consola serie por SBI, el teclado USB, el temporizador, el panic handler y el dispositivo de bloque USB/SD, con E/S de bloque SD verificada en Duo 64M/256M reales: una lectura compacta de cómo se arma un runtime mínimo en S-mode de RISC-V · 3★
- [pengzechen/avatar-next](https://github.com/pengzechen/avatar-next) — Avatar OS: un núcleo freestanding de 64 bits para AArch64 / RISC-V 64 / x86_64 con ABI de llamadas al sistema de Linux; entre las placas soportadas está SG2002 (LicheeRV Nano / Milk-V Duo S): `PLATFORM=sg2002-riscv64` ya funciona en hardware real, con rootfs en tarjeta SD sobre sdblk, un solo núcleo y sin extensión H. El mismo núcleo trae busybox y userland musl dinámico, ext4/FAT, lwIP, sus propias clases de planificación RT (FIFO/RR 1..99, cadenas PI anidadas, RT throttling) y virtualización (extensión H de RISC-V) bajo QEMU; la documentación de placa cubre consola serie, creación de la tarjeta, encendido y salida esperada, MIT · 9★
- [riscv-vela-os/vela](https://github.com/riscv-vela-os/vela) — Vela: un pequeño sistema operativo monolítico para RISC-V escrito en Zig, basado en la arquitectura e interfaces de xv6, para la Duo 64M (CV1800B), la Duo 256M (SG2002, C906 RV64GC, 256 MiB DRAM) y QEMU virt; el núcleo incluye memoria virtual Sv39, planificación de procesos, temporizadores PLIC/SBI, sistema de archivos con journal, una pila TCP/IP compacta integrada (con servidor DHCP) y un sshd en espacio de usuario (inicio de sesión por contraseña, sesiones exec y pty); en la Duo la red USB es CDC-NCM + DHCP por defecto (RNDIS opcional). v1.0.0 (2026-12-26) fue la primera versión; v1.1.0 (2026-12-27) añade un driver SDHCI PIO con una raíz persistente microSD p2 de 768 MiB en la imagen completa para Duo 64M, un sshd concurrente de 6 workers (rekey, reenvío de puertos, SFTP, legacy SCP) y una shell estilo bash, incluye `vela-top` y `vela-ed` y un ejemplo `vela-httpd`; las Releases ofrecen imágenes completas y `boot.sd` para Duo 64M y Duo 256M, y `zig build duo-image` sigue generando un `boot.sd` FIT para la cadena de arranque oficial; MIT; verificado en hardware real Duo 64M, Duo 256M aún no · 0★

**Cadenas de herramientas y entornos de compilación**

- [aidancrowther/Milk-V-Duo-Docker-Compile](https://github.com/aidancrowther/Milk-V-Duo-Docker-Compile) — imagen Docker con la cadena de herramientas preinstalada · 24★
- [ejortega/milkv-host-tools](https://github.com/ejortega/milkv-host-tools) — compila con crosstool-ng dentro de Docker una cadena de herramientas cruzada riscv64 musl a partir del código del SDK V2 y publica tarballs para amd64 y arm64 en Releases; fijada al SDK V2 v2.0.0, útil cuando los binarios precompilados de host-tools ya no funcionan en distribuciones nuevas · 1★
- [Tosainu/docker-milkv-duo-linux](https://github.com/Tosainu/docker-milkv-duo-linux) — compilación de Linux en contenedor
- [boberace/milkv_duo_dc](https://github.com/boberace/milkv_duo_dc) — Dev Container de VS Code
- [kitnerboy/milkv-duo-buildroot](https://github.com/kitnerboy/milkv-duo-buildroot) — BSP de Buildroot al estilo de la línea principal
- [jorgencorrea/milkv-duos-v2](https://github.com/jorgencorrea/milkv-duos-v2) — devuelve el soporte de Arduino al SDK V2: lo que tenía la rama `arduino` de la V1 y faltaba en la V2 —el driver `cvitek_remoteproc`, la región de memoria reservada con el nodo `c906l_rproc` del device tree y el demonio `burnd`— queda como tres parches para `git am`, probado en un Duo S real (SSH, consola serie, subida de sketches); pinpong sigue en curso · 0★
- [prejudicing/triton2tpu](https://github.com/prejudicing/triton2tpu) — Triton2TPU (v0.2.0rc1): un compilador C++/MLIR de programas Triton estáticos soportados a paquetes de despliegue para CV181X / Duo S. El frontend en Python exporta TTIR real, contratos de invocación y pesos congelados; C++/MLIR analiza SSA, índices de memoria, máscaras, bucles y reducciones y emite Top IR; después el backend oficial TPU-MLIR produce un `.cvimodel` BF16 sin pasar por importación ONNX. Un ResNet18 adaptado a Triton está verificado en placa y el 2026-12-05, con 1000 imágenes reales, la ruta ONNX oficial y la propia coincidieron en Top-1 57,4% con un 99,8% de predicciones iguales, conservando TTIR/Top/TPU/IR del backend y los logs de compilación · 0★
- [Muhammad-Yunus/DuoS_Vision_Studio](https://github.com/Muhammad-Yunus/DuoS_Vision_Studio) — IDE embebido visual para el Duo S: sobre un lienzo React Flow se montan canalizaciones heterogéneas OV5647 → VI → ISP → VPSS → TPU/NMS → OSD → VENC → RTSP → Mailbox/IPC y FreeRTOS/8051, con DRC en tiempo real (compatibilidad de buses, aislamiento de dominios núcleo grande / núcleo pequeño / 8051, conflictos de pinmux J3/J4, presupuesto de 256 MB de ION), generación de código multinúcleo (`main.c`, `CMakeLists.txt`, `pinmux_setup.sh`, `freertos_app.c`, `mcu8051_main.c`, conservando las ediciones manuales en Monaco), gestión de modelos TPU (subida de `.cvimodel`/`.onnx`/`.pt` y scripts de conversión TPU-MLIR), terminal UART por Web Serial, sondeo RTSP y despliegue por SSH/SCP; el host es Linux o Windows + WSL 2 · 1★

**Controladores y periféricos**

- [hexdump0815/linux-cvitek-cv18xx-kernel](https://github.com/hexdump0815/linux-cvitek-cv18xx-kernel) — árbol del kernel de la comunidad (origen del kernel de varias imágenes)
- [leafpmpmp/sg200x-camera-dkms](https://github.com/leafpmpmp/sg200x-camera-dkms) — paquete DKMS de los drivers de cámara SG200x de mainline (`cv1800-csi2`, `cv1800-vi`); Armbian los integra en su kernel. Probado en el Duo S con Linux 7.2 en ambos núcleos: Camera Module 3 / v1 en J2, Milk-V CAM-GC2083 en J1 (solo riscv64) · 0★
- [ret7020/CVI_HW_OpenCV](https://github.com/ret7020/CVI_HW_OpenCV) — port de OpenCV acelerado con la NPU · 7★
- [pavelanni/gpiod-milkvduo](https://github.com/pavelanni/gpiod-milkvduo) — uso de libgpiod · 3★
- [Satharus/I2C-WiringX-Milk-V](https://github.com/Satharus/I2C-WiringX-Milk-V) — manejo de I²C con wiringX · 2★
- [KuLvo/milk-v_duo_oled_driver](https://github.com/KuLvo/milk-v_duo_oled_driver) — controlador para OLED de 0,96 pulgadas · 3★
- [queenkjuul/aic8800-milkv-duos](https://github.com/queenkjuul/aic8800-milkv-duos) — adaptación del AIC8800 WiFi+BT
- [GrootLiu/milkv-duo-rtl8723du](https://github.com/GrootLiu/milkv-duo-rtl8723du) — port del RTL8723DU WiFi
- [harshareddy1611/milkv-duo-s-baremetal-drivers](https://github.com/harshareddy1611/milkv-duo-s-baremetal-drivers) — GPIO/UART bare metal en el Duo S
- [wanghengZzz/Milkv-Duo-FreeRTOS-DMA](https://github.com/wanghengZzz/Milkv-Duo-FreeRTOS-DMA) — HAL de DMA para FreeRTOS
- [qtopie/mt7603u](https://github.com/qtopie/mt7603u) — driver mac80211 para el MediaTek MT7603U (USB 802.11n 2T2R): esqueleto en C más lógica en `no_std` Rust; verificado en la Duo S (SG2000, Linux 5.10.4 musl) para enumeración USB, carga de firmware, escaneo y RSSI, modo AP y modo monitor, con pasos en el README para compilar de forma cruzada contra el árbol del kernel del SDK del Duo · 4★
- [open-ep/PIXPAPER-213-M](https://github.com/open-ep/PIXPAPER-213-M) — módulo de papel electrónico de 2,13 pulgadas mono (4 niveles de gris) con interfaz SPI y refresco parcial, GPL-3.0; el repositorio incluye una guía de cableado y driver para el Duo 256M, además de notas para placas Pico, Zephyr y Arduino · 2★

**Proyectos prácticos**
- [tidesense](https://github.com/HumpbackLab/tidesense) — odometría visual-inercial estéreo sobre SG2002 (placa propia, no es una Duo 256M): dos OV9281 de obturador global más una IMU SC7U22, SchurVINS con corrección visual a 20 Hz y predicción a 200 Hz, además de comparación con OpenVINS, calibración y herramientas de dataset; el VIO corre en el Cortex-A53 y arranca solo desde SD. El hardware es abierto bajo CC BY-NC-SA 4.0 (enlace en el README del repositorio) · 142★

- [pavelanni/milkv-duo-experiments](https://github.com/pavelanni/milkv-duo-experiments) — colección de experimentos escritos en Go · 27★
- [driver1998/DiscEmu](https://github.com/driver1998/DiscEmu) — emulador de CD-ROM con el Duo · 11★
- [0x1iii1ii/Pwn-V-Duo](https://github.com/0x1iii1ii/Pwn-V-Duo) — port del exploit PPPwn · 6★
- [aceraoc/MilkV-Duo_TPU](https://github.com/aceraoc/MilkV-Duo_TPU) — ejemplo de inferencia en la TPU · 8★
- [xmdjy/milkv-car](https://github.com/xmdjy/milkv-car) — coche inteligente basado en el Duo
- [Arielfoever/milkv-duo-yolo11](https://github.com/Arielfoever/milkv-duo-yolo11) — despliegue de YOLO11
- [Basicname/SG200x_GC2083_Yolov8_11](https://github.com/Basicname/SG200x_GC2083_Yolov8_11) — despliegue en un solo archivo de YOLOv8/11 + GC2083
- [chius-cc/globi-v](https://github.com/chius-cc/globi-v) — sistema de visión asistiva para personas con discapacidad visual en el Duo S
- [f3jry/milkv-duo-xmrsigner](https://github.com/f3jry/milkv-duo-xmrsigner) — monedero frío de Monero portado al Duo
- [sdwood68/MilkV_Duo_S_Camera](https://github.com/sdwood68/MilkV_Duo_S_Camera) — nodo de cámara compatible con Frigate / Home Assistant
- [ar90n/ptp-server-milkv-duos](https://github.com/ar90n/ptp-server-milkv-duos) — servidor de reloj maestro PTP
- [avalitan/MilkV-Duo-S-NTP-UPS-Server](https://github.com/avalitan/MilkV-Duo-S-NTP-UPS-Server) — monitorización de NTP + UPS con NUT
- [vojinvukcevic/boot-time-optimization-milkv](https://github.com/vojinvukcevic/boot-time-optimization-milkv) — registro completo del arranque en frío de 14.1 s → 3.2 s
- [manio/milkv-duos-hwcodec-test](https://github.com/manio/milkv-duos-hwcodec-test) — la autoprueba más pequeña del códec H.264 por hardware en el Duo S: llama directamente a libsys / libvenc / libvdec de cvi_mpi, omite VI/VPSS/VO, codifica tramas sintéticas y las decodifica de vuelta para comparar el PSNR (1280×720, 60 tramas por defecto), medido sobre una imagen Buildroot (kernel 5.10.4) · 0★
- [Tom-game-project/MilkV-DuoS-rust-tpu-example](https://github.com/Tom-game-project/MilkV-DuoS-rust-tpu-example) — multiplicación de matrices en la TPU desde Rust en la Duo S: el Makefile descarga host-tools, tpu-sdk-sg200x y tpu-mlir, compila ONNX a .cvimodel, compila Rust de forma cruzada para riscv64 musl y lo copia por scp · 0★
- [lukaszsobala/duos-camera](https://github.com/lukaszsobala/duos-camera) — registro completo del CAM-GC2083 en el Duo S: 1080p a 29.7 fps en J1, con los drivers ya en la rama principal de Armbian (PR #10936); H.265 sigue en curso · 0★
- [leafpmpmp/duos-detect](https://github.com/leafpmpmp/duos-detect) — detección de personas con YOLO11 en el Duo S y una Camera Module 3: 60 fps, 35 ms de extremo a extremo, API JSON / SSE / vista MJPEG, paquetes Debian y servicio systemd · 0★
- [wsdmzz/SG2000-Hand-Gesture-Recognition](https://github.com/wsdmzz/SG2000-Hand-Gesture-Recognition) — crónica completa del reconocimiento de gestos en el Duo S (SG2000, 512 MB): captura con GC2083 → detección de manos → 21 puntos clave → clasificación de gestos → streaming MJPEG/RTSP, incluyendo la vía oficial de puntos clave del TDL SDK y la conversión ONNX→cvimodel de un modelo YOLOv8-pose entrenado por el autor; el registro de tropiezos deja dos conclusiones duras — `convertPixelFormat` de TDL solo acepta INT8/UINT8 (los modelos FP32 propios necesitan el cviruntime en crudo), y `CONFIG_PWM_CVITEK` comparte `clk_fpll` con la TPU, así que activar PWM colapsa la inferencia de puntos clave (arrancar un kernel sin PWM); incluye el registro de validación #0-#128, una línea base `boot.sd` que funciona y scripts SSH de un solo paso, MIT · 0★
- [cybersyn-stm/milkv-duo-256-yolov5_s-gesture](https://github.com/cybersyn-stm/milkv-duo-256-yolov5_s-gesture) — canalización completa para el reconocimiento de cinco gestos (one/two/three/four/five) en el Duo 256M / Duo S (SG200x, TPU CV181x): conjunto propio de 1645 imágenes de entrenamiento y 554 de validación (con fondos vacíos como negativos para suprimir falsos positivos), YOLOv5s exportado a ONNX de 9 salidas y cuantizado a INT8 simétrico con TPU-MLIR v1.28.1 — en la conversión hay que reordenar las salidas a `[obj,cls,bbox]` con `--output_names` para que funcione el antiguo `CVI_TDL_Detection`; dos programas en C para la placa (procesamiento por lotes de imágenes sueltas y cámara GC2083 en vivo), medidos 73,8 ms/imagen (13,6 fps con decodificación y NMS), Top-1 100% y cero falsos positivos de fondo en las 200 imágenes de validación (techo dentro de la misma distribución), con los manuales del TDL SDK, la matriz de confusión y el script de evaluación de una pasada · 0★
- [ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S](https://github.com/ETH-PBL/ROS2-on-RISCV-MilkV-Duo-S) — ROS 2 Humble nativo en un nano-dron Crazyflie 2.1 mediante una placa de expansión propia (BT-MV Duo 01 Deck) con un Duo Module 01 (SG2000): el Crazyflie envía la actitud por UART2 a 100 Hz, un nodo puente en rclpy sobre el único núcleo C906 publica `/joint_states` por DDS a 35–45 Hz medidos (510 mW de consumo de toda la placa) y RViz2 reproduce la orientación en remoto; la misma imagen también funciona en una Duo S independiente, con esquemático / layout / BOM, guía de montaje desde cero e imagen precompilada en Zenodo · 1★
- [brolando1/auto-uav-milkv](https://github.com/brolando1/auto-uav-milkv) — conjunto completo para el vuelo autónomo por puertas con un Crazyflie 2.x (AI-deck + ToF deck): la inferencia, el control de vuelo, la detección de choques y el reentrenamiento corren enteros en el Duo S, mientras que el PC solo hace de puente con el Crazyradio, muestra la vista y reenvía las teclas. El JPEG del GAP8 y los fotogramas ToF del STM32 llegan al Duo S por el WiFi del AI-deck (la placa es el único cliente), con un bucle de control a 33 Hz y evitación de obstáculos; tras un choque vuelca los últimos 90 fotogramas del búfer circular como conjunto de datos, ajusta el clasificador y cambia los pesos en caliente, bajando la inferencia a ~1 Hz mientras entrena. La pérdida del flujo, la falta de teclas y la caída del PC tienen cada una su failsafe (hover a los 0,3–1 s, aterrizaje a los 2–3 s, el watchdog del propio Crazyflie corta los motores en unos 500 ms). En la placa usa la imagen Debian 13 riscv64 de scpcom (kernel 5.10 del fabricante); torch / onnxruntime solo se pueden instalar por apt, porque no hay wheels pip para riscv64 · 0★
- [aa-proxy/aa-proxy-rs](https://github.com/aa-proxy/aa-proxy-rs) — proxy de Android Auto con cable e inalámbrico en Rust cuya lista de placas compatibles incluye la Milk-V Duo S: en la Duo S usa el códec H.264 por hardware del proveedor mediante `cvi_mpi` (`overlay_hw_accel = "cvi"`, requiere los módulos `cvi_vc_driver` y el firmware en `/usr/share/fw_vcodec`), que ya trae la imagen Buildroot; si el hardware no está disponible vuelve a codificación por software · 525★
- [Laikulo/milkv-ups](https://github.com/Laikulo/milkv-ups) — árbol externo de Buildroot que construye una imagen con NUT para la Duo (CV1800B, arranque desde tarjeta SD), llevando la monitorización de UPS a un sistema mínimo: buildroot 2025.02 LTS más un entorno de compilación en contenedor (ccache, directorio dl propio, mapeo de UID), con fragmentos de configuración fusionados mediante `confload` · 1★
- [vooon/odin-os](https://github.com/vooon/odin-os) — árbol externo de Buildroot para el controlador de vuelo Odin: construye la cadena de arranque, el kernel, el sistema de archivos raíz y la actualización USB con ranuras A/B para placas CV1800B / SG2002; actualmente arranca en la Milk-V Duo (CV1800B) con su propia cadena de arranque, se actualiza por USB y la ruta de cámara a codificador funciona, mientras que el firmware del núcleo pequeño aún no está iniciado · 0★
- [hitsan/duo-lab](https://github.com/hitsan/duo-lab) — dos experimentos en la Duo (CV1800B, 64 MB): `vcamera` convierte la placa en una cámara USB UVC (habla al micrófono y la boca de la ilustración se mueve), `sobel` reparte la detección de bordes entre el núcleo Linux y el núcleo RTOS; se compila con el toolchain de duo-examples · 0★
- [xuyifeng77/dianzi-shixun-digital-twin](https://github.com/xuyifeng77/dianzi-shixun-digital-twin) — proyecto de curso de formación electrónica «Cuatro Ojos Edge»: dos Duo 256M (SG2002, 256 MB, ampliable a cuatro) actúan como nodos de visión en el borde y un Arduino UNO como capa de tiempo real estricto, comparando la inferencia en el borde frente a la del centro; en el lado Duo se ejecuta detección facial TDL (`scrfd_768_432_int8_1x.cvimodel`) y el script puente `duo_bridge` v1.5.2 envía los resultados a un panel en el PC por HTTP según un esquema JSON, con 29 pruebas unitarias offline y una biblioteca de evidencias · 0★
- [Lam920/ghibi_music_player](https://github.com/Lam920/ghibi_music_player) — una caja de música temática Ghibli sobre el Duo (CV1800B): GIF en un panel SPI ST7789 de 1,56 pulgadas y 240×320, audio por un DAC PCM5102 (I2S) y hora de un RTC DS3231 (I2C); tres demonios se comunican por un bus de eventos sobre socket de dominio Unix — `event_bus` es un bróker pub/sub con epoll, `display_manager` escribe fotogramas `.bin` preconvertidos directamente en `/dev/fb0` (puede cambiar a vista de reloj/calendario) y `music_player` sigue los cambios de GIF con TinyALSA y ajusta el volumen mediante la ganancia del ADC del CV1800B; incluye conversor GIF→`.bin` y notas sobre los parches de kernel para el framebuffer ST7789 y el DS3231 · 0★
- [RetroCoreLabs/nd100x](https://github.com/RetroCoreLabs/nd100x) — emulador del minicomputador Norsk Data ND-100 escrito en C, con terminal completa, depurador y herramientas de inspección de SINTRAN OS; en Releases publica `nd100x-linux-riscv64.tar.gz` para RISC-V 64 musl, compilado de forma cruzada con las `host-tools` de Milk-V y probado bajo `qemu-user-static`, pensado para el Duo (CV1800B / C906); la build RISC-V desactiva por defecto la CPU secundaria ND-500 porque la placa es demasiado pequeña para ambas · 2★
- [Shmeeeh/CS4250-Project](https://github.com/Shmeeeh/CS4250-Project) — proyecto de curso, un «gabinete arcade mini»: al principio todo iba a correr en el Duo S, pero como la placa no tiene HDMI y la pantalla de alta resolución más la emulación resultaban demasiado pesadas, el Duo S pasó a ser la placa codificadora del mando — el núcleo Arduino (`remoteproc0`) sondea las diez entradas arcade del header J3 (`INPUT_PULLUP`, antirrebote de 5 ms) y, cuando cambia el estado, envía un paquete de 3 bytes `[0xAA, alto, bajo]` por `UART1_TX` (pin 18) a una Raspberry Pi 3, donde un puente Python `uinput` lo convierte en un gamepad virtual; después también se logró que el núcleo Linux del Duo S emulara un gamepad USB por USB-C, con mejor respuesta, y esa vía fue la elegida · 0★
- [lspecian/milkv-duo-experimentations](https://github.com/lspecian/milkv-duo-experimentations) — cuaderno de prácticas y experimentos en el Duo (CV1800B, 64 MB) desde una tarjeta SD en blanco hasta SSH: el panel de métricas Prometheus `duo-metrics` escrito solo con la biblioteca estándar de Rust (temperatura de CPU, memoria, top, sensor de habitación, FreeRTOS, en `:8080`), el buzón Linux ↔ núcleo FreeRTOS `duo-mbox`, las pruebas vectoriales RVV 0.7.1 en `duo-vector` y un emulador de unidad de cinta donde una microSD en SPI es la cinta: el núcleo FreeRTOS hace de unidad y un host Rust en Linux de biblioteca virtual de cintas (formato SIMH `.tap`, interfaces de terminal y navegador); todas las herramientas Rust se compilan de forma cruzada con `cargo build --release` para `riscv64gc-unknown-linux-musl`; `fip/` contiene parches de FreeRTOS del SDK que se aplican en orden con `git am` (el `fip.bin` del fabricante no viene en el repositorio; hay que reconstruirlo con el SDK público v1.1.4); código MIT · 0★
- [TechnoTUT/dmx-gateway](https://github.com/TechnoTUT/dmx-gateway) — prototipo de pasarela Art-Net → DMX512 para el Duo (CV1800B, 64 MB): `artnet2dmx` recibe Art-Net por UDP 6454 y genera tramas DMX512 a través de UART2 (`/dev/ttyS2`) y un transceptor LTC485CN8; las 7 pruebas de pseudoterminal de `make test` pasan, se compiló de forma cruzada para riscv64 y se arrancó en un Duo comprobando tanto el arranque como las rutas de error; el cableado y la BOM están diseñados según los datasheets pero no se han montado ni probado, y el pinmux de UART2 y el tiempo real de DMX quedan sin medir (el reloj UART del Duo no logra 250000 baudios exactos, véase `docs/design.md`) — diseño más software funcional, no un producto terminado; MIT · 0★
- [weilinfox/a7r5-milkv-duo-bridge](https://github.com/weilinfox/a7r5-milkv-duo-bridge) — kit de arranque sin conexión y copia de seguridad de solo lectura para una Sony A7R V con un Duo (CV1800B / Duo 256M): el conector de 40 pines alimenta el puerto serie Multi de 15 pines de la cámara a través de un aislamiento de nivel de 1,8 V para la inyección serie en RAM del BootROM, y el USB Host se conecta al USB-C lateral de la cámara (se puede recompilar para el USB 2.0 de la fila frontal Multi) con Fastboot a 480 Mbps; el autostart es de solo lectura por defecto, tras la transferencia vacía la caché de páginas, relee en frío y verifica doble hash SHA-256 + SHA-512 con `SHA256SUMS.txt` / `SHA512SUMS.txt`, y el LED azul parpadea códigos de estado. Cuatro partes: `uart-boot` (núcleo Linux + temporización exacta del núcleo C906), `usb-fastboot` (herramienta de host en C puro), `camera-payload` (carga bare-metal AArch64 `fastboot.bin`, unos 24,8 KiB) y `system` (autostart de Buildroot y despliegue por SSH en un paso), con 4.338 aserciones unitarias en el host; el código de desbloqueo de 32 bits del BootROM no se incluye y hay que rellenarlo desde el repositorio upstream; lado host MIT, carga GPL-2.0-only · 0★
- [chuckyemsys/duos-eldercare-ai](https://github.com/chuckyemsys/duos-eldercare-ai) — radio para dormir y compañero de voz con Gemini para mayores sobre el Duo S (tailandés / inglés): en Debian 13 ejecuta una interfaz web Flask en :8080 y un servicio systemd, reproduce MP3 sin conexión o audio de YouTube por Bluetooth A2DP con PulseAudio 17 y tiene temporizador de sueño de 30 minutos a 6 horas con fundido final; el README recoge cuatro trampas verificadas en placa y su solución — PipeWire de Debian 13 emite instrucciones RVV 1.0 en el C906 y muere con SIGILL (cambiar a PulseAudio), los logs de depuración del AIC8800 inundan el puerto serie y dejan el SBC Bitpool en 2 (al silenciarlos vuelve a 53), journald consume el 30% de la RAM (reducido a unos 9 MB) y el micrófono interno devuelve 0 bytes por HFP (usar un micrófono USB); MIT · 0★

**Hardware y carcasas**

- [iyegoroff/milkv-duo-s-case](https://github.com/iyegoroff/milkv-duo-s-case) — carcasa imprimible en 3D paramétrica para el Duo S · 12★
- [pauleffect90/MilkVDuoKicad](https://github.com/pauleffect90/MilkVDuoKicad) — símbolos y footprints de KiCad · 4★
- [Tosainu/milkv-duo-iob](https://github.com/Tosainu/milkv-duo-iob) — archivos de diseño de la placa de expansión IO
- [ambraglow/milkv-pi-template](https://github.com/ambraglow/milkv-pi-template) — plantilla KiCad para una placa de tamaño Raspberry Pi Zero HAT en el Milk-V Duo: símbolos y footprints del Duo (`MilkV_Duo.kicad_sym` / `MilkV_Duo.pretty`) más un proyecto de placa portadora trazado según los agujeros de montaje del Pi Zero v1.3 HAT · 0★

---

## 11. Proyectos en Gitee y tutoriales en chino

**Gitee (21)**

- [tinylab/milkv-buildroot](https://gitee.com/tinylab/milkv-buildroot) — proyecto de compilación con Buildroot del espejo de la comunidad 泰晓
- [tinylab/duo-buildroot-sdk](https://gitee.com/tinylab/duo-buildroot-sdk) — espejo nacional del SDK V1 oficial
- [tinylab/duo-examples](https://gitee.com/tinylab/duo-examples) — espejo nacional de los ejemplos oficiales
- [tinylab/i2c-lsm6dsr](https://gitee.com/tinylab/i2c-lsm6dsr) — ejemplo del sensor I²C LSM6DSR
- [weilinfox/pinpong-milkv-duo-doc](https://gitee.com/weilinfox/pinpong-milkv-duo-doc) — ejecutar pinpong en el Duo · 3★
- [lan-ruixin/duo-buildroot-sdk](https://gitee.com/lan-ruixin/duo-buildroot-sdk) — rama V1 mantenida por un particular, con instrucciones de compilación en chino añadidas
- [lan-ruixin/milkv-duo-rtl8723du](https://gitee.com/lan-ruixin/milkv-duo-rtl8723du) — adaptación del RTL8723DU WiFi/Bluetooth
- [qhw136/milkv_duo_sdk](https://gitee.com/qhw136/milkv_duo_sdk) — SDK mejorado con LCD/táctil/WiFi/Bluetooth
- [zhidao101/Milkv_duo_Ubuntu_image](https://gitee.com/zhidao101/Milkv_duo_Ubuntu_image) — imágenes Ubuntu 22.04 para 256M y 512MB
- [tiberium/duosdk2yocto](https://gitee.com/tiberium/duosdk2yocto) — convierte el SDK en una compilación Yocto
- [tiberium/meta-milkv-duo-sdk](https://gitee.com/tiberium/meta-milkv-duo-sdk) — capa meta correspondiente
- [fixxer2020/duo-multimedia-examples](https://gitee.com/fixxer2020/duo-multimedia-examples) — espejo de los ejemplos multimedia
- [dongshan-community/DongShanPiExtboard](https://gitee.com/dongshan-community/DongShanPiExtboard) — placa de expansión mini-ITX para el Duo 256M
- [linux-proj/Milkv-duo_Cross_Compile_software](https://gitee.com/linux-proj/Milkv-duo_Cross_Compile_software) — paquetes de dependencias de compilación cruzada precompilados
- [atari/opencv-mobile](https://gitee.com/atari/opencv-mobile) — espejo sincronizado de opencv-mobile (riscv64-musl, decodificación JPG por hardware, MIPI CSI) · 5★
- [unicornx/riscv-operating-system-mooc](https://gitee.com/unicornx/riscv-operating-system-mooc) — código del curso RVOS (ya portado al Duo) · 541★
- [openeuler/UniProton](https://gitee.com/openeuler/UniProton) — incluye ejemplos de doble núcleo en `demos/milkv-duo` · 73★ (el repositorio se ha trasladado a AtomGit)
- [k0059/duo-buildroot-sdk-v2](https://gitee.com/k0059/duo-buildroot-sdk-v2) — rama sg200x-evb del SDK V2
- [xju_kjc/duo-buildroot-sdk](https://gitee.com/xju_kjc/duo-buildroot-sdk) — espejo completo del SDK V1 (README en chino/japonés/inglés)
- [jinghang/hos](https://gitee.com/jinghang/hos) — HOS: sistema bare-metal mínimo para la Duo 256M (SG2002) que reutiliza FSBL/OpenSBI/U-Boot del SDK; U-Boot carga mediante FIT un kernel en modo S en `0x80200000` y el kernel imprime `Hello Hos` por la UART. Incluye un driver ST7789V (240×320, SPI2, por sondeo) y una fuente de mapa de bits de 16×32; la documentación cubre la depuración por JTAG (GP0~GP3 conmutados a 4-wire JTAG, con CKLink + T-Head DebugServer) y la actualización de `boot.sd` mediante U-Boot `fatload`; la cadena de compilación es un [host-tools](https://gitee.com/jinghang/host-tools) recortado
- [adrian-tobar/duos-buildroot-arm](https://gitee.com/adrian-tobar/duos-buildroot-arm) — rama `ap_img` del SDK V2 para la Duo S: quita módulos de multimedia/Bluetooth y utilidades de usuario sobrantes para reducir la imagen, configura IPv6 y udhcpc, añade la configuración de hostapd/dnsmasq y un script de arranque `S99zz-ap-network`, y genera directamente una imagen de punto de acceso Wi-Fi; el repositorio indica que compila en plataformas ARM

**Tutoriales y artículos en chino (23)**

- 博客园 [Análisis del proceso de arranque de milkv-duo: compilar fip.bin a mano [1/2]](https://www.cnblogs.com/maomaotou-thu/p/17765721.html) · [2/2](https://www.cnblogs.com/maomaotou-thu/p/17766024.html) · [compilar boot.sd a mano](https://www.cnblogs.com/maomaotou-thu/p/17767315.html) — lectura imprescindible para entender la cadena de arranque
- 博客园 [Informe de uso del Milk-V Duo S](https://www.cnblogs.com/BiaoZyx/p/18956632) — del unboxing a las pruebas de periféricos, con los problemas encontrados
- 博客园 [Trabajo final: diario de diseño del coche con milkv-duo](https://www.cnblogs.com/Cybersites/p/18859275)
- 博客园 [Arrancar un RTOS en el núcleo pequeño — RISC-V C906](https://www.cnblogs.com/gaoyang3513/articles/18854508)
- 博客园 [El sistema de archivos raíz Buildroot en el proceso de compilación integrado](https://www.cnblogs.com/gaoyang3513/p/18854502) · [actualización de firmware por red](https://www.cnblogs.com/gaoyang3513/p/18854509) · [uso y configuración de Ethernet](https://www.cnblogs.com/gaoyang3513/p/18854518) · [preparación del entorno de desarrollo con Docker](https://www.cnblogs.com/gaoyang3513/p/18854511)
- 博客园 [Uso de Debian en el milkv duo 256M](https://www.cnblogs.com/GrootStudy/p/18225934)
- 博客园 [Preparación del entorno de desarrollo Linux para el milkV-duo](https://www.cnblogs.com/yzh0526/p/18098794)
- 博客园 [Arrancar directamente un programa en Rust en el milk-v duo](https://www.cnblogs.com/longxiangam/p/19640491)
- 掘金 [Preparación del entorno y grabación del milkv-duo](https://juejin.cn/post/7269416466314821668) · [Problemas al empaquetar el SDK y cómo resolverlos](https://juejin.cn/post/7269417409370505235) · [Encender un LED y poner en marcha el sensor en la placa 小奶板](https://juejin.cn/post/7269644295588659261) · [image burn](https://juejin.cn/post/7269424598260334648) · [Primeras impresiones del milkv 256duo](https://juejin.cn/post/7355829021311238182) · [Convertir el Duo S en un punto de acceso Wi-Fi](https://juejin.cn/post/7712110170349027391)
- Columna de Bilibili [Milk-v Duo: una placa de desarrollo Linux de 35 yuanes con TPU a 1 GHz](https://www.bilibili.com/read/cv24253633) · [Desarrollo de doble núcleo con Linux y RTOS en la práctica](https://www.bilibili.com/read/cv27449966) · [Tutorial completo para desplegar PicoClaw en el Duo S](https://www.bilibili.com/read/cv46804507) · [Guía detallada para preparar el entorno de compilación en Ubuntu 20.04](https://www.bilibili.com/read/cv24743710)

> **CSDN y Zhihu están pendientes**: desde la red de este equipo ambos sitios devuelven 521 / 403 (el acceso directo desde el navegador también queda bloqueado), así que no superan la comprobación de «la página existe realmente» y no se incluyen enlaces sin verificar. La comunidad de preguntas de RT-Thread, `club.rt-thread.org`, también está bloqueada por un WAF. Se añadirán cuando sea posible conectarse directamente.

---

## 12. Cómo se mantiene este índice

- Cada día a las 14:00 se ejecuta automáticamente un escaneo incremental de toda la web (releases oficiales, páginas nuevas del sitio de documentación, vídeos nuevos, repositorios nuevos) y, si hay cambios, se envía una actualización
- Solo se recogen enlaces **que se pueden abrir**; en cada actualización se ejecuta una comprobación completa de enlaces y los enlaces muertos se retiran o se sustituyen por la dirección nueva
- En los vídeos se exige que realmente se use la familia Duo; en los proyectos, que el repositorio dé soporte real a estas placas (no solo una mención de pasada)
- Aparecer en la lista no implica respaldo. La seguridad, la licencia y el estado de mantenimiento de las imágenes y proyectos de terceros debes juzgarlos tú mismo
- Si encuentras un recurso que falta, puedes abrir un issue o enviar un PR; al enviar un PR, colócalo en la sección correspondiente e indica las placas compatibles (Duo / Duo 256M / Duo S)

[Volver al índice de idiomas](README.md)
