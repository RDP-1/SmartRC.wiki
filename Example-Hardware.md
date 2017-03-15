# Example Hardware - _FPV RC Car with Pan/Tilt Camera and LEDs_
***
The hardware implemented for this project is comprised of an FPV RC car, which includes these controllable (mostly output) components:
* Camera mount with servo motors attached for pan and tilt.
* A driving motor with forwards and backwards movement. (Controlled by a [L298N H-Bridge](https://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf))
* A steering motor with left and right movement. (Also Controlled by a [L298N H-Bridge](https://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf))
* A custom made array of 30 white LEDs to aide the camera's vision.
* A Raspberry Pi running [CCTV software](https://packages.debian.org/jessie/video/motion) which can be remotely rebooted.
* An [RT5370 USB WiFi](https://wikidevi.com/wiki/Ralink_RT5370_Reference_Design) dongle in an Access Point configuration.
* An [Arduino Nano](https://www.arduino.cc/en/Main/arduinoBoardNano) controlling all the hardware on the vehicle.

Non-controllable (mostly input) components:
* Generic LDR - Light Dependent Resistor used as a light meter.
* [DHT11](https://akizukidenshi.com/download/ds/aosong/DHT11.pdf) - Hygrometer and Thermometer
* [MQ-7](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf) - Carbon Monoxide Sensor

![SmartRC Overview](http://projects.exler.info/images/SmartRCOverview.jpg)
This image shows a messy prototype of the example device with most of it's components labeled. (I forgot the LDR).

![SmartRC Example](http://projects.exler.info/images/FinalSmartRC.jpg)
This image shows the final revision of the example described above, but lacking all inputs except for the DHT11.

[![System Circuit Diagram.png](https://s22.postimg.org/b9y4uqjtd/System_Circuit_Diagram.png)](https://postimg.org/image/6bamg7g0d/)
This circuit diagram shows the how the main components (excluding the RPi powered FPV) are connected to the Arduino board and power rails.