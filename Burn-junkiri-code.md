Requirements

1. [Java](https://www.java.com/en/download/linux_manual.jsp)


### Steps to burn junkiri code

1. Download Junkiri
```
$ git clone https://github.com/deepsadhi/junkiri
$ # OR
$ wget https://codeload.github.com/deepsadhi/junkiri/zip/master
$ unzip junkiri-master.zip
```
2. Download [ESPlorer](http://esp8266.ru/esplorer-latest/?f=ESPlorer.zip) (IDE for ESP8266) from [ESP8266](https://esp8266.ru/esplorer/)
3. Unzip ESPlorer.zip
```
$ unzip ESPlorer.zip
```
4. Run ESPlorer
```
$ cd ESPlorer
$ java -jar ESPlorer.jar
```
5. Select USB from drop down and click on Open button
![esplorer/esplorer.png](ESPlorer)
5. Press RST button of NodeMCU
6. Open nodemcu/config.broker.lua from Junkiri directory
![esplorer/broker.png](Broker config)
7. Set BROKER_HOST to your server IP addres sand save it
8. Open nodemcu/config.wifi.lua from Junkiri directory
![esplorer/wifi.png](Wifi config)
9. Set WIFI_SSID and WIFI_PASS of your router and save it
10. Step by step burn all lua files from junkiri/nodemcu to NodeMCU by clicking on Upload button
![esplorer/burn.png](Burn code)

