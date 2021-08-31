## Connecting an Uninverted Signal to an RX Pad

SBUS and SmartPort are inverted signals. The F4 processor can't invert input signals, so it needs an uninverted signal. For this you might need an external inverter to invert the inverted signal, or maybe you can get an uninverted signal from the receiver itself. Then you can connect that uninverted signal to an RX pad. In case of the GHF13AIO you can connect the uninverted SBUS signal to RX1. This frees TX2 which you can then use for OpenLog/OpenLager.

Uninverted SBUS / SmartPort signals:
* [On FrSky receivers](https://oscarliang.com/uninverted-sbus-smart-port-frsky-receivers/)
* [Simple external inverter](https://quadmeup.com/simplest-hardware-inverter-for-flight-controller/)
* [External SmartPort Inverter](https://quadmeup.com/smartport-inverter-for-f4-flight-controllers/)

