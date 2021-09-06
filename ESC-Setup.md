[RPM Filtering](RPM-Filter) is recommended when using Rotorflight: it uses motor RPM information to identify and filter out vibrations that are coming from the main and tail rotors. There are two ways for obtaining it:

* Bidirectional DSHOT RPM telemetry
* Frequency sensor

# 1. Bidirectional DSHOT RPM Telemetry
BLHeli_32 and some BLHeli_S alternatives -like Bluejay- support [bidirectional DSHOT](Bidirectional-Dshot). For helicopters it's important that *braking* **and** *damped light* are disabled on the ESC for the main motor, else the main motor will stop too abrupt. Not nice, especially if your helicopter doesn't support autorotation. In BLHeli_32, disable *Brake On Stop* and enable *Non Damped Mode*, like this:

![BLHeli_32](https://github.com/rotorflight/rotorflight/blob/master/wiki/esc-setup/blheli_32%20main%20motor.png)

However, enable damping on the ESC for the tail motor if you have one. It will improve tail performance.

BLHeli_S doesn't support bidirectional DSHOT, but there's one [very specific version of Bluejay](Bidirectional-Dshot#1-bluejay) that supports both bidirectional DSHOT *and* non damped mode.

# 2. Frequency Sensor
If your ESC doesn't support telemetry, you can use an RPM sensor. [Hobbywing has one](https://www.hobbywingdirect.com/products/rpm-sensor) for brushless motors. [This page](Frequency-Sensor) describes how to configure it.

# Wait... Can't I Use That ESC Telemetry Wire?
Some ESCs have a seperate signal wire for telemetry, like some BLHeli_32 and KISS ESCs. These ESCs use the KISS protocol, which contains RPM information. However, it's too slow to be usefull for RPM filtering. See [this article](https://brushlesswhoop.com/dshot-and-bidirectional-dshot/#what-is-esc-telemetry) from Chris Landa.

Some Hobbywing ESCs also have telemetry output, see for example the Developers Guide in the [Platinum 50A/100A V3 user manual](https://www.hobbywing.com/products/enpdf/Platinum50AV3-100AV3.pdf). This signal too can't be used for RPM filtering, since it's not fast enough.