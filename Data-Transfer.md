# Data Transfer
These are the procedures for getting data from the PyRock to another computer (laptop) without disassembling the PyRock and removing the SD card.

The process involves:
1. Starting up a mobile wifi hotspot on the PC (or cell phone)
2. Waking the PyRock via a magnetic reed switch.
3. Transferring the file via FileZilla (or phone software)

There may be better (more automated) ways of doing this, but this works.

The following are assumed:
* You have a mobile laptop with Filezilla installed
* There is a C:/PyRock directory to receive the data file
* You can create a Wifi hotspot
* The PyRock stores data at /sd/data/Data.csv
* The PyRock is configured to connect to PyRockHotspot.

## Download and install [Filezilla](https://filezilla-project.org/) to the laptop.  This is a FTP application for moving files from one computer to another over a network.
* From the file menu, open the Site Manager and create a new site named 'PyRock'
* In the "General" tab on the right, set the following:
    * Protocol = FTP
    * Host copy the IP address in the Hotspot Settings list (or leave blank till you have it)
    * Encryption = "Only use plain FTP"
    * Login Type = Anonymous
* In the Transfer Settings Tab, set the following:
    * Transfer Mode = Passive
    * Check "Limit number of simultaneous connections" and set the number to 1
* Save the settings

## Data directory
* Create a C:/PyRock directory on the laptop

## Mobile Hotspot
The following instructions are for a Windows 10 system
* On the bottom right wifi icon, left mouse click.  You should see three options at the bottom of the pop-up window: Wifi, Airplane Mode, and Mobile Hotspot
* Right mouse click on the Mobile Hotspot icon and click on "Settings"
* In the settings window, change the following:
** "Share Internet Connection".  Leave this off, as you will likely be out of internet range while in the field, so these settings don't matter.  The PyRock does not use internet for data transfer.
** Edit the Name, Password and Network Band; these are the values the PyRock is looking for
** Set the name to "PyRock_Hotspot"
** Set the password to "12345678"
** Set the Network Band to "2.5Gh"
* Exit the settings
* Click the hotspot icon to start the Hotspot

## Waking the PyRock
* Place a magnet on the "Data Transfer" washer.  This will wake up the PyRock and start the Wifi and FTP server.

The "Data Transfer" magnet flips a magnetic switch which closes an electrical connection, setting pin 99? to HIGH.  This is a flag that indicates data transfer is to be initiated.

## Downloading data
* Open the Wifi Hotspot settings and check the IP address of the PyRock (listed as ....)
* Open FileZilla and go to the Site Manager
* Check that the IP address listed in the Hotspot matches the FileZilla setting, change it if necessary.
* Click the "Connect" button in the Site Manager to open a FTP connection.
* On the right pannel, navigate to the PyRock directory (C:/PyRock)
* On the left pannel, navigate to the /sd/data directory of the PyRock
* Drag and drop the Data.csv file from the right pannel to the left pannel
* When the data transfer if finished, click on the Data.csv file in the right pannel (in the PyRock) and rename Data.csv to Data_1.csv (or the next unused number).  The next sensor logging will create a new file for future records.  There is plenty of space on the SD card, so it is good to keep a back-up of the data here that can be retreived (if necessary) when the PyRock is taken back to the lab for maintenance. 
* Close FileZilla when done.  This will stop the PyRock FTP server and the PyRock will go back to sleep.