# Hints and Help
The following are tools that I have used, and issues I have encountered that may be helpful to others.

## Flashing the pyboard

> sudo dfu-util --alt 0 -D PYBD-SF2-20200902-V1.13.dfu

Where PYBD-SF2-20200902-V1.13.dfu is the file to flash

## Screen on Linux

> sudo screen /dev/ttyACM0

## pyboard D LED indications

The LED cycling on the PYBD goes: red, green, blue, white, and corresponds to:
* red: normal boot
* green: safe boot (don't execute boot.py or main.py)
* blue: factory reset of internal filesystem
* white: enter mboot USB DFU bootloader

1. Press the USR button then the REPL button.
2. Release the REPL button and the leds will start to cycle
3. Release the USR button when the desired led is lit