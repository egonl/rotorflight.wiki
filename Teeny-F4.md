The Teeny F4 Pro is an F405 based FC that runs on 1S or 2S. It is a 16x16mm mounting pattern.


![TeenyF4 wiring](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4/Teeny-F4-Pro.png)

![TeenyF4 Specifications](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4/Teeny-F4-Pro-Specs.png)


# Teeny-F4-Pro hardware configuration settings
The Teeny F4 Pro uses the OMNIBUSF4SD custom defaults. These are located in the [[custom defaults repository | https://github.com/rotorflight/rotorflight-targets/tree/master/configs]]. Load the OMNIBUSF4SD.config file to your board after flashing rotorflight to configure your hardware (e.g. Servo pins, motor pins, timers, DMA etc). As this is a custom defaults file it can be used for any FC sharing the AIRB-OMNIBUSF4SD custom defaults (this can be found in the specs as shown in the pic above).    

# Teeny-F4-Pro Configuration Examples
## K110 
The teeny F4 Pro has been used on a K110 helicopter using a HAKRC 10Ax4 ESC and servo top hat ([See Servo Wiring](Servo-Wiring)). The ESC is BLheli_S so [Bidirectional DSHOT](Bidirectional-Dshot) is configured with Bluejay ESC firmware. The configuration Diff file for this helicopter is located in the [[Examples repository| https://github.com/rotorflight/rotorflight/tree/master/examples/contrib]].
   
<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4/Teeny-F4-Pro-1.jpg" width=390 align=right>
<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4/Teeny-F4-Pro-2.jpg" width=390 align=center>
<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4/Teeny-F4-Pro-3.jpg" width=390 align=left>


