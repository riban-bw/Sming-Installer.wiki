This page describes the process to build a version of the Sming-Installer.

## xtensa-lx106-elf
This is platform specific - a package must be created for each platform.
This does not need to be updated for each Sming release unless new version of Sming depends on newer version of xtensa-lx-106 or updated cross compiler provides fixes, e.g. security update.

* git clone --recursive https://github.com/pfalcon/esp-open-sdk.git
* cd esp-open-sdk
* sudo chown -R [username] ./
* make STANDALONE=n
* zip -r xtensa-lx106-elf-PLATFORM-ARCHITECTURE.zip xtensa-lx106-elf
* Upload to bintray

## SDK
This is platform agnostic - a common package is used by all platforms.
This does not need to be updated for each Sming release unless new version of Sming depends on or supports newer version of SDK.

* wget https://github.com/espressif/ESP8266_NONOS_SDK/archive/v3.0.zip
* Upload to bintray

## Sming
This is platform agnostic - a common package is used by all platforms.
This needs to be updated for each Sming release. It may be created from any platform.

* git clone https://github.com/SmingHub/Sming.git
* cd Sming
* git checkout SMING_VERSION
* export SMING_HOME=$PWD/Sming
* export ESP_HOME=PATH_TO_ESP_TOOLKIT
* make -C $SMING_HOME dist-clean
* make -C $SMING_HOME
* make -C $SMING_HOME clean
* make -C $SMING_HOME ENABLE_SSL=1
* chmod a+x $SMING_HOME/third-party/axtls-8266/tools/make_certs.sh
* cd ..
* zip -r Sming-X.Y.Z.zip Sming/Sming Sming/samples Sming/LICENSE Sming/tools/decode-stacktrace.py Sming/tools/memanalyzer.py
* Upload to bintray

### Changes to Sming-Installer
* git branch X.Y.Z
* Change Sming version in header comments
* Change SMING_VERSION
* Update README.md Sming version

## esptool
This is platform agnostic - a common package is used by all platforms.
This does not need to be updated for each Sming release unless new version of Sming depends on newer version of esptool. It may be created from any platform.

* wget https://github.com/themadinventor/esptool/archive/master.zip
* unzip master.zip
* cd esptool-master
* zip esptool.zip esptool.py LICENSE README.m	d
* Upload to bintray

## esptool2
This is platform specific - a package must be created for each platform.
This does not need to be updated for each Sming release unless new version of Sming depends on newer version of esptool2.

* wget https://github.com/raburton/esptool2/archive/master.zip
* unzip master.zip
* cd esptool2-master
* make
* zip esptool2-PLATFORM-ARCHITECTURE.zip esptool2.EXT
* Upload to bintray
	
## spiffy
This is platform specific - a package must be created for each platform.
This does not need to be updated for each Sming release unless new version of Sming contains changes of spiffy source code.

* cd $SMING_HOME/../tools/spiffy
* make
* zip spiffy-PLATFORM-ARCHITECTURE.zip spiffy.EXT
* Upload to bintray

## bintray (sming-bw)
* Publish files

## github
* Change "Current version of Sming:"
