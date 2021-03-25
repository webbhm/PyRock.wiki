# History
The PyRock has gone through a number of iterations.

## Raspberry Pi Zero
The first attempt was with a Zero, in combination with a WittyPi board for power management.  Unfortunately, being a full operating system, the power demands of the Pi gave a battery life of no more than 4 days.

## [Pyboard](https://store.micropython.org/category/pyboard%20D-series)
The Pyboard was a good hardware and software solution.  It comes with a built in RTC, SD card holder and WiFi and runs MicroPython.  It was a success in testing (emulated over a year of sampling on 3 AA batteries).  While a workable solution, there were several reasons to look for an alternative.
1) Price - the Pyboard runs about $40 and ships from England
2) Pinning - to get the board size, it has very dense pins.  A break-out board doubles the size (and adds $20 to the cost)
## Pico
The Pico has been a bit of a challenge.  It is a brand-new board so the support is just building out.  Two big features are it comes from the Raspberry Pi foundation, so there will be a lot of support and availability.  Picking an operating system takes some thinking.  While Raspberry Pi supports MicroPython, Adafruit has quickly added CircuitPython as an option.  Arduino will soon be added to the list.  I chose CircuitPython, the main reason being that it provides as native file system to the on-board memory.  This allows plugging the Pico into a PC via USB cable and directly downloading data files.
Adding an SD card is a bit of work (and still doesn't get you a full file system), but by minimizing the data logging format, it is possible to get a year's worth of data into the generous memory.
Price is also a significant factor.  The retail price is $4.00 (US), and they have been on sale at Microcenter for as low as $2.00.
[Power management](https://github.com/webbhm/PyRock/wiki/Power_Management) was a challenge, but the solution ended up being quite simple.