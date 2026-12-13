# Commands

The settings are kept over a restart. Most of them need `root`.

## Screen and keys

| Command | Does |
|---|---|
| `display` | show the settings |
| `display 8` | brightness, 1 to 16 |
| `display timeout 5` | screen off after 5 minutes, 0 is never |
| `display keys low` | key light: `off`, `low`, `high` or 0 to 255 |
| `display status off` | no line at the top |
| `display off` | screen off now |

## WiFi

| Command | Does |
|---|---|
| `wifi` | pick a network |
| `wifi connect "NAME" "PASSWORD"` | join without the list |
| `wifi status` | connection and address |
| `wifi off`, `wifi on` | switch it off and on, with Bluetooth |

## Beep

| Command | Does |
|---|---|
| `beep` | a tone |
| `beep 880 200` | 880 Hz for 200 milliseconds |
| `beep error` | two low tones |
| `beep volume low` | `off`, `low` or `high`; also for the beep of the start |

In a script, `my-script || beep error` beeps when something went wrong.

## Power

| Command | Does |
|---|---|
| `battery` | level and voltage, while charging only the voltage |
| `poweroff` | off; a click on the trackball starts it again |
| `reboot` | restart |

## More

| Command | Page |
|---|---|
| `sd` | [SD card](SD-Card) |
| `remote-login`, `web-server`, `ble-prov` | [[Network]] |
| `session`, `crontab`, `micropython` | [[Programming]] |
| `cat /usr/share/t-linux/version` | the version of T-Linux |
| `bootlog verbose` | kernel messages on the display after the start too |
