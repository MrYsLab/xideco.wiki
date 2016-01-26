Before using the Raspberry Pi Bridge, you will need to install and configure the necessary components on your PI. 

* [Install Python 3.5 or 3.5.1](http://bohdan-danishevsky.blogspot.com/2015/10/building-python-35-on-raspberry-pi-2.html)
* [Install ZeroMQ](https://github.com/MrYsLab/xideco/wiki/Installing-ZeroMQ-on-Linux)
* [Configure the Pi for I2c (optional if using the PCF8591 YL-40 Analog to Digital converter)](http://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/)
* [Install the PIGPIO Library](https://github.com/MrYsLab/xideco/wiki/Installing-ZeroMQ-on-Linux)
* [Install Xideco](https://github.com/MrYsLab/xideco/wiki/Installing-Xideco)
* [Configure the Xideco Port Map](https://github.com/MrYsLab/xideco/wiki/Configuring-Xideco)

The entire installation process is rather lengthy. I used a Raspberry Pi B+ and it took about 3.5 hours. It should be considerably faster on a PI 2.

## Please note all GPIO pin numbers are expressed as BCM GPIO numbers.

To start the Raspberry Pi Bridge, first start the PIGPIO daemon by typing:
```
sudo pigpiod
```

Then start the Raspberry Pi Bridge by typing:

```
xirb
```

Note: There are some differences in the way to interact with the Scratch blocks when using xirb. These differences [can be found here.](https://github.com/MrYsLab/xideco/wiki/Scratch-Blocks)

### Wiring Up the RPi for Sonar Operation
[This page contains wiring instructions](http://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi). Adjust the pins to match those that you picked.

### Wiring Up the RPi for PCF8591 YL-40]

| YL-40| RPi|
| ------------- |-------------| 
|VCC     | 3.3V | 
| GND      |GND |
| SDA | SDA1      |
|SCL|  SCL1|
