# Pico version of the PyRock

##Issues
Deep sleep functionality seems to be missing in Python (Circuit Python or microPython), deep sleep leaves minimal functionality running, and wakes on a pin event (going high with a square wave from an RTC).

Can do a full board re-powering from an external RTC (real time clock) and a MOSFET switch, but the RTC needs constant power, other than the back-up battrey, for the alarm to work (not needed for square wave output).

May be able to extend the power life by using 4AA batteries rather than 3.