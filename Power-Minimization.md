# Power Minimization
Power minimization is the main challenge for the PyRock. Regardless of what power reductions are employed for a Raspberry Pi, a Linux OS takes a lot of energy to start up and run.  Initial tests seem to indicate that a 1000mA battery will only get through about two weeks - which is not long enough to meet the requirements of matching the current Smart Rock (about 3 months).

An alternative to a full OS is to use a [micropython](https://micropython.org) controller, where the Python runs 'directly on the metal' without an OS.  I am not sure this really gains anything over an Arduino, other than using the Python language, as it still requires development on a PC with transfer of code (NOTE: not true), and micropython requires a number of modifications from the current Raspberry code (NOTE: this has been minimal).  Hopefully the current code abstraction layers will minimize the code modifications to the utility layers, keeping most of the code portable. The [pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2) has the advantage of a built-in real-time clock and SD card slot.

The following are steps to reduce power consumption.  The Pi Zero consumes ~65mA in idle mode, verses ~30mA for an Adruino.  The Witty Pi has a standby current of ~1mA.  At the moment, power consumption is so low that I have not bothered with minimizing power consumption steps:
* Switch on power to peripherals (sensors) only when they are being used.
* Turning off LEDs (leave them on for status checks)
* Code simplification and power optimization (write for clarity)

