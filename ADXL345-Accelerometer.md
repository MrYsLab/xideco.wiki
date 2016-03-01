[The ADXL345 class]() is provided as a library class that allows control and monitoring of ADXL345 Accelerometers. It is a Xideco Universal i2c implementation that will allow simultaneous use of the ADXL345 on Arduino, Raspberry Pi, and BeagleBone MCUs from a single instance of this class.
Range is set to 16 g.

This module will report:
* board number
* raw x,y,z values
* accelerometer values for x,y,z expressed in g's
* normalized value for x,y,z
* pitch and roll angles

The class may be operated in a polled 'one-shot' mode, or it may be configured for continuous reading of data by providing a user callback function . If running continuously, it may be temporarily halted and restarted at anytime.

Here is some sample code utilizing this class. It is provided at the bottom of the adxl345.py file.

```
# a sample callback routine
def data_callback(data):
    p = data['pitch'] * math.pi / 180
    r = data['roll'] * math.pi / 180
    print('Pitch: {0}, Roll: {1}.'.format(p, r))
    # print('Pitch: {0}, Roll: {1}.'.format(r, p))
    # print(data['x_raw'], data['y_raw'], data['z_raw'])
    # print(data['x_a'], data['y_a'], data['z_a'])


# instantiate the device forcing the routing IP address and sending the data publisher envelope to 'z'
device = ADXL345('192.168.2.192', data_publish_envelope='z')

try:

    # poll data for 10 iterations
    print("polling 10 times")

    # first initialize the device
    device.initialize_device()

    # now poll ten times and print to the console
    for x in range(0, 10):
        device.read_device()
        print(device.get_last_data())
        time.sleep(.1)

    print("continuous callback for 3 seconds")

    # to run continuous, initialize the device specifying a call back function
    device.initialize_device(data_callback)

    # start continuous operation with a delay after data reported of .001 seconds
    device.start_continuous(.001)

    time.sleep(3)

    # we can halt the continuous operation by calling stop_continuous
    print('halting for 3 seconds')
    device.stop_continuous()
    time.sleep(3)

    # We can re-enable by calling start_continuous
    print('enabling continuous for 3 seconds')
    device.start_continuous(.001)
    time.sleep(3)

    # Halt and then read read the last data reported
    print('halting and reading the last value reported then wait 2 seconds')
    device.stop_continuous()
    print(device.get_last_data())
    time.sleep(2)

    # we are out of here
    print('exiting')
    device.clean_up()
    sys.exit(0)
except KeyboardInterrupt:
    device.clean_up()
    sys.exit(0)
```

Here is a simple ZeroMQ subscriber for the 'z' message envelopes published by the code above.

```
# adxl345_monitor.py
import umsgpack
import zmq
import time
import sys

context = zmq.Context()
subscriber = context.socket(zmq.SUB)
connect_string = 'tcp://192.168.2.192:43125'
subscriber.connect(connect_string)

env_string = 'z'
envelope = env_string.encode()
subscriber.setsockopt(zmq.SUBSCRIBE, envelope)

try:
    msg = subscriber.recv_multipart(zmq.NOBLOCK)
    payload = umsgpack.unpackb(msg[1])
    print(payload)
except KeyboardInterrupt:
    subscriber.close()
    context.term()
    sys.exit(0)
except zmq.error.Again:
    time.sleep(.001)
```