Sming-Installer is a simple script to install a fully working Sming development environment using pre-compiled packages. It installs the following modules:

* Sming - the Sming libraries, headers, samples, etc.
* ESP8266 SDK - Libraries and supporting files for the core ESP software development kit provided by Espressif
* esptool - Python script for uploading firmware to the ESP8266
* esptool2 - Tool to manipulate firmware images
* xtensa-lx106-elf - Cross-compiler for compiling firmware that will run on the ESP8266.
* spiffy - Tool to create SPIFFS file system images

The script is supported on the following platforms and architectures:

* GNU/Linux i686 (32 bit Linux on Intel x86 compatible processor)
* GNU/Linux x86_64 (64 bit Linux on Intel x86 compatible processor)
* GNU/Linux armv6l (32 bit Linux on ARM V6 LE compatible processor, e.g. Raspberry Pi)
* Cygwin32 (32 bit Cygwin (POSIX environment) running on 32 bit or 64 bit Microsoft Windows)
* OSX (64 bit macOS running on Intel x86 compatible processor)

Installation is performed from the command line of a POSIX terminal:

```
wget https://github.com/riban-bw/Sming-Installer/raw/master/install.sh
chmod u+x install.sh
./install.sh
```

This installs all modules to a directory called Sming in the current working directory.