# Power Minimization
Power minimization is the main challenge for the PiRock. Regardless of what power reductions are employed for a Raspberry Pi, a Linux OS takes a lot of energy to start up and run.  Initial tests seem to indicate that a 1000mA battery will only get through about two weeks - which is not long enough to meet the requirements of matching the current Smart Rock (about 3 months).

An alternative to a full OS is to use a [micropython](https://micropython.org) controller, where the Python runs 'directly on the metal' without an OS.  I am not sure this really gains anything over an Arduino, other than using the Python language, as it still requires development on a PC with transfer of code, and micropython requires a number of modifications from the current Raspberry code.  Hopefully the current code abstraction layers will minimize the code modifications to the utility layers, keeping most of the code portable. The [pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2) has the advantage of a built-in real-time clock and SD card slot.

The following are steps to reduce power consumption.  The Pi Zero consumes ~65mA in idle mode, verses ~30mA for an Adruino.  The Witty Pi has a standby current of ~1mA

The goal is to turn off all non-essential components and run the minimum required to read and log the sensors.  Since the USB is not used, and it has one of the highest power uses, it is shut off.  The low voltage shut-off of the WittyPi is set to 6.0 so everything will stop running when the battery supplies 6.0 volts or less (note: this is 3 volts per cell). The Zero is fine with less (down to 2.8 volts), but below 6.0 volts could damage the battery and prevent it from being re-charged. This should give us a voltage from 8.4 to 6.0 to work with.

The LEDs are turned off once for all by configuration
* Turn off status LED - edit /boot/config.txt

dtparam=act_led_trigger=none

dtparam=act_led_activelow=on

The following are turned off by a script at each boot
* Turn off HDMI

/usr/bin/tvservice -o

/usr/bin/tvservice -p # turns back on

* Turn off USB chip

Can also try:
iwconfig wlan0 txpower off

echo '1-1' |sudo tee /sys/bus/usb/drivers/usb/unbind

Turn ON USB chip

echo '1-1' |sudo tee /sys/bus/usb/drivers/usb/bind