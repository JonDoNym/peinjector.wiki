### overview
Install all components (server, webgui, proxy) on one system and use it for a small example.
This tutorial also works with debian.

 - **3333:**    python webserver (GUI)
 - **31337:**   peinjector data port (communication proxy <-> peinjector)
 - **31338:**   peinjector control port (communication GUI <-> peinjector)
 - **8080:**    proxy

Attention: 31337 and 31338 listen on localhost only. You can change this in the GUI.

### installation

preparations for git clone
```
sudo apt-get update
sudo apt-get install git
```

clone peinjector project
```
cd /tmp
git clone https://github.com/JonDoNym/peinjector
```

install peinjector-server (Provides PE file patching as a service)
 - the install script install gcc (if not exist)
 - compile the source and copy the binary to /usr/bin/peinjector
 - install the server as a service with autostart!  (sudo service peinjector start|stop)
 - CONFIG: /etc/peinjector
 - LOG: /var/log/peinjector/
 - HELP: sudo peinjector -h
```
cd /tmp/peinjector/peinjector/install/
sudo chmod +x peinjector_install.sh
sudo ./peinjector_install.sh
```

install peinjector-control (manage the peinjector server with webgui)
 - the install script install python3 (if not exist)
 - copy the controler to /etc/peinjector-control   (?? what??! ^^)
 - install the python webserver as a service with autostart!  (sudo service peinjector-control start|stop)
 - CONFIG: /etc/peinjector-control
 - LOG: /var/log/peinjector-control
 - **webserver listen on:  https://{your_ip}:3333/**
```
cd /tmp/peinjector/pe-injector-control/install/
sudo chmod +x peinjector-control_install.sh
sudo ./peinjector-control_install.sh
```

install peinjector-interceptor (the MitM-Proxy with peinjector connector)
 - the install script install ... many stuff!
 - copy the interceptor to /etc/peinjector-interceptor  (why?)
 - install the interceptor as a service with autostart!  (sudo service peinjector-interceptor start|stop)
 - CONFIG: /etc/peinjector-interceptor
 - LOG: /var/log/peinjector-interceptor
 - **proxy listen on: 8080**
```
cd /tmp/peinjector/pe-injector-interceptor/install/
sudo chmod +x peinjector-interceptor_install.sh
sudo ./peinjector-interceptor_install.sh
```

### usage
1. go to _https://{your_ip}:3333_
1. navigate to "_shellcode_"
1. scroll to "_demo (calc)_"
1. klick on "_create and send shellcode_"
1. set your firefox proxy setting to _{your_ip}:8080_
1. download any PE-File (example: putty.exe)
1. you will see, the program is infected!

### peinjector feature
 - Remove integrated integrity checks, such as PE header checksums, certificates, force-check-checksum-flag, ...
 - Try to inject the shellcode at the end of an executable section. This is possible because of the gap between the SizeOfRawData and the VirtualSize value.
 - Try to resize an executable section and to inject the shellcode there. This is possible because of the gap between the FileAlignment and the SectionAlignment value.
 - Insert a new section and inject the shellcode there.
 - Try to discover if the executable could possibly detect infection (e.g. NSIS setups) and skip the executable.
 - Generate a random name for sections created by the "new section name" flag.
 - Encrypt payload with random keys. The decryption stub is generated and obfuscated individually on-the-fly for each injection, using the integrated polymorphic engine.
 - Inject shellcode with one of the enabled methods and insert an obfuscated jump to the payload in another section. The EP doesn't point to the shellcode now, but this can increase some AV's heuristic detection rate. _(default: OFF)_