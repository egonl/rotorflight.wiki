To control the main motor of your model, the mixer must be configured using the CLI:
```
# Use the Stabilized Throttle at full range:
mixer input ST 0 1000 1000

# Mix the Stabilized Throttle (ST) into Motor 1:
mixer rule 8 set ST M1 1000 0
```
If you have a motor-driven tail you must also mix the Stabilized Yaw (SY) into the tail motor:

```
mixer input SY -1000 1000 500
mixer rule 9 set SY M2 1000 0
```

Do not forget to `save` your changes.