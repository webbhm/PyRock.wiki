# Hardware: Electronics
## Processor
### Raspberry Pi Pico

### RTC (Real Time Clock)

### SD Card
Adding an SD card seemed like a good option, due to the memory limitations on the micro-controller.
Code development and initial testing on USB power went well, but hit a critical issue when I could not get the SD adapter to run on battery power.  It appears that the Pico does not supply sufficient amperage when on battery power.  I have gone back to internal memory with a minimal data format.

## Sensors
### Pressure & Temperature
[MS580302](https://www.digikey.com/en/products/detail/te-connectivity-measurement-specialties/MS580301BA01-00/5277628) for pressures of 1 to 2 atmospheres (surface to 30 feet deep).
### Turbidity
[DF Frost](https://www.dfrobot.com/product-1394.html) - modified from a dishwasher sensor
### Electrical Conductivity
[Probe](https://www.dfrobot.com/product-1662.html)

## Raspberry Pi - No longer an option, but documented here for historical information.
## Raspberry Pi
Raspberry Pi Zero W, the smallest Raspberry with Wifi built in.  While slower than others, it has minimal energy usage.
## Witty Pi
Witty Pi is a power manager that can put the Raspberry to sleep and wake it up on schedule.  It is a 'hat' that fits over the Pi's expansion pins.

Normal schedule management depends on scheduling on/off cycles, not by specifying a repeating time schedule.  For the PiRock, start-time is reset after each run (via the I2C bus), and the last step of the script shuts down the Raspberry Pi

A 2 cell LiPo battery is used.  Being over normal voltage, it is fed in through the HX2.54 plug where the Witty Pi has a voltage regulator.

### Reason for not using.
The Raspberry Pi configuration was working flawlessly and the battery seemed to be doing well.  From the time the OS had booted up till the shutdown command was issues was about 5 seconds of processing.  The battery (1000mAh, 2 cell) was not fully charged at the start, but seemed to be doing well.  However after three days the voltage took a sudden drop.  The low voltage cut-off had not been set, so the battery drained below its re-charging voltage and was ruined.  Projecting the battery voltage drop, even if fully charged, and doubling the capacity (the Smart Rock uses a 1500mAh battery) it would not last more than a week or two.  This short battery life is the sole reason for giving up on the Raspberry Pi.
## [pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2)
## Pyboard
The pyboard packages a controller, SD card reader, Wifi, Bluetooth and GPIO pins (analog and digital) into a single board which runs microPython 'on the metal' without an operating system.  The lack of an OS means that development and access must be indirect (like the Arduino), but with the advantage of needing significantly less power to run (the reason the Raspberry Pi did not work).

The pyboard has two other advantages over the Raspberry Pi:
* The GPIO pins can be configured for analog reading.  Eliminating the need for a separate DAC card.
* There is a real-time-clock and built in sleep mode.  The Raspberry Pi required a separate WittyPi to manage this.

### Reason for not using
Two issues ended this development path.
* Cost was a factor, the board costs more that a Pico or Adafruit feather.
* Pinning seems to be non-standard, with very close pins of two sized.  This requires either awkward soldering (normal headers only work for every other pin), or an $18 break-out board.