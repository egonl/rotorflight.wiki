# THIS IS A SKELETON WIKI PAGE - IT IS WORK-IN-PROGRESS

> The purpose of the servo configuration is to convert the _commanded servo angle_ into _servo PWM signal_.

See `CLI commands` for further details about the commands used.

- If possible, do initial setup before installing servos to the frame

- Configure initial values for each servo type: 1520us or 760us.

    Servo #1 is 1520us cyclis servo: `servo 1 1000 2000 1500 0 500 0`

    Servo #4 is 760us tail servo: `servo 4 500 1000 750 0 250 0`

- Attach servo arms

- Check that servos are connected correctly (movement & correct ports)

    Set servo #1 position to +50%: `servo override 1 500`

    Set servo #1 position to -50%: `servo override 1 -500`

- Adjust trim to center the arms

    Force all servos to center: `servo override 0`

    Adjust servo #1 trim to -10: `servo 1 1000 2000 1500 -10 500 0`

- OPTIONAL: Check correct scale, 100% should give 60deg deflection

    Set servo #1 to 100%: `servo override 1 1000`

    Measure deflection - adjust multiplier if needed:

    Set multiplier to 490: `servo 1 1000 2000 1500 -10 490 0`

- Install servos to the frame

- Check correct direction - reverse if needed

    Set servo position to +50%: `servo override 1 500`

    Reverse servo #1: `servo 1 1000 2000 1500 -10 -490 0`

- Check free movement range - adjust limits

    Set high limit to 1900: `servo 1 1000 1900 1500 -10 -490 0`

    Set low limit to 1100: `servo 1 1100 1900 1500 -10 -490 0`

- Save new settings

**NOTE!** Servo limits are for avoiding mechanical issues!

**DO NOT** use servo limits for adjusting maximum roll/pitch/collective.

