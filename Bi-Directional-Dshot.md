Several features of Rotorflight require telemetry data for the motor speed such as the Govenor and RPM Filtering. One method for the FC to get this motor Speed is via Bi_directional Dshot  [[More details on Bi-directional Dshot and RPM filtering at betaflight |https://github.com/betaflight/betaflight/wiki/Bidirectional-DSHOT-and-RPM-Filter]]  

### 'Bi-directional Dshot'

Bi-directional dshot is an ESC protocol which enables communications in both directions between the FC and the ESC. The speed command can be sent by the FC to the ESC and the ESC responds by sending the current motor eRPM (electrical RPM).

From the 'Motors' tab in Rotorflight Configurator select Dshot ESC protocol (DSHOT150-DSHOT600) and enable Bi-Directional Dshot. As indicated this functionality requires supported ESC firmware. 

### 'Supported ESC Firmware'  
#### 'BLHeli_32'
Bi-directional dshot is fully supported from firmware version 32.7.0 onward. ESC's with earlier firmware will have to be updated before speed telemetry will operate.     

#### 'BLHeli_s'
BLHeli_s ESC's do not support bi-directional Dshot. In order to access this functionality with a BLheli_s ESC, aftermarket firmware must be flashed. There are currently 3 options for this: 

##### 'Bluejay'
Bluejay is an open source firmware for BLheli_s ESC's which supports Bi-directional Dshot [[https://github.com/mathiasvr/bluejay]]. This firmware has been used successfully for several Heliflight & Rotorflight builds. Bluejay is capable of flashing individual settings to each ESC (tail and main) which is important when using an all in one (AIO) board. Bluejay also has firmware that disables damped_light (regenerative breaking) which if left on the main motor can result in rapid yawing on throttle hold.    

Bluejay can be flashed to the ESC via betaflight passthrough. After connecting the ESC to the FC and assigning the correct resource pins open the [[online configurator|https://esc-configurator.com/]]. From the 'Settings' button (next to connect) select 'disable common settings'. This will enable individual configs to be written. Firmware with no brake and damped light mode disabled can be found [[here|https://github.com/mathiasvr/bluejay/files/6618061/v0.13_nobrake.zip]]. This can be flashed via the 'Flash local' command.   

##### 'BLheli_M'
BLheli_M or JazzMaverick. This does work however is not recommended after firmware version 16.73. Cannot disable damped light mode and does not have the ability to download individual config to each ESC [[JazzMaverick|https://github.com/JazzMaverick/BLHeli/tree/JazzMaverick-patch-1/BLHeli_S%20SiLabs]] 

##### 'JESC'
Jesc is a paid firmware version for BLheli_s ESC's which supports Bi-directional Dshot [[https://jflight.net/index.php]]. 

  



