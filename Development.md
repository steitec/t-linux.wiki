# Development

T-Linux is built on [Linux-on-esp32-S3](https://github.com/paulneja/Linux-on-esp32-S3) by paulneja, which stands on the
Xtensa Linux work of [Max Filippov](https://github.com/jcmvbkbc).

## Where is what

| Path | What is there |
|---|---|
| `new-files/board/espressif/esp32s3/patches/linux/` | the kernel patches; 0063 to 0084 are for the T-Deck |
| `new-files/board/espressif/esp32s3/rootfs_overlay/` | start scripts and commands such as `wifi`, `sd`, `display` |
| `experiments/mmu-poc/programs/` | programs in C: `tmenu` (menu), `statusbar`, `beep` |
| `build/` | the build and the tests |
| `docs/design/` | why the T-Deck parts are the way they are |

## The flash

| Offset | Size | Content |
|---|---|---|
| `0x10000` | 768 KB | firmware for WiFi and Bluetooth, on the first core |
| `0xd0000` | 448 KB | `/etc`, your settings |
| `0x140000` | 4 MB | Linux |
| `0x540000` | 7.5 MB | programs, read-only |
| `0xcc0000` | 3.25 MB | internal `/home` |

Linux runs on the second core. [ARCHITECTURE.md](https://github.com/steitec/t-linux/blob/main/ARCHITECTURE.md) explains
how both share the chip.

## Build

`build/reproduce.sh` builds everything from fixed sources in a container, see [[Installation]]. The sources have to be
committed. More is in [build/README.md](https://github.com/steitec/t-linux/blob/main/build/README.md).

## Versions

T-Linux has its own versions, see the [[Changelog]]. How to make a new one is in
[DEVELOPMENT.md](https://github.com/steitec/t-linux/blob/main/DEVELOPMENT.md#versions).

## Tests

They run on the computer, without a T-Deck:

```sh
python3 build/test-services.py
python3 build/test-wifi-script.py
```

GitHub runs these and more after every change. The board's shell differs from that of a computer: to test with it, build
it once with `build/host-hush.sh DIRECTORY` and set `BOARD_SH` to the path it shows.

## The console over USB

The messages of the start and a login are also on the USB port, 115200 baud, such as
`screen /dev/ttyACM0 115200`.
