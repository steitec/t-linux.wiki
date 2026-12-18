# Network

## SSH

SSH is off until you choose it at the first login. Later:

```sh
remote-login ssh       # or: telnet, off
wifi status            # shows the address
```

From your computer:

```sh
ssh root@192.168.1.50
```

The first connection takes a few seconds. Four sessions at the same time are possible, one more is turned away.

| Command | Does |
|---|---|
| `remote-login status` | show the settings |
| `remote-login port ssh 2222` | another port, `default` puts it back |
| `remote-login auth key` | only with a key; also `password`, `both` |

Keys go to `.ssh/authorized_keys` in the home directory, for root `/home/root/.ssh/authorized_keys`.

## Copy files

```sh
scp -O notes.txt root@192.168.1.50:/home/root/
```

The `-O` is needed: there is no SFTP.

## Web page

`web-server on` shows `/home/www/index.html` to everybody in your network, `web-server off` ends it.

## WiFi from a phone

Without a WiFi set up, the T-Deck can be found over Bluetooth as `Esp32-Linux`. Connect with an app for a serial
connection over BLE, send any character and pick a network. Details are in
[BLE.md](https://github.com/steitec/t-linux/blob/main/BLE.md). There is no PIN, so anybody nearby can do this.
`ble-prov off` switches it off.

## Safety

Use T-Linux in a network you trust. There is no firewall, and programs are not protected from each other. See
[SECURITY.md](https://github.com/steitec/t-linux/blob/main/SECURITY.md).
