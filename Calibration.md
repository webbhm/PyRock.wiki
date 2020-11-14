# Testing and Calibration
The code you downloaded has been thoroughly tested and should have no issues.  It is however a good idea to test things to make sure that all wiring is correct and things are running correctly.  A test script has been provided that you can run, which will exercise all of the main functions.  Run this high level function, and if all is well, you are good to go.  If by chance you encounter problems, do some bottom up testing to see where the problem is located.

## Main Test
From a REPL prompt, type the following:
> import Test

> Test.test()

You should get a print out of of the results.  Look for any "ERROR" statements.

## Bottom Up Testing
The goal here is to test the low level components, then work your way up the stack of code that calls these components/functions.  The following runs through all the available tests:
> import Test

> Test.detail_test()
