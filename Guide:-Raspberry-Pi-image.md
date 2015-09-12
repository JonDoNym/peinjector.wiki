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
1. Go to _https://{your_rasp_ip}:3333_
1. Navigate to "_shellcode_"
1. Scroll to "_demo (calc)_"
1. Click on "_create and send shellcode_"
1. Set your firefox proxy setting to _{your_rasp_ip}:8080_
1. Download any PE-File (Example: putty.exe or a hundreds of megabytes big AV setup to see the seamless infection in action)
1. You will see, the program is infected!