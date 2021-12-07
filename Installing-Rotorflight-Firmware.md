### Install Rotorflight Configurator
Start by downloading and installing the latest Rotorflight Configurator [snapshot](Snapshots). This walk-through uses Windows, but it should also work on Linux or Mac OS.

### Install Drivers
On Windows, install the STM USB Drivers from the links on the Rotorflight Configurator page.

### Back up Betaflight Config
Rotorflight is based on Betaflight, and uses the Betaflight configuration as its base. You should make a copy of the configuration that the FC shipped with:

1. Launch the Rotorflight Configurator.
2. Plug in your FC and click Connect. You may need to choose the appropriate serial port from the dropdown in the top right.
3. Ignore message about "Non - Rotorflight firmware" and Close the dialog.
4. Go to the CLI tab if not already selected.
5. Press *Clear output history*.
6. Type `dump all` into the command box and press Enter.
7. Press *Save to File* and save the file somewhere.

It is recommended that you create a directory on your computer for saving information related to Rotorflight.

### Flash Firmware to FC

Now you are ready to install the Rotorflight firmware.

![Step 1](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic1.png)

1. Connect the flight controller to your computer with an USB cable and click on *Update Firmware*.
2. Click *Load Firmware (Local)* and select the `.hex` file which matches your flight controller, e.g. `rotorflight_4.2.9_20211018_STM32F7X2.hex`. Make sure the target HEX is built for your flight controller's processor (e.g. STM32F411, STM32F405, STM32F722 etc).
3. Select the *Full Chip Erase* option from the switch. This will remove all previous configurations.

![Step 2](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic2.png)

4. Click on *Flash Firmware* to load firmware to the flight controller. Once complete it should show *Programming Successful*. 

![Step 3](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic3.png)

**Note**: If you receive the error *Rebooting device to bootloader: FAILED* then you will need to manually place the FC into bootloader mode. Do this by holding down the *BOOT* button while connecting it to your computer.

**Note**: If you're on Windows and it hangs while displaying *Initiating reboot to bootloader*, you'll need to install the proper driver for the *STM32 BOOTLOADER* device.
- Make sure the device *STM32 BOOTLOADER* is installed and showing up in the *Device Manager*, either under *Other Devices* or under *Universal Serial Bus devices*. Select *View > Show Hidden Devices* in order to see all installed devices. You might need to de-install all *STM Device in DFU Mode* devices under *Universal Serial Bus Controllers* before Windows will install the *STM32 BOOTLOADER* device.
- In the Configurator, go to the *CLI* and type `dfu`. 
- Start Zadig (see download link on the *Welcome* tab in the Configurator), select *Options > List all Devices*, select *STM32 BOOTLOADER* and change the driver to WinUSB. *Flash firmware* should now work.

![Zadig](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/zadig.png)

### Configure using dump file 
The flight controller now has the Rotorflight Firmware. However, in this state there are no pins configured. The FC does not know how to talk to the ESC's, servos, receiver etc. We need to load a configuration dump file to assign these inputs and outputs.  

Initially you will load in the Betaflight configuration you have saved in the first step. This will be the starting point for your configuration. If you do not have this, you may also use the correct target for your `board_id` from Betaflight: https://github.com/betaflight/unified-targets/tree/master/configs/default.

Click on the *Connect* icon in the top right hand of the screen. 

![Step 4](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic4.png)

A warning message will be displayed letting you know that nothing is configured yet. Just click *Close*.

![Step 5](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic5.png)

Click on the *CLI* tab. Select *Load from file* and select your dump file. This can also be done by copy and paste of the text into the CLI. 

![Step 7](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic7.png)

When the file is loaded type `save` and press Enter. The FC will now reboot.

![Step 8](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic8.png)

**Note:** You may see some errors from loading the Betaflight configuration, these are just due to changed commands and can be ignored.

### Help... that didn't work. Its bricked!
Ok, so after rebooting you are no longer able to connect to the FC via USB. This can happen if your configuration file is not correct (USB becomes unallocated) or if you have loaded the incorrect firmware for the processor type. Don't worry: the bootloader can't be bricked, it's in ROM. You can always reload the firmware via the DFU (device firmware update) mode. Most flight controllers have a 'boot' button or pins which are used to enter DFU mode. Generally you can just enter DFU mode by pushing the button or bridging the boot pins as you plug the USB in (while the Rotorflight Configurator is open).
    
![Boot Pins](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic9.png)

Rotorflight Configurator will display *DFU - STM32 BOOTLOADER* at the top of the page after a successful DFU connection. Click on the *Update Firmware* and follow the steps above to re-flash the firmware as required. 
  
![Boot Pins](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic10.png)

**Next**: Proceed to [Manual Setup](Manual-Setup).