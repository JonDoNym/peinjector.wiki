## Overview
Preconfigured Raspberry Pi (2) dd - Image, based on [Minibian](https://minibianpi.wordpress.com/).
In this image all the components (server, WebGUI, Proxy) are installed. The system needs a IP via DHCP!

**SSH:**
 - user: **root**
 - pass: **raspberry**

**Ports:**
 - **3333:**    python webserver (GUI)
 - **31337:**   peinjector data port (communication proxy <-> peinjector)
 - **31338:**   peinjector control port (communication GUI <-> peinjector)
 - **8080:**    proxy

## Download 
```
raspi2_peinjector_image.xz
SHA-256: B73B2335B20BC61FEB1C9DDD20663D5F92B6ACEC6B3912E2DD63A148955EC031
```
 - [Download from Google Drive](https://drive.google.com/file/d/0B6Ky4EnlmZeMRUNNV1drbHYtQzQ/view?usp=sharing)
 - [Download from Dropbox](https://www.dropbox.com/s/hv3il65ybjksyrd/raspi2_peinjector_image.xz?dl=0)

## Unpack
xz is a lossless data file format: [[https://en.wikipedia.org/wiki/Xz]]
* Linux:
```
xz -d raspi2_peinjector_image.xz
```

* Windows:
Use [7-Zip](http://www.7-zip.org/)

## Installation                                  
* [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)
* [Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
* [Mac Os](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

## Usage
 - The system needs a IP via DHCP
 - peinjector, peinjector-control und peinjector-interceptor laufen als Service.

SSH Zugang: root
Passwort: raspberry

Der Interceptor-Proxy hört auf Port 8080 und das Config-Interface ist via https auf Port 3333 zu erreichen.

Viel Spaß damit ;)