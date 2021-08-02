## Rotorflight snapshot 20210802 available

**NOTE!** You must be logged in to Github in order to download the snapshot build artifacts.

- The firmware is available to download [here](https://github.com/rotorflight/rotorflight-firmware/actions/runs/1090190012).
- The configurator is available to download [here](https://github.com/rotorflight/rotorflight-configurator/actions/runs/1090184083).
- The blackbox is available to download [here](https://github.com/rotorflight/rotorflight-blackbox/actions/runs/1090188030).

Please also read the [Snapshots Wiki page](https://github.com/rotorflight/rotorflight/wiki/Snapshots) for general information about snapshots.

Changes to the firmware:
- Add _rescue_ function
- Add motorized tail support
- Add rate normalization with three options: absolute, linear, natural
- Fix PID gain normalization
- Fix governor RPM signal detection with direct drive motors
- Adjust PID default values

Changes to the Configurator:
- Visual fixes
- Refactor Motors tab
- Add 250Hz and 125Hz Blackbox log speed
- Add Governor parameters
- Fix PID Profile gain issues
- Fix Adjustments tab
- Fix welcome page links

Changes to the Blackbox:
- Rebase to latest Betaflight Blackbox
- Add Rotorflight icons and colours
- Fix Rotorflight firmware detection


***

## Rotorflight snapshot 20210707 available

Today the first public snapshot of Rotorflight has been made available online. The firmware is fully functional, and should enable people to start playing with it. The configurator CLI is fully working too, while the rest of the configurator is still unfinished and buggy.

- The firmware is available to download [here](https://github.com/rotorflight/rotorflight-firmware/actions/runs/1008012661).
- The configurator is available to download [here](https://github.com/rotorflight/rotorflight-configurator/actions/runs/1008108890).
- The blackbox is available to download [here](https://github.com/rotorflight/rotorflight-blackbox/actions/runs/1008069336).

If anybody has enough courage to try this out, please report back in the Rotorflight Discord chat!

