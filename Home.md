# T-Linux

T-Linux is Linux for the **LilyGO T-Deck**. It runs natively on the ESP32-S3, without an emulator, and uses the
display, keyboard, trackball, touchscreen, SD card, battery and speaker of the T-Deck.

<img src="images/t-deck-boot.gif" alt="T-Linux starts on the T-Deck" width="420">

## Features

- **Linux 7.2.4** with Bash, MicroPython, nano, GNU Make, curl, SSH and cron.
- **Login after about 20 seconds**, with the messages of the start on the display.
- **Menu** for settings and programs, by touch or trackball.
- **All keys a shell needs:** Ctrl, Tab, Esc, arrows and the symbols that are not printed on the keyboard.
- **`/home` on the SD card**, if you like.
- **Saves battery:** the screen goes off after a while, and `poweroff` really switches off.
- **Beep** for your scripts.
- **GPS** on a T-Deck Plus: `gps` shows position, speed and time.

Not supported: LoRa, the microphone, music.

## Pages

- **[Web flasher](https://steitec.github.io/t-linux/)** – install T-Linux from the browser
- [[Installation]] – web flasher, esptool, update, building
- [[First start|First-Start]] – login, password, WiFi
- [[Keys and trackball|Keys-and-Trackball]] – every key, also with LilyGO's keyboard firmware
- [[Menu]] – settings and your own programs
- [[Commands]] – `wifi`, `display`, `battery`, `beep`, `app`, `gps` and more
- [[SD card|SD-Card]] – files for other computers, and `/home` on the card
- [[Network]] – SSH, copying files, web page, WiFi from a phone
- [[Programming]] – MicroPython, shell scripts, tasks at fixed times
- [[Screenshots]] – pictures of the display
- [[Development]] – build, layout, tests
- [[Troubleshooting]]
- [[Changelog]] – all versions and their changes

**[Install T-Linux from the browser](https://steitec.github.io/t-linux/)** with Chrome, Edge or Firefox (151 or newer), or see [[Installation]] for the other ways.
