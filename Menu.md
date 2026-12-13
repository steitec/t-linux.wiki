# Menu

<img src="images/t-deck-menu.png" alt="The menu" width="320">

Hold the trackball for a second, in any program. Somebody has to be logged in on the display.

- Tap a tile, or roll to it and click.
- Esc goes back.
- Holding the trackball again closes the menu, and so do 30 seconds without input.

| Tile | Values |
|---|---|
| WiFi | on, off. Bluetooth goes with it. `...` while it is switching |
| Screen off | after 1, 3, 5, 10 minutes, or never |
| Brightness | 4, 8, 12, 16 |
| Key light | off, low, high |
| Beep | off, low, high |
| Programs | see below |
| Power off | asks first |

## Your own programs

The list comes with Top, Nano, MicroPython and a shell. To change it:

```sh
cp /usr/share/t-linux/menu.conf /etc/menu.conf
nano /etc/menu.conf
```

One `Name=command` per line, up to seven:

```
Nano=nano
Notes=nano /home/root/notes.txt
Game=micropython /home/root/game.py
```

- They run as the user who is logged in on the display.
- One program runs at a time. The menu also opens over it.
