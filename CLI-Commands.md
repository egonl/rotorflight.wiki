This page documents the CLI Commands that are different from Betaflight.

Please refer to [Betaflight Wiki](https://github.com/betaflight/betaflight/wiki) for all compatible commands.


# Rotorflight specific CLI Commands

## mixer

The `mixer` command is used to configure the output mixing facility, that is responsible for directing control commands to the correct output ports.

### mixer

The `mixer` command without any parameters will print the current mixer configuration.


### mixer reset

The `mixer reset` command will reset the mixer, and delete all configurations.


### mixer input

The `mixer input` command is used for configuring the mixer input channels.
Without any parameters, it will print the current configuration.

The mixer input channels are:

* SR - Stabilized Roll
* SP - Stabilized Pitch
* SY - Stabilized Yaw
* SC - Stabilized Collective
* ST - Stabilized Throttle
* CR - Commanded Roll
* CP - Commanded Pitch
* CY - Commanded Yaw
* CC - Commanded Collective
* CT - Commanded Throttle
* RR - Receiver Roll channel
* RP - Receiver Pitch channel
* RY - Receiver Yaw channel
* RC - Receiver Collective channel
* RT - Receiver Throttle channel
* AUX1 - Receiver AUX1 channel
* AUX2 - Receiver AUX2 channel
* AUX3 - Receiver AUX3 channel
* CH9..CH18 - Receiver channels 9..18

#### mixer input reset

This command will delete all mixer input configurations.


#### mixer input _ch min max scale_

This command is used for setting the minimum, maximum, and scaling values for the input.


### mixer rule 

### mixer override


## servo

## motor



# Deleted CLI Commands

This is a list of Betaflight CLI commands that are not available in Rotorflight.

* smix

