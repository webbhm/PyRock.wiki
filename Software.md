# Software
Initialization and setup software are located on the pyboard in the /flash directory.

Software needed at run-time is located on the SD card in the /sd/ directory.
## Workflow
The pyboard first calls /sd/Main.py, which handles event routing based on the wake-up mode.
* If woken by the RTC (real time clock) it is assumed it is from the schedule and will then:
    * Log the sensors
    * Go back to sleep.
* If from a pin/switch interrupt, this is a request to download data via FTP (see: [Data Transfer](https://github.com/webbhm/PyRock/wiki/Data-Transfer)).

## Configuration
Customizations need to be made to the software for each deployment site.  All customization is done by opening the conf.py file in a text editor and changing the following values:
1) Find the latitude and longitude of your deployment site, either via a GPS while you are at the site, or clicking on a location in Google Maps.  Type the latitude and longitude into the appropriate locations in conf.py.
> LATITUDE = 000.000000

> LONGITUDE = -000.000000
2) Modify the Wifi information for your network.  You need to connect the pyboard to your network for it to synchronize its real time clock.  When done it should look like:
> SSID = 'SomeWIFIName'

> PWD = 'Secret'  
If you set up a hotspot on your PC according to the directions, you should not need to change the 'hotspot' information.
> HOTSPOT_SSID = 'PyRock_Hotspot'

> HOTSPOT_PWD = '12345678'
## Python Code on /flash
* boot.py - mounts the SD card and calls the initial fuctions (main or smain) 
* main.py - configuration functions
* Wifi.py - creates a network connection
* ntptime.py - calls an internet time server an sets the real time clock
* ftp.py - creates an ftp server for file transfer
## Python Code on /sd
* smain.py - function routing
* CSV_Util.py - utility to hide csv file details
* EC.py - electrical conductivity sensor, converts analog voltage to meaningful value
* env.py - program variables
* Environ.py - creates and updates env.py
* LogSensors.py - coordinates the reading and logging of all the sensors
* BME280.py - manages the pressure and temperature readings via I2C
* Turbidity.py - converts the analog voltage to turbidity values
## Code management
* Download the code from the [github site](https://github.com/webbhm/PyRock) onto your PC.  
* Unzip the file.
* Copy the contents of the /code/python/ directory to the root of the SD card
* Stick the SD card in the pyboard and you are ready to go.  When making a USB connection from a PC to the pyboard, the SD card will show up as the /sd/ directory.