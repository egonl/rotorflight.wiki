### Mixer input scaling setup procedure

For calibrating the mixer scaling, please follow the steps below.

1.  Turn on mixer input override
    This will force all inputs to a constant value.

    `mixer override 0`

2.  Set override to 66.6% on the axis to be calibrated (pitch in the following)

    `mixer override SP 666`

3.  Measure the pitch blade angle.

4.  Adjust the scaling rate until blade angle is 8deg
    
    For example - change pitch scaling to 800:

    `mixer rate SP 800`

5.  Repeat for all stabilized control axis
    * ROLL (SR)
    * PITCH (SP)
    * YAW (SY)
    * COLLECTIVE (SC)

6. Turn off mixer override

    `mixer override off`

7. Save / store new settings

**NOTE!** Yaw axis is rather difficult to measure, so a best guess is usually enough. It's
not necessary to get it spot on, unlike the other axis.