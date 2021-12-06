# Welcome to the PyRock!
PyRock is a fork of Oregon State University's [Smart Rock](http://www.open-sensing.org/smart-rock), a low cost (under $200) steam monitoring sensor package that collects:
* water depth (via a pressure sensor)
* temperature
* electrical conductivity (water hardness)
* turbidity

I am forking the Smart Rock for several reasons:
* If I am building and deploying sensors, I want to be able to maintain and modify them.
* I work in Python, not Arduino.  I find it easier to work directly on code rather than a build/compile/deploy cycle, and the Python makes it easier to call and run particular functions for debugging, testing and verification.
* The Smart Rock is a branch of the OPEnSLab Loom project where the code base is designed for a range of uses, not just the Smart Rock.  As such I find the code to be a "Swiss Army Knife", where I would prefer a single good chef's knife.

I have worked on four 'forks' of the PyRock:
* [pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2)
* Raspberry Pi [Pico version](https://github.com/webbhm/PyRock/wiki/PyRock_Pico)
* Adafruit Feather RP2080 (Pico chip on Adafruit Feather format)
* Adafruit Feather MO Express

##Pyboard
This is a great little board with all the needed functionality (RTC alarm, SD card).  The downsides were:
* MicroPython (limited support)
* Cost (~$40) 
* Pinning.  It has a strange pin setup that is awkward to solder, and has an unusual plug connector (additional cost) to convert to standard header pins.

It is definitely something to consider as a back-up option.

##Pico
The Pico is a nice Raspberry Pi board with great support.  It is my current system, though not without some issues.  The onboard clock has an alarm which will put the system to sleep, and wake it up at a future time.  This is not a RTC (Real Time Clock) and does not have a battery for persistence and back-up.
I have had two related issues with the Pico:
* The Pico, when not USB powered, only has 3V for accessories.  While there are 3V SD Card readers, they are sensitive to voltage.  They work nicely when connected to the 3V3 pin, but fail when attempting to use them via a MOSFET or powering via a GPIO.  Without power switching, the SD card will quickly drain a battery.
* Without an SD card, data must be stored in the flash memory.  Flash is more limited in size than an SD card, but works if the data has a sparse format.  I have had problems with memory corruption of the flash, either due to low voltage, or trying to write when memory is full.  This, at times, has resulted in the flash memory being corrupted and all data being lost.  I am currently testing voltage and memory at start-up, and stopping the PyRock if it is below set thresholds.
The Pico takes an input voltage between 1.8 and 5.5 volts. Initial testing has been with 3 AA NiMh batteries in parallel (max 3.9 volts), but the final design will likely be 4 AA batteries (5.2 volts, 9,600 mah).  If this doesn't have long enough life (6 months), it will be easy to add another pack in parallel to double the amperage.
After initial development with memory issues, I dropped the Pico and tried Adafruit Feathers, but have since returned to the Pico for my final development.

## Adafruit Feather MO Express
I have prototyped on the Adafruit Feather MO Express (designed for Python), but it does not have the 'alarm' library needed for sleep (which is a necessary feature for power management). There are also some memory constraints that are a nuisance to work around (need to convert Python py files to mpy format).
I have looked into simply replacing the SmartRock Arduino code with Python (which the board now supports), but this would take a good bit of work to figure out the pin assignments and custom hardware logic.

## Adafruit Feather RP2080
This is the Raspberry Pi Pico chip in an Adafruit Feather form factor. Adding a Feather Logger makes a nice package, adding SD card support and a RTC.  Unfortunately there were several major problems.  The Feather only runs with LiPo battery support, and there are few LiPos with the amperage to last the needed time.  It is also awkward to rewire the peripherals so they shut down and don't drain the battery between data loggings.
I considered swapping the RP2080 with the SmartRock Feather, but the RP2080 draws more power, hence will not last as long.

## Reason for Change
Being an DIY person, I like systems that I can understand and fix.  To be generic, the SmartRock has a rather complex software architecture, and is written in Arduino, which is not one of my preferred languages (ie Python).  I also found the Pico chip to be much cheaper ($4 -vs- $20).

Deployment is as simple as copying a directory of python files to the board via a USB cable.  Plug in the power, press a button and the PyRock will start working.

Due to the simplicity of the deployment, the code is written in a modular format, but not as part of a larger integration environment.  This makes it easy to use code (sensors) from other projects. 

The Smart Rock is part of [OPEnS](http://www.open-sensing.org/projects) Lab's ecology of projects built around the LOOM modular infrastructure.  Smart Rock is an extension and configuration of this larger project.  Since I am not interested in these other projects, the code base provides me no value.  I am however interested at integration on the data level.

The rest of the build, housing and sensors are basically the same.

The index of PyRock pages is [here](https://github.com/webbhm/PyRock/wiki).
