> ### The purpose of the governor is to maintain a constant headspeed regardless of flight inputs, flying conditions, battery voltage, external disturbances, etc.

In Rotorflight, the governor also provides other motor related features, like slow spoolup, autorotation control, battery voltage drop compensation, and fault detection and recovery.


## Governor Feature

The governor can be turned ON/OFF with the feature flag `feature GOVERNOR`. 

If the feature flag is disabled, all governor functions are disabled, and there is no output to `STABILIZED_THROTTLE` in the mixer.


## Governor Modes

The governor has multiple operating _modes_, each using a slightly different method for the throttle control in the PID loop.

The mode is selected with the `gov_mode` setting with one of the values below, e.g. `set gov_mode = MODE2`

#### `OFF`

The governor is disabled, and the stabilized throttle output `ST` is always zero. In the mixer, the throttle signal must be routed to the ESC from another source, for example from the receiver throttle channel (`RT`).

#### `PASSTHROUGH`

The governor does not control the headspeed, but provides all the aux functions, like slow spool up, autorotation bailout, and error recovery. In the _active_ state, the receiver throttle channel is directly passed through to the stabilized throttle output `ST`.

#### `STANDARD`

The governor is stabilizing the headspeed with a _standard_ PID control, similar to most ESCs. All aux functions are also active.

#### `MODE1`

Like _standard_, but with collective/cyclic precompensation. This is similar to governors in most FBL systems.

#### `MODE2`

Like _mode1_, but with battery voltage compensation. The PID loop does not need to react to battery voltage fluctuations, as it is taken into account outside the PID loop.

This is usually **the best choice**.

## Governor Basic Settings

#### `gov_max_headspeed`

The governor target headspeed is calculated by multiplying the `gov_max_headspeed` setting with the throttle input signal. Thus, this is the highest headspeed that the governor would ever try to maintain, when the throttle input is at 100%.

This setting is _also_ used in the PID loop, as a reference for gain normalization.

It is preferable to set this to a known maximum value for the type of the helicopter, and try not to change it afterwards, as it will affect the PID loop gains and normalization.


#### `gov_gear_ratio`

This setting defines the gearing ratio between the motor #1 and the main rotor (x1000). For example, Trex-450 with 150:14 gearing would have `set gov_gear_ratio = 10714`.


## Governor acceleration limits and timeouts

There are multiple settings for controlling the acceleration limits and various timeouts.

#### `gov_spoolup_time`

This is an acceleration limit used for spooling up. It sets the acceleration limit that is equivalent to total time for spooling up from zero to max headspeed. The unit is 0.1s. Value 0 disables the limit.

For example, with a value of 30 and max headspeed of 3000rpm, the acceleration would be 3000 / (30 * 0.1) = 1000 rpm/s.

#### `gov_tracking_time`

Acceleration limit for normal operation. When the requested headspeed changes when the governor is active, this parameter limits the rpm change speed (acceleration). Units as above.

Typical value is 5..50.

#### `gov_recovery_time`

Acceleration limit for error recovery. When the governor is recovering from lost headspeed or lost throttle signal, this is the max acceleration for the following (faster) spoolup. Units as above.

#### `gov_autorotation_bailout_time`

Acceleration limit for autorotation bailout. When the governor is spooling up from autorotation, it is limiting the spoolup speed with this parameter. Units as above.

#### `gov_autorotation_min_entry_time`

The governor must have been active at least this many seconds, before autoration state can be entered. 

Unit is seconds.

#### `gov_autorotation_timeout`

In the _autorotation _state, if high throttle returns before this timeout expires, the spoolup is done with bailout acceleration.
After the expiration, the governor enters the _idle_ state, and any subsequent spoolup is slow.

Unit is 0.1s.

Typical value is 10..100.

#### `gov_lost_headspeed_timeout`

If the headspeed rpm signal is lost, the governor enters an intermediate state where it is waiting for the rpm signal to return. If the signal returns before this timeout expires, the spoolup is done with the recovery acceleration. If the timeout expires, the governor enters the _idle_ state, and any future spoolup would happen with the default (slow) spoolup acceleration. 

Unit is 0.1s.

