+++
title = "running rust on the LILYGO T-QT Pro S3N8"
description = "first experiments running rust on cheap microcontrollers"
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

i got a couple [$12 Lilygo T-QT Pro ESP32](https://lilygo.cc/products/t-qt-pro?variant=42568397324469) devices recently, and i used `espup` and `arduino-cli` to run rust!

{{ <figure src="/img/tqt_howdy.webp" alt="photo of 'howdy from rust!' text on a tiny 128x128 screen"/> }}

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

this was my first time writing rust for an embedded device.

## what is that thing?

> T-QT is a development board whose main control chip is ESP32-S3. It is equipped with a 0.85-inch LCD color screen and two programmable buttons. Retains the same layout design as T-Display. You can directly use ESP32S3 for USB communication or programming.

this is the T-QT PRO S3N8 With Shell [K191], running the ESP32-S3FN4R2 Xtensa LX7 microprocessor. that's part of the [ESP32-S3 series](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf). it's got:
- 4M of flash memory,
- 2M of PSRAM,
- a clock frequency of 240Mhz,
- a 128x128 [GC9A01 LCD](https://www.lcdwiki.com/res/MSP1281/GC9A01_Datasheet_REV.1.0.pdf),
- and 4-wire SPI.

{{ <figure src="/img/tqt_back.avif" caption="photo from lilygo product page" alt="photo of back of the PCB, showing the xtensa chip and SPI interface"/> }}

there's a [`Xinyuan-LilyGO/T-QT`](https://github.com/Xinyuan-LilyGO/T-QT) development repository with some [example code](https://github.com/Xinyuan-LilyGO/T-QT/tree/main/examples)! they recommend using the [`espressif/arduino-esp32`](https://github.com/espressif/arduino-esp32) arduino boards.

a simple C++ program for the device can look like this:
```c++
#include <TFT_eSPI.h>

TFT_eSPI tft = TFT_eSPI();

void setup(void) { tft.init(); }
void loop() { tft.fillScreen(TFT_BLACK); delay(2000); }
```

we wrote some [zig for the inkplate](/blog/zig-xtensa) previously. let's write a bit of [embedded rust](https://docs.rust-embedded.org/book/) for the t-qt pro!

## running some example code

i like to start getting familiar with a device by running some example code provided by the developer. they almost always ship a [conway's game of life](https://github.com/Xinyuan-LilyGO/T-QT/blob/main/examples/Arduino_Life/Arduino_Life.ino) implementation, so we'll use that!

first step is some arduino chores. i used `arduino-cli` to update my core index with the `espressif-esp32` package index JSON:
```bash
URL="https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json"

arduino-cli core update-index \
  --additional-urls "${URL}"
```

we can use the same URL to install the `esp32:esp32@4.0.0` core. the documentation said to use `2.0.14`, but i was feeling adventurous:
```bash
arduino-cli core install \
  --additional-urls "${URL}" \
  esp32:esp32@4.0.0
```

that's it, actually?? we need to set a few configuration flags, but we can attempt to compile the sketch now:
```bash
FLASH="FlashSize=8M"
PARTITION="PartitionScheme=default"
PSRAM="PSRAM=disabled"
USBMODE="USBMode=hwcdc"
CDC="CDCOnBoot=cdc"
UPLOAD="UploadSpeed=921600"

SETTINGS="${FLASH},${PARTITION},${PSRAM},${USBMODE},${CDC},${UPLOAD}"

arduino-cli compile \
  --fqbn "esp32:esp32:esp32s3:${SETTINGS}" \
  --libraries ~/code/T-QT/lib \
  ~/code/T-QT/lib/examples/Arduino_Life
```

that was successful for me on my first try:
```
Sketch uses 341693 bytes (10%) of program storage space. Maximum is 3342336 bytes.
Global variables use 33404 bytes (10%) of dynamic memory, leaving 294276 bytes for local variables. Maximum is 327680 bytes.  
```

`arduino-cli board list` will tell us the port to upload our sketch:
```
$ arduino-cli board list
Port                            Protocol Type              Board Name          FQBN                     Core
/dev/cu.Bluetooth-Incoming-Port serial   Serial Port       Unknown
/dev/cu.NothingEar              serial   Serial Port       Unknown
/dev/cu.SKDYKilo                serial   Serial Port       Unknown
/dev/cu.debug-console           serial   Serial Port       Unknown
/dev/cu.usbmodem2101            serial   Serial Port (USB) ESP32 Family Device esp32:esp32:esp32_family esp32:esp32
```

we definitely want `/dev/cu.usbmodem2101`. we can just run the same `arduino-cli compile` command as before, with `--upload --port /dev/cu.usbmodem2101`:
```
...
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
```

give it a bit of time, and finally: 

{{ <figure src="/img/tqt_life.webp" /> }}

hooray!

## setting up the toolchain

ok, rust time. this will be a bit trickier.

we'll use [`esp-rs/espup`](https://github.com/esp-rs/espup), which [explicitly supports the ESP32-S3](https://docs.espressif.com/projects/rust/book/introduction/hardware-overview.html):

> The crates under the esp-rs organization include support for the ESP32, ESP32-S, ESP32-C and ESP32-H Series SoCs.

> To enable support for Espressif targets, espup installs:
> - Espressif Rust fork with support for Espressif targets
> - `stable` toolchain with support for RISC-V targets
> - LLVM fork with support for Xtensa targets
> - GCC toolchain that links the final binary

```bash
cargo install espup --locked && \
  espup install --targets esp32s3
```

we use the [toolchain override shorthand](https://rust-lang.github.io/rustup/overrides.html#toolchain-override-shorthand) `+esp` to invoke this special compiler:
```bash
# building for eps32s3
cargo +esp build --release --target xtensa-esp32s3-none-elf
```

once we can compile a rust `staticlib` for `xtensa-esp32s3`, we can use `--build-property=build.extra_libs=foo.o` to link in our rust code (similar to what we did with zig previously).


we'll create a small C++ shim, and write our "application code" in rust.

this means we'll need to `extern` both:
- C++ functions for rust to call, and
- rust functions for C++ to call

we'll export a `draw_text(int32_t x, int32_t y, const char *text)` function from C++ (calling internal TFT functions), and we'll export a `rust_draw_hello()` function from Rust (calling `draw_text`).

## cargo## the C++ sketch

we'll create a simple program that rotates the screen, fills it with black, and draws some white text.

we can just export our `draw_text` function directly from the arudino sketch:

```c++
#include <TFT_eSPI.h>

TFT_eSPI tft;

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

`draw_text` is just a thin wrapper around `tft.drawString`, accessible through the C ABI.

## 🚨 unsafe rust 🚨

alright, buckle up. we're gonna write some `#![no_std]` unsafe rust.

don't worry, it's only a few lines of code:
```rust
#![no_std]
use core::ffi::c_char;
use core::panic::PanicInfo;

unsafe extern "C" {
    fn draw_text(x: i32, y: i32, text: *const c_char);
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
fn panic(_info: &PanicInfo) -> ! {
    loop {}
}
```

rust needs a bit more ceremony when interfacing with the C ABI.

for a start, we needed to [define a panic handler](https://docs.rust-embedded.org/book/start/panicking.html):

> Panicking is a core part of the Rust language. Built-in operations like indexing are runtime checked for memory safety. When out of bounds indexing is attempted this results in a panic.
>
> In the standard library panicking has a defined behavior: it unwinds the stack of the panicking thread, unless the user opted for aborting the program on panics.
>
> In programs without standard library, however, the panicking behavior is left undefined. A behavior can be chosen by declaring a `#[panic_handler]` function.

we also needed to use `#[unsafe(no_mangle)]` to make our symbols callable from C++ with predictable names.

if you wrote a lot of 2021 edition embedded rust, you might remember that you were allowed to use the `no_mangle` attribute without `unsafe` previously. i'm using rust 2024, where [`unsafe` is now required](https://doc.rust-lang.org/reference/abi.html#the-no_mangle-attribute):

>  The `no_mangle` attribute must be marked with `unsafe` because an unmangled symbol may **collide with another symbol with the same name** (or with a well-known symbol), leading to undefined behavior.

our code uses a `static` `u8` slice with an explicit null terminator (`\0`) for our text (so we don't have to think about dynamic allocations), and we call `draw_text` in an `unsafe` block, as [foreign functions are assumed to be unsafe](https://doc.rust-lang.org/nomicon/ffi.html#calling-foreign-functions):

> Foreign functions are assumed to be `unsafe` so calls to them need to be wrapped with `unsafe {}` as a promise to the compiler that everything contained within truly is safe. C libraries often expose interfaces that aren’t thread-safe, and **almost any function that takes a pointer argument** isn’t valid for all possible inputs since **the pointer could be dangling, and raw pointers fall outside of Rust’s safe memory model.**

i also needed to add `unstable.build-std = ["core"]` to `.cargo/config.toml` to resolve an error compiling:
```
error[E0463]: can't find crate for `core`
  |
  = note: the `xtensa-esp32s3-none-elf` target may not be installed
  = help: consider building the standard library from source with `cargo build -Zbuild-std`
```
```toml
[unstable]
build-std = ["core"]
```
i still feel a bit confused by this - aren't we using `#![no_std]`? i wonder if this is a development environment issue.

## flashing the firmware

to flash the firmware, first, we need to build the rust library:
```bash
cargo +esp build --release --target xtensa-esp32s3-none-elf
```

we can check that our `rust_draw_hello` function is in there:
```bash
xtensa-esp32-elf-objdump \
  --disassemble='rust_draw_hello' \
  target/xtensa-esp32s3-none-elf/release/librust_poc.a \
  | less
```
```objdump
Disassembly of section .text.rust_draw_hello:

00000000 <rust_draw_hello>:
   0:	004136        	entry	a1, 32
   3:	0a4c      	movi.n	a10, 64
   5:	ffffc1        	l32r	a12, 4 <rust_draw_hello+0x4> (ffffc10a <rust_draw_hello+0xffffc10a>)
   8:	000081        	l32r	a8, fffc0008 <rust_draw_hello+0xfffc0008>
   b:	0abd      	mov.n	a11, a10
   d:	0008e0        	callx8	a8
  10:	f01d      	retw.n
```

at this point, we can compile our sketch:

```bash
RUST_OBJ="target/xtensa-esp32s3-none-elf/release/librust_poc.a"

arduino-cli compile --upload \
  --fqbn "esp32:esp32:esp32s3:${ARDUINO_SETTINGS}" \
  --build-property "build.extra_libs=${RUST_OBJ}" \
  --libraries "${ARDUINO_LIBRARY}" \
  --port "${PORT}" \
  arduino
```

and with a bit of time, we should see "howdy" on our screen!

# thanks :)

the code (yeah i'm moving to codeberg slowly):
- [djanatyn/rust-t-qt-pro-poc](https://codeberg.org/djanatyn/rust-t-qt-pro-poc)

that's it! thanks for reading :)
