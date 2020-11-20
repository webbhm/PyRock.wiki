# Hints and Help
The following are tools that I have used, and issues I have encountered that may be helpful to others.

## Flashing the pyboard

This command is for a Linux platform.  I have been using a RaspberryPi.

> sudo dfu-util --alt 0 -D PYBD-SF2-20200902-V1.13.dfu

Where PYBD-SF2-20200902-V1.13.dfu is the file to flash

## Working from the [REPL](http://docs.micropython.org/en/v1.9.2/pyboard/reference/repl.html) prompt
### On Linux
* Download and install screen
> apt-get install screen
* from a command prompt, run:
> sudo screen /dev/ttyACM0
* This will change to the REPL prompt where you can work on the pyboard

### On Windows
* Download [Putty](https://www.putty.org/)
* From the Windows Device Manger, go to the Ports section and look for a USB port (mine was on COM3)
* In Putty, set the connection type to "Serial", and the serial line to "COM3" (or the value you found).
* You can save these settings so you don't have to type them in again.
* Click on "Open" and you should have a window with the REPL prompt.

## pyboard D LED indications
The LED cycling on the PYBD goes: red, green, blue, white, and corresponds to:
* red: normal boot
* green: safe boot (don't execute boot.py or main.py)
* blue: factory reset of internal filesystem
* white: enter mboot USB DFU bootloader

1. Press the USR button then the REPL button.
2. Release the REPL button and the leds will start to cycle
3. Release the USR button when the desired led is lit

## Useful commands
* See all modules on the pyboard
> help('modules')
* inspect a module
> dir(<module name>)