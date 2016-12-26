# You must use Python 3.6.X to run Xideco 


###**Windows and Mac Users**

To install Python 3.6 or later, go to the [Python home page](https://www.python.org/), and download the 3.6.0 (or later) distribution for your operating system.

If you have Python 2.7 installed, you do not need to remove it. 

During the installation process, if there is a checkbox to add Python 3.6 to your path, make sure it is checked before proceeding with the installation.

![](https://github.com/MrYsLab/xideco/blob/master/documentation/images/pythonInstall.png)

###**Linux Users:**
If you are using linux, here are the build and installation instructions

1. sudo apt-get update
1. sudo apt-get upgrade
1. sudo apt-get dist-upgrade
1. sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus
1. sudo apt-get install build-essential libncursesw5-dev libgdbm-dev libc6-dev
1. sudo apt-get install zlib1g-dev libsqlite3-dev tk-dev
1. sudo apt-get install libssl-dev openssl
1. cd ~
1. mkdir build
1. cd build
1. wget https://www.python.org/ftp/python/3.6.0/Python-3.6.0.tgz
1. tar -zxvf Python-3.6.0.tgz
1. cd Python-3.6.0
1. ./configure --enable-optimizations
1. make
1. sudo make install

### **After Installation Verify The Python Version**

After installation, open a command window and type: **python -V**. You should see **Python 3.6.0** or something similar.