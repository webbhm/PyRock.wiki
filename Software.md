# Software
## Workflow
![Workflow](https://github.com/webbhm/PiRock/blob/master/Images/Workflow.jpg)
* Witty Pi is a timer that wakes up the Raspberry Pi every 20 minutes.
* When started, the Raspberry checks if the Wifi pin is HIGH or LOW
* If LOW (Default) the sensors are called and data logged
* If HIGH, SSH and Wifi are enabled; once connected to the hotspot the Pi can be accessed and data downloaded
* When actions are complete, the Raspberry Pi shuts down
## Settings
The goal is to have the minimal number of processes running.
  
Under Settings:
* Set to boot from the CLI
* Check auto login
Under the Raspberry Pi configuration (Preferences/Rasapberry Pi Configuration/Interfaces), set the following
* Enable SSH
* Enable I2C
* Everything else should be diasbles
There are two main groups of code, the scripts that coordinate everything, and the Python code which handles the sensors.
## Installs
The following libraries need to be installed for the Python code.
* Witty Pi
* Pyton-Periphery: sudo pip2 install python-periphery
* GetMac: sudo pip3 install getmac
* MS5803: sudo pip3 install ms5083py (or use MS5083_14BA.py)

## Scripts
Scripts are located at /home/pi/scripts.  There are three scripts:
* StartUp.sh - this script is called when the Raspberry boots.  The last line of this script shuts down the Raspberry Pi.  If you want to work on the software while the Witty Pi is connected, comment out this last line so the Raspberry remains running after started from the Witty Pi. The file can be edited by putting the SD card in a card reader and mounting it on another Raspberry via the USB port, then editing with a text editor.
* LogSensors.sh - invokes the Python code which reads the sensors and logs the data to the file
* StartWifi.sh - called if the wifi switch pin is HIGH to start up the wifi service.  This is used for data transfer
* StartSSH.sh - starts the SSH service used for data transfer (what FileZilla interacts with)
## Python Code
Code is located at /home/pi/python
* ADS1115.py - handles the Analog to Data chip, used by the EC sensor and turbidity sensor.
* CSV_Util.py - utility to hide csv file details
* EC.py - electrical conductivity sensor, converts voltage to meaningful value
* env.py - program variables
* Environ.py - creates env.py
* I2CUtil.py - utility to hide low level I2C communications
* KeepAwake.py - loop to keep the Raspberry Pi awake while data transfer is in process
* LogSensors.py - coordinates the reading and logging of all the sensors
* LogUtil.py - utility to log error messages from the code files
* Turbidity.py - converts the voltage to turbidity values
## Image
Complete code (operating system and custom code) has been built into a single image file that can be installed on an SD and run without making any changes.