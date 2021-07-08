This page documents the CLI settings that are different from Betaflight.

Please refer to [Betaflight Wiki](https://github.com/betaflight/betaflight/wiki) for all compatible settings.

# Rotorflight specific CLI settings

#### `abs_control = ON|OFF`

Master on/off switch for Absolute Control.

#### `angle_level_limit`

Renamed from `level_limit`


## Helicopter settings

#### `main_rotor_dir = CW|CCW`

Main rotor rotation direction: Clock-wise (CW) or counter-clock-wise (CCW).

#### `motor_tail = ON|OFF`

Set to ON if tail has a separate motor.

#### `motor_rpm_lpf = <Hz>,<Hz>,<Hz>,<Hz>`

LPF cutoffs for motor RPM measurement filters, one for each (possible) motor.

#### `normalization_mode = NONE|LINEAR|ABSOLUTE`

Type of normalization applied to PID gains vs. rotor speed.

#### `iterm_decay = <value>`

I-term decay rate when not fully spooled up. Prevents tipping over on the ground.


## Governor settings

#### `gov_mode = OFF|PASSTHROUGH|NORMAL|MODE1|MODE2`

The main rotor speed governor operating mode. 

#### `gov_gear_ratio = <value>`

The gearing ratio between the main rotor and the motor, x1000. 
For example, TREX-450 with 150:14 gears would have value 10714.

#### `gov_max_headspeed`

The maximum headspeed for the helicopter, matching 100% throttle input.

#### `gov_spoolup_time`

The time constant when spooling up from idle [x10].

For example, value 150 would mean it takes 15sec for the main rotor to spool up from zero to max headspeed.

#### `gov_tracking_time = <value>`

The time constant for throttle signal changing speed [x10]. This value indicates the time for the full range throttle change.

For example, value 30 would mean it takes 3sec for the main rotor to change speed from zero to max headspeed.

#### `gov_recovery_time = <value>`

#### `gov_autorotation_bailout_time`
#### `gov_autorotation_min_entry_time`
#### `gov_autorotation_timeout`

#### `gov_lost_headspeed_timeout`
#### `gov_lost_throttle_timeout`

#### `gov_pwr_filter`
#### `gov_rpm_filter`

#### `gov_collective_ff_weight`
#### `gov_cyclic_ff_weight`

#### `gov_gain`
#### `gov_p_gain`
#### `gov_i_gain`
#### `gov_d_gain`
#### `gov_f_gain`

#### `gov_ff_exponent`

#### `gov_vbat_offset`

## RPM Filter settings

#### `gyro_rpm_filter_bank_gear_ratio`
#### `gyro_rpm_filter_bank_max_hz`
#### `gyro_rpm_filter_bank_min_hz`
#### `gyro_rpm_filter_bank_motor_index`
#### `gyro_rpm_filter_bank_notch_q`

#### `pitch_lpf = <Hz>`

Extra filtering on PID pitch axis.

#### `roll_lpf = <Hz>`

Extra filtering on PID roll axis.

#### `yaw_lpf`

Extra filtering on PID yaw axis.

#### `yaw_center_offset`

An extra offset for yaw, if zero yaw command does not yield zero yaw rate.

#### `yaw_collective_ff_gain`
#### `yaw_collective_ff_impulse_freq`
#### `yaw_collective_ff_impulse_gain`
#### `yaw_cyclic_ff_gain`



# Removed settings

Below is a list of settings that are not available in Rotorflight.

#### `3d_deadband_high`
#### `3d_deadband_low`
#### `3d_deadband_throttle`
#### `3d_limit_high`
#### `3d_limit_low`
#### `3d_neutral`
#### `3d_switched_mode`
#### `acc_limit`
#### `acc_limit_yaw`
#### `airmode_start_throttle_percent`
#### `anti_gravity_gain`
#### `anti_gravity_mode`
#### `anti_gravity_threshold`
#### `auto_profile_cell_count`
#### `channel_forwarding_start`
#### `crash_delay`
#### `crash_dthreshold`
#### `crashflip_expo`
#### `crashflip_motor_percent`
#### `crash_gthreshold`
#### `crash_limit_yaw`
#### `crash_recovery`
#### `crash_recovery_angle`
#### `crash_recovery_rate`
#### `crash_setpoint_threshold`
#### `crash_time`
#### `d_min_advance`
#### `d_min_boost_gain`
#### `d_min_pitch`
#### `d_min_roll`
#### `d_min_yaw`
#### `dterm_rpm_notch_harmonics`
#### `dterm_rpm_notch_min`
#### `dterm_rpm_notch_q`
#### `dyn_lpf_dterm_curve_expo`
#### `dyn_lpf_dterm_max_hz`
#### `dyn_lpf_dterm_min_hz`
#### `dyn_lpf_gyro_max_hz`
#### `dyn_lpf_gyro_min_hz`
#### `feedforward_transition`
#### `fpv_mix_degrees`
#### `gimbal_mode`
#### `gyro_rpm_notch_harmonics`
#### `gyro_rpm_notch_min`
#### `gyro_rpm_notch_q`
#### `ibatv_offset`
#### `ibatv_scale`
#### `idle_adjustment_speed`
#### `idle_max_increase`
#### `idle_min_rpm`
#### `idle_p`
#### `idle_pid_limit`
#### `integrated_yaw_relax`
#### `iterm_windup`
#### `launch_angle_limit`
#### `launch_control_gain`
#### `launch_control_mode`
#### `launch_trigger_allow_reset`
#### `launch_trigger_throttle_percent`
#### `level_limit`
#### `level_race_mode`
#### `motor_output_limit`
#### `pid_at_min_throttle`
#### `pidsum_limit`
#### `pidsum_limit_yaw`
#### `rpm_notch_lpf`
#### `runaway_takeoff_deactivate_delay`
#### `runaway_takeoff_deactivate_throttle_percent`
#### `servo_center_pulse`
#### `servo_lowpass_hz`
#### `small_angle`
#### `thr_corr_angle`
#### `thr_corr_value`
#### `thr_expo`
#### `thr_mid`
#### `throttle_boost`
#### `throttle_boost_cutoff`
#### `thrust_linear`
#### `tpa_breakpoint`
#### `tpa_mode`
#### `tpa_rate`
#### `transient_throttle_limit`
#### `tri_unarmed_servo`
#### `use_integrated_yaw`
#### `vbat_pid_gain`
#### `vbat_sag_compensation`
#### `vbat_sag_lpf_period`
#### `yaw_lowpass_hz`
#### `yaw_motors_reversed`
#### `yaw_spin_recovery`
#### `yaw_spin_threshold`
