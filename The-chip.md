## The chip
The chip used (pictured below) is the Adafruit LSM9DS0 Accelerometer + Gyro + Magnetometer 9-DOF chip giving me the capability to truly orient myself in space. Inside it, there is a 3-axis accelerometer that measures the gravitational force on the chip and how fast it is accelerating in space. The 3-axis gyroscope measures how fast the chip is twisting and turning in the x, y, and z direction. Lastly, the 3-axis magnetometer, measures where the strongest magnetic force is coming from. While this last component may not be directly useful towards the final goal of the project, it may help us orient ourselves and determine which direction is 'North'. 

## Pins

Due to the different degrees of freedom, the chip has many pin-outs that help isolate certain sub-chips and use them more efficiently. Since electrical stimulation works under very small time constraints, it is important to only turn-off any subchips that are not being used at a specific time. The table below displays the pin-outs and their meaning:

### Power Pins

| Name | Function |
| --- | --- |
| Vin | Accepts anywhere between 3.3V to 5V. There is a voltage regulator on the board that safely regulates the voltage down |
| 3V3 | This is simply the 3.3V  output |
| GND | Ground Pin |

### I2C and Interrupt Pins

| Name | Function |
| --- | --- |
| SCL| I2C clock pin that connects to the Arduino's clock|
| 3V3 | I2C data pin that connects to the Arduino's I2C data line |
| DEN | This can be used to enable/disable the gyroscrope |
|INT 1/2| Interrupts for the accelerometer and magnetometer subchip respectively|
|INT G| Interrupt for the gyroscrope subchip|

