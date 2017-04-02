### Requirements

1. [Python](https://www.python.org/downloads/)
2. [NodeMCU](http://nodemcu.com/index_en.html) and an USB cable


### Steps to flash NodeMCU

1. Download [NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware/releases/download/0.9.6-dev_20150704/nodemcu_float_0.9.6-dev_20150704.bin)
2. Download [esptool](https://github.com/espressif/esptool) to flash firmware
3. Add your user to uucp group to access NodeMCU from computer. Log out your system after executing following command for the first time    
```
$ sudo usermod -a -G uucp $USER
```
4. Connect NodeMCU to your computer via USB cable
5. Erase NodeMCU 
```
$ cd esptool
$ py ./esptool.py --port=/dev/ttyUSB0  erase_flash
```
6. Flash firmware 
```
$ python ./esptool.py --port=/dev/ttyUSB0  write_flash  -fm=dio -fs=32m 0x00000 nodemcu_float_0.9.6-dev_20150704.bin
```
