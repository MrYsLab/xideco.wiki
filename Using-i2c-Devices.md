Xideco uses a single, common, Python3 based i2c device object to communicate with one or more i2c devices on one or more boards. The device objects are provided in library form with a fully runnable usage example at the end of the file. You may create your own applications by importing the specific device object into your application. 

For Arduino and Raspberry Pi, i2c support is included with [xiab](https://github.com/MrYsLab/xideco/wiki/Starting-the-Arduino-Bridge) and [xirb](https://github.com/MrYsLab/xideco/wiki/Raspberry-Pi-Bridge). You would just start the bridges as described by the previous links.

To support i2c on the BeagleBone Black, a separate "Bridge" needs to be run since the BeagleBone Black support library from i2c is limited to running with Python2.