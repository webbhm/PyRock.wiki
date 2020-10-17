# Power Minimization
The following are steps to reduce power consumption.  The Pi Zero consumes ~65mA in idle mode, verses ~30mA for an Adruino.  The Witty Pi has a standby current of ~1mA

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