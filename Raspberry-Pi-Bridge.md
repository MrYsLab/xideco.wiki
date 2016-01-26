Before using the Raspberry Pi Bridge, you will need to install and configure the necessary components on your PI. 

* [Install Python 3.5 or 3.5.1](http://bohdan-danishevsky.blogspot.com/2015/10/building-python-35-on-raspberry-pi-2.html)
* [Install ZeroMQ](https://github.com/MrYsLab/xideco/wiki/Installing-ZeroMQ-on-Linux)
* [Configure the Pi for I2c (optional if using the PCF8591 YL-40 Analog to Digital converter)](http://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/)
* [Install the PIGPIO Library](https://github.com/MrYsLab/xideco/wiki/Installing-ZeroMQ-on-Linux)
* [Install Xideco](https://github.com/MrYsLab/xideco/wiki/Installing-Xideco)
* [Configure the Xideco Port Map](https://github.com/MrYsLab/xideco/wiki/Configuring-Xideco)

The entire installation process is rather lengthy. I used a Raspberry Pi B+ and it took about 3.5 hours. It should be considerably faster on a PI 2.

To start the Raspberry Pi Bridge, first start the PIGPIO daemon by typing:
```
sudo pigpiod
```

Then start the Raspberry Pi Bridge by typing:

```
xirb
```

Note: There are some differences in the way to interact with the Scratch blocks when using xirb. These differences [can be found here.](https://github.com/MrYsLab/xideco/wiki/Scratch-Blocks)