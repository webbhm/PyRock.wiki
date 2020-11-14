# PiRock Timeline
## Events

11/10/2020
* Working on [prototype](https://github.com/webbhm/PyRock/wiki/Prototype) to work through code and performance issues
* [Pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2) is up and running with analog sensors and I2C (BME280 for testing)
* Real time clock (RTC) has its own battery
* Initialize RTC over internet (NTP)
* Working on power consumption.  By sampling every 2 seconds, one month of performance can be modeled in 1 day.  Standby mode is only 6mAh, so negligible for testing.
* Still need to figure out the best battery power. 

10/26/2020
* Dropping the Raspberry Pi and switching to [Micropython](https://micropython.org) [pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2)
* Converting the code to use the Micropython libraries (board specific code)

10/18/2020
* Code (other than Wifi transfer) is running.  
* Collecting power metrics while running from a 1000mA battery.  
* Looking to have the PiRock connect to a laptop Wifi hotspot, then use FileZilla to transfer the data.
* Investigating micropython as an alternative to the Raspberry Pi

9/1/2020
* Fork the Smart Rock to work on a Raspberry Pi.  
* Set up breadboard with sensors and start logging data.  
* Initial set-up is using a Bosh BME280 pressure sensor and stubbing off turbidity and conductivity with an ADS1115 analog/digital converter.
 
## Plan
* Spend the rest of 2020 collecting sensors and parts, and working on code.
* Add 'drive-by' data transfer using SSH.  Look at using a phone as a WiFi hotspot for collecting data.  Transfer may be triggered via a magnetic switch on the PiRock.
* Early 2021 - put the PiRock into the Smart Rock housing and deploy for environmental testing.
* Spring 2021 - deploy the PiRock to [Kurst](https://waterdata.usgs.gov/nwis/uv?site_no=03371600) for parallel testing with the existing stream gage.