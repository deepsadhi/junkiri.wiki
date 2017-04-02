### Requirements

1. [Python](https://www.python.org/downloads/)
2. [esptool](https://github.com/espressif/esptool)
3. [NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware/releases/download/0.9.6-dev_20150704/nodemcu_float_0.9.6-dev_20150704.bin)
4. [NodeMCU](http://nodemcu.com/index_en.html) and an USB cable


### Steps to flash NodeMCU

1. Add user to uucp group to access NodeMCU. Log out system after executing following command for the first time    
```
$ sudo usermod -a -G uucp $USER
```
2. Connect NodeMCU to your computer via USB cable
3. Erase NodeMCU 
```
$ cd esptool
$ py ./esptool.py --port=/dev/ttyUSB0  erase_flash
```
4. Flash firmware 
```
$ python ./esptool.py --port=/dev/ttyUSB0  write_flash  -fm=dio -fs=32m 0x00000 nodemcu_float_0.9.6-dev_20150704.bin
```
