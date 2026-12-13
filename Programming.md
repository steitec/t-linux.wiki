# Programming

## MicroPython

```sh
micropython                      # try things out, leave with ALT+D
micropython /home/root/hello.py  # run a file
```

This is the Unix version of MicroPython. `pip` and the `machine` module are not there.

## Shell scripts

Bash is the shell you log in to, `/bin/sh` is BusyBox. A script that says when it is done:

```sh
#!/bin/sh
if curl -fs http://192.168.1.10/status > /home/root/status.txt; then
	beep 1200 100
else
	beep error
fi
```

## Tasks at fixed times

```sh
crontab -e
```

```
# minute hour day month weekday command
0 7 * * 1-5 beep 880 500
*/10 * * * * micropython /home/root/log.py
```

Cron uses the clock of the T-Deck. It is right once WiFi was connected.

## Keep a program running

| Command | Does |
|---|---|
| `session work` | a shell that keeps running; leave it with Ctrl+] |
| `session work` again | back to it |
| `session list` | all of them |

This is meant for SSH: the program stays alive when the connection ends.

## Limits

- **8 MB of RAM for everything.** Two large programs at once can be too much.
- **No compiler on the T-Deck.** Programs in C are built on a computer, for Xtensa with FDPIC. The programs in
  [`experiments/mmu-poc/programs`](https://github.com/steitec/t-linux/tree/main/experiments/mmu-poc/programs), such as
  `beep.c` with `build-beep.sh`, show how.
- **Only `/home`, `/etc`, `/media` and `/tmp` can be written.** The rest of the system is read-only and comes with the
  image.
- **No protection between programs.** A faulty program can crash the whole system.
