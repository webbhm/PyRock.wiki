# Power Minimization
The following are steps to reduce power consumption.  The Pi Zero consumes ~65mA in idle mode, verses ~30mA for an Adruino.  The Witty Pi has a standby current of ~1mA

The goal is to turn off all non-essential components and run the minimum required to read and log the sensors.  Since the USB is not used, and it has the highest voltage demand, it is possible to run the Zero on as little as 2.8 volts.  The low voltage shut-off of the WittyPi is set to 6.0 so everything will stop running when the battery supplies 6.0 volts or less (note: this is 3 volts per cell). The Zero is file with less, but below 6.0 volts could damage the battery and prevent it from being re-charged. This should give us a voltage from 8.4 to 6.0 to work with.

The LEDs are turned off once for all by configuration
* Turn off status LED - edit /boot/config.txt

dtparam=act_led_trigger=none

dtparam=act_led_activelow=on

The following are turned off by a script at each boot
* Turn off HDMI

/usr/bin/tvservice -o

/usr/bin/tvservice -p # turns back on

* Turn off USB chip

echo '1-1' |sudo tee /sys/bus/usb/drivers/usb/unbind

Turn ON USB chip

echo '1-1' |sudo tee /sys/bus/usb/drivers/usb/bind