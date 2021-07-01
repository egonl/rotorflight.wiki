# THIS IS A SKELETON WIKI PAGE - IT SHOULD BE REWRITTEN ASAP

Read the command reference for `servo` command.

- Configure the initial values for each servo type: 1520us or 760us.

    Example: `servo 1 1000 2000 1500 0 500 0`

    Example: `servo 1 500 1000 750 0 250 0`

- Attach servo arms

- Check that servos are connected correctly (movement & correct ports)

    Set servo position to +50%: `servo override 1 500`

    Set servo potision to -50%: `servo override 1 -500`

- Adjust trim to center the arms

    Force all servos to center: `servo override 0`

    Adjust trim: `servo trim 1 -10`

- Install servos to the frame

- Check correct direction - reverse if needed

    Set servo position to +50%: `servo override 1 500`

    Reverse servo #1: `servo reverse 1`

- Check free movement range - adjust limits

    Set upper limit to 1900: `servo 1 1000 1900 1500 -10 500 0`

- Save new settings

