# Initial setup 
Run these commands inside Linux to clone the Rotorflight repository and install the toolchain.
```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install build-essential
$ git clone https://github.com/rotorflight/rotorflight-firmware.git
$ cd rotorflight-firmware
$ make arm_sdk_install
```
# Updating and Rebuilding the Firmware
Navigate to your local Rotorflight repository and use the following steps to pull the latest changes and rebuild your version of Rotorflight. Processor targets are STM32F405, STM32F411, STM32F745 and STMF7X2. This example uses the STM32F411 target.

```
$ git pull
$ make clean TARGET=STM32F411
$ make STM32F411
```

You can now find the firmware HEX files in the obj directory, e.g. obj/rotorflight_4.2.9_STM32F411.hex.

# Switch to a Different Branch
De default branch is *master*. However, most development is done in the *devel* branch. To switch to the *devel* branch, navigate to your local Rotorflight directory and type:
```
$ git checkout devel
```
Switching back to the *master* branch is just as easy:
```
$ git checkout master
```
