- [how to setup raspberry pi with and without monitor](http://www.powerdev.de/?p=120)
- [how to connect camera and take video and picture](http://blog.pi3g.com/2013/05/raspberry-pi-kamera-richtig-anschlieen/)
- [Motion sensor](http://tutorials-raspberrypi.de/raspberry-pi-bewegungsmelder-sensor-pir/)
- [GPIO of raspberry pi 1](https://developer-blog.net/raspberry-pi-gpio-schnittstelle-teil-1/)
- [how to use gpio](http://raspberrypiguide.de/howtos/raspberry-pi-gpio-how-to/)
- [Put a raspberry pi zero into snes controller](https://www.youtube.com/watch?v=j5dXx0NhLxg)
## Setup Wifi
```
sudo nano /etc/network/interfaces
```
```
auto lo

iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
auto wlan0
iface wlan0 inet dhcp
   wpa-ssid "NETWORK_NAME"
   wpa-psk "NETWORK_PASSWORD"
```
