# First start

The start takes about 20 seconds. A short high beep says that the login is ready.

1. Type `root`, then the password `changeme123`. The password does not appear while you type.
2. Choose a new password.
3. Choose how to log in over the network: SSH, Telnet or not at all. Take SSH; Telnet sends your password in clear text.
4. If an SD card is in, T-Linux offers to put `/home` on it. This **erases the card**. You can do it later with
   `sd setup`, see [[SD card|SD-Card]].

## WiFi

```sh
wifi
```

It lists the networks; type the number and the password. The T-Deck joins it again after every start, and then also
sets its clock.

## The line at the top

<img src="images/t-deck-login.png" alt="The login with the status line" width="320">

Time, WiFi (grey: not connected) and battery. `display status off` hides it.

The clock uses Central European time. For another time zone change `/etc/TZ`, for example to `EST5EDT,M3.2.0,M11.1.0`,
and restart.

## Switching off

`poweroff`, or **Power off** in the [[Menu]]. A click on the trackball starts the T-Deck again. Do this before you
use the power switch, so that nothing is lost on the SD card.
