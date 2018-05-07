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

## Sming
This is platform agnostic - a common package is used by all platforms.
This needs to be updated for each Sming release. It may be created from any platform.

* git clone https://github.com/SmingHub/Sming.git
* cd Sming
* git checkout 3.5.1
* export SMING_HOME=$PWD/Sming
* export ESP_HOME=
* cd $SMING_HOME
* make -C $SMING_HOME dist-clean
* make -C $SMING_HOME test
* Build docs. (or don't - make available online)
* cd ..
* rm -rf .git AddingExternalSource.md appveyor.yml commandHandler.md CONTRIBUTING.md docker Readme.md
* cd ..
* zip -r Sming-X.Y.Z.zip Sming/Sming Sming/samples Sming/docs Sming/LICENSE Sming/tools/decode-stacktrace.py Sming/tools/memanalyzer.py
* Upload to bintray

## SDK
This is platform agnostic - a common package is used by all platforms.
This does not need to be updated for each Sming release unless new version of Sming depends on or supports newer version of SDK.

* Download SDK from Espressif
* Upload to bintray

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

## bintray
* Publish files

## github
* Change "Current version of Sming:"
