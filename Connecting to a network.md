## How to connect to a WiFi network.
When you start up the chip, WiFiConnect will attempt to connect to the last network used or the network you have specified in the autoConnect() parameters.  
If no network has ever been connected to or if the connection fails, WiFiConnect will create an access point with the default 192.168.4.1 or the ip address you have manually set.
if you are using WiFiConnectOLED then a screen similar to the following will be present.  
!["Access Point Screen"](images/accesspoint.png)  
To access the access point, use a WiFi enabled device and select the access point name from the list to connect to it.  
!["Select Access Point"](images/wifisettings.png)  
Once selected the captive portal should redirect you to the menu after a few seconds.  
!["Access Point Menu"](images/apmenu.png)  
Click on Configure WiFi and after a few seconds while the chip scans for networks you will be shown the available networks.  
!["Available networks"](images/apsettings.png)  
Click on the SSID yo want to connect to or type the SSID into the box, then enter you password.
If you have setup custom parameters these will also be shown.  
!["Custom Parameters"](images/customparams.png)  
Finally click the save button and your chip will retstart and try to connect to the network with the information provided.  
If you are using an OLED display and WiFiConnectOLED then once you are connected a screen similar to below should be seen.  
!["Wifi Connected"](images/wificonnected.jpg)  
