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

Start BLYNK
Login or create a new Account

( to create a new account we just need an email and a password )

Create a new Project with some widgets:

* Terminal ( V2 )
* LCD ( V4 )
* Level H ( V1 )
* Numeric Input ( V3 )
* Notification 

Some crucial adaption within the BLYNK lib: **BlynkSimpleEsp8266.h**
ISSUE:  blynk is using a while loop without an "emergancy exit"..it can happen that the wifi connection fails.. in that case the MCU will hang or run into an Error!

Here a (possible ) fix for this:

//KRISTINA / CK / ITcon :26.08.18 - No endles loop..mcu might hang / we leave the loop in case of an issue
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

