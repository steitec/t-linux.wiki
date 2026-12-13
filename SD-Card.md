# SD card

## Exchange files

A card with FAT appears as `/media`. exFAT does not work; format larger cards as FAT32.

| Command | Does |
|---|---|
| `sd` | show the state |
| `sd mount` | use a card that is not mounted yet |
| `sd eject` | before you take it out |

## /home on the card

The internal `/home` has about 3 MB. With

```sh
sd setup
```

`/home` moves to the card, with your files. This **erases the card** and asks before. The card then has two parts:

- a quarter of it, 4 GB at most, as FAT for `/media`
- the rest for `/home`

It is in use after a restart. From then on:

- Switch off with `poweroff` before you take the card out.
- Without the card T-Linux starts with the internal `/home` again.
- The second part is ext4. Linux computers can read it, Windows only the FAT part.