Typical value is 5..50.

#### `gov_lost_throttle_timeout`

When the throttle input (from receiver) goes to zero, the governor enters an intermediate state where it is waiting for the throttle to return. If the throttle returns before this timeout expires, the spoolup is done with the recovery acceleration. If the timeout expirs, the governor enters _off_ state, and any future spoolup will be slow.

**NOTE!** The purpose of this feature is to allow fast spoolup in case the throttle cut (hold) is hit accidentally. If high throttle is returned very soon after, the heli will spool up quickly and hopefully keep on flying.

Unit is 0.1s.

Typical value is 5..50.


## Governor Tuning

#### `gov_gain`

Master gain for the governor PID loop.

#### `gov_p_gain`

P-gain for the governor PID loop.

#### `gov_i_gain`

I-gain for the governor PID loop.

#### `gov_d_gain`

D-gain for the governor PID loop.

#### `gov_f_gain`

Feedforward gain for the governor PID loop.

#### `gov_cyclic_ff_weight`
#### `gov_collective_ff_weight`

The relative weights for cyclic and collective feedforward, respectively.

Typical value 10..100.

#### `gov_pwr_filter`
#### `gov_rpm_filter`

The inputs to the governor must be clean from excess noise. Both the voltage and RPM input are filtered with a BIQUAD filter, with the frequency cutoffs set by these variables. 

For TREX-450, 10Hz is a suitable value. Smaller helis may need higher cutoffs, as they have less momentum in the rotor.


## Governor throttle input ranges

With the governor, the transmitter throttle channel is controlling the governor, rather than the ESC directly.

Depending in which range the throttle value falls into, the governor will function differently.

#### THROTTLE < `min_check`

This throttle value indicates _throttle hold_ (throttle cut) condition. It's guaranteed that all motors are stopped immediately. The throttle output from the governor is guaranteed to be zero.

**NOTE!** Make sure your transmitter is sending a value lower than `min_check` when _throttle hold_ is activated.

**NOTE!** Throttle hold **SHOULD NOT** be used for autorotation.

#### `min_check` < THROTTLE < `1100us`

In this range, the governor is in _idle_ or _autorotation_ state, and the output is zero - the main motor is stopped. 

**NOTE!** Motorized tail is fully active in this range.

**NOTE!** If you want to perform autorotation with the main motor stopped, use this range!


#### `1100us` < THROTTLE < `1200us`

In this range, the governor is in _idle_ or _autorotation_ state, and the output is in 0% - 10%, increasing linearly through the range.

**NOTE!** Motorized tail is fully active in this range.

**NOTE!** If you want to perform autorotation with the main motor running, use this range!


#### `1200us` < THROTTLE < `2000us`

In this range, the governor is in _active_ state, and the requested rpm is 20%..100% of the `gov_max_headspeed`.


## Governor State

The governor internal state can be observed in the blackbox log. It is a good indication what the governor is trying to do.

#### `OFF`

The governor is disabled and the throttle output is zero.

#### `IDLE`

The governor is idle, because the input throttle is in the _idle_ range. The throttle ouput is as described above - 0..10%.

#### `SPOOLING_UP`

The input throttle has transitioned from low to high, and the governor is spooling up slowly.

#### `ACTIVE`

The governor has reached the target headspeed and is actively maintaining it.

#### `LOST_THROTTLE`

The throttle signal has suddenly dropped from high to low. If the throttle returns quickly, a recovery spoolup is performed.

This state is for convenience, when the pilot accidentially hits throttle hold, and then realises the mistake.

#### `LOST_HEADSPEED`

The RPM input signal is lost. The governor will wait for a little while for the signal to return, before spooling down.

It the signal returns quickly, a recovery spoolup is performed.

#### `RECOVERY`

The governor is performing a recovery spoolup after one of the conditiona above.

#### `AUTOROTATION`

The throttle has dropped from high to the autorotation range. The governor is expecting the throttle to return once the autorotation has been performed. Once the throttle return, the governor moves to the state below.

#### `AUTOROTATION_BAILOUT`

Throttle has returned while in `AUTOROTATION` state, and the governor is performing a autorotation bailout.










