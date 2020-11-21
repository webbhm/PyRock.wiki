# Welcome to the PyRock!
PyRock is a fork of Oregon State University's [Smart Rock](http://www.open-sensing.org/smart-rock), a low cost (under $200) steam monitoring sensor package that collects:
* water depth (via a pressure sensor)
* temperature
* electrical conductivity (water hardness)
* turbidity

Where the Smart Rock is built around an Arduino core, the PyRock is built around the pyboard (D series).  Other than this change, the housing and sensors are the same.
## Reason for Change
The pyboard is similar to the Arduino.  There is no OS so the code runs 'on the metal'.  The pyboard runs Python, with which I am already familiar, and it is a standard language, unlike Arduino's custom language.  The big advantage is that the pyboard comes with Wifi, an SD card slot and a real time clock (RTC) all built into the board; so there are fewer parts to buy and assemble.  Installation and running of code is also simpler.  The RTC can be powered by an independent battery, so once set, it does not turn off when the pyboard is powered down.

The Smart Rock is part of [OPEnS](http://www.open-sensing.org/projects) Lab's ecology of projects built around the LOOM modular infrastructure.  Since I am not interested in the larger ecosystem, I felt free to start with a clean slate.  In addition, I have already worked with most of these sensors in the Raspberry Pi environment and would have no trouble integrating them for the pyboard (the Python code is basically the same).

The other factor is the cost and complexity of the Smart Rock build.  Custom PCB boards need to fabricated and individual components soldered. The Arduino requires additional resources:
* Real time clock
* SD card reader
* WiFi

The rest of the build, housing and sensors is basically the same.

The index of PyRock pages is [here](https://github.com/webbhm/PyRock/wiki/Home).
