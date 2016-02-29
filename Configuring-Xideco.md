Xideco requires that the file called port_map.py be updated with the IP address of the computer that will be 
running the Xideco Router.

After installing Xideco, choose the computer that will run the Xideco Router. Open a command window and type:
```
xirt
```

You should see console output that will look similar to the following:

```
~$ xirt
router IP address = 192.168.2.194

port_map.py is located at:
/usr/local/lib/python3.5/dist-packages/xideco/data_files/port_map

Set router_ip_address in the port_map to the address printed above.

```
Make note of the IP address. This is address of the computer that the router is running on. 

For version 0.4.0, when published, the output will be:

```
Xideco Router

******************************************
Using router IP address = 192.168.2.192
******************************************

If using the port map, port_map.py is located at:

/usr/local/lib/python3.5/dist-packages/xideco/data_files/port_map

NOTE: The path to port_map.py may be different for each Operating System/Computer

Set the router_ip_address entry in port_map.py to the address printed above
for each computer running Xideco, or optionally set the address manually for each Xideco module
using the command line options.
```

Then open port_map.py using the path provided, and enter the IP address into the router_ip_address field and then save the file. For Linux and Mac you may need to use _sudo_ to edit the files.


```
port_map = {"router_ip_address": "192.168.2.194", "http_port": "50501", "command_publisher_port": "50502", "1": "50503",
            "2": "50504", "3": "50505", "4": "50506", "5": "50507", "6": "50508", "7": "50509", "8": "505010",
            "9": "505011", "10": "505012", "reporter_publisher_port": "505013"}
```

## Every computer that is running Xideco, must have its port_map.py file updated with this same address!

For Version 0.4.0, the port map format has been simplified. You may either update the port_map.py file with the IP address f your router, or you may enter the router IP address through command line options when starting each Xideco module.

```
port_map = {"router_ip_address": "192.168.2.192",
            "publish_to_router_port": "43124", "subscribe_to_router_port": "43125"}
```