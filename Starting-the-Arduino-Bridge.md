The Arduino Bridge is used to connect an Arduino board to the Xideco network. Each Arduino board will have its own associated Arduino Bridge.

The command to start the Arduino Bridge is:
```
xiab
```

The command accepts 2 command line options. To see a help screen type: xiab -h

```
~$ xiab -h
usage: xiab [-h] [-b BOARD_NUMBER] [-p COMPORT]

optional arguments:
  -h, --help       show this help message and exit
  -b BOARD_NUMBER  Board Number - 1 through 10
  -p COMPORT       Arduino COM port - e.g. /dev/ttyACMO or COM3
```

The BOARD NUMBER is the board number you will select when using the Scratch Extension Blocks.