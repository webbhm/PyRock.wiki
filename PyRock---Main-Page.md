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

I am working on three 'forks' of the PyRock:
* Raspberry Pi [Pico version](https://github.com/webbhm/PyRock/wiki/PyRock_Pico)
* Adafruit Feather RP2080 (Pico chip on Adafruit Feather format)
* Adafruit Feather MO Express

The Pico is my ultimate target, but I have had trouble getting parts (MOSFETs) to control the power for creating a 'sleep' mode between samplings.  This will also require a custom board for the RTC (real time clock) and circuitry.  For expediency, this is on hold at the moment, though the code is complete and is the basis for the other hardware versions.

The Adafruit Feather MO Proto (what Smart Rock is using) technically runs Python, but can only hold about 250 lines of code in memory - thus not a workable option.

I have prototyped on the Adafruit Feather MO Express (designed for Python), but it does not have the 'alarm' library needed for sleep (which is a necessary feature for power management). There are also some memory constraints that are a nuisance to work around (need to convert Python py files to mpy format).

I am looking into the Adafruit Feather RP2080 which has the Raspberry Pi Pico chip, but the form factor of the Adafruit Feather boards.  This has the advantage of the power of Pico, and at the same time being a plug-in replacement for the Smart Rock, working with the Hypnos board (RTC).

Where the Smart Rock is built around an Arduino core, the PyRock is built around the Raspberry [Pi Pico](https://www.raspberrypi.org/products/raspberry-pi-pico/).  Other than a 'brain' transplant, the housing and sensors are basically the same.

## Reason for Change
The Pico is similar to the Arduino.  There is no OS so the code runs 'on the metal'.  The board also has a set of GPIO (General Purpose Input/Output) pins which can be connected to sensors, actuators and other devices.  The big difference is that the Pico can run micropython (CircuitPython) interactively on the board, avoiding the write/compile/deploy cycle.  Also, with CircuitPython there is a file system on the board do files can be uploaded and downloaded via a USB connection (hence easy data export!)

An RTC (real time clock) can be powered by an independent battery. So once set, it does not turn off when the Pico is powered down.  this preserves the datetime, and serves as an 'alarm' to wake up and start the Pico.
### Hardware differences
The Pico has fewer parts (no SD card holder) and a lower price ($4).  Now that Arduino can be ported to the Pico, the differences are becoming minimal.
### Software differences
The Pico runs Python, with which I am already familiar, and it is a standard language, unlike Arduino's custom language.  There is an interpreter built into the board, so software can be developed directly on the board.  There is no need for development on a PC, with compile/export steps.  This also allows running of code snippets from the command line which simplifies testing and debugging.  High level code remains the same, though some changes need to be made at the hardware level.

Deployment is as simple as copying a directory of python files to the board via a USB cable.  Plug in the power, press a button and the PyRock will start working.

Due to the simplicity of the deployment, the code is written in a modular format, but not as part of a larger integration environment.  This makes it easy to use code (sensors) from other projects. 

The Smart Rock is part of [OPEnS](http://www.open-sensing.org/projects) Lab's ecology of projects built around the LOOM modular infrastructure.  Smart Rock is an extension and configuration of this larger project.  Since I am not interested in these other projects, the code base provides me no value.  I am however interested at integration on the data level.

The rest of the build, housing and sensors are basically the same.

The index of PyRock pages is [here](https://github.com/webbhm/PyRock/wiki).
