### Install Rotorflight Configurator
Start by downloading and installing the latest Rotorflight Configurator [snapshot](Snapshots). This walk-through uses Windows, but it should also work on Linux or Mac OS.

### Install Drivers
On Windows, install the STM USB Drivers from the links on the Rotorflight Configurator page. 

### Flash Firmware to FC

![Step 1](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic1.png)

Connect the flight controller to your computer with an USB cable and click on **Update Firmware** then **Load Firmware (Local)**. Select the **Full Chip Erase** option from the switch. This will remove all previous configurations. Choose a firmware HEX file, either downloaded from a [snapshot](Snapshots) or compiled from the source code (## Link needed. As per heliflight3D). Make sure the target HEX is built for your flight controllers processor (e.g. STM32F411, STM32F405, STM32F722 etc).

![Step 2](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic2.png)

Click on **Flash Firmware** to load firmware to the flight controller. Once complete it should show **Programming Successful**

![Step 3](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic3.png)

### Configure using dump file 
The flight controller now has the Rotorflight Firmware. However, in this state there are no pins configured. The FC does not know how to talk to the ESC's, servos, receiver etc. We need to load a configuration dump file to assign these inputs and outputs.  

Click on the **Connect** icon in the top right hand of the screen. 

![Step 4](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic4.png)

A warning message will be displayed letting you know that nothing is configured yet. Just click **Close**.

![Step 5](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic5.png)

Click on **Enable Expert Mode** to expand the list of Tabs available. Click on the **CLI** tab.

![Step 6](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic6.png)

Select **Load from file** and select your dump file. This can also be done by copy and paste of the text into the CLI. 

![Step 7](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic7.png)

When the file is loaded type `save` and press Enter. The FC will now reboot.

![Step 8](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic8.png)

### Help... that didn't work. Its bricked!
Ok, so after rebooting you are no longer able to connect to the FC via USB. This can happen if your configuration file is not correct (USB becomes unallocated) or if you have loaded the incorrect firmware for the processor type. Don't worry: the bootloader can't be bricked, it's in ROM. You can always reload the firmware via the DFU (device firmware update) mode. Most flight controllers have a 'boot' button or pins which are used to enter DFU mode. Generally you can just enter DFU mode by pushing the button or bridging the boot pins as you plug the USB in (while the Rotorflight Configurator is open).
    
![Boot Pins](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic9.png)

Rotorflight Configurator will display **DFU  - STM32 BOOTLOADER ** at the top of the page after a successful DFU connection. Click on the **Update Firmware** and follow the steps above to re-flash the firmware as required. 
  
![Boot Pins](https://github.com/rotorflight/rotorflight/blob/master/wiki/Firmware%20flashing%20and%20configuring/pic10.png)