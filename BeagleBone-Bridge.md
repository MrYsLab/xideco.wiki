# Feature Status
|        Task        |    Status   |
|:------------------:|:-----------:|
| Digital Write      | Complete    |
| Analog (PWM) Write | Complete    |
| Digital Read       | Complete    |
| Analog Read        | Complete    |
| Tone               | Complete    |
| Tone Off           | Complete    |
| Servo              | Complete    |
| SONAR              | HC-SR04 Currently not supported, but [GP2Y0A21YK0F](https://www.adafruit.com/products/164) is supported and complete |

I am using the 2015-11-12 Debian 7.9 image. I tried the 8.3 image and the device trees are not setup correctly for PWM.

I will be documenting the full setup procedure from a clean image install.

1. log in as debian (I used ssh)
1. sudo apt-get update
1. sudo apt-get upgrade
1. sudo apt-get dist-upgrade
1. sudo dpkg-reconfigure tzdata
1. sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus -y
1. sudo pip install Adafruit_BBIO
1. sudo apt-get install build-essential libncursesw5-dev libgdbm-dev libc6-dev
1. sudo apt-get install zlib1g-dev libsqlite3-dev tk-dev
1. sudo apt-get install libssl-dev openssl
1. cd ~
1. mkdir build
1. cd build
1. wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz
1. tar -zxvf Python-3.5.0.tgz
1. cd Python-3.5.1
1. ./configure
1. make
1. sudo make install
1. Verify that python 3.5 was installed by typing python3
1. sudo pip3 install Adafruit_BBIO


## **Supported Pins:**

### **GPIO :**
* P9_11, P9_12, P9_13, P9_14, P9_15, P9_16, P9_17, P9_18, P9_21, P9_22, P9_23, P9_24, P9_25, P9_26,
* P9_27, P9_29, P9_30, P9_31, P9_41, P9_42

* P8_7, P8_8, P8_9, P8_10, P8_11, P8_12, P8_13, P8_14, P8_15, P8_16, P8_17, P8_18, P8-19, P8-26



### **PWM / Servo**
* P9_14, P9_16, P9_21, P9_22, P9_42, P8_13, P8_19

### **Analog**
* P9_33, P9_35, P9_36, P9_37, P9_38, P9_39, P9_40

