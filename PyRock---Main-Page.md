# Welcome to the PyRock!
PyRock is a fork of Oregon State University's [Smart Rock](http://www.open-sensing.org/smart-rock), a low cost (under $200) steam monitoring sensor package that collects:
* water depth (via a pressure sensor)
* temperature
* electrical conductivity (water hardness)
* turbidity

Where the Smart Rock is built around an Arduino core, the PyRock is built around the pyboard (D series).  Other than a 'brain' transplant, the housing and sensors are basically the same.
## Reason for Change
The pyboard is similar to the Arduino.  There is no OS so the code runs 'on the metal'.  The board also has a set of GPIO (General Purpose Input/Output) pins which can be connected to sensors, actuators and other devices.

The RTC can be powered by an independent battery. So once set, it does not turn off when the pyboard is powered down.  this preserves the datetime, and serves as an 'alarm' to wake up and start the full pyboard.
### Hardware differences

The big advantage is that the pyboard (version D) comes with Wifi, an SD card slot and a real time clock (RTC) all built onto the board.  Arduino requires these as separate parts (Adafruit feather).  This reduces the parts to purchase, assembly and code complexity.

### Software differences
The pyboard runs Python, with which I am already familiar, and it is a standard language, unlike Arduino's custom language.  There is an interpreter built into the board, so software can be developed directly on the pyboard.  There is no need for development on a PC, with compile/export steps.  This also allows running of code snippets from the command line which simplifies testing and debugging.  High level code remains the same, though some changes need to be made at the hardware level.

Deployment is as simple as copying a directory of python files to the SD card via an SD card reader, and another set of files to the pyboard (/flash directory) via a USB connection.  The pyboard shows up as a mass storage device.  Plug in the power and the PyRock will start working.

Due to the simplicity of the deployment, the code is written in a modular format, but not as part of a larger integration environment.  This makes it easy to use code (sensors) from other projects. 

The Smart Rock is part of [OPEnS](http://www.open-sensing.org/projects) Lab's ecology of projects built around the LOOM modular infrastructure.  Smart Rock is an extension and configuration of this larger project.  Since I am not interested in these other projects, the code base provides me no value.  I am however interested at integration on the data level.

The rest of the build, housing and sensors are basically the same.

The index of PyRock pages is [here](https://github.com/webbhm/PyRock/wiki).
