My thoughts on data modeling are [here](https://github.com/futureag/blog/wiki/Data_Model).
The PiRock data is just 'Environmental Observation' data.
## Data structure
My current candidate fields are:
* Record type: "Environmental Observation"
* Device identifier: MAC address of the Raspberry Pi
* Location: GPS latitude and longitude - these will be cached in a file (no GPS sensor on the PiRock).  MAC and location give a unique identifier for a project.
* Timestamp: GMT in ISO format
* Subject: "Water" - this is all we are tracking at the moment
* Attribute: Turbidity, Temperature, Pressure, Conductivity
* Attribute Value
* Attribute Units: NTU, C, mbar, ppm
* Status: Success, Failure or Test
* Status Qualifier: likely not used for this project
* Status Qualifier Reason: likely not used for this project
* Comments: may be used for error messages or possible later additions

## Data Format
For now I am going with a simple CSV file