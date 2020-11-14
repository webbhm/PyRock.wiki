# Prototype Design and Testing

* [Pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2) is up and running with analog sensors and I2C (BME280 for testing)
* Real time clock (RTC) has its own battery
* Initialize RTC over internet (NTP)
* Working on power consumption.  By sampling every 2 seconds, one month of performance can be modeled in 1 day.  Standby mode is only 6mAh, so negligible for testing.
* Still need to figure out the best battery power. 
