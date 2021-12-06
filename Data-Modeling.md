My thoughts on data modeling are [here](`https://github.com/futureag/blog/wiki/Data_Model`).
The PyRock data is just 'Environmental Observation' data.  There are no other activities (workflows).
## Data Storage Structure
Data is being stored in the Pico memory, as such space is the critical issue (not clarity).  There will be a separate meta-data file with the information needed to expand these records.

The record consists of the following fields:
* timestamp
* temperature
* pressure
* humidity
* EC
* NTU


### Timestamp
This is a compressed format like: 20210432103320
* 0-3: Year
* 4-5: Month
* 6-7: Day
* 8-9: Hour
* 10-11: Minute
* 12-13: Second
Time is taken from the real time clock, and the accuracy is dependent on how it was set.  It should be GMT time and not local time for consistency across all locations.

### Temperature
Units are Centigrade
This is a two place decimal, though I suspect it is only accurate to one decimal.
### Pressure
Units are mbar
This is a two place decimal, though I suspect it is only accurate to one decimal.
### EC - Electrical Conductivity
Units are volts.
EC and Turbidity are analog voltage sensors.  I am suspect of their drift over time due to fouling, so intend to capture the raw voltage reading and adjust the voltage to EC readings as a post-processing step.  Calibration readings will be made before and after stream deployment so see if there are any differences due to fouling.
### Turbidity
Units are volts
Turbidity will follow the same pattern as EC.

### Data Format
Storage is as a simple CSV text file

## Data Transfer Structure

## Data Reporting Structure
Data reporting is likely unique for each project, depending on what questions are being asked and the underlying storage system.  As such, the following is a suggestion of what I intend to use.

