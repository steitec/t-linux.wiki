# Installation

> [!CAUTION]
> Installing replaces everything in the flash: the firmware that is on it now and, with T-Linux on it already, your
> settings and the internal `/home`. An SD card is not touched. To keep them, use the [update](#update).

## Web flasher

You need Chrome, Edge or Firefox (151 or newer) on a desktop computer.

1. Switch the T-Deck off.
2. Hold the trackball down and switch it on. The screen stays dark.
3. Open the **[web flasher](https://steitec.github.io/t-linux/)**, click **Install T-Linux** and pick the serial port,
   often "USB JTAG/serial debug unit".
4. Leave the box at "Erase device" unticked.
5. When it is done, switch the T-Deck off and on. Go on with [[First start|First-Start]].

## esptool

Download `t-linux-vX.Y.Z-full.bin` from the [releases](https://github.com/steitec/t-linux/releases) and install
[esptool](https://docs.espressif.com/projects/esptool/) (`pip install esptool`). Switch the T-Deck on with the trackball
held down, as above, then:

```sh
esptool.py --chip esp32s3 -p /dev/ttyACM0 -b 921600 write_flash 0x0 t-linux-vX.Y.Z-full.bin
```

## Update

An update replaces Linux and its programs and keeps your settings, WiFi and files. End T-Linux with `poweroff` first.
Then use the power switch: off, hold the trackball, on.

Click **Update T-Linux** in the web flasher, or write four files of the release with esptool:

```sh
esptool.py --chip esp32s3 -p /dev/ttyACM0 -b 921600 write_flash 0x0 t-linux-vX.Y.Z-bootloader.bin \
    0x10000 t-linux-vX.Y.Z-firmware.bin \
    0x140000 t-linux-vX.Y.Z-linux.bin 0x540000 t-linux-vX.Y.Z-rootfs.bin
```

The first start after an update brings the files in `/etc` up to date. What you changed or deleted there stays as it
is, and so do WiFi and passwords. The messages of the start name each file; `cat /run/boot.log` shows them again.

## Build it yourself

You need Linux with Git and Docker, at least 25 GB of free space and one to two hours, more on a slow computer.

```sh
git clone https://github.com/steitec/t-linux.git
cd t-linux
build/reproduce.sh
```

At the end it shows the directory of the result. The image is `linux-esp32s3-native-full.bin` in there.

## Back to another firmware

Write the other firmware the usual way. T-Linux leaves nothing behind that would be in its way.
