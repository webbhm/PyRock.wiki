# Prototype Design and Testing

## Phase 1
The first phase is to approximate the SmartRock with hardware on hand and work out issues unique to the pyboard.  Key issues are:
* Port over I2C and analog sensor code
* Test the RTC functions
* Work out boot cycle issues (ways the pyboard can start up, and what code gets run)
* Confirm that the pyboard will run for 3 - 4 month samplings.

### Hardware 
![Breadboard](https://github.com/webbhm/PyRock/blob/master/Images/IMG_20201112_142452641.jpg)
The prototype is a breadboard construction of the [pyboard](https://store.micropython.org/product/PYBD-SF2-W4F2) running with analog sensors and I2C (using a BME280 for testing).  An [analog moisture sensor](https://www.amazon.com/KeeYees-Sensitivity-Moisture-Watering-Manager/dp/B07QXZC8TQ/ref=asc_df_B07QXZC8TQ/?tag=hyprod-20&linkCode=df0&hvadid=343238573411&hvpos=&hvnetw=g&hvrand=13555484542538185522&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1017003&hvtargid=pla-757549749596&psc=1&tag=&ref=&adgrpid=71762478951&hvpone=&hvptwo=&hvadid=343238573411&hvpos=&hvnetw=g&hvrand=13555484542538185522&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1017003&hvtargid=pla-757549749596) is used as a 'stand in' for the EC and turbidity sensors.  It provides analog readings and pulls power.  A BME280 barometric sensor is a stand in for the [Digikey](https://www.digikey.com/en/products/detail/te-connectivity-measurement-specialties/MS580301BA01-00/5277628) sensor, providing the same data types over I2C, but giving atmospheric readings instead of water depth.  This should allow for realistic development and testing, with the final version only needing a swapping out of the physical sensors and code modules.

### Initial Development
Initial coding and testing was done via a USB connection between the pyboard and a Raspberry Pi 4.  A Linux system running [screen](https://linuxize.com/post/how-to-use-linux-screen/) in a terminal window has been the most convenient development platform.
The pyboard was mounted to an [adapter](https://store.micropython.org/product/WBUS-DIP28) to make most of the pins accessible via a header, plugged into the breadboard.  From here, various sensors could be attached along with the power supplies.
## Power Supply
The real time clock (RTC) can be powered separately from the main board, so that the board can be put into deep sleep or disconnected without loosing current time or alarm information.  A CR2032 battery was attached to the VBAT and GND pins to provide RTC power. This should power the clock for several years.

Main power is via a 3 AAA battery pack.  Current testing is with 1900mAh LiPo batteries.  For field deployment, regular alkaline batteries may have better amperage/life.  The battery pack supplies 3.8V via the VIN and GND pins.  The VIN can support voltages from 3.3 to 4.8V.
### Power Testing
The goal is to achieve at least three months of sampling without maintenance (at least needing to open the housing).  Other experimenting indicates that the 'sleep' mode is negligible - consuming 6μah, or about 53mAh per year.  The issue is to test the power load when the sensors are on and data is logged.  The easiest way is to 'accelerate' the sampling cycle and then projecting the sampling rate over a longer period of time.

The field goal is to sample every 20 minutes, which calculates to 72 samples/day or about 2,232 samples/month.  So a test target of 10,000 samples should be a sufficient power test of about 3 or 4 months.

For testing, sampling was conducted every 2 seconds or 43,200 samples/day (30 samples/min * 60 minutes/hr * 24 hours/day).  An led was turned on to add to the power usage (which will likely be turned off in production).  A two day run dropped the voltage from 3.86V to 3.60V (0.26V drop).  While cold weather and other factors will affect battery life, clearly the goal has been met.

The initial test ended (11/14/2020) when the voltage was too low for the pyboard to continue running.  It ran for about 3 days, logging 479,258 records over 95,851 logging sessions (5 records per session).  At 72 sessions/day this is the equivalent of 1,331 days (over 3 years!).  Further tests need to be run with lower frequency to see if these numbers hold up over longer time periods, but this is promising.

## Phase 2
The goal is to test the actual sensors and work out options.  This will likely be dependent on the next SmartRock release when new sensors have been finalized.

Options include:
* Wifi data download using a magnetic reed switch to trigger connection to a wifi hotspot.
* Investigate final hardware: custom PCBs, plugs, etc
## Phase 3
Build and deploy a PyRock for environmental testing
