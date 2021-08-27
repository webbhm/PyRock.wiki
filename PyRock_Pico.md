# Pico version of the PyRock

CircuitPython ver 7 has a deep sleep function that shuts down most of the power to the Pico, and sets a wake-up alarm.  If it only had a battery back-up to the chip's RTC it would be perfect.  As it is, a separate I2C RTC is needed for timekeeping (its only use).  With this functionality, there is no need for the external RTC alarm and MOSFET power switching.

Early testing had problems with the deep sleep.  The function was set with a date structure, but then would not wake up.  It appears the problem is due to first synchronizing the Pico RTC with the external RTC, setting the alarm (relative to the current date), then the power-off cycle resetting the clock.  The result seems to be the alarm appearing as if it is way into the future.  This was fixed by using the monotonic time clock (counts relative to when last started) and relative time.

Turning off power to the sensors is accomplished via a switchable GPIO pin providing 3v power

## Prior Issues
Deep sleep functionality seems to be missing in Python (Circuit Python or microPython), deep sleep leaves minimal functionality running, and wakes on a pin event (going high with a square wave from an RTC).

Can do a full board re-powering from an external RTC (real time clock) and a MOSFET switch, but the RTC needs constant power, other than the back-up battrey, for the alarm to work (not needed for square, wave output).

May be able to extend the power life by using 4AA batteries rather than 3.
