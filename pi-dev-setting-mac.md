## prerequisite
  - [balena etcher](https://www.balena.io/etcher/)
  - [raspberry pi os](https://www.raspberrypi.org/downloads/)
  - raspberry pi
  - micro sdcard
  - usb to ttl serial cable


### burn os image onto sdcard
![](https://user-images.githubusercontent.com/16329817/90854285-8948ee80-e3b7-11ea-9745-be8da6c98bb5.png)

### enable ssh
from terminal
```
  touch /Volumes/boot/ssh
```
### add wifi info (it's optional. not always works as you expected)
from 
```
  cd /Volumes/boot
  nano wpa_supplicant.conf
```
then write like below (change country, ssid and psk on your own)
```
country=KR
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="NETWORK-NAME"
    psk="NETWORK-PASSWORD"
}
```

### refs
  - [headless raspberry pi 4 ssh wifi setup (mac + windows)](https://desertbot.io/blog/headless-raspberry-pi-4-ssh-wifi-setup)
