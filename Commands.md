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
| `beep ready` | three rising tones, as at the start |
| `beep volume low` | `off`, `low` or `high`; also for the tones of the start |

In a script, `my-script || beep error` beeps when something went wrong.

## Programs over WiFi

`app` installs small programs without flashing. It comes with the version after 0.1.0.

| Command | Does |
|---|---|
| `app search` | what there is: `lua`, `ncdu`, the file manager `nnn`, the chat client `irc` and the text browser `web` so far |
| `app search file` | look for a word in names and descriptions |
| `app install nnn` | install it, or bring it to the newest version |
| `app list` | what is installed, and whether there is something newer |
| `app remove nnn` | remove it |

`install` and `remove` need `root`, everybody can run the programs. After the first one log in again, then
the name is enough. The programs are in `/home/apps` and survive an update. When one does not start, memory
is short: close something else first.

| `nnn`, the file manager | `ncdu`, what takes the space |
|---|---|
| <img src="images/app-nnn.png" alt="nnn shows a directory" width="320"> | <img src="images/app-ncdu.png" alt="ncdu shows the sizes below /usr" width="320"> |

| `lua`, the programming language | |
|---|---|
| <img src="images/app-lua.png" alt="A few lines typed into lua" width="320"> | More about `irc` and `web` is below. |

## Chat

`app install irc` brings a small IRC client. The first start asks for server,
name, password and channels; `irc setup` asks again. The settings are in `~/.irc`.
The connection is encrypted, and the date has to be right for that.

<img src="images/app-irc.png" alt="A channel in irc, with example messages" width="320">

| Key or command | Does |
|---|---|
| roll up, down | scrolls |
| roll left, right | the next window, while nothing is typed |
| SYM + Space (Tab) | goes to the window with news, or completes a name |
| ALT + P, ALT + N | older and newer input |
| `/join #channel`, `/close` | enters and leaves a channel |
| `/msg name text` | a message to one person |
| `/help`, `/quit` | all commands, the end |

## Web

`app install web` brings a small text browser. `web` shows a search and the kept
pages, `web example.com` opens a page, `web "some words"` searches.

| The first page | An article of Wikipedia |
|---|---|
| <img src="images/app-web.png" alt="The first page of web with the search" width="320"> | <img src="images/app-web-page.png" alt="The article about the ESP32 in web" width="320"> |

| Key | Does |
|---|---|
| roll up, down | scrolls |
| roll left, right | the link before, the next link or field |
| click | opens the link, fills the field |
| a number, then Enter | the link with that number |
| Space, `-` | a page down, up |
| `b` or Backspace | back |
| `g` | an address, or words to search for |
| `/`, `n` | finds on the page, again |
| `h` | the next heading, past the menus of a page |
| `m`, `s` | keeps the page, shows the kept ones |
| `?`, `q` | all keys, the end |

There are no pictures and no JavaScript, so some sites stay empty. "open" at the
bottom means that the connection is not encrypted. Very long pages are cut when
the memory is full. `web -d example.com` prints the text of a page, for scripts.

## GPS

Only the T-Deck Plus has a GPS receiver. `gps` comes with the version after 0.1.0.

| Command | Does |
|---|---|
| `gps` | position, altitude, speed, satellites and time; `q` ends it |
| `gps position` | wait up to 5 minutes for a position and print latitude, longitude and altitude in meters |
| `gps position 600` | wait up to 600 seconds |
| `gps time` | set the clock without a network, as `root` |
| `gps raw` | what the receiver says (NMEA) |

Put the T-Deck under the open sky or at a window, the display up, and let it lie still: the first position can
take up to 10 minutes. Inside a house there is often none. South and west are negative. One
program at a time can use the receiver. `gps` is also in the [[Menu]] under Programs.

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
