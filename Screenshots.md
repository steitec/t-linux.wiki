# Screenshots

Pictures of the display are taken from a computer with Python and SSH:

```sh
git clone https://github.com/steitec/t-linux.git
cd t-linux
build/screenshot.py shot.png --host root@192.168.1.50
```

`--scale 1` gives the original size of 320 x 240, without it the picture is twice as large.

- SSH has to be on, see [[Network]].
- It has to be `root`: nobody else may read the display.
- The menu and running programs are in the picture as well.
