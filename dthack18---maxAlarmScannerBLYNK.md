We use the NodeMcu as a wifiScanner in combination with BLYNK

Parts:

* NodeMcu ESP8266 Lolin V3
* OLED Display
* BreadBoard ( some patch cable )
* Micro USB Cable 
* BLYNK APP on your Android Device ( should also work on IOS..our example here is tested with ANDOID!! )

Name of the example-Code: **maxAlarmScannerBLYNK**

[Install/setup BLYNK](https://play.google.com/store/apps/details?id=cc.blynk)  on your tablet/SmartPhone

[Please read this BLYNK getting started..](https://www.blynk.cc/getting-started/)

[We will need a BLYNK App which look like this](https://user-images.githubusercontent.com/37293282/44958750-c4109e00-aee4-11e8-84e6-21371e8b5709.png)

[START BLYNK](https://user-images.githubusercontent.com/37293282/44958682-e524bf00-aee3-11e8-95ab-ed97582d0846.JPG)

[Login or create a new account](https://user-images.githubusercontent.com/37293282/44958617-0638e000-aee3-11e8-9524-3f67f27d0370.JPG)

( to create a new account we just need an email and a password )

Create a new  [new Project](https://user-images.githubusercontent.com/37293282/44958646-75163900-aee3-11e8-8425-a6e520814b4c.JPG)  Project with some widgets:

* Terminal ( V2 )
* LCD ( V4 )
* Level H ( V1 )
* Numeric Input ( V3 )
* Notification 

Here are some pictures from The BLYNK APP ( Android ) which fit to our Example Code

[theApp](https://user-images.githubusercontent.com/37293282/44958887-a7756580-aee6-11e8-87c3-d6e183fdfd61.png);
[Terminal](https://user-images.githubusercontent.com/37293282/44958887-a7756580-aee6-11e8-87c3-d6e183fdfd61.png);
[LCD](https://user-images.githubusercontent.com/37293282/44958898-f6bb9600-aee6-11e8-89b4-2a5c3bdcb7ce.png);
[Level H](https://user-images.githubusercontent.com/37293282/44958913-5023c500-aee7-11e8-95fe-80468c39dbff.png);
[Numeric](https://user-images.githubusercontent.com/37293282/44958932-8d885280-aee7-11e8-9f07-a14fca0ba971.png);
[Notify](https://user-images.githubusercontent.com/37293282/44958944-ba3c6a00-aee7-11e8-80a8-b3ecd3c47d0f.png);
[ProjectSettings](https://user-images.githubusercontent.com/37293282/44958988-359e1b80-aee8-11e8-98b2-0a7b5a20b38e.png)

**OPTIONAL:**

Some crucial adaption within the BLYNK lib: **BlynkSimpleEsp8266.h**
ISSUE:  blynk is using a while loop without an "emergency exit"..it can happen that the wifi connection fails.. in that case the MCU will hang or run into an Error!

Original:
```
void connectWiFi(const char* ssid, const char* pass)
    {
        BLYNK_LOG2(BLYNK_F("Connecting to "), ssid);
        WiFi.mode(WIFI_STA);
        if (WiFi.status() != WL_CONNECTED) {
            if (pass && strlen(pass)) {
                WiFi.begin(ssid, pass);
            } else {
                WiFi.begin(ssid);
            }
        }
        while (WiFi.status() != WL_CONNECTED) {   // MIGHT impact some issue !!!!!!!
            BlynkDelay(500);
        }
        BLYNK_LOG1(BLYNK_F("Connected to WiFi"));

        IPAddress myip = WiFi.localIP();
        BLYNK_LOG_IP("IP: ", myip);
}
```

Here a (possible ) fix for this:
open the include file: D:\..depends on your installation..\libraries\**blynk-library-master\src\BlynkSimpleEsp8266.h**

![blynkIncludeFile](https://user-images.githubusercontent.com/37293282/44958490-3f705080-aee1-11e8-8005-05853b70f46a.png)

```
In line 43 we modify:
//KRISTINA / CK / ITcon :26.08.18 - No endles loop..mcu might hang we leave the loop
		int wifiCounter = 0;
		while (WiFi.status() != WL_CONNECTED) {
			BlynkDelay(500);
			Serial.print("BLYNK loop wifi waiting  for connection/ new Wifi-State: ");
			Serial.println(WiFi.status());
			//12.12.17/ nach 100 Versuchen Resetten wir den chip
			if (++wifiCounter >= 100) {
				Serial.println("WIFI_Connect()/ NO WIFI  !! RESET");
				wifiCounter = 0;
				wdt_reset(); ESP.restart(); while (1)wdt_reset();		//ESP.restart();
				break;
			}
		}
```

Bring all Parts together:

![BreadBoard](https://user-images.githubusercontent.com/37293282/44959251-a7c42f80-aeeb-11e8-9bc8-65a350ef0f42.png)



