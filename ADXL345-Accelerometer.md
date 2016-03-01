[The ADXL345 class]() is provided as a library class that allows control and monitoring of ADXL345 Accelerometers. It is a Xideco Universal i2c implementation that will allow simultaneous use of the ADXL345 on Arduino, Raspberry Pi, and BeagleBone MCUs from a single instance of this class.
Range is set to 16 g.

This module will report:
* board number
* raw x,y,z values
* accelerometer values for x,y,z expressed in g's
* normalized value for x,y,z
* pitch and roll angles

The class may be operated in a polled 'one-shot' mode, or it may be configured for continuous reading of data by providing a user callback function . If running continuously, it may be temporarily halted and restarted at anytime.

At the bottom of adxl345.py there are examples of usage.