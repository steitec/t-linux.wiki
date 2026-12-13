# Keys and trackball

## Trackball

| | |
|---|---|
| roll | arrow keys |
| click | Enter |
| hold for a second | the [[Menu]] |
| hold + key | Ctrl + key |
| hold + Space | Tab |
| hold + Backspace | Esc |
| click while the screen is off | switches it on, nothing else |

Only the trackball switches the screen on again, not a key or a touch.

## Keyboard

| Key | Does |
|---|---|
| ALT + key | Ctrl + key, such as ALT+C to stop a program |
| Microphone | Esc |
| SYM + key | the printed symbol |
| SYM + Space | Tab |
| SYM + Backspace | Delete |
| ALT + B | key light: low, high, off |
| ALT + Shift + B | Ctrl+B |

SYM and Shift together give what is not printed on the keys:

| Key | Symbol | Key | Symbol |
|---|---|---|---|
| q | `~` | i | `<` |
| w | vertical bar | o | `>` |
| e | `^` | p | `&` |
| r | `%` | g | `\` |
| t | `[` | h | `{` |
| y | `]` | j | `}` |
| u | `=` | k | backtick |

## Which firmware is on the keyboard?

The keyboard has a chip of its own. T-Linux finds out by itself what runs on it.

| | T-Keyboard, LilyGO since June 2025 | LilyGO before, and from the factory |
|---|---|---|
| Letters and printed symbols | yes | yes |
| ALT as Ctrl | yes | only ALT+C |
| Microphone as Esc | yes | no, hold the trackball + Backspace |
| Symbols with SYM + Shift | yes | no |
| Keys repeat | yes | no |
| ALT + B | low, high, off | on, off |

Holding the trackball works with all of them. `dmesg | grep tdeck-kbd` shows what T-Linux found; with LilyGO's firmware
only after the first key.

[T-Keyboard](https://github.com/steitec/t-keyboard) is a free firmware for the keyboard and works with other programs
for the T-Deck too.
