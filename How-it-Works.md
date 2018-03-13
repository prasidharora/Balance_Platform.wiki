## Wiring
* Both the Breakout Board and the servo motors are connected as follows:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/Wiring.jpg" width="800">;

* If the breakout board has been implemented successfully, it will state some information in the serial printer before providing the data. It will also print out the following message and continue to configure the sensor.
> Found LSM9DS0 9DOF
* If the breakout board cannot be detected, it will print the following message:
> Ooops, no LSM9DS0 detected ... Check your wiring or I2C ADDR!
* The breakout board reads the data based on the movement, the raw data is outputted into the serial printer as follows:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/Orig_output.jpg" width="500">;

* Since this data is difficult to read and get true data values out of, it can be modified to show data in the following form:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/mod_output.jpg" width="800">;

## Coding


