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
### 2-1. add wifi info (works for 5g. others not always works as you expected)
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
### 3-2. if wifi not works
goto system preferences > sharing > internet sharing.  
turn on your ethernet device.  
then connect pi to mac via ethernet cable (lan cable). 
![](https://user-images.githubusercontent.com/16329817/90856278-90263000-e3bc-11ea-9460-c36ed789012b.png)
### 4. update
change serial option
```
sudo raspi-config
```
![](https://user-images.githubusercontent.com/16329817/90856764-a4b6f800-e3bd-11ea-96de-753c649a4cfe.png)
![](https://user-images.githubusercontent.com/16329817/90856771-a8e31580-e3bd-11ea-854d-b5bdacf55ef5.png)
![](https://user-images.githubusercontent.com/16329817/90856780-ad0f3300-e3bd-11ea-96e1-0ce196a13c72.png)
![](https://user-images.githubusercontent.com/16329817/90856785-b00a2380-e3bd-11ea-9367-46c6e5642854.png)
```
sudo apt-get update -y
sudo apt-get upgrade -y
```
### refs
  - [headless raspberry pi 4 ssh wifi setup (mac + windows)](https://desertbot.io/blog/headless-raspberry-pi-4-ssh-wifi-setup)
