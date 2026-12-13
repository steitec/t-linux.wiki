# Installation

> [!CAUTION]
> Writing the complete image replaces everything in the flash: the old firmware and, with T-Linux on it already, your
> settings and the internal `/home`. An SD card is not touched.

## Build the image

You need Linux with Git and Docker, at least 25 GB of free space and about two hours, more on a slow computer.

```sh
git clone https://github.com/steitec/t-linux.git
cd t-linux
build/reproduce.sh
```

At the end it shows the directory of the result, such as `build-output/reproduce.AbC123/artifacts`. The image is
`linux-esp32s3-native-full.bin` in there.

## Write it

You need [esptool](https://docs.espressif.com/projects/esptool/) (`pip install esptool`).

1. Switch the T-Deck off.
2. Hold the trackball down and switch it on. The screen stays dark.
3. Write the image:

```sh
esptool.py --chip esp32s3 -p /dev/ttyACM0 -b 921600 write_flash 0x0 linux-esp32s3-native-full.bin
```

4. Switch the T-Deck off and on. Go on with [[First start|First-Start]].

## Update

To keep your settings and files, write only the kernel and the programs. Both files are next to the image. End
T-Linux with `poweroff` first. Then use the power switch: off, hold the trackball, on.

```sh
esptool.py --chip esp32s3 -p /dev/ttyACM0 -b 921600 write_flash 0x140000 xipImage 0x540000 rootfs.cramfs
```

The start scripts in `/etc/init.d` belong to your settings and stay the old ones.

## Back to another firmware

Write the other firmware the usual way. T-Linux leaves nothing behind that would be in its way.
