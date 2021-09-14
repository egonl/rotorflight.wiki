For smaller builds you will probably choose to use a flight controller designed for quadcopters. These offer a great deal of features, and due to the popularity of drone racing, they are usually lightweight and very low cost. This makes them ideal for use in helicopters, with the exception that wiring them up can be fiddly. The most difficult part is usually wiring up the servo bus, as you will want to create something that accepts your existing servo connectors, and that also must be wired to different control outputs AND power, while remaining compact.

# Wiring Loom

The most straightforward options using on-hand materials is to create a wiring loom:

<img alt="Servo wiring loom" src="/rotorflight/rotorflight/blob/master/images/servo-loom.jpg" height="400" />

To create this you will need some sockets that can accept the connectors for your servos. For small helicopters these will be "PicoBlade" and for larger helicopters they will be 2.54mm pin headers, sometimes called "Futaba" or "DuPont" connectors.

If you do not have any connectors, you can remove them from your outgoing flight controller. To do this, plug a servo into the connector you want to remove. This will prevent the connector housing becoming soft and deforming. Underneath the board, apply enough solder so that you have drenched all three pins. First, press on the pins evenly from the bottom of the board with your soldering iron. Finally pull on the servo plug to remove the connector. **Be careful:** If you just try to pull on the plug without pushing the pins first, you will likely leave a pin behind on the board.

Next, using some hookup wire, solder wires to each of the control pins, as well as the power and ground pins. Connect all the power wires and solder into a single wire, then do the same for ground. Lastly you can connect your control wires to the servo outputs on your flight controller.

You may wish to use a cable tie to secure the loom together, alternatively you can carefully use CA to glue the connectors together and create a block.

# "Top Hat" PCB

<img alt="Top hat servo board" src="/rotorflight/rotorflight/blob/master/images/top-hat.jpg" height="400" />
<img alt="Top hat servo board" src="/rotorflight/rotorflight/blob/master/images/top-hat-wired.jpg" height="400" />


A neater way of accepting servo inputs is to use a "top hat" PCB designed for your application. There are a number available to be fabricated in different sizes. Please refer to the instructions in the linked repositories:

* 16x16mm, motorized tail: https://github.com/robhaswell/heli-servo-board-ghf13aio
* 20x20mm, motorized tail: https://github.com/robhaswell/heli-servo-board-20mm
* There is also a version with 5 servos and Futaba connectors, this can be printed with: https://github.com/robhaswell/heli-servo-board-20mm/blob/master/gerber-5-servos.zip

Please note that ordering these PCBs can take up to 3 weeks, so a degree of planning or patience is required!

Once you have received your board, it is recommended that you wire up connectors for your servo control wires and power, so that the board can be removed from the flight controller without desoldering.