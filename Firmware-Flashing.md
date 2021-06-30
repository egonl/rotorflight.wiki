There are multiple ways to flash the RotorFlight firmware into the flight controller.

Betaflight [Wiki](https://github.com/betaflight/betaflight/wiki/Installing-Betaflight) explains the flashing process in detail.

Below, the most common methods are listed shortly.

## Using RotorFlight Configurator

The easiest option is to use Configurator Firmware Flasher to select, download, and flash the firmware all-in-one go.

**NOTE!** This is not implemented YET.


## Using RotorFlight Configurator Firmware Flasher with a firmware file

First, download a firmware [release](https://github.com/rotorflight/rotorflight-firmware/releases) or a firmware [snapshot](https://github.com/rotorflight/rotorflight-firmware/actions).

Then, using the Configurator Firmware Flasher, click "Load Firmware (Local)" and select the previously downloaded firmware file.
Finally, click "Flash Firmware".


## Using the Makefile in the firmware source package

If you are developing the firmware, you can simply type "make dfu_flash" or "make dfu_erase_and_flash" on the command prompt in Linux.


