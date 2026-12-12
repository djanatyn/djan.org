+++
title = "running rust on the LILYGO T-QT Pro S3N8"
description = "tailscale, frigate, openwrt"
date = 2026-12-12
draft = false

[taxonomies]
categories = ["lab notebook"]

[extra]
toc = false
code_copy = true
comment = false
og_image = "/img/tqt_howdy.webp"
+++

got rust running on a [$12 Lilygo T-QT Pro ESP32](https://lilygo.cc/products/t-qt-pro?variant=42568397324469)!!

{{ <figure src="/img/tqt_howdy.webp" /> }}

```bash
cargo +esp build --release --target xtensa-esp32s3-none-elf
arduino-cli compile --upload \
  --fqbn 'esp32:esp32:esp32s3:FlashSize=8M,PartitionScheme=default_8MB,PSRAM=disabled,USBMode=hwcdc,CDCOnBoot=cdc,UploadSpeed=921600' \
  --build-property=build.extra_libs=target/xtensa-esp32s3-none-elf/release/librust_poc.a \
  --libraries ~/code/T-QT/lib \
  --port /dev/cu.usbmodem2101 \
  arduino
```
```rust
#[unsafe(no_mangle)]
pub extern "C" fn rust_draw_hello() {
    // null-terminated static string
    static TEXT: &[u8] = b"howdy from rust!\0";

    // does this have to be unsafe? probably!
    unsafe {
        draw_text(64, 64, TEXT.as_ptr().cast());
    }
}
```


i couldn't use zig because i think they don't support the ESP32-S3 ISA yet:
- https://codeberg.org/ziglang/zig/src/branch/master/lib/std/Target/xtensa.zig
---
getting my development environment setup (`espup`, `arduino-cli`):

### rust development setup
```bash
# install espup cargo plugin + esp32s3
cargo install espup --locked
espup install --targets esp32s3
# build package for xtensa-esp32s3
cargo +esp build --target xtensa-esp32s3-none-elf
```
### installing board definitions
- https://github.com/Xinyuan-LilyGO/T-QT
- `arduino-cli core update-index --additional-urls https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
```text
Downloading index: package_index.tar.bz2 downloaded
Downloading index: package_esp32_index.json 0 B / 720.12 KiB    0.Downloading index: package_esp32_index.json downloaded
Downloading missing tool builtin:ctags@5.8-arduino12...
builtin:ctags@5.8-arduino12 downloaded
Installing builtin:ctags@5.8-arduino12...
Skipping tool configuration....
builtin:ctags@5.8-arduino12 installed
Downloading index: package_index.tar.bz2 downloaded
Downloading index: package_esp32_index.json 0 B / 720.12 KiB    0.Downloading index: package_esp32_index.json downloaded
```
---
exploring the [example repository](https://github.com/Xinyuan-LilyGO/T-QT/tree/main/examples):
### flashing example programs

{{ <figure src="/img/tqt_life.webp" /> }}

```text
~/code/T-QT/examples/Arduino_Life: arduino-cli compile --fqbn 'esp32:esp32:esp32s3:FlashSize=8M,PartitionScheme=default_8MB,PSRAM=disabled,USBMode=hwcdc,CDCOnBoot=cdc,UploadSpeed=921600' --libraries /Users/jstrickland/code/T-QT/lib .
Sketch uses 341693 bytes (10%) of program storage space. Maximum is 3342336 bytes.
Global variables use 33404 bytes (10%) of dynamic memory, leaving 294276 bytes for local variables. Maximum is 327680 bytes.
~/code/T-QT/examples/Arduino_Life: arduino-cli board list
Port                            Protocol Type              Board Name          FQBN                     Core
/dev/cu.Bluetooth-Incoming-Port serial   Serial Port       Unknown
/dev/cu.NothingEar              serial   Serial Port       Unknown
/dev/cu.SKDYKilo                serial   Serial Port       Unknown
/dev/cu.debug-console           serial   Serial Port       Unknown
/dev/cu.usbmodem2101            serial   Serial Port (USB) ESP32 Family Device esp32:esp32:esp32_family esp32:esp32

~/code/T-QT/examples/Arduino_Life: arduino-cli compile --upload --fqbn 'esp32:esp32:esp32s3:FlashSize=8M,PartitionScheme=default_8MB,PSRAM=disabled,USBMode=hwcdc,CDCOnBoot=cdc,UploadSpeed=921600' --libraries /Users/jstrickland/code/T-QT/lib . --port /dev/cu.usbmodem2101
Sketch uses 341693 bytes (10%) of program storage space. Maximum is 3342336 bytes.
Global variables use 33404 bytes (10%) of dynamic memory, leaving 294276 bytes for local variables. Maximum is 327680 bytes.
esptool v5.3.1
Connected to ESP32-S3 on /dev/cu.usbmodem2101:
Chip type:          ESP32-S3 (QFN56) (revision v0.2)
Features:           Wi-Fi, BT 5 (LE), Dual Core + LP Core, 240MHz, Embedded Flash 8MB (GD)
Crystal frequency:  40MHz
USB mode:           USB-Serial/JTAG
MAC:                44:1b:f6:fa:03:b8

Stub flasher running.
Changing baud rate to 921600...
Changed.

Configuring flash size...

Writing '/Users/jstrickland/Library/Caches/arduino/sketches/AC706005CB8CAFC562DDED70610768E9/Arduino_Life.ino.bootloader.bin' at 0x00000000...
Flash will be erased from 0x00000000 to 0x00004fff...
Wrote 20096 bytes (13127 compressed) at 0x00000000 in 0.2 seconds (670.7 kbit/s).
Hash of data verified.

Writing '/Users/jstrickland/Library/Caches/arduino/sketches/AC706005CB8CAFC562DDED70610768E9/Arduino_Life.ino.partitions.bin' at 0x00008000...
Flash will be erased from 0x00008000 to 0x00008fff...
Wrote 3072 bytes (146 compressed) at 0x00008000 in 0.0 seconds (642.9 kbit/s).
Hash of data verified.

Writing '/Users/jstrickland/Library/Arduino15/packages/esp32/hardware/esp32/4.0.0/tools/partitions/boot_app0.bin' at 0x0000e000...
Flash will be erased from 0x0000e000 to 0x0000ffff...
Wrote 8192 bytes (47 compressed) at 0x0000e000 in 0.1 seconds (831.8 kbit/s).
Hash of data verified.

Writing '/Users/jstrickland/Library/Caches/arduino/sketches/AC706005CB8CAFC562DDED70610768E9/Arduino_Life.ino.bin' at 0x00010000...
Flash will be erased from 0x00010000 to 0x00063fff...
Wrote 341840 bytes (197009 compressed) at 0x00010000 in 2.1 seconds (1302.4 kbit/s).
Hash of data verified.

Hard resetting via RTS pin...
```

---

# `Cargo.toml`
```toml
[package]
name = "rust_poc"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["staticlib"]

[profile.dev]
panic = "abort"

[profile.release]
panic = "abort"
```

# `arduino/arduino.ino`
```c++

#include <TFT_eSPI.h>

TFT_eSPI tft;

extern "C" int rust_add(int a, int b);
extern "C" void rust_draw_hello();

extern "C" void draw_text(int32_t x, int32_t y, const char *text) {
    tft.drawString(text, x, y, 2);
}

void setup() {
    tft.init();
    tft.setRotation(0);
    tft.fillScreen(TFT_BLACK);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.setTextDatum(MC_DATUM);

    rust_draw_hello();
}

void loop() {
    delay(10);
}
```

# `src/lib.rs`
```rust
#![no_std]
use core::ffi::c_char;
use core::panic::PanicInfo;

unsafe extern "C" {
    fn draw_text(x: i32, y: i32, text: *const c_char);
}

#[unsafe(no_mangle)]
pub extern "C" fn rust_add(a: i32, b: i32) -> i32 {
    a + b
}

#[unsafe(no_mangle)]
pub extern "C" fn rust_draw_hello() {
    // null-terminated static string
    static TEXT: &[u8] = b"howdy from rust!\0";

    // does this have to be unsafe? probably!
    unsafe {
        draw_text(64, 64, TEXT.as_ptr().cast());
    }
}

#[panic_handler]
fn panic(_: &PanicInfo<'_>) -> ! {
    loop {
        core::hint::spin_loop();
    }
}
```
