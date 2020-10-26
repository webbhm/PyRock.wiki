# Software
All software is located on the SD card in the /sd/ directory.
## Workflow
The pyboard first calls /sd/Boot.py, which has been modified to call Controller.py.  Controller determines the wake-up mode.
* If woken by the RTC (real time clock) it is assumed it is from the schedule and is to log the sensors.
* If from a pin/switch interrupt, this is a request download data via Wifi

## Configuration
Two customizations need to be made to the software for each deployment site.  All customization is done by opening the env.py file in a text editor and changing the following values:
1) Find the latitude and longitude of your deployment site, either via a GPS while you are at the site, or clicking on a location in Google Maps.  Type the latitude and longitude into the appropriate locations in env.py.  When done, this portion of the text should look something like:
>'location':{
    'latitude': 39.15493,
    'longitude': -86.47705
  }
2) Modify the Wifi information for your network.  You need to connect the pyboard to your network for it to synchronize its real time clock.  When done it should look like:  
> 'internet': {
    'network':'MyNetworkName',
    'pwd':'KeepSecret'
  }
3) 'id' should be populated when you connect to your network and the RTC is synchronized.  
If you set up a hotspot on your PC according to the directions, you should not need to change the 'hotspot' information.
## Python Code
* CSV_Util.py - utility to hide csv file details
* EC.py - electrical conductivity sensor, converts analog voltage to meaningful value
* env.py - program variables
* Env.py - creates and updates env.py
* I2CUtil.py - utility to hide low level I2C communications
* LogSensors.py - coordinates the reading and logging of all the sensors
* Pressure.py - manages the pressure and temperature readings via I2C
* Turbidity.py - converts the analog voltage to turbidity values
## Code management
* Download the code from the [github site](https://github.com/webbhm/PyRock) onto your PC.  
* Unzip the file.
* Copy the contents of the /code/python/ directory to the root of the SD card
* Stick the SD card in the pyboard and you are ready to go.  When making a USB connection from a PC to the pyboard, the SD card will show up as the /sd/ directory.