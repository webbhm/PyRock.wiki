# Instructions for Running the PyRock
These instructions assume you have already built the hardware (at least the electronics) and are ready to initialize the system or calibrate sensors.

These instructions assume you are working on a Windows PC and will use [WebREPL](http://micropython.org/webrepl/) to interact with your board.
1. Download the data from [here](https://github.com/webbhm/PyRock)
2. Unzip the file to a convenient location.  Under the 'micropython' directory you will have two sub-directories containing the code.
> /flash

> /sd
## Load files to the Pyboard
1. Plug the pyboard into your computer with a USB cable.  You should see the pyboard mounted as a memory device.
2. Copy the files in the /flash directory to the pyboard.  You will be overwriting/replacing the boot.py and main.py files, as well as adding some new ones.
## Load files to the SD card.
1. Stick the SD card into a card reader, and insert the card reader into a USB port.  It will show up as a memory device.
2. Copy the files from the /sd directory to the SD card
3. Create a "data" directory on the SD card (data logging will create a file here).
## Configure variables for Wifi and sampling location
1. On the pyboard, open the file conf.py with a text editor (Notepad). You need to provide network access (name and password) so the RTC can connect to a time host.  If you don't want this information available to others at a later time, delete this information before deploying the SmartRock to the field.
* Set SSID to your network name, replace 'MyRouterName' with the name of your router.  Click on the wifi icon of your PC and it should show you the name of the network you are attached to.
>  SSID = 'MyRouterName'
* Set the PWD to your password or passphrase
> ID = 'Password' 
* Set the longitude and latitude of the monitoring location, this will be used to tag the sensor records.  You can get this from Google Maps.  Double left click on a location and a small box should appear at the bottom of the map with information about the location.  Copy longitude to:
> LONGITUDE = 43.345677
* Copy latitude to:
> LATITUDE = -83.345678
* Set the sampling variables.  SAMPLE_MIN is the frequency of sampling, the default is every 20 minutes.  With fresh AA batteries, you should be able to run at this sampling rate for over three months.
* You can control when the samples are taken more accurately by setting the START_TIME to the next time frequency for sampling.  ie. if you want every 20 minutes, and the current time is 10:36, set the START_MIN = 40 (ie. 10:40).
2. Save the file
## Set the Real Time Clock (RTC)
You need to set the RTC to the current time, and update some variables for proper data logging

NOTE: Do not insert the SD card at this time.
1. Press the reset button on the pyboard.  You should see a blinking green light, which after a few moments will turn a solid green.
2. Open Putty and connect to the PyRock.  See instructions [here](https://github.com/webbhm/PyRock/wiki/Hints-and-Help) for working with Putty.

There are two options for setting the timer.  It is assumed samples will be collected a repeating number of minutes (defaults to 20). Set the conf.py variables:
> START_TIME = 00 # Defaults to the start of the hour

> SAMPLE_MIN = 20 # Number of minutes between samplings 

If you do not care which minutes of the hour a sample is collected
1. At a REPL prompt (>>>), type:
> import main
* Then press the 'Enter' key.
2. At a REPL prompt (>>>), type:
> init_now
* Then press the 'Enter' key.
3. If you want to specify a start time, make sure you START_MIN variable is set to the next desired sampling time.
4. At the REPL prompt (>>>), type 'init_later' (without the quotes) and press the 'Enter' key.  The system will wait till the START_TIME arrives before setting the timer.  You should then see the blue LED turn on.  You PyRock is now ready to configure and deploy.  The battery connected to the RTC clock will preserver this time setting and alarm.  You will only need to change this if you disconnect the button battery, or want to make changes.
## [Testing and Calibrating Sensors](https://github.com/webbhm/PyRock/wiki/Calibration)
## Begin Monitoring
To start monitoring.
1. Unplug the pyboard from the USB connection
2. Insert the SD card into the SD card slot under the USB connection (contacts facing up toward the USB connector).
3. Plug in the main battery power.
* The PyRock will start recording.
* To make sure that things are working correctly, wait several hours then:
    * Unplug the power
    * Remove the SD card, put it in a card reader and plug it into the PC USB port
    * Look at Data.csv data file in the /data directory.  It should contain some records with an accurate timestamp (GMT time).

To save power, there is only a single Green LED flash when the pyboard starts and a sample is recorded.
