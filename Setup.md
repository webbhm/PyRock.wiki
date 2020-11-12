# Instructions for Running the PyRock
These instructions assume you have already built the hardware (at least the electronics) and are ready to start capturing data.
1. Download the data from [here](https://github.com/webbhm/PyRock)
2. Unzip the file.  You will have two directories.
/flash
/sd
## Load files to the Pyboard
3. Plug the pyboard into your computer with a USB cable.  You should see the pyboard mounted as a memory device.
4. Copy the files in the /flash directory to the pyboard 
## Load files to the SD card
5. Copy the files from the /sd directory to the SD card
## Configure the Real Time Clock (RTC) and variables
You need to set the RTC to the current time, and update some variables for proper data logging
6. Open the config.py file on the pyboard with a text editor and replace the variables with your information.  You need to provide network access (name and password) so the RTC can connect to a time host.  If you don't want this information available to others at a later time, delete this information after initialization.
> * Set SSID to your network name, replace 'MyRouterName' with the name of your router.  Click on the wifi icon and it should show you the name of the network you are attached to.
> SSID = 'MyRouterName'
> * Set the PWD to your password or passphrase
> * ID = 'Password' 
> * Set the longitude and latitude of the monitoring location.  You can get this from Google Maps.  Double left click on a location and a small box should appear at the bottom of the map with information about the location.  Copy longitude to:
> LONGITUDE = 43.345677
> * Copy latitude to:
> LATITUDE = -83.345678
7. Press the reset button on the pyboard.  You should see a blinking green light, which after a few moments will turn a solid blue.  This indicates that the time and alarm have been set, and the variables stored to env.py.
## Begin monitoring
8. To start monitoring.
* Insert the SD card into the SD card slot under the USB connection (contacts facing up toward the USB connector).
* Plug in the main battery power.
* The PyRock will start recording readings every 20 minutes.
* To make sure that things are working correctly, unplug the power, remove the SD card, and look at data file in the /data directory.  To save power, there are no blinking LED lights to indicate that data is being recorded.
