# Data Transfer
These are the procedures for getting data from the PiRock to another computer (laptop) without disassembling the PiRock and removing the SD card.

The process involves starting up a mobile wifi hotspot, then waking the PiRock with the transfer switch set.

## Data directory
* Create a C:/PiRock directory on the laptop

## Mobile Hotspot
The following instructions are for a Windows 10 system
* On the bottom right wifi icon, left mouse click.  You should see three options at the bottom of the pop-up window: Wifi, Airplane Mode, and Mobile Hotspot
* Right mouse click on the Mobile Hotspot icon and click on "Settings"
* In the settings window, change the following:
** You will likely be out of internet range while in the field, so these settings don't matter.  The PiRock does not use internet.
** Edit the Name, Password and Network Band; these are the values the PiRock is looking for
** Set the name to "PiRock_Hotspot"
** Set the password to "12345678"
** Set the Network Band to "5Gh"
* Exit the settings
* Click the hotspot icon to start the Hotspot

## Waking the PiRock
* Place a magnet on the "Data Transfer" washer
* Place a magnet on the "Wake" washer

The "Data Transfer" magnet flips a magnetic switch which closes an electrical connection, setting pin 99? to HIGH.  This is a flag that indicates data transfer is to be initiated.

The "Wake" magnet activates another magnetic switch that is wired as a 'start up' button for the Witty Pi board.  This will start the Raspberry Pi and the data transfer process will be initiated.