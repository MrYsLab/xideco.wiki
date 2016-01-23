Here are the steps necessary to build and install ZeroMQ on Ubuntu, BeagleBone Black and Raspberry Pi.

1. sudo apt-get update
1. sudo apt-get upgrade
1. sudo apt-get install python3.5-dev  (not available for Raspberry Pi)
1. cd
1. sudo apt-get install libtool pkg-config build-essential autoconf automake
1. mkdir build
1. cd build/
1. wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.8.tar.gz
1. tar -zxvf libsodium-1.0.8.tar.gz
1. cd libsodium-1.0.8/
1. ./configure
1. make
1. sudo make install
1. sudo ldconfig
1. cd ..
1. wget http://download.zeromq.org/zeromq-4.1.4.tar.gz
1. tar -zxvf zeromq-4.1.4.tar.gz
1. cd zeromq-4.1.4/
1. ./configure
1. make
1. sudo make install
1. sudo ldconfig
1. reboot