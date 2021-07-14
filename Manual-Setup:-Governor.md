> ### The purpose of the governor is to maintain constant headspeed regardless of flight inputs, flying conditions, battery voltage, external disturbances, etc.

In Rotorflight, the governor also provides other headspeed and motor related features, like slow spoolup, autorotation control, battery voltage drop compensation, and fault detection and recovery.

The governor has multiple operating _modes_, each using a slightly different equation for the throttle control. All governed modes are based on a PID control loop.


## Governor Modes

#### `OFF`

The governor is disabled, and the stabilized throttle output `ST` is always zero. The throttle signal must be routed to the ESC from another source, for example from the receiver throttle channel (`RT`).

#### `PASSTHROUGH`

The governor does not control headspeed, but provides all the other functions, like slow spool up, autorotation bailout, error recovery. In the _active_ state, the receiver throttle channel is passed through directly to the stabilized throttle output `ST`.

#### `STANDARD`

The governor is stabilizing the headspeed with the _standard_ PID control, similar to most ESCs. All aux functions are also available.

#### `MODE1`

Like _standard_, but with collective/cyclic feedforward. This is similar to the governor in most FBL systems.

#### `MODE2`

Like _mode1_, but with battery voltage compensation. The PID loop does not need to react to battery voltage fluctuations, as it is taken into account outside the PID loop.

This is usually **the best choice**.


## Governor Setup

* First enable `feature GOVERNOR`. Without the feature flag, no governor code gets executed.

* Set the governor mode to the desired operating mode, as above.

    `set gov_mode = MODE2`

* Set the motor-to-head gearing ratio. For example, a TREX-450 with 150:14T gearing would be

    `set gov_gear_ratio = 10714`

* Set maximum headspeed. Use a value that is known to be a maximum reasonable headspeed for this type of helicopter.

    **NOTE!** This value is also used for PID gain normalization. Please don't change it afterwards, as your gains will also change.

    `set gov_max_headspeed = 3400`

* Configure your transmitter throttle output for the desired headspeed.

* Tweak the timeouts and spoolup speeds/times to your liking. See below.


## Governor acceleration limits and timeouts

There are multiple settings for controlling the acceleration limits and various timeouts.

#### `gov_spoolup_time`

This is a acceleration value used in spool up. It sets the total time for spooling up from zero to max headspeed.

The unit is 0.1s.

For example, with the value 30 and max headspeed of 3000, the acceleration would be 1000 rpm/s.

Note! This parameter sets the acceleration value (to max), not the actual time to spool up to your target headspeed.


#### `gov_tracking_time`

#### `gov_recovery_time`

#### `gov_autorotation_bailout_time`

#### `gov_autorotation_min_entry_time`

#### `gov_lost_headspeed_timeout`

#### `gov_lost_throttle_timeout`


