## Wiring
* Both the Breakout Board and the servo motors are connected as follows:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/Wiring.jpg" width="800">

* If the breakout board has been implemented successfully, it will state some information in the serial printer before providing the data. It will also print out the following message and continue to configure the sensor.
> Found LSM9DS0 9DOF
* If the breakout board cannot be detected, it will print the following message:
> Ooops, no LSM9DS0 detected ... Check your wiring or I2C ADDR!
* The breakout board reads the data based on the movement, the raw data is outputted into the serial printer as follows:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/Orig_output.jpg" width="500">

* Since this data is difficult to read and get true data values out of, it can be modified to show data in the following form:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/mod_output.jpg" width="800">

### Pan-Tilt Kit
* Once the unassembled pan-tilt kit has been purchased [here](https://www.adafruit.com/product/1968), follow [these](https://learn.adafruit.com/mini-pan-tilt-kit-assembly) instructions to put it together. The final product should look like the following:

<img src="https://github.com/prasidharora/Balance_Platform/blob/master/Images/pan-tilt.jpg" width="400">


## Coding

* Due to the easy control and use of the header files, accessing the values for accelerometer, gyroscope and magnetometer was relatively simple. Since the accelerometer was mainly used to map values on to the micro-servos, the values can be accessed as follows:
> accel.acceleration.x
> accel.acceleration.y
> accel.acceleration.z

In order to create my code such that it was a little more universal and truly understand how the map function works, the following code was used to map the acceleration values to the servo:
> double m1 = 1.0 * (map_out_end - map_out_start) / (map_in_end - map_in_start);
  pos_servo1 = map_out_start + m1* (accel.acceleration.x - map_in_start);

Thus, this value was written on the servo allowing the pan-tilt kit to move as the arduino moves in different directions. The input map values are determined based on which part of the chip is used. For acceleration, we know that it can only range between -9.8 m/s^2 and 9.8 m/s^2. Since the accelerometer is not perfect, the values used were -10 and 10. Similarly, the output map values were determined by the servo motors. Since they move between 0 and 180 degrees, the values are thus determined to be within that range.
