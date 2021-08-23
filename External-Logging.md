(egonl)

Blackbox data can be logged to:
* An SD card on the FC. This is probably the best way to log: it's fast and storage is only limited by the capacity of the SD card.
* A flash chip on the FC. Logging is fast, but storage is limited and copying log files can be slow.
* Or to an external logging device: OpenLog or OpenLager. Both devices use a micro SD card. OpenLog is slow, OpenLager is a lot faster.

A flash chip or an SD card on the FC are nice, but if your FC doesn't have that you can connect an OpenLog or OpenLager logging device.

## Connecting OpenLog or OpenLager

OpenLog and OpenLager can be connected to the FC using just three wires: +5V, ground and a TX output pad from a free UART on the FC, which is connected to the RX pad of the logging device. As soon as you power the device on, it will create a new log file on the SD card. Then it'll log everything it receives to that file. Simple but effective. For maximum performance the SD card should be formatted with the [SD Association's special formatting tool](https://www.sdcard.org/downloads/formatter/). A fast SD card is needed, e.g. the Sandisk Extreme 16GB Class 10 UHS microSDHC.
 
### OpenLog
OpenLog is a [data logger developed by SparkFun](https://www.sparkfun.com/products/13712). It can record up to 250kbps, but since it doesn't have a write buffer data could be lost. For better results the original SparkFun firmware should be replaced with [Blackbox firmware](https://github.com/cleanflight/blackbox-firmware). You need an FTDI cable/adapter to update the OpenLog board. There are also OpenLog clones for sale that are already equipped with Blackbox firmware. You can check your firmware by inspecting the Config.txt file on the SD card, a file that will be created if it doesn't already exist. If it just states the baud rate (e.g. a line with a number and then a line with the word baud), it's using the Blackbox firmware. The SparkFun firmware specifies more properties in Config.txt: baud, escape, esc#, mode, verb, echo, ignoreRX.

### OpenLager
OpenLager is a Blackbox [data logger developed by dRonin](https://github.com/d-ronin/openlager/wiki). It can log a lot faster (up to 2470kbps) and uses a write buffer. It's superior to OpenLog, and unless you're on a very tight budget there's no excuse not to use OpenLager.

### F4 boards only: connecting uninverted SBUS to an RX pad to free up a TX pad
Both OpenLog and OpenLager need to be connected to the TX pin of a free UART on the FC. That UART can't be used for anything else. Some F4 boards also have an SBUS input. This is usually an inverted RX input. For example, the JHEMCU GHF13AIO has a TX2 output pad and an SBUS input pad. However, that SBUS input pad is actually an inverted RX2. Since it's not possible to have two devices on the same UART, it's not possible to connect the logging device to TX2 and a receiver to SBUS/RX2. Either connect the logger to another TX or the SBUS receiver to another RX.

SBUS is an inverted signal. The F4 processor can't invert input signals, so it needs an uninverted SBUS signal. For this you might need an external inverter, or maybe you can get an uninverted signal from the receiver itself. Then you can connect that uninverted signal to an RX pad. In case of the GHF13AIO you can connect the uninverted SBUS signal to RX1. This frees TX2 which you can then use for OpenLog/OpenLager.

Uninverted SBUS / SmartPort signals:
* [On FrSky receivers](https://oscarliang.com/uninverted-sbus-smart-port-frsky-receivers/)
* [Simple external inverter](https://quadmeup.com/simplest-hardware-inverter-for-flight-controller/)
* [External SmartPort Inverter](https://quadmeup.com/smartport-inverter-for-f4-flight-controllers/)

## Configure blackbox logging
After you've connected OpenLog/OpenLager, you should configure your helicopter for logging in Rotorflight Configurator. First you have to specify which UART is connected to OpenLog/OpenLager. Go to _Serial Ports_ tab, then select _Blackbox logging_ under _Peripherals_ for the UART used for logging. For OpenLog, select a baudrate of 250kbps, for OpenLager select 2000kbps. Click _Save and Reboot_.

Now you can assign a transmitter switch for logging under the _Modes_ tab. Find the _Blackbox_ mode and assign a range. You can choose a very broad range in order to log always. Click _Save_.

Configure what to log in the _Blackbox_ tab. Select _Serial Port_ as your _Blackbox logging device_ and a log rate of _500 Hz_ for OpenLog or _2 kHz_ for OpenLager. Under _Blackbox  debug mode_ you can specify what should be logged. There are a lot of choices, but you can select _GYRO_SCALED_ for PID tuning, _GOVERNOR_ for analyzing the governor or _CYCLETIME_ if you're interested in CPU time. Click _Save and Reboot_.

Logging will start if you arm your helicopter, unless you set `blackbox_mode` to something else than `NORMAL`. The log files can be read with Rotorflight Blackbox Explorer.