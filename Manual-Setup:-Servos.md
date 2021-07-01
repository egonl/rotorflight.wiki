# THIS IS A SKELETON WIKI PAGE - IT SHOULD BE REWRITTEN ASAP

See the CLI reference page for full description of the commands used.

1.  Configure the servo type for each servo

    Example. For normal (1520us) servos, set

    `servo 1 1000 2000 1500 0 500 0`

    Example. For narrow band (760us) servos, set

    `servo 1 500 1000 750 0 250 0`


2.  Check that the servos are connected correctly

    Set the servo override for each servo separately, and observe that the right servo is moving!

    Example. Override servo #1 to +50% (30deg).

    `servo override 1 500`

    Example. Disable servo #1 override.

    `servo override 1 off`


