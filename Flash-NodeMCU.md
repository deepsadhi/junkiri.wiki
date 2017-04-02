### Steps to flash NodeMCU
1. Download [NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware/releases/download/0.9.6-dev_20150704/nodemcu_float_0.9.6-dev_20150704.bin)
2. Download [esptool](https://github.com/espressif/esptool) to flash firmware
3. Add your user to uucp group to access NodeMCU from computer. Log out your system after executing following command for the first time    
```$ sudo usermod -a -G uucp $USER```
4. ```$ cd esptool```
6. Erase NodeMCU 
```$ py ./esptool.py --port=/dev/ttyUSB0  erase_flash```
5. Flash firmware 
```$ python ./esptool.py --port=/dev/ttyUSB1  write_flash  -fm=dio -fs=32m 0x00000 nodemcu_float_0.9.6-dev_20150704.bin```
