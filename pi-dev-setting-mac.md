## prerequisite
  - [balena etcher](https://www.balena.io/etcher/)
  - [raspberry pi os](https://www.raspberrypi.org/downloads/)
  - raspberry pi
  - micro sdcard
  - usb to ttl serial cable


### 1. burn os image onto sdcard
![](https://user-images.githubusercontent.com/16329817/90854285-8948ee80-e3b7-11ea-9745-be8da6c98bb5.png)

### 2. enable ssh
from terminal
```
  touch /Volumes/boot/ssh
```
### 2-1. add wifi info (it's optional. works for 5g. others not always works as you expected)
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
### 3. insert sd into pi. power on.
from terminal
```
ping raspberrypi.local
ssh pi@raspberrypi.local
```
![](https://user-images.githubusercontent.com/16329817/90855513-ca8ecd80-e3ba-11ea-9b94-0e18c1a0e98d.png)
### 3-1. if error
remove relevant line (starts with raspberrypi.local) from ~/.ssh/known_hosts
![](https://user-images.githubusercontent.com/16329817/90855970-d62ec400-e3bb-11ea-96b5-1e3d73c95068.png)

### refs
  - [headless raspberry pi 4 ssh wifi setup (mac + windows)](https://desertbot.io/blog/headless-raspberry-pi-4-ssh-wifi-setup)
