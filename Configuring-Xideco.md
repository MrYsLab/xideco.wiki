When you start the Xideco router using the xirt command, you will console output that will look similar to the following:

```
~$ xirt
router IP address = 192.168.2.194

port_map.py is located at:
/usr/local/lib/python3.5/dist-packages/xideco/data_files/port_map

Set router_ip_address in the port_map to the address printed above.

```
Make note of the IP address. This is address of the computer that the router is running on. 

Then open port_map.py using the path provided, and enter the IP address into the router_ip_address field and then save the file. For Linux and Mac you may need to use sudo to edit the files.

```
port_map = {"router_ip_address": "192.168.2.194", "http_port": "50501", "command_publisher_port": "50502", "1": "50503",
            "2": "50504", "3": "50505", "4": "50506", "5": "50507", "6": "50508", "7": "50509", "8": "505010",
            "9": "505011", "10": "505012", "reporter_publisher_port": "505013"}
```