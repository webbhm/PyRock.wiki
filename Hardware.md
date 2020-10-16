# Hardware
## Raspberry Pi
Raspberry Pi Zero W, the smallest Raspberry with Wifi built in.  While slower than others, it has minimal energy usage.
## Witty Pi
Witty Pi is a power manager that can put the Raspberry to sleep and wake it up on schedule.  It is a 'hat' that fits over the Pi's expansion pins.

Normal schedule management depends on scheduling on/off cycles, not by specifying a repeating time schedule.  For the PiRock, start-time is reset after each run (via the I2C bus), and the last step of the script shuts down the Raspberry Pi

A 2 cell LiPo battery is used.  Being over normal voltage, it is fed in through the HX2.54 plug where the Witty Pi has a voltage regulator.
## Sensors
### Pressure & Temperature
### Turbidity
### Electrical Conductivity