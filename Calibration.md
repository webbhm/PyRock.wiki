# Testing and Calibration

# Testing
The code you downloaded has been thoroughly tested and should have no issues.  It is however a good idea to test things to make sure that all wiring is correct and things are running correctly.  A test script has been provided that you can run, which will exercise all of the main functions.

## Getting into Test Mode
With the SD card in place, when you power up the pyboard you will automatically be put into the data logging cycle.  To break out of this you need to perform a HARD reset by pressing the RST (Reset) button on the pyboard (the small black button closest to the micro-USB socket on the board).  This should start up wifi so you can make a WebREPL connection without having to plug the pyboard into your PC.  When finished testing, you can simply unplug the main power and plug it back in.  Powering up the system, with the SD card in place, should always start the PyRock in data logging mode (PWRON_RESET).

## Main Test
Run this high level function, and if all is well, you are good to go.  If by chance you encounter problems, do some bottom up testing to see where the problem is located.

From a REPL prompt, type the following:
> import Test

> Test.test()

You should get a print out of of the results.  Look for any "ERROR" statements.

## Bottom Up Testing
The goal here is to test the low level components, then work your way up the stack of code that calls these components/functions.  The following runs through all the available tests:
> import Test

> Test.detail_test()

# Calibration
Since the PyRock uses the same sensors as the SmartRock, refer to [their documentation](https://github.com/OPEnSLab-OSU/SmartRock/tree/master/Workshop%20Materials/Day%203) for general instructions.  The following are differences specific to the PyRock.

