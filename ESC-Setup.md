[RPM-Filtering](RPM-Filter) is recommended when using Rotorflight: it uses motor RPM information to identify and filter out vibrations that are coming from the main and tail rotors. There are three ways for obtaining it:

* Bidirectional DSHOT RPM telemetry
* ESC telemetry
* Frequency sensor

# 1. Bidirectional DSHOT RPM telemetry
BLHeli_32 and some BLHeli_S alternatives -like Bluejay- support [bidirectional DSHOT](Bidirectional-Dshot). For helicopters it's important that *braking* **and** *damped light* are disabled on the ESC for the main motor, else the main motor will stop too abrupt. Not nice, even if your helicopter doesn't support autorotation. In BLHeli_32, disable *Brake on Stop* and enable *Non damped mode*, like this:

![BLHeli_32](https://github.com/rotorflight/rotorflight/blob/master/wiki/esc-setup/blheli_32%20main%20motor.png)

However, enable damping on the ESC for the tail motor if you have one. It will improve tail performance.

BLHeli_S doesn't support bidirectional DSHOT, but there's one [very specific version of Bluejay](Bidirectional-Dshot#1-bluejay) that supports both bidirectional DSHOT *and* non damped mode.

# 2. ESC telemetry
Some ESC's have a seperate signal wire for RPM telemetry, like some Hobbywing ESC's. Connect that signal wire to an RX pad of a free UART.

TODO: Check support in Rotorflight for `set esc_sensor_protocol = HOBBYWINGV4` and test.

# 3. Frequency sensor
If your ESC doesn't support telemetry, you can use an RPM sensor. [Hobbywing has one](https://www.hobbywingdirect.com/products/rpm-sensor) for brushless motors. Attach the sensor to two of the three motor wires, and connect the signal wire of the sensor to an RX pad of a free UART. 

TODO: Check support in Rotorflight for `set esc_sensor_protocol = HOBBYWINGV4` and test.
