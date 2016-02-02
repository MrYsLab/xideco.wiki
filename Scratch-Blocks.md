The Scratch blocks for Xideco are essentially the same as the blocks for [s2aio](https://github.com/MrYsLab/s2aio/wiki/s2aio-Programming-Blocks), with the exception that an additional drop down list has been added to allow you to assoicate an Arduino board with the block.

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/newBlock.png)

The board selector is located on the extreme left hand side of all the blocks.

Please note: Currently only Scratch is supported. Blocks for Snap! will be available sometime in the future.

[Click here for block documentation](https://github.com/MrYsLab/s2aio/wiki/s2aio-Programming-Blocks).

### Raspberry PI Specifics

The Raspberry PI SONAR support requires the use of 2 pins as opposed to the Arduino which utilizes a single pin. To accommodate inputting 2 pins, use the following convention:

pin1.pin2

So for example if you are using GPIO 4 for the trigger and GPIO 17 for the echo, the pin number is specified as:
4.17

To retrieve Sonar values, use the trigger pin number in the Read Digital Pin  block.

### BeagleBone Black Specifics
The HC-SR04 Distance module is not currently supported but the [GP2Y0A21YK0F](https://www.adafruit.com/products/164) Infrared distance sensor is. Distances are reported in centimeters. A wiring diagram can be [found here](https://github.com/MrYsLab/xideco/blob/bbbBridge/documentation/images/BBB_infraredWiring.png).