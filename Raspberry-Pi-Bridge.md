Before using the Raspberry Pi Bridge, you will need to install the necessary components on your PI. 

* [Install Python 3.5 or 3.5.1](http://bohdan-danishevsky.blogspot.com/2015/10/building-python-35-on-raspberry-pi-2.html)
* [Install ZeroMQ](https://github.com/MrYsLab/xideco/wiki/Installing-ZeroMQ-on-Linux)
* [Configure the Pi for I2c (optional if using the PCF8591 YL-40 Analog to Digital converter)](http://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/)
* [Install the PIGPIO Library](https://github.com/MrYsLab/xideco/wiki/Installing-ZeroMQ-on-Linux)
* [Install Xideco]()
* [Configure the Xideco Port Map](https://github.com/MrYsLab/xideco/wiki/Configuring-Xideco)

The entire installation process is rather lengthy. I used a Raspberry Pi B+ and it took about 3.5 hours. 

To start the Raspberry Pi Bridge, first configure the port_map.py file with the IP Address of the machine that is running the Xideco Router.