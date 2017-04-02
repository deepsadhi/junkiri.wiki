### Requirements

1. [Java](https://www.java.com/en/download/linux_manual.jsp)
2. [Junkiri](https://github.com/deepsadhi/junkiri/wiki)
3. [ESPlorer](http://esp8266.ru/esplorer-latest/?f=ESPlorer.zip)
4. [Flash NodeMCU firmware](https://github.com/deepsadhi/junkiri/wiki/Flash-NodeMCU-firmware)


### Steps to burn Junkiri code
1. Connect NodeMCU to computer via USB cable
2. Run ESPlorer
```
$ cd ESPlorer
$ java -jar ESPlorer.jar
```
3. Select USB from drop down and click on Open button
[[esplorer/esplorer.png]]
4. Press RST button of NodeMCU
5. Open nodemcu/config.broker.lua from Junkiri directory
[[esplorer/broker.png]]
6. Set BROKER_HOST to your server IP addres sand save it
7. Open nodemcu/config.wifi.lua from Junkiri directory
[[esplorer/wifi.png]]
8. Set WIFI_SSID and WIFI_PASS of your router and save it
9. Step by step burn all lua files from junkiri/nodemcu to NodeMCU by clicking on Upload button
[[esplorer/open.png]] 
[[esplorer/burn.png]]

