# Troubleshooting

| Problem | What to do |
|---|---|
| The menu does not open | Log in on the display first; a login over SSH does not count. |
| The screen stays dark | Click the trackball: the screen may only be off. After writing an image, switch the T-Deck off and on. |
| A key does nothing | The keyboard may have LilyGO's older firmware, see [Keys and trackball](Keys-and-Trackball). |
| No beep | `beep volume` may say `off`. |
| The SD card does not appear | `sd` shows the state. The card has to be FAT32, not exFAT. |
| "Volume was not properly unmounted" | The T-Deck was switched off without `poweroff`. The card still works; check it on a computer some time. |
| HTTPS does not work | The clock has to be right, and HTTPS needs a lot of memory. Connect WiFi, wait a minute and end other programs. |
| "Cannot allocate memory", or the shell changes to dash | The memory is full. End other programs; `use-shell bash` brings Bash back. |
| esptool does not find the T-Deck | Hold the trackball down while you switch it on, and use a USB cable that carries data. |
| Password forgotten | Only writing the complete image helps. It deletes your settings and the internal `/home`, not the SD card. |
| Something went wrong during the start | `/run/boot.log` has what the start scripts said, `dmesg` the messages of the kernel. |

More about the system itself is in [TROUBLESHOOTING.md](https://github.com/steitec/t-linux/blob/main/TROUBLESHOOTING.md).
Found a bug? [Open an issue](https://github.com/steitec/t-linux/issues).
