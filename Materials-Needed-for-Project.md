## Hardware
* Wires
* LEDs (for testing)

### LSM9DS1 Breakout Board

* [LSM9DS0](https://www.adafruit.com/product/3387)
* The main pins needed for this project are Vin, GND, SCL, and the SDA pin. This allows us to access all of the degrees of freedom.
  * On the arduino, the Vin and GND pins go to the those labeled on the Arduino.
  * The SCL pin goes into A5 and the SDA pin goes into A4
* Along with this, comes the Adafruit library for easy usage of the chip. Although this was used for the midterm, I hope to create my own version for the final project.
* You can check the functionality and the sensitivity of the gyro/accelorometer/magnetometer using three separate LEDs, one for each axis.

### Micro-servos

* 2 [micro-servos](https://www.adafruit.com/product/169?gclid=Cj0KCQjw7Z3VBRC-ARIsAEQifZRHlOWI8brNsT_oMMNbXvL1S9FZFM6FBKPPAhI-Demm8CV20h_9GNAaAo6IEALw_wcB); one for the x-axis of movement and one for the y-axis
* It has 3 pin-outs, one PWM, one Vcc, and one ground. It runs between 3V and 6V which is ideal for the Arduino.
* Unfortunately, it is a discrete motor with low torque, thus, it will not result in continuous motion

### [Pan-Tilt Kit](https://www.adafruit.com/product/1968)
* It order for the balance platform to easily attach to something, the pan-tilt kit is ideal way to do that. 
* The kit comes unassembled, but these [instructions ](https://learn.adafruit.com/mini-pan-tilt-kit-assembly)can be followed, with some difficulty, to fully assemble it.


## Software
Currently, on the software side, there isn't much needed to function to create the self-balancing platform except for the Arduino IDE itself.

* [Arduino IDE](https://www.arduino.cc/en/Main/Software)
* **Make sure you add "Adafruit_LSM9DS0.h" and "Adafruit_Sensor.h" as libraries in your Arduino IDE**