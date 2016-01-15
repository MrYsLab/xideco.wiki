The Node.js Bridge is optional and was provided to demonstrate that software written in languages other than Python can easily connect to and communicate with the Xideco network.

The demo bridge provided, listens for all commands being sent to board #1 and prints those commands to the console.

Here is the JavaScript code for the bridge:
```
// This is a simple JavaScript Xideco Bridge that subscribes to
// Scratch control messages destined for board #1.

var zmq = require('zmq')
  , sock = zmq.socket('sub');

var msgpack = require("msgpack-lite");
var data;

sock.connect('tcp://192.168.2.194:50502');
sock.subscribe('A1');
console.log('Subscriber connected to port 50502');

sock.on('message', function(topic, message) {
  data = msgpack.decode(message);
  console.log('received a message related to:', topic, 'containing message:', data);

});

```

