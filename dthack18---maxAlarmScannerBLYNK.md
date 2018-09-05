
**!! This code ist still in BUILD !!...Description is pointing the Basic Concept..**

We use the NodeMcu as a wifiScanner in combination with BLYNK.
The challenge with this sketch is the Channel-Hopping which we use in promiscuous-Mode. During this Loop a connection to BLYNK ( any other AP...or even Cloud ..) is not possible. Promiscuous Mode is NOT allowing OTHER Modes beside or in Parallel!

**The trick** here is to "Pause/Delay" for some Time X.
The Channelhop is doing every 1 Second. With **14 Wifi-Channels** we need approx 14 Second.
After THIS we send some state-Data to BLYNK. With Blynk.begin(auth, ssid, pass);  we initiate a connection ( new connection ) to BLYNK.
Loop:  14Sec-Scan -- BLYNK -- 14Sec-Scan -- -- BLYNK -- 14Sec-Scan -- ............

Parallel to all this the scanned Device-Data ( e.g. MAC,..) is stored in an Array. This Array is limited by **MAX_MAC_DEVICES_IN_ARRAY** ( e.g. 400 ).

If this BUFFER is Full or the  **RESET_OUTER_LOOP_LONG_TIMER** is reached we may send this Data to a **Cloud-Server**.
Function **sendDataPack()** is handling this - In T**HIS EXAMPLE we only have the BASIC concept for this DataTransfer into the CLOUD!! In This Code is NO cloud connection!**

Other highlights/challanges:

* IoT_WatchDog
* Timer for TimeAfterLastRestart ( BetriebsStundenZähler )
* tone(piezoPin, 4500, 1);   // **optional**..you will hear a "klick, click,.." if you connect a piezo speaker
* Callback for promiscuous mode
* OledMessage
* adler32-HASH
* Inner and Outer Millis-Loops


Parts:

* NodeMcu ESP8266 Lolin V3
* OLED Display
* BreadBoard ( some patch cable )
* Micro USB Cable 
* BLYNK APP on your Android Device ( should also work on IOS..our example here is tested with ANDOID!! )

Name of the example-Code: **maxAlarmScannerBLYNK.INO**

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

Your BLYNK-APP should look like this:

![BLYNK-APP](https://user-images.githubusercontent.com/37293282/44959485-3dad8980-aeef-11e8-8840-95f5132cd524.png)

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
open the include file: D:\ xxdepends on your installation..\libraries\**blynk-library-master\src\BlynkSimpleEsp8266.h**

or D:\ALL_DEVEL\ARDUINI_NodeMCU8266\EXAMPLES\libraries\Blynk\src\BlynkSimpleEsp8266.h   
( depending on your local istall of Arduino IDE )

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

**Bring all Parts together**

![BreadBoard](https://user-images.githubusercontent.com/37293282/44959503-92e99b00-aeef-11e8-98f8-edf0bec1c9d3.png)

![fritzing](https://user-images.githubusercontent.com/37293282/44959522-14d9c400-aef0-11e8-9199-b23126a72d87.png)

**Checkout the ExampleCode** for **maxAlarmScannerBLYNK.ino**

![blynk code](https://user-images.githubusercontent.com/37293282/44960368-a4866f00-aefe-11e8-8005-e4e00d95217d.png)

**Extract the code from the Zip-File into your Work-Folder or just to desktop**

![extract](https://user-images.githubusercontent.com/37293282/44960397-840ae480-aeff-11e8-82d5-f987c2d67e84.png)

**Double-Click maxAlarmScannerBLYNK.ino  - the IDE will get opened automatically!**

![openInIde](https://user-images.githubusercontent.com/37293282/44960516-6c346000-af01-11e8-9253-f38cc8e6c172.png)


**Setup and publish maxAlarmScannerBLYNK.ino** with [Arduino IDE](https://github.com/iCounterBOX/dthack18/wiki/dthack18----ARDUINO-IDE-(integr.-devel.-environment))  The only adaption we need to do ist the BLYNK auth code ( you got this via email from BLYNK ! )  and the credentials from your AP


```
// You should get Auth Token in the Blynk App.
// Go to the Project Settings (nut icon).
char auth[] = "the authCode from Blynk";

//wlanRouter @ Home
char ssid[] = "yourAPssid";
char pass[] = "yourAPpw";
```

**Verify and Upload the sketch**

![upload](https://user-images.githubusercontent.com/37293282/44960569-2fb53400-af02-11e8-9d11-1afa91ca1708.png)

If there is no compile-Error the blue LED is fast blinking during the Upload process. The IDE Gui will show something like this:

![ok](https://user-images.githubusercontent.com/37293282/44960617-08ab3200-af03-11e8-8687-152e88e7bdbe.png)

**In parallel we can see the Scan_Output also on the serial Monitor from the Arduino IDE**

![IDE_serialMonitor](https://user-images.githubusercontent.com/37293282/44960734-f16d4400-af04-11e8-9ee1-606a47e93b62.png)

**This will be the final Result**  - **congratulation**

![fin](https://user-images.githubusercontent.com/37293282/44960692-10b7a180-af04-11e8-970f-bfaf96e3a6c8.png)



